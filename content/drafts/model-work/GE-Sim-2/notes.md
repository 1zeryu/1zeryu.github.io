---
title: "GE-Sim 2.0 问答记录"
description: "按时间记录关于 GE-Sim 2.0 的提问与回答，供写博客时查证"
slug: ge-sim-2-notes
date: 2026-11-03 11:00:00+0800
draft: true
build:
  render: never
  list: never
categories:
  - 人工智能
tags:
  - GE-Sim 2.0
  - 具身智能
authors:
  - "Yukun Zhou"
type: post
---

> 用途：逐条记录我问过的问题和当时的回答，方便写博客时回溯。不做知识总结。后续提问继续追加到文末。

## 2026-11-03

### Q1：引子段落帮我理通顺

**问**：`content/post/model-work/GE-Sim-2/index.md` 帮我理通顺（选中“具身 3D 仿真器和数据驱动的具身仿真器）的 Benchmark。之后需要对现有的工作进行评估，而 GE-Sim 系列是国内较早在数据驱动仿真器上的探索 / ### 项目介绍”）。

**答**：给出改写方案：把“一直在做……这个项目，并且最近弄了一个……”拆成两句；“关于……的 Benchmark”改成“具身仿真器的 Benchmark，覆盖……”避免“仿真器”重复嵌套；“之后需要对现有的工作进行评估，而 GE-Sim 系列是……”改为“接下来……，而……正是……的项目之一”补主语衔接；中英文之间补空格（具身 3D、GE-Sim），句末加句号。

### Q2：补充“借鉴 GE-Sim 2.0”后的润色

**问**：我们研发 Uranus 的时候借鉴和学习了 GE-Sim 2.0，相当于参考了这个工作；这篇文章主要是记录一些个人的理解。据此再通顺一遍。

**答**：改成“……GE-Sim 2.0 于今年上半年发布，我们研发 Uranus 时也借鉴和学习了这项工作。这篇文章主要记录我对 GE-Sim 2.0 的一些个人理解。”并指出行尾还挂着未完成的“对 GE-Sim 2.0”，建议引出下文时写成“下面结合算法、代码和实验，对 GE-Sim 2.0 做一次梳理”。

### Q3：GE-Sim 2.0 功能的段落通顺

**问**：`index.md` 通顺一下（选中“从功能上来说，GE-Sim 2.0 被训练的目的是……要能预测出瓶子的未来状态（被抓取还是没有被抓取）。”）。

**答**：主要改四处：①“被训练的目的是”改为“定位是”，删掉重复的“模拟机器人在执行过程中遇到的各种环境和交互”；②“也就是其实质是作为一个仿真环境存在”删掉，与前半句重复；③三处“在已知……的情况下”合并为一次前提；④例子精简为“以抓瓶子为例，已知机械臂未来的动作轨迹……”，括号改为破折号收尾。

### Q4：第 27 行技术描述“感觉不太对”

**问**：`index.md` 感觉不太对，这个说法（选中“从技术实现上看，GE-Sim 2.0 实际是一个以动作为控制条件（机械臂/机器人的动作）的视频生成模型……多视角，动作控制，视频生成是 GE-Sim 2.0 的核心设计思路。”）。

**答**：查 README、docs 和 arXiv 后指出三处不准确：

1. “视频生成模型”说小了——它是 closed-loop video world simulator，即以动作为条件的世界模型；视频只是输出形态，同时输出机器人预测状态（Pose-Expert predicted state）。
2. “初始观测”不准确——动作不是直接喂进去，16 维关节目标要先经正运动学生成“轨迹带”（trajectory band）和相机位姿作为条件；闭环运行时上一步生成的画面就是下一步观测。
3. 核心设计点漏了闭环——原句只列“多视角、动作控制、视频生成”，而闭环长时程生成才是它能当仿真器用的前提。

改写为：“从技术实现上看，GE-Sim 2.0 本质上是一个以动作为条件的视频世界模型，而不只是一个视频生成模型……多视角、动作条件、闭环长时程生成，是它的三个核心设计点。其中闭环最关键：上一步生成的画面会成为下一步的观测输入，这也是它能当仿真器用的前提。”

