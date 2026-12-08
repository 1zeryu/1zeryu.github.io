---
title: "SMD：简化匹配蒸馏"
description: "面向流匹配视频模型的高效蒸馏：粗分段 + on-policy 采样 + 正弦基 Pivot"
slug: smd
date: 2026-11-26 10:00:00+0800
image: ""
categories:
    - algorithm
    - 中文
tags:
    - SMD
    - 蒸馏
    - 流匹配
authors:
  - "Yukun Zhou"
math: true
---

## 引言

视频生成模型的多步采样是推理成本的主要来源。流匹配（Flow Matching）模型在训练时学到的是一个速度场 \(v_\theta(x,\sigma)\)，推理时需要用 ODE 求解器逐步把噪声（\(\sigma=1\)）推进到干净数据（\(\sigma=0\)）。步数越多，质量与一致性越好，但成本也线性上升。

蒸馏（distillation）的思路是：让一个"学生"模型直接学会用更少的步数复现"教师"模型的多步采样结果。SMD（Simplified Matching Distillation）就是面向因果 teacher-forcing 视频模型的一种蒸馏方案。它的"简化"体现在：不引入额外的判别器或概率密度估计，而是把多步采样轨迹直接切成若干段，在段内用 on-policy 的采样点做速度匹配。

本文基于我在 [Uranus-smd](https://github.com/1zeryu/Uranus-smd) 仓库中的实现，讲解 SMD 的算法实现、关键代码，以及训练与调试中的一些经验。

## 流匹配与速度蒸馏回顾

在流匹配中，噪声与数据之间通过线性插值构造前向过程：

\[
x_\sigma = (1-\sigma)\,x_0 + \sigma\,\epsilon,\qquad \epsilon \sim \mathcal{N}(0, I)
\]

速度定义为 \(x\) 对 \(\sigma\) 的变化率：

\[
v = \frac{dx}{d\sigma} = \epsilon - x_0
\]

训练时，模型学习在任意噪声水平 \(\sigma\) 下预测这个速度 \(v_\theta(x,\sigma)\)。推理时，从 \(\sigma=1\) 的纯噪声出发，用 ODE 求解器沿 \(\sigma\) 递减方向推进：

\[
x_{\sigma'} = x_\sigma + v_\theta(x_\sigma,\sigma)\,(\sigma' - \sigma),\qquad \sigma' < \sigma
\]

一阶 Euler 求解器的精度取决于步长：步数越少、每步跨的 \(\sigma\) 区间越大，直线近似的误差越大。SMD 要解决的问题就是：在极少步数（默认 4 步）下，如何让学生的每一步仍然贴合教师的真实采样轨迹。

## SMD 核心思想

关键洞察是：用 \(N\) 步 Euler 采样，等价于把整条采样轨迹分成 \(N\) 个"粗段"，每段用一条直线（一阶近似）连接两个端点。SMD 的训练目标，就是让学生的每段预测去逼近教师在这段**内部**的"真实"速度。

三个核心设计：

1. **粗分段**：`num_steps` 既是推理的 Euler 步数，也是粗分段数。一个 optimizer step 只训练一段，段与段之间通过 `smd_cycle` 把上一段的端点传给下一段，从而保持整条轨迹的"循环一致性"（cycle-consistent）。

2. **on-policy 查询点**：每段内采样 `num_query_points` 个点。先在段起点 \(x_i\) 处用学生预测 base velocity，再沿这个方向插值到 \(x_k\)，让教师在这个"学生真正会走到的位置"上给 target。

3. **Pivot 弯曲**：base velocity 是直线，无法表达段内的真实弯曲；Pivot 用正弦基残差让段内路径可以弯曲，但两端点仍锚定在直线端点上，保证多段轨迹无缝衔接。

其中第 2 点尤其重要：教师不在"教师自己的轨迹"上给监督，而是在"学生自己的轨迹"上给监督。否则两者偏差会在推理时逐段累积放大——这正是经典蒸馏方法失效的常见原因。

## 实现解析

### sigma 网格

```python
def smd_sigma_grid(num_steps: int, shift: float) -> list[float]:
    base = torch.linspace(1.0, 0.0, num_steps + 1, dtype=torch.float64)
    shifted = shift * base / (1.0 + (shift - 1.0) * base)
    shifted[-1] = 0.0
    return shifted.tolist()
```

它复刻了 `FlowMatchScheduler` 的 sigma 网格：从 1 到 0，用 `shift` 把更多步数集中在低噪声（靠近干净图）区域，末端强制为 0。`num_steps` 个段对应 `num_steps + 1` 个端点。

### 距离度量

```python
def rms_distance(prediction, target, beta=1.0, eps=1e-6):
    dims = tuple(range(1, prediction.ndim))
    mse = (prediction.float() - target.float()).pow(2).mean(dim=dims)
    return (mse + eps).pow(beta / 2.0)
```

`rms_distance` 计算 batch 之外所有维度的均方根距离，再按 `beta/2` 取幂：`beta=1` 时是 RMSE（L2 距离），`beta=2` 时退化为 MSE。`distance_beta` 控制距离度量的"锐度"，影响对大误差样本的惩罚程度。

### 损失主循环

一个 optimizer step 训练一段，核心逻辑（简化后）如下：

```python
# 段起点与跨度
sigma_i, sigma_j = self.sigmas[segment], self.sigmas[segment + 1]
delta = sigma_j - sigma_i

# 学生在段起点预测 base velocity（可选：同时捕获 pivot 的 split 激活）
base_velocity = self._predict(models, x_i, clean_latents, sigma_i, inputs)
# pivot 从 split 激活中预测 K 个残差模态 modes

teacher_models = self._video_models(teacher=True)
for alpha in self._sample_alphas():          # on-policy 查询点
    sigma_k = sigma_i + alpha * delta
    velocity = base_velocity + einsum("k,bkncfhw->bncfhw", dphi, modes)   # 弯曲后的学生速度
    x_k = x_i + alpha * delta * base_velocity.detach() + delta * curved.detach()
    with torch.no_grad():
        # 教师冻结，只算一次前向提供 target
        target = self._predict(teacher_models, x_k, clean_latents, sigma_k, inputs, checkpointing=False)
        # weak reference：去掉 VACE adapter 的教师 flow，作为 repulsion 目标
        reference = self._predict({**teacher_models, "uranus_video_control_adapter": None}, ...)

    # 两个距离都在 no_grad 之外，携带学生梯度
    imitation_terms.append(rms_distance(velocity, target, self.beta))
    repulsion_terms.append(rms_distance(velocity, reference, self.beta))

imitation = torch.stack(imitation_terms).mean()
repulsion = torch.stack(repulsion_terms).mean()
loss = self.norm * (self.imitation_weight * imitation - self.repulsion_weight * repulsion)
```

几个关键点：

- **on-policy**：\(x_k\) 用的是学生自己的 base velocity（`detach()` 后）算出的位置，而不是教师轨迹上的位置。这样教师给的 target 是"学生在真实推理时确实会到达的点"上的监督，天然对齐推理时的分布。

- **教师冻结**：教师用 `no_grad` + `checkpointing=False`，只做一次前向提供 target，不产生梯度，也不做重计算。

- **weak reference（repulsion）**：`teacher_repulsion_weight` 项对应一个"去掉 VACE adapter"的教师 flow。这个参考 flow 是"无控制信号"的，损失里把它作为负号项（`- repulsion_weight * repulsion`）减去，等价于**推开**学生速度与"无控制 flow"之间的距离——逼迫学生真正利用控制信号，而不是退化成无视控制的平均运动。

- **端点传递**：段的终点 `endpoint = x_i + delta * base_velocity`（直线端点）交给下一段。这里用的是 base velocity 而非弯曲路径——因为正弦基在 \(a=1\) 处为 0，弯曲路径天然回到直线端点，轨迹因此连续（详见下文）。

### Pivot：正弦基残差路径

当 `num_steps` 很小（默认 4）时，每段跨度很大，直线 base velocity 无法表达段内的真实弯曲，学生被迫学一个"平均直线"，质量受限。

Pivot 的思路是：让段内路径可以弯曲，但**两端点仍锚定在直线端点上**。它引入 \(K\) 个正弦基模态，把段内路径参数化为：

\[
v(a) = v_{\text{base}} + \sum_{k=1}^{K} b_k \cdot k\pi \cos(k\pi a)
\]

\[
x(a) = x_i + a\,\Delta t\, v_{\text{base}} + \Delta t \sum_{k=1}^{K} b_k \sin(k\pi a)
\]

其中 \(a\in[0,1]\) 是段内归一化位置，\(\Delta t = \delta = \sigma_j - \sigma_i\)。

这个参数化有两个关键性质：

1. **端点连续**：\(\sin(k\pi a)\) 在 \(a=0\) 和 \(a=1\) 处均为 0，所以
   \[
   x(1) = x_i + \Delta t \cdot v_{\text{base}}
   \]
   与直线端点完全一致。这意味着无论 Pivot 如何弯曲段内路径，每一段的终点都严格等于下一段的起点，多段轨迹无缝衔接。

2. **零初始化即直线基线**：\(b_k\) 全部零初始化，所以一个刚初始化的 Pivot 输出恒为零，路径退化为纯直线。这保证了蒸馏从一个稳定、正确的直线解出发，再逐步"长出"弯曲能力，避免了随机扰动导致的训练初期崩溃。

Pivot 在实现上是一个小的"解码器尾部副本"：它读取学生中间某层（`pivot_split_layer`，默认倒数第 4 层 block）的激活，跑剩下几层 block + head；head 被扩宽为 `pivot_num_slots`（\(=K\)）个输出，分别对应 \(K\) 个模态 \(b_k\)，扩宽部分零初始化。`capture_split` 通过 forward pre-hook 抓取 `dit.blocks[split_layer]` 的输入——由于梯度 checkpointing 会重放该 block，hook 只记录第一次前向的激活。

### 配置项

```python
@dataclass
class SMDConfig:
    num_steps: int = 4              # 推理 Euler 步数 == 粗分段数
    sigma_shift: float = 5.0
    num_query_points: int = 2       # 每段 on-policy 查询点数
    imitation_weight: float = 1.0
    teacher_repulsion_weight: float = 0.1
    loss_rescale: float = 30.0
    distance_beta: float = 1.0
    pivot_enabled: bool = True
    pivot_split_layer: int = -4
    pivot_num_slots: int = 4        # K 个正弦基残差模态
    pivot_residual_scale: float = 1.0
```

损失最终为

\[
\mathcal{L} = \frac{\text{loss\_rescale}}{2\cdot\text{num\_steps}}\Big(\text{imitation\_weight}\cdot \ell_{\text{imitation}} - \text{teacher\_repulsion\_weight}\cdot \ell_{\text{repulsion}}\Big)
\]

`loss_rescale / num_steps` 让总损失尺度与分段数无关（每个 optimizer step 只训练一段，而一条完整轨迹有 `num_steps` 段）。

## 实验与调试经验

这一部分记录实现与训练过程中的一些观测和踩坑。

- **Pivot 是否"睡死"的监控**：代码里专门计算了 `smd_pivot_velocity_ratio` 与 `smd_pivot_displacement_ratio` 两个指标，衡量 Pivot 残差相对 base velocity 的幅度。由于 \(b_k\) 零初始化，训练初期这两个值接近 0（Pivot 处于休眠态），随训练逐渐增大，说明模型在"长出"弯曲能力。如果这两个值一直为 0，需要排查 Pivot 是否真的接收到了梯度，以及 `pivot_enabled`、`pivot_split_layer` 是否配置正确。

- **resume 时的 layout mismatch**：从旧 checkpoint 恢复训练时，如果模型结构发生变化（例如新增了 Pivot 的扩宽 head 参数），会出现权重 layout 不匹配的报错。当时的处理方式是**不 resume**，直接修改 `exp_name` 从预训练权重重新开始，避免旧 ckpt 与新结构的 key 对齐问题。

- **`pivot_enabled` 默认值**：默认设为 `True`。原因是无 Pivot 的纯直线基线在 4 步下质量明显不足，Pivot 是 SMD 在极少步数下保持质量的关键。

- **序列并行调试**：调试阶段用 sp=2 的配置跑，降低显存占用，便于单机复现与定位问题。

> **<span style="color:#FF6B35">TODO：此处可补充实际的 loss 曲线、收敛步数、显存占用，以及与基线方法的对比等实验数据。</span>**

## 总结

SMD 把流匹配的多步采样蒸馏成 \(N\) 段 on-policy 的速度匹配：教师只负责在"学生真正走到的位置"上给 target，学生在每段内用正弦基 Pivot 学习弯曲残差，且零初始化保证训练起点是稳定的直线解。整体设计简洁、无判别器、无概率密度估计，适合因果 teacher-forcing 的视频生成蒸馏。

> **<span style="color:#FF6B35">如有错误或遗漏，欢迎指正！</span>**
