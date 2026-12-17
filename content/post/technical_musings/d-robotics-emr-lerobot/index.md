---
title: "基于 LeRobot Reference 模式探索 PB 级具身数据高效训练之路"
description: "地瓜机器人大模型团队与火山引擎 EMR 团队合作，用 ve-lerobot 的 Reference 模式让视频留在 TOS 不搬家、训练按需直读，并在 Uranus 世界模型上完成零拷贝接入的端到端实测"
slug: d-robotics-emr-lerobot
date: 2026-12-18 00:50:00+0800
draft: false
image: ""
categories:
  - 人工智能
  - 中文
authors:
  - "Yukun Zhou"
type: post
---

> [Lance & LanceDB 公众号](https://mp.weixin.qq.com/s/XuQqIjjrUSUgurWF-i9j1w)

## 背景：数据涨到 PB 级之后

随着真机操作数据持续积累并快速向 PB 级规模演进，地瓜机器人大模型团队面向多种机器人本体与多路相机视角采集了海量视频、关节状态与相机内外参数据，统一沉淀在火山引擎 TOS 对象存储及内部 Lance 数据湖中。这些数据将支撑数据驱动的具身智能仿真器（世界模型）Uranus 训练——给定一段动作序列，预测未来画面的演化。

在数据源的构建上，Uranus 不仅依赖地瓜自有的真机数据，也需要广泛融合 DROID、AgiBot World、RoboChallenge 等开源社区数据集。目前社区开源具身数据几乎都采用 LeRobot 格式，训练侧只要统一适配 LeRobot 接口，就可以用同一套加载逻辑混训内外部数据。面向规模持续扩大的云上训练场景，外部社区数据首先要能稳定同步到 TOS 并锁定版本，在训练时直接从 TOS 按需直读，避免在每个训练节点预下载整套数据。

更大的工程阻力来自自有数据的接入。按照标准 LeRobot 接入方式，必须先把分散在各个 episode 的原始视频重新编码、拼接整合为统一的视频文件。在几十 GB 的小规模实验里这或许可以接受，但一旦面向未来 PB 级的数据体量，这步“复制 + 重编码”带来的双份存储成本与漫长转存耗时在架构上完全不可持续；而如果直接读取内部 Lance 数据湖，又难以和社区数据集收敛到同一套 LeRobot 训练接口下混训，同时全量数据的索引转换也要求具备分布式并行生产能力。

更进一步看，即便让原始视频留在 TOS 原地不动、训练期直接按需读取，云端直读依然会带来两方面的现实考验：一方面，高频随机从对象存储拉帧，必须依靠缓存管理、批次内重复帧复用与多路相机并行解码等读取侧优化，才能扛住解码吞吐压力；另一方面，跳过重编码之后，也必须守住源视频时间轴一致性、字段对齐与使用边界，防止隐性脏数据污染模型训练。

为此，地瓜机器人大模型团队联合火山引擎 EMR 团队展开实践，依托火山团队打造的增强版 LeRobot SDK（ve-lerobot）及其 Reference（外部视频引用）模式，探索“视频留在 TOS 不搬家、训练直接按需读取”的统一训练链路，为即将到来的 PB 级具身数据规模提前做好架构准备。下面两章先由火山侧能力展开，介绍 ve-lerobot 在云端同步、TOS 直读、分布式生产与读取优化上的核心特性，以及 Reference 模式的设计机制与边界；第四章再结合 Uranus 接入 Lance 数据的实测，验证整套链路的效果。

## 火山引擎 LeRobot SDK：简介与核心特性

火山引擎 LeRobot SDK（ve-lerobot）是在社区 LeRobot 基础上构建的增强版 SDK。它保留标准 LeRobot v3 数据格式和熟悉的 Dataset 接口，把增强重点放在云上数据同步、TOS 按需读取、分布式数据集生产和训练读取优化上。已有的本地与 Hugging Face 数据集访问方式继续保留，训练侧可以沿用 LeRobot 的数据接口。

图 1｜ve-lerobot 核心能力图：同步、标准 TOS 直读、分布式生产与读取增强是并列能力，不是必须依次执行的四个步骤。图中“不可变快照”指同步工具按 commit 发布并避免覆盖；“重叠帧复用”指使用 TorchCodec 批量读取 RGB 视频时，在有界批次内对同一路相机、同一 MP4 的重复时间点去重。

<img src="/p/d-robotics-emr-lerobot/images/02.png" alt="" style="max-width: 680px;">

### 把社区数据同步到 TOS，固定训练版本

lerobot-sync-dataset 可以把 Hugging Face 上指定 revision 的数据集同步到 S3 兼容存储或 TOS。同步前先把 branch、tag 解析成具体 commit，保证元数据、Parquet 和视频来自同一个版本，再发布到按 commit 区分的快照目录；同步工具通过条件写入避免覆盖已发布文件。数据直接从 Hugging Face 流向对象存储，不需要先在本地磁盘落下完整数据集。

同步支持大文件分片上传、断点续传和分级文件校验；默认校验对象身份及校验记录，也可选择抽样或全量回读校验。重复同步同一个 commit 时跳过已验证的文件，发布新 commit 时可以在同一桶内复制未变化的文件；执行前还能通过 dry-run 查看文件数量、总大小和上传计划。完成后返回的 snapshot_uri 可以直接交给 TOS reader，用来固定一次训练使用的数据版本。

### 训练直接读 TOS，不预下载整套数据

对于标准 LeRobot v3 数据集，LeRobotDataset 支持直接读取 tos:// 根目录。必要元数据缓存在本地，Parquet 列、row group 和视频时间窗口按需读取；dataset[i]、批量索引、episode 子集和 delta_timestamps 等接口保持不变。读取侧还提供有界的 Parquet、视频块和解码器缓存，避免把完整数据集搬到训练节点。

标准格式同时支持 StreamingLeRobotDataset。它按训练 rank 和 DataLoader worker 分配 episode，让不同消费者分摊读取，并通过有界的 episode pool 和字节预算进行样本混合，支持时序窗口。这条原生 TOS reader 路径是只读的，不用于向 TOS 根目录直接录制、追加或编辑 episode；它与下节介绍的外部视频 reference 模式也有不同的使用边界。

### 按 episode 并行生产，统一提交元数据

构建新数据集时，SDK 支持在共享文件系统上用多进程或 Ray 并行写入。各 worker 处理分配给自己的 episode，独立生成数据文件，driver 校验结果后统一发布全局元数据。任务中断后可以复用已验证的 episode，只重跑未完成项，而不是从头生成整套数据。该能力面向单 driver 协调的新数据集生产，不支持多 driver 或并发追加到已有数据集。

### 增强 Lance 读取，复用已有视频

Lance 读取侧支持通过 storage_options 配置远端连接，相机数据可以采用内嵌图片、外部图片路径、视频或混合布局。get_raw_item() 和惰性的 select_columns() 让只需要状态、动作等字段的任务避免读取视频；RGB 视频可选择 PyAV 或 TorchCodec 解码。外部 MP4 引用则进一步支持让视频留在原位置，数据集只保存表格数据和引用元数据；使用 TorchCodec 批量读取 RGB 视频时，可在有界批次内合并同一路相机对同一 MP4 的取帧请求，对重叠时间点去重，减少重复解码和对象检查。

## LeRobot Reference 模式简介

LeRobot Reference 模式是 ve-lerobot 为复用已有 RGB MP4 增加的视频引用能力。创建数据集时设置 video_mode="reference"，状态、动作和任务信息照常写入，视频则保留在本地、共享文件系统或 TOS 的原位置，不重新编码、不拼接，也不复制到新数据集目录。生成的目录只有 meta/ 和 data/，视频通过路径和时间区间与 episode 关联。

### 引用记录什么

每个 episode 的每路相机都登记一份 ExternalVideoReference：source_path 指向源 MP4 的相对路径，from_timestamp 和 to_timestamp 记录引用的起止秒。一个 MP4 可以对应一个 episode，也可以被多个 episode 引用不同时间段；多相机数据则分别登记各自的视频和区间。一个 episode 的同一路相机需要对应一个 MP4 中的连续区间。

root 是生成元数据和 Parquet 的目录，video_root 是原视频根目录或 TOS 前缀，两者可以分开。source_path 必须是相对 MP4 路径，不能包含 ..，也不能填写完整 TOS URI。换机器或调整存储前缀时，可以在读取时覆盖 video_root，只要保留相同的相对文件布局，就不用重写引用索引。

图 2｜Reference 模式的存储与读取：元数据和表格数据保存在本地或共享文件系统，原 MP4 留在 TOS；训练时通过路径和时间区间按需取帧。图中两个 episode 的时间区间为示意。

<img src="/p/d-robotics-emr-lerobot/images/03.png" alt="" style="max-width: 680px;">

### 生成时只写非视频数据，读取时再取帧

导入时，add_frame() 只接收已经对齐的状态、动作、任务等非视频字段，不需要提供图像。一个 episode 完成后，通过 save_episode(video_refs=...) 为全部视频特征登记同名引用；SDK 校验路径、帧率、分辨率和时间范围，并抽样解码生成图像统计量。最后调用 finalize() 保存数据并释放导入资源。

读取仍通过普通 LeRobotDataset 接口。reader 把 episode 内的时间戳加上引用起点，定位到源视频中的对应时刻，再按需取帧。TOS 视频通过范围请求探测和解码，不生成本地视频副本；PyAV、TorchCodec、时序窗口和多进程 DataLoader 都可使用。读取量仍受视频索引位置和关键帧间隔影响，reference 模式省掉的是导入阶段的视频复制与重编码，训练时的视频读取和解码仍然需要执行。

### 视频复用的前提是时间和字段一致

源视频必须是 RGB MP4，具有从零开始的恒定帧率时间轴，并与数据集声明的 fps 一致；状态和动作也要预先对齐到这个帧率。引用起点应与视频帧时间对齐，区间采用左闭右开边界，并覆盖该 episode 的全部逻辑时间点。不同相机可以使用不同起始时间，但每一路都必须覆盖同一条任务记录所需的观测时刻。

reference 模式不会自动完成状态、动作与视频的时间对齐。路径、帧率、分辨率和引用范围问题会在保存 episode 时校验；模型需要的像素值域仍要在训练接入层对齐。原视频在导入和训练期间也必须保持稳定，迁移或共享引用数据集时，要同时保证目标环境能访问对应的视频根目录。

### 与标准 TOS 直读区分开

当前 reference 模式要求 meta/ 和 data/ 位于本地或共享文件系统，只有被引用的视频可以在 TOS；训练使用随机访问方式，设置 dataset.streaming=false。第二节所述“标准 LeRobot v3 数据集整体放在 TOS，并支持 streaming”是另一条读取路径，不能直接套用到外部视频引用数据集。

本版引用模式暂不支持深度视频、变帧率、逐帧时间映射、同一相机跨多个 MP4，以及引用模式与编码模式混用。连接 TOS 时，endpoint 和 region 通过 storage 或环境变量配置，访问密钥与令牌由运行环境提供，不写进元数据或训练配置。TOS 多进程读取使用 spawn，每个 worker 建立自己的连接，避免通过 fork 继承已打开的客户端。

## 实测：把 Lance 数据接进地瓜机器人 Uranus 世界模型中

落在地瓜机器人 Uranus 这类多视角条件可控的具身世界模型上，数据接入远不只是“把视频读出来”。基于视频扩散与控制架构，Uranus 每次训练采样都需要一段连续的时序窗口、三路同步相机画面与统一的 [0, 255] 像素值域，并依据关节状态和相机内外参实时解算运动学（FK）、在线渲染三路相机骨架控制条件。地瓜机器人大模型团队围绕 Uranus 的真实训练诉求，基于 Lance 数据湖验证了跨本体零搬家接入、输入适配改造以及从纯解码到 8 卡集群训练的全链路表现。

### 数据与方案

为了验证 Uranus 跨机器人本体统一训练的可行性，本次从内部 Lance 数据湖选取了覆盖三种本体的四个子集（每个子集各取 2 个 episode 样例，均为 30fps、三相机），其中 ALOHA 与 ARX5 为 480×640，AgiBot G2 则存在 400×640 与 528×640 的相机异构分辨率：

<img src="/p/d-robotics-emr-lerobot/images/04.png" alt="" style="max-width: 680px;">

<img src="/p/d-robotics-emr-lerobot/images/05.png" alt="" style="max-width: 680px;">

三种本体的状态和动作字段长度不一样，ALOHA 是 16、ARX5 是 8、AgiBot G2 是 18。转换时统一补到 18 位，训练时再按各自长度截断，多个数据集就能混在一起训练。其中 rc-rollout 的两个 episode 实际上共用了 TOS 上同一批 3 个 MP4 文件，只通过不同的时间区间区分片段。

### 不转存，只记引用：对比社区版重编码的存储与时间代价

转换这一步的关键，是按照第三章的 Reference 模式做到“不动原始视频”。转换脚本中将 video_mode 设为 "reference"：

```python
dataset = LeRobotDataset.create(
    repo_id=repo_id,
    fps=fps,
    features=features,
    root=out_root,
    use_videos=True,
    video_mode="reference",        # 视频不拷贝、不重编码
    video_root="tos://uranus-data/",
)
```

每个片段对应的引用这样存：

```python
video_refs["observation.images.cam0"] = ExternalVideoReference(
    source_path="raw/rc-table30/episode_001.mp4",   # 源视频在 TOS 根目录下的相对路径
    from_timestamp=0.0,                             # 这段数据从第 0 秒开始
    to_timestamp=10.5,                              # 到第 10.5 秒结束
)
dataset.save_episode(video_refs=video_refs)
```

一个引用只有三个字段：源视频在 TOS 根目录下的相对路径、这段数据在源视频里的起止秒。四个子集共计 8 个 episode、16,734 逻辑帧，导出目录里没有任何视频文件，合计只占 4.03 MiB，却直接索引了 TOS 上 222.28 MiB 的原始 MP4。

为了量化对比社区方案的转存代价，在同台机器上取 rc-table30 v1（2 个 episode、3,150 帧、3 相机）作为样本，实测了社区原版 lerobot==0.4.4 必须走的重编码转存路径（基于预下载到本地盘的原始 MP4 计时，未计入网络下载时间）：

<img src="/p/d-robotics-emr-lerobot/images/06.png" alt="" style="max-width: 680px;">

可以看到，走社区标准转存时，仅 2 个 episode 就要新生成 35.72 MiB 的视频副本（总产出体积为 Reference 模式的 52.8 倍）；如果使用社区默认的 libsvtav1 编码器，单集体积甚至与 H.264 双集相当，且需要持续吃满多核 CPU 进行软编码。随着未来数据迈向 PB 级，省掉这整份视频副本和重编码耗时就是决定性的架构收益。

### 读取优化

不转存省了存储，代价是训练要频繁从 TOS 上按字节区间随机直读原始视频。结合第二章的读取侧增强与第三章的时间轴前提，地瓜机器人大模型团队在读取链路落地了时间轴校验与并发解码优化。

读视频之前，先校验源视频的时间轴是否满足第三章“零起始恒定帧率”的要求：

```python
index = fetch_mp4_index(path, read_range, file_size=size)   # 读 mp4 的采样表
pts = np.sort(index.sample_pts)                              # 每一帧的实际时间戳
if not np.allclose(pts, np.arange(len(pts)) / fps, atol=tolerance_s, rtol=0):
    raise ValueError("reference videos require a zero-based constant FPS timeline")
```

index.sample_pts 是源视频里每一帧的实际时间戳，np.arange(len(pts)) / fps 是按声明帧率推算的理论时间点。两个对不上就直接报错，像社区 DROID 数据集中部分“容器头写 60fps、实际 15fps”的源视频在这一步就会被直接拦截。

真正解码时，ve-lerobot 在 TorchCodec 路径下通过线程池按相机数并发解码，而不是逐路串行：

```python
max_workers = len(video_keys)                     # 三路相机 = 三个线程
pool = ThreadPoolExecutor(max_workers=max_workers)
batches = pool.map(decode, requests)              # 三路相机的视频同时解
```

在 rc-table30 v1（3 相机 480×640，30fps）上对比了社区版 lerobot==0.4.4（读取本地 SSD 上的标准重编码产物）与 ve-lerobot（Reference 模式直接从远端 TOS 按需直读原 MP4）在 34 帧连续训练窗口（即 Uranus 实际使用的 33+1 帧窗口，单窗含 102 个相机帧）下的吞吐表现：

<img src="/p/d-robotics-emr-lerobot/images/07.png" alt="" style="max-width: 680px;">

这组对照直接体现出后端选型与批处理优化的差距。在 TOS 随机区间读取下，PyAV 频繁触发远程 seek 往返，吞吐只有约 20 f/s；切换至 TorchCodec 后，如果训练侧仍用 Python 循环逐帧调 ds[i]，吞吐停在 108–117 f/s；一旦改为切片 ds[s:s+34] 或 delta_timestamps 窗口读取，触发 ve-lerobot 的单 MP4 请求合并、三相机线程池并发与远程字节缓存复用，吞吐立刻跃升至 525–694 f/s（提速 4.8×–6.0×）——即便视频留在远端 TOS 直读，速度依然比已经转存到本地 SSD 的社区版 lerobot==0.4.4（355.55–421.87 f/s）快出 1.5×–1.9×。

除此之外，实测专门验证了第二章提到的“重叠帧复用”机制：在有界批次（64 MiB working set）内通过 getitems 发起批量读取时，32 帧连续批量相比逐次循环将吞吐从 115.56 f/s 提升到 403.91 f/s（3.50×），而 64 帧 4× 重叠请求（16 个物理帧各重复 4 次）则从 93.85 f/s 提升到 347.30 f/s（3.70×），大幅减少了重复解码开销。

进一步按第三章的 spawn 规范开启多进程 DataLoader，在同一 34 帧窗口配置下测试不同 num_workers 的稳态吞吐，两者的扩展差距更加明显：

<img src="/p/d-robotics-emr-lerobot/images/08.png" alt="" style="max-width: 680px;">

社区版受限于单样本三相机串行解码与每次重开解码器，nw=4 仅跑出 559.38 f/s；而 ve-lerobot 远端直读 TOS 在 nw=0 就已经大幅领先，在 nw=8 下进一步扩展到 1192.50 f/s（每秒稳定供给 11.69 个 34 帧三相机窗口）。至于跨本体 4 子集混合读取场景（MultiLeRobotDataset，共 16,734 帧，含 rc-rollout 长序列视频及 AgiBot G2 异构分辨率视频），34 帧窗口平均吞吐为 258.84 f/s（P50 = 401.04 ms/窗），主要受多数据集间跨 12 路源 MP4 随机跳转时的解码器缓存淘汰（capacity=8）及长视频区间跨度影响。

### 训练接入：LerobotInputAligner 与取帧方式的工程差异

遵循第三章的边界约定（meta/ 和 data/ 位于本地或共享文件系统、随机访问设置 dataset.streaming=false、spawn 多进程），训练侧不用新写一套数据读取代码，在 train.py 里加一个分支即可复用 LeRobot 的读取器：

```python
if dataset_type == "lerobot":
    from lerobot.datasets import LeRobotDataset, MultiLeRobotDataset
    if len(repo_ids) == 1:
        dataset = LeRobotDataset(repo_id=repo_ids[0], root=..., return_uint8=True)
    else:
        dataset = MultiLeRobotDataset(repo_ids=repo_ids, root=root or None)
```

但 LeRobotDataset 与 MultiLeRobotDataset 本质上都是单帧数据集（每次 ds[i] 只返回 1 帧），而 Uranus 需要连续 34 帧窗口以及同步的图像缩放和在线骨架条件。为此，地瓜机器人大模型团队在数据集外层封装了适配层 LerobotInputAligner，专门完成单帧到 Uranus 训练样本的转换，使 UranusTrainingModule 与训练主循环保持零侵入：每次取样时，它从数据集中取出连续 34 帧，将 MultiLeRobotDataset 默认返回的 [0, 1] 浮点画面还原回 Uranus VAE 预处理预期的 [0, 255] 值域，双线性缩放到训练分辨率 192×320，并基于剥离补零后的关节状态与相机内外参实时渲染三路相机骨架视频（同步缩放内参并对齐世界坐标系外参）。

在实际调优中，地瓜机器人大模型团队定位到影响 Uranus 数据供给的关键一环：取这连续 34 帧的调用方式。早期 LerobotInputAligner 为兼容只支持整数索引的 MultiLeRobotDataset，在 _load_slice 里用 for 循环连续调用 34 次 ds[i]。在 ve-lerobot 底层看来，这等同于 34 次互不关联的单帧请求，既重复查表又无法合并解码。当改用切片批量 ds[s:e]（触发 ve-lerobot 的 get_items 与 ThreadPoolExecutor 三相机线程池并发解码）——并在 MultiLeRobotDataset 混训场景下增加子集切片派发，把连续区间直接映射到对应子集 sub[loc_s:loc_e] 后——单次调用即可一次性批量读表并并发解完三路连续帧，彻底释放了 ve-lerobot 的云上读取优化能力。

### 吞吐汇总与端到端训练流水线拆解

在此前同等网络环境的纯解码四口径专项对比中（pickle 指此前加载帧元数据、按相机逐个解码的基线方式），新版 ve-lerobot 的并发优化已经把封装和格式开销基本消除：

<img src="/p/d-robotics-emr-lerobot/images/09.png" alt="" style="max-width: 680px;">

同样三相机并行的口径下，新版 ve-lerobot 与 pickle 并行裸解码基本打平（284.01 对 269.40，差距在约 5% 正常波动范围内），较旧版 56.60 f/s 提升约 5 倍；如果 pickle 保持现有的三相机串行加载不动，训练时单样本窗口新版 lerobot 约有 2.7 倍 优势。

为了进一步看清落到真实训练时的完整耗时构成，我们在开发机（num_workers=0）上按同一输出规格（33+1 帧、3 相机、192×320、开启在线骨架渲染）对五组配置做了逐段拆解实测。其中 UranusDataset 是读取 meta/train.txt（DROID 720×1280 源视频）的原生产基线，LerobotInputAligner 单集对比了 rc-table30 v1 子集下“逐帧循环 ds[i]”与“切片批量 ds[s:e]”两种取帧方式，4 子集混训则对比了 MultiLeRobotDataset 下“逐帧循环”与“子集切片派发”的表现（注：UranusDataset 基线源视频为 720p，四个 LeRobot 子集原视频为 400p–528p，两者原始解码像素量不同，此处重点对比耗时占比结构及两种取帧写法的直接收益）：

<img src="/p/d-robotics-emr-lerobot/images/10.png" alt="" style="max-width: 680px;">

拆解结果表明，原 pickle 链路（解码占 88.3%）与 LerobotInputAligner 早期循环写法（取帧占 84.1%–86.7%）都把绝大部分时间消耗在未合并的解码等待上；而在 resize（约 125–143 ms）与三路骨架渲染（约 56–60 ms）开销完全不变的前提下，改为切片批量与子集切片派发后，单集取帧耗时从 951.2 ms 降至 191.0 ms（5.0× 加速），4 子集跨本体混训取帧从 1224.2 ms 降至 282.8 ms（4.3× 加速），端到端单窗加载分别缩至 375.3 ms 和 486.2 ms（提速 2.9×–3.0×）。视频直读占比已降到 50.9%–58.2%，不再是压倒性瓶颈。

最终在 8 卡多卡训练集群上，地瓜机器人大模型团队混训上述四个跨本体子集完成了 Uranus 端到端验证。在整个训练过程中，配合异步预取机制，训练步间的数据读取等待时间始终稳定在 0.007–0.009 ms 量级（wait=0.00），整体训练吞吐稳步保持在 3.86 samples/s，没有出现因 TOS 远程直读导致的 GPU 算力空转——验证了“视频留在 TOS 不搬家”的链路能够直接支撑 Uranus 的多卡多本体实时训练。

## 未来工作

本次验证跑通了从内部数据湖到 Uranus 的零拷贝接入闭环，下一步将依托火山引擎团队在分布式数据集生产与社区数据版本化同步上的能力，把这套链路逐步推广至全量真机数据与更多开源数据集，为未来 PB 级数据规模的平滑扩容做好准备。随着多源数据全量汇入，研发重心也将从“格式兼容”转向“数据质量”与“标准契约”——一方面在入库阶段引入轨迹质量评估与冗余筛选，甄别真正有助于世界模型泛化的高价值样本；另一方面把跨本体维度对齐、时间轴规范等工程约定沉淀为统一的数据契约，让自有数据与社区数据在同一标准下长期协同。

在免去视频复制和重编码之后，数据侧的核心优化空间已转移到“云端直读”与“端到端训练流水线”上。后续将继续发挥云原生读取优化的潜力，沿着读取缓存、样本采样与计算预处理（如 latent 预计算）等方向深入打磨，并结合 Reference 模式向更丰富的多模态与存储形态演进，进一步抹平云上直读与本地加载之间的每一层开销。