依据：本地仓库 README、`docs/closed_loop.md`、[arXiv 2605.27491](https://arxiv.org/abs/2605.27491)、[项目主页](https://ge-sim-v2.github.io/)。

### Q5：帮我梳一遍代码结构，方便随时定位

**问**：`/Users/zhouyukun/work/codes/temp/GE-Sim-V2` 帮我看一下这个工作，主要阅读一下代码的结构，然后方便我随时能找到对应的代码。

**答**：整体是三层：`WorldModelEnv`（客户端，Gym 风格）→ HTTP → `WorldModelServer` → `WorldModel` 抽象 → `GeSimV2WorldModel`（Cosmos 视频主干 + Pose Expert）→ diffusers 风格 pipeline。

一次 `step` 的调用链：

1. `examples/closed_loop.py`：策略给出 `(50,16)` 动作，调用 `env.step()`。
2. `src/gesim/env.py`：压缩动作块（50→25）→ `PolicyBandRenderer` 渲染轨迹带和逐帧 c2w → `/set_episode_traj` → `/step` → 用最后一帧和预测状态组装新 `Observation`。
3. `src/gesim/client/transport.py`：动作以 float32 直接发送，返回帧是逐帧 JPEG 解码后的数组。
4. `src/gesim/server/app.py`：解析二进制块、校验 chunk 长度、加锁调用 `model.step`，按 T 帧逐张编码 JPEG 返回。
5. `src/gesim/models/gesim_v2/model.py` 的 `inference`：准备 memory（chunk 0 复制首帧 4 份，之后从生成帧 linspace 采样）→ 切本轮轨迹带与 c2w → 生成 6 通道 ray map → 拼 9 通道条件 → 组装 PE 输入 → 调 pipeline → 拆输出、更新历史缓冲。
6. pipeline：第一遍视频 latent 4 步蒸馏去噪；第二遍只跑 pose 分支，复用第一遍保存的 video buffer。
7. transformer forward：28 层视频主干（每 3 层一次跨视角注意力）+ 挂在后面的 Pose Expert 块。

目录速查（根目录 `/Users/zhouyukun/work/codes/temp/GE-Sim-V2`）：

| 层 | 文件 | 职责 |
|---|---|---|
| 入口 | `examples/closed_loop.py` / `replay.py` | 闭环 rollout / 回放录制 episode |
| 客户端 | `env.py` | Gym 封装：reset/step/存视频 |
| 客户端 | `client/transport.py` | HTTP + 二进制块协议 |
| 客户端 | `client/codecs.py` | JPEG 编解码、块打包 |
| 数据 | `episode.py` | episode bundle 格式与加载 |
| 数据 | `action_chunk.py` | 长动作块压缩 |
| 条件 | `conditioning/policy_band.py` | 闭环：动作→正运动学→轨迹带 |
| 条件 | `conditioning/band.py` | 开环：用录制 eef 轨迹渲染 |
| 条件 | `conditioning/kinematics.py` | 编译好的 G01 正运动学 `.so` |
| 服务端 | `server/app.py` | 路由与单会话锁 |
| 服务端 | `server/__main__.py` | 启动器（`--demo` 空跑看板） |
| 服务端 | `server/dashboard.py` | 单页监控看板 |
| 抽象 | `models/base.py` | `WorldModel` 接口 + 注册表 |
| 模型 | `models/gesim_v2/model.py` | 权重加载、memory、条件拼装 |
| 模型 | `pipelines/pipeline_cosmos_acwm_PE_eff.py` | 两段式去噪调度 |
| 模型 | `transformers/transformer_cosmos_multiview_PE.py` | 多视角 DiT 主干 + PE 分支 |
| 模型 | `autoencoders/autoencoder_kl_wan.py` | Wan VAE（8× 空间、4× 时间压缩） |
| 模型 | `raymap.py` | 由 c2w 生成 6 通道射线图 |
| 模型 | `schedulers/scheduling_flow_match_euler_discrete.py` | Flow-match Euler，支持蒸馏 sigma |
| 加速 | `liger_norms.py` / `triton_rope.py` / `sparge_attention.py` | 算子级加速，config 可关 |
| 策略 | `policies/openpi.py` + `openpi_serving/serve_pi05.py` | pi05 websocket 客户端与服务端 |
| 奖励 | `rewards/base.py` | 只定义协议，不内置模型 |
| 部署 | `scripts/serve_world_models.py` | 每卡起一个服务，自动改 device |
| 配置 | `configs/gesim_v2.yaml` | 权重路径、4 步蒸馏、加速开关 |
| 批量 | `run.py` | 多服务器批量回放 |

维度约定：

- 动作 `(L,16)`，布局 `[左臂7, 左夹爪1, 右臂7, 右夹爪1]`，绝对关节目标。
- 输出帧 `(T,3,V,H,W)`，V=3（头 + 左右腕），384×512。
- 轨迹带 `(3,V,T,H,W)`，c2w `(V,T,4,4)`。
- 条件：3 通道轨迹带 + 6 通道 ray map = 9 通道，拼在 latent 后面。
- PE 输入 `(1,58,16)` = 历史动作 4 + 未来动作 25 + 历史姿态 4 + 未来噪声姿态 25，输出未来 25 帧 16 维。
- 常量集中在 `model.py`：`CHUNK_SIZE=25`、`N_PREV=4`、`N_VIEW=3`、`FPS=30`。

想改某处去哪：换机器人/夹爪看 `kinematics.py` 的 `.so` + `policy_band.py` 的 16→14 映射 + `norm_stats.json`；改时序/分块看 `model.py` 常量 + `action_chunk.py`；接策略继承 `policies/base.py`；接 reward 实现 `rewards/base.py`；加新世界模型继承 `WorldModel` 并注册到 `models/base.py`；调速度看 `configs/gesim_v2.yaml`。

两个容易踩的点：①返回帧是 JPEG 有损的（`server/app.py` 逐帧编码），做画质评测会混入压缩误差；②文本条件并不是动态的——`set_task` 没有在模型里重写，实际用的是 `prompt_embeds.pt` 里预计算好的一条固定 embedding。

建议阅读顺序：`closed_loop.py` → `env.py` → `transport.py` → `server/app.py` → `model.py` 的 `inference` → pipeline 二段式 → transformer 的 PE 分支。

### Q6：整个推理过程画张图；训练代码开源了吗

**问**：那整个推理过程，帮我画张图理解一下，整个数据流是怎么走的，目前开源了训练的代码吗，还是只开源了推理代码？

**答**：画了数据流图（白底、编号从 0 开始）：[ge-sim-2-inference-flow.svg](file:///Users/zhouyukun/work/codes/github/1zeryu/diagrams/ge-sim-2-inference-flow.svg)。

三个最值得记住的机制：

1. Memory（步骤 5）：chunk 0 没有历史，只能把首帧复制 4 份充当“过去”；chunk 1 之后从已生成的全部帧里 linspace 抽 4 帧。轨迹带和 c2w 用同一组下标，保证画面与几何条件对齐。
2. 条件（步骤 6）：进模型的不是原始图像，而是 3 通道轨迹带 + 6 通道射线图共 9 通道，拼在 latent 序列后面；memory 视频另经 VAE 编码作为条件 latent。
3. 两遍去噪（步骤 7-8）：先跑视频主干出画面，再复用保存的 video buffer 只跑 Pose Expert 分支预测关节，共享主干特征，第二遍很便宜。

训练代码：**没有开源，仓库只有推理与服务**。依据：

- `src/gesim` 全目录没有 loss、优化器、dataloader、训练循环；`_load()` 只做权重加载，VAE / scheduler / transformer 全从 checkpoint 读。
- 全仓库唯一带训练代码的地方是 `third_party/openpi`，那是上游 Physical Intelligence 的策略训练框架，与 GE-Sim 世界模型无关。
- `run.py` 是批量回放，`scripts/` 是多卡起服务，`tools/` 只做数据格式转换。
- README 发布记录只有技术报告、代码、权重，没有训练配方或数据说明。

所以能推理、评测、接自己的策略和奖励，不能复现训练，也没有微调脚本。

### Q7：50 帧压成 25 的代码在哪、具体怎么做

**问**：50 帧动作压成模型块长 25，这个的代码在哪里，我想知道具体怎么做的。

**答**：实现是 `src/gesim/action_chunk.py` 的 `compress_action_chunk`（L21-L63），调用在 `env.py` L144-L146；开关 `WorldModelEnv(..., compress_actions=True, chunk_size=25)`，默认开启。

做法：

1. 只降采样：`L < 25` 直接报错，不补帧造数据；`L == 25` 原样返回。
2. 夹爪（第 7、15 维）→ 最近邻抽取：`idx = round(linspace(0, L-1, 25))`，50 帧取到 0,2,4…49，保留开合时刻。
3. 机械臂 14 维 → 首尾保留 + 中间平均池化：第 0 行取原第 0 行，第 24 行取原第 49 行；中间 48 行用 `adaptive_avg_pool1d` 压成 23 行，每箱约 2.09 行。
4. 输出 `(25,16)`，仍是绝对关节目标，只是时间轴压掉一半。

为什么是 50→25：pi05 一轮吐 50 步，世界模型一次只消费 25 帧（`CHUNK_SIZE=25`）。压成 25 是一轮策略只触发一次推理；代价是时间分辨率减半，一帧大致对应真实两步。

不想牺牲时间分辨率就 `compress_actions=False`，`env.py` L150-L159 会按 25 切成两个子块，各自渲染轨迹带、各自调 `/step`，最后拼帧：压缩 = 少一次推理、时间变粗；切分 = 多一次推理、时间完整。

注释里的“server-parity”指池化规则与服务端预处理一致，不是服务端也会压缩；压缩实际在客户端发生。

### Q8：中间做平均池化的目的是什么

**问**：中间做平均池化的目的是？

**答**：三件事：抗混叠、保持端点、贴合训练分布。

1. 抗混叠（最主要）：50→25 相当于采样率减半，直接抽第 0、2、4… 帧会丢一半信息，机械臂快速运动或轻抖时容易被采成带偏的样本、轨迹“跳着走”。相邻两步平均相当于跨度 2 的均值滤波，用区间内的等效匀速运动代表这两步，后续 FK 渲染的轨迹带更接近真实执行路径。
2. 端点必须精确，所以只池化中间：首行决定这段动作从哪起步，要和上一 chunk 的末帧（memory 条件帧）接上；末行决定下一 chunk 的初始位姿。被平均带偏会随 chunk 累积误差。代码显式保留 `out[0]` 和 `out[-1]`。
3. 和训练时的预处理一致：注释里的 “server-parity” 指训练时动作就按这套规则降采样，推理换规则会让轨迹带的时序统计和幅度分布错位。

为什么夹爪不能这么处理：夹爪是离散开关量，平均会得到 0.5 这种“半开”非法状态，还会抹平开合时刻，所以那两维改最近邻。

代价：平均会削弱快速往复运动的幅度，所以只用于压缩模式；想保留完整时间分辨率就关掉压缩、改走子块切分。

注：代码注释只写了做法（keep first/last, avg-pool interior），没写动机；抗混叠 / 端点连续 / 训练一致是从实现和上下文推断的。

### Q9：第二步“正运动学 → 轨迹带”的代码，轨迹带到底是什么

**问**：接下来我们看第二部正运动学到轨迹带的代码，主要是我不太懂轨迹带是什么。

**答**：一句话：轨迹带是把动作“画成一段视频”。每一帧是一张 384×512 的灰度背景图，上面画出左右两条机械臂的骨架和夹爪状态，投影方式与真实相机一致。连续 25 帧拼起来，就是一段只有几何、没有外观的机械臂动作视频。它不是轨迹曲线图，而是可被视频模型直接读取的视觉条件。

代码路径：

1. `PolicyBandRenderer.render()` → `render_policy_traj_from_bundle`（`policy_band.py` L162-L251）：16 维动作 → 正运动学 `fk_action` → 14 维末端位姿 `eef_rpy`（L102-L132）；同时算逐帧 c2w，头相机固定用录制值，两个腕相机用 `T_base_link7[t] @ T_link7_camera`（L135-L159）。
2. `render_traj()` → `_render_traj_fast`（`band.py` L317-L492），真正的画图在这里。
3. 输出 `(3, V, 25, 384, 512)`，数值 [0,1]，交给 `/set_episode_traj`。

`eef_rpy` 的 14 维布局：`[左xyz, 左rpy, 左夹爪, 右xyz, 右rpy, 右夹爪]`。

每帧画什么：

| 元素 | 画法 | 编码的信息 |
|---|---|---|
| 背景 | 统一灰度 50/255 | 中性底，无信息 |
| 圆点 | 末端原点投影位置，半径 `clip(1 - 距相机距离 - 0.07/0.73, 0, 1) × 100` 像素 | 末端在画面里的位置；越近圆越大，近似透视 |
| 三根“棍” | 原点连到末端坐标系局部 +0.1m 的 x/y/z 轴端点，线宽 8px | 末端朝向 |
| 左臂配色 | 圆点用 Greens 色图，三根棍固定蓝/黄/青 | 左夹爪开合度映射到颜色深浅 |
| 右臂配色 | 圆点用 Reds 色图，三根棍固定品红/红/绿 | 右夹爪开合度 |

夹爪颜色映射：`norm = (grip × 85 + 35) / 120`。投影前 `correct[2,3] = 0.15`，把末端沿相机 z 轴推 15cm，对应夹爪指尖相对 link7 的偏移。

为什么这么设计：

1. 不需要额外的动作编码器：动作渲染成和图像同构的张量，可直接和画面 latent 拼接（3 通道轨迹带 + 6 通道射线图）。
2. 几何先验显式化：模型看到的是“机械臂在这台相机里会出现在哪、什么角度、夹爪张多大”，而非 16 个抽象数字。
3. 与评测场景一致：投影用该 episode 的内外参，条件图和生成画面在同一套相机几何里。
4. 跨本体成本低：换机器人只需换 FK 和相机安装关系，画法不变。

两个易误解点：①轨迹带不过 VAE，它在像素空间被缩放到 latent 分辨率（7×48×64）后直接拼通道，只有 memory 视频走 VAE；②它记录的是“意图”不是“结果”——夹爪闭合后瓶子有没有被抓住，轨迹带本身给不出答案。

### Q10：这里是不是涉及正向动力学和图形学

**问**：这里是不是涉及正向动力学和图形学知识？

**答**：是图形学，但不是“正向动力学”。这里用的是正运动学（forward kinematics）：输入关节角，沿 URDF 链算出末端位姿；正向动力学（forward dynamics）是输入力矩算加速度，属于物理仿真，这条链路里没有。

图形学部分集中在 `_render_traj_fast`：

1. 齐次变换：xyz + rpy → 4×4 位姿矩阵，`T_world←eef`。
2. 相机模型：`w2c = inv(c2w)`，`p_cam = w2c @ T_eef @ p_local`，再 `uv = K @ p_cam`，做透视除法 `u = fx·X/Z + cx`、`v = fy·Y/Z + cy`。就是标准针孔相机投影。
3. 栅格化：圆点用距离掩码填充，线条按 Bresenham 思路逐像素描点，并用偏移向量模拟 8px 线宽。
4. 简单的深度线索：圆心半径随到相机的距离线性衰减，模拟“近大远小”。
5. 颜色映射：夹爪开合度经 matplotlib 色图映射为 RGB。

没有的东西：没有 z-buffer、遮挡、光照、材质，也没有物理引擎——只有一个常数灰度底加几个图元。所以它很便宜（向量化实现约 10ms，参考实现约 750ms），并且“物理”完全交给学出来的视频模型，而非渲染器。

### Q11：跑几个官方样本的轨迹带渲染视频

**问**：官方提供了几个样本，你能跑几个渲染出来的视频吗，我这样更好理解。

**答**：在远程 `/LargeModelDev/users/yukun.zhou/codes/github/GE-Sim-V2`（仓库自带 `.venv`，torch 2.10+cu128、cv2 4.11、numpy 1.26）用 `render_traj_from_bundle` 渲染了 3 个 demo，纯 CPU，44 秒跑完：

| 样本 | 帧数 | 时长（30fps） | 文件 |
|---|---|---|---|
| demo_000 | 456 | 15.2s | `renders/ge-sim-2/demo_000_band.mp4` |
| demo_001 | 299 | 10.0s | `renders/ge-sim-2/demo_001_band.mp4` |
| demo_002 | 625 | 20.8s | `renders/ge-sim-2/demo_002_band.mp4` |

另有各样本第 120 帧的静帧 png，便于快速查看。

读图方式：三个视角横向平铺（头相机 + 左右腕相机）。圆点位置 = 末端在画面中的位置，圆点大小随离相机距离变化，颜色深浅 = 夹爪开合度（左臂 Greens、右臂 Reds）；三根短线 = 末端坐标系的 x/y/z 轴，编码朝向。整段视频就是这段动作的骨架动画，没有纹理、光照和遮挡。

说明：这里渲染的是 `render_traj_from_bundle`，用的是录制的 EEF 位姿（回放模式）；闭环模式则先由动作经正运动学生成 EEF，再走同一套渲染。

### Q12：模型拿到的动作信息是不是就是这个视频；第三步“上传”传了什么

**问**：也就是在后续的流程中，模型实际上拿到的动作相关的信息就是这个视频吗；接下来我们可以跳到第三步上传，我主要想知道这里上传了什么东西。

**答**：分两条支路看。**画面生成这条路，是的**：视频 transformer 的动作相关信息只有 9 通道条件（3 通道轨迹带 + 6 通道射线图），16 维动作本身不进视频分支。但**网络里另一条支路吃了原始动作**：Pose Expert 分支输入 `(1, 58, 16)`，其中 25 行是未来动作数值，用来预测机器人自身状态，不参与出图。另外轨迹带只编码末端位姿 + 夹爪开合，**丢掉了臂的关节构型**（肘部角度不同但末端位姿相同的两种姿态，轨迹带完全一样）。

上传分三次，按调用顺序：

| 端点 | 方式 | 内容 | 编码 |
|---|---|---|---|
| `/set_camera_params` | JSON | 内参 `(V,3,3)`、初始外参 `(V,4,4)` | 明文列表，很小 |
| `/set_episode_data` | 二进制 | 首帧 `(3,V,H,W)` + meta | JPEG |
| `/set_episode_traj` | 二进制 3 块 | ①逐帧 JPEG 的轨迹带（T 帧）②c2w `(V,T,4,4)` 原始 float32 ③meta | 带 JPEG 有损，c2w 无损 |

`set_episode_traj` 的时机分两种模式：`reset` 时以 `conditioning="episode"` 一次传整集；闭环模式则在**每个 step 前**上传当前 25 帧 chunk（`PolicyBandRenderer.render(chunk)`），覆盖旧值。服务端解码后把 band 以 `(1,3,V,T,H,W)` 存在 **CPU** 上（避免整集占用显存），每次推理再切片搬到 GPU；c2w 则用于生成 6 通道 ray map。

`/step` 本身只传动作的原始 float32 字节（不经 JPEG），返回的 T 帧才是逐帧 JPEG。

注意：轨迹带在上传时也被 JPEG 压过一次，和返回帧一样是有损的，做画质评测时要留意。

### Q13：reset 时模型实际不会真正运行吗

**问**：reset 时模型实际是不会真正运行的对吧。

**答**：对，`reset` 不跑扩散、不跑 VAE。服务端 `reset()` 只调用 `reset_buffers()` 清空 frame_buffer / chunk_index（`model.py` L474-L475）；`set_episode_data` 只做 resize + 归一化到 `[-1,1]` 并追加进缓冲（L564-L585），没有编码；`set_episode_traj` 只做形状校验并把 band 存到 CPU（L539-L546）。真正的模型前向只发生在 `step → inference`。

唯一的“计算”在客户端：`conditioning="episode"` 时 reset 会一次性渲染整集轨迹带（CPU，456 帧约 44 秒）；闭环模式只在 reset 构造 `PolicyBandRenderer`，不预渲染。权重加载发生在服务启动时（`from_config`），也在 reset 之前。
