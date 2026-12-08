---
title: "GE-Sim 2.0：可训练、可评估的具身世界仿真器"
description: "解读智元 GE-Sim 2.0：算法，代码，实验验证"
slug: ge-sim-2
date: 2026-11-02 17:00:00+0800
draft: true
image: ""
categories:
    - 人工智能
    - 中文
tags:
    - GE-Sim 2.0
    - 具身智能
authors:
  - "Yukun Zhou"
type: post
math: true
---

### 引子

下半年我一直在做数据驱动的具身仿真器项目 [Uranus](https://d-robotics-ai-lab.github.io/large-model-team/blog/uranus/)，最近又搭了一个具身仿真器的 Benchmark，把传统的 3D 仿真器和数据驱动的仿真器都纳入评估范围。接下来要评估现有工作，而 GE-Sim 系列正是国内较早探索这条路线的项目，GE-Sim 2.0 也在今年上半年发布。我们在研发 Uranus 时也借鉴和学习了这项工作，这篇文章就记录一些我个人的理解。

## GE-Sim 2.0

从功能上看，GE-Sim 2.0 的定位是一个仿真环境：在已知机器人接下来要做什么动作的前提下，预测环境会如何变化，从而模拟机器人在执行任务时遇到的各种环境和交互。以抓瓶子为例，已知机械臂未来的动作轨迹，它要能预测出瓶子未来的状态——最终是被抓走，还是留在原地。

从技术实现上看，GE-Sim 2.0 实际是一个以动作为控制条件（机械臂/机器人的动作）的视频生成模型。他的输入条件包括机器人的动作轨迹，初始的环境观测（每个相机视角下的图像），以及文本信息；输出是未来一段时间内每个相机视角下的视频。多视角，动作控制，视频生成是 GE-Sim 2.0 的核心设计思路。接下来我也是从这个角度来理解它的工作原理。

### 输入层，仿真器接口

在了解一个算法，特别是阅读代码时；我习惯采用数据流的形式来了解算法的运作流程。因为无论内部的模型设计再怎么复杂，都可以将其视为一个函数黑盒，提供输入，产出；GE-Sim-V2 的代码设计参考了 仿真器的接口；主要有 `reset` 和 `step` 两个接口函数。其作用如下：

- `reset`：重置环境到初始状态，返回初始观测。

多说无益，这里直接给出reset的代码核心段实现，在reset中设置了环境的任务文本描述（`self._task`），以及相机参数（`bundle.intrinsic, bundle.initial_extrinsic`），以及初始的环境观测（`bundle.first_frame`）；返回初始的环境观测。在这个过程中，模型已经被加载到了服务器端，但是不会真正运行，只是记录下初始状态。

```python
def reset(self) -> Observation:
    ... 
    self._client.reset() # client就是GE-Sim-V2的服务器端，会话开始时需要重置
    self._client.set_task(self._task) # 设置任务文本描述
    self._client.set_camera_params(bundle.intrinsic, bundle.initial_extrinsic) # 设置相机参数
    self._client.set_episode_data(bundle.first_frame) # 设置初始环境观测

    if conditioning == "episode":
        band, c2w = render_band_from_bundle(bundle)
        self._client.set_episode_traj(np.asarray(band), c2w)
        self._band_renderer = None
    else:
        self._band_renderer = PolicyBandRenderer(bundle)

    self._obs = bundle.first_observation(self._task)
    return self._obs
```

这里要注意的是，GE-Sim-V2 在设计仿真器时，考虑了两种情况，也就是上面由于 `conditioning` 不同而导致的两种分支，如果对于后续完整`action`（未来要执行的动作轨迹）是已知的，那么可以一次把所有轨迹信息上传，这种一般是用来数据回放等场景；但是考虑到与 遥操设备或 policy (pi0等模型) 交互时，每次只会收到若干个动作步，在这种需要实时上传并处理的场景，则会在 `step` 持续上传动作轨迹。


- `step`：上传若干个动作步，返回新的观测、奖励、是否结束、额外信息。

当 `conditioning != "episode"` 时，`step` 会持续上传动作轨迹。这里由于每次模型层只能处理固定 25 帧的动作轨迹，所以当收到的动作轨迹长度超过25帧时，需要分多次上传和运行模型处理。

```python
def step(self, actions):
    ...
    for start in range(0, actions.shape[0], self._chunk_size):
        chunk = actions[start : start + self._chunk_size]
        if self._band_renderer is not None:
            band, c2w = self._band_renderer.render(chunk)
            self._client.set_episode_traj(np.asarray(band), c2w)
        frames, state = self._client.step(chunk)
    ...
```

#### 动作轨迹处理：平均池化与正运动学渲染

<figure>
  <img src="condition.png" alt="GE-Sim 2.0 的条件输入：视觉输入与动作输入">
  <figcaption>GE-Sim 2.0 的条件输入：上半部分是视觉输入，历史帧经采样器抽出长时程上下文，再叠加三个视角的初始观测；下半部分是动作输入，动作轨迹经标定与投影后变成图像形式的条件。图片截自 GE-Sim 2.0 论文。</figcaption>
</figure>

前面解释了算法的输入，实际正入上图内容。这里的动作输入有些细节要说明；在机器人运行时，我们一般用一个向量 \(a_t\) 来表示第 \(t\) 步的动作，这个向量的维度取决于机器人的关节和夹爪数量。以 AgiBot G1 为例，两条机械臂各 7 个关节，加上两个夹爪，所以 \(a_t\) 是 16 维向量。

但是模型最终看到的并不是 (T, 16) 的动作向量，T 表示动作序列的长度，而不是“画”出来的轨迹带，轨迹带实际上是通过正运动学渲染出的图像，并且由于模型设计的限制；上传给模型的 `T == 25`。这里涉及两个问题： 

**1. 如何将机器人每个时刻 16 维关节向量渲染成图像？**

渲染图像的过程涉及 正运动学计算和图形学渲染，并非本文的重点；感兴趣可以去看 GE-Sim 2.0 的代码实现。这里展示渲染出来的轨迹带视频示例：

<figure>
  <div style="display:flex; gap:12px; justify-content:center; margin:1em 0; flex-wrap:wrap;">
    <video src="band-000.mp4" autoplay loop muted playsinline style="width:calc(33.33% - 8px); min-width:220px; height:auto; border-radius:6px;"></video>
    <video src="band-001.mp4" autoplay loop muted playsinline style="width:calc(33.33% - 8px); min-width:220px; height:auto; border-radius:6px;"></video>
    <video src="band-002.mp4" autoplay loop muted playsinline style="width:calc(33.33% - 8px); min-width:220px; height:auto; border-radius:6px;"></video>
  </div>
  <figcaption>三个官方样本渲染出的轨迹带。每段视频从左到右是头相机和左右腕相机，圆点位置表示末端位置，圆点颜色深浅表示夹爪开合度，三根短线表示末端朝向。</figcaption>
</figure>

于是模型实际看到的输入，就从 `(T, 16)` 的关节向量变成了 `(3, 3, 25, H, W)` 的图像条件。动作以图像的形式进入模型，后续会通过特征拼接的方式与视觉信息融合。



**2. Policy 模型推理出的 action 序列长度可能超过 25 帧，如何将其压缩到 25 帧？**

最简单的做法是按 25 帧切分，每次推理一段。但是如果对于无法被 25 整除的动作序列，这种处理并不好，所以 GE-Sim 2.0 使用了 默认把整段动作直接压成一个 25 帧的块；保留动作序列的首尾帧，中间帧取平均池化的方式。核心代码如下：

```python
# src/gesim/action_chunk.py
# 夹爪两维：最近邻降采样，保留开合时刻
idx = np.round(np.linspace(0, L - 1, target_len)).astype(int)
out[:, grip] = actions[idx][:, grip]

# 机械臂 16 维：首尾保留，中间平均池化
out[0, cont] = actions[0, cont]
out[-1, cont] = actions[-1, cont]
mid = torch.from_numpy(actions[1:-1, cont]).float().T.unsqueeze(0)
out[1:-1, cont] = F.adaptive_avg_pool1d(mid, target_len - 2).squeeze(0).T.numpy()
```

这样做的好处是抗混叠，不会导致动作序列中相邻帧之间的差值被放大，从而保持动作的连续性。


### 模型层




### 实验验证


## 锐评环节


## 结语