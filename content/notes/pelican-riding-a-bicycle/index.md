---
title: "大模型中的“鹈鹕测试”是什么？"
date: 2026-12-15 13:40:55+0800
draft: false
---

每逢新模型发布，社区总会想出各种花样来试探它的能力边界，久而久之便多了一批“××测试”，“鹈鹕测试”就是其中流传较广的一个。最早由 [Simon Willison](https://simonwillison.net/tags/pelican-riding-a-bicycle/) 在 2024 年底用来随手测文本大模型，后来一路演变成常见的“体感基准”。

## 从 2D SVG 开始

最初的“鹈鹕测试”是一个纯文本生成 2D 矢量图的任务，Prompt 只有一句话：

```text
Generate an SVG of a pelican riding a bicycle
（生成一个骑自行车的鹈鹕的 SVG）
```

题面看着像玩笑，实际同时卡住了纯文本模型的几项硬能力：写 SVG 时模型没有“眼睛”实时预览，全靠心算路径坐标、部件比例和图层前后遮挡；车架三角、前叉倾角和长喙大喉囊本来就不好画，加上“鹈鹕骑自行车”在现实语料里几乎不存在，很难靠记忆模板蒙混过关。

拿同一句 Prompt 在本机实测了四款模型，SVG 输出结果如下：

<div style="display:grid; grid-template-columns:repeat(2,1fr); gap:14px; margin:20px 0; align-items:start;">
  <figure style="margin:0;">
    <img src="/notes/pelican-riding-a-bicycle/minimax-m4.svg" alt="MiniMax-M4 生成的骑自行车鹈鹕 SVG" style="width:100%; border-radius:8px; display:block; background:#fff;" />
    <figcaption style="font-size:0.85em; color:#64748b; text-align:center; margin-top:6px;">MiniMax-M4：卡通海滨风，红车架与帆船背景，翅尖扶车把、双脚落踏板。</figcaption>
  </figure>
  <figure style="margin:0;">
    <img src="/notes/pelican-riding-a-bicycle/claude-opus-5-5.svg" alt="Claude Opus 5.5 生成的骑自行车鹈鹕 SVG" style="width:100%; border-radius:8px; display:block; background:#fff;" />
    <figcaption style="font-size:0.85em; color:#64748b; text-align:center; margin-top:6px;">Claude Opus 5.5：暖色海风插画，戴红围巾，跨步车架与双腿前后层级自然。</figcaption>
  </figure>
  <figure style="margin:0;">
    <img src="/notes/pelican-riding-a-bicycle/gpt-6.2-sol.svg" alt="GPT-6.2 Sol 生成的骑自行车鹈鹕 SVG" style="width:100%; border-radius:8px; display:block; background:#fff;" />
    <figcaption style="font-size:0.85em; color:#64748b; text-align:center; margin-top:6px;">GPT-6.2 Sol：复古版画海报风（带链条罩），不过翅膀收在身侧没有扶车把。</figcaption>
  </figure>
  <figure style="margin:0;">
    <img src="/notes/pelican-riding-a-bicycle/gemini-4-hydrogen.svg" alt="Gemini 4 Hydrogen 生成的骑自行车鹈鹕 SVG" style="width:100%; border-radius:8px; display:block; background:#fff;" />
    <figcaption style="font-size:0.85em; color:#64748b; text-align:center; margin-top:6px;">Gemini 4 Hydrogen：青绿复古单车，前车筐露出两条小鱼，翅尖扶把、链条完整。</figcaption>
  </figure>
</div>

## 升级到 3D 交互场景

随着主流模型在 2D SVG 上普遍能交出像样的作品，静态画图的区分度越来越小，后续便衍生出了难度更高的 3D 交互版 Prompt：

```text
Create a sophisticated, interactive 3D web scene using Three.js: a pelican riding a bicycle.

The pelican, bicycle, environment, animation, lighting, camera, and interactions are all implemented procedurally. The pelican needs to realistically ride a bicycle with coordinated leg, pedal, wheel, and body movements.

Do not use SVG, 2D Canvas, external 3D models, or pre-rendered animations.

The final output is a complete HTML file that can run directly in modern browsers.
```

```text
使用 Three.js 创建一个精致、可交互的 3D 网页场景：一只鹈鹕正在骑自行车。

鹈鹕、自行车、环境、动画、灯光、摄像机和交互均通过程序实现。鹈鹕需要真实地骑自行车，并具有协调的腿部、脚踏、车轮和身体运动。

不要使用 SVG、2D Canvas、外部 3D 模型或预渲染动画。

最终输出一个可以直接在现代浏览器中运行的完整 HTML 文件。
```

到了 3D 场景里，静态坐标凑齐已经不够用了：不准借用 SVG、2D Canvas 或外部模型，车轮、链条、踏板、鸭蹼和翅膀必须按真实运动学联动起来——只要两骨逆运动学（IK）或右手定则的正负号算错一点，转动视角或者加速踩踏时就会穿模、倒转。

同样用这一组 Prompt 实测四个模型，各自产出的单文件 Three.js 网页如下（点击可直接新窗口打开交互）：

| 模型 | 3D 在线试玩 | 依赖方式 | 实现亮点 |
|---|---|---|---|
| MiniMax-M4 | [打开 3D 场景](/notes/pelican-riding-a-bicycle/minimax-m4-3d.html) | CDN (Three.js r170) | 速度调节、多机位与白天/时段切换、车铃及点击打招呼 |
| Claude Opus 5.5 | [打开 3D 场景](/notes/pelican-riding-a-bicycle/claude-opus-5-5-3d.html) | CDN (Three.js r160) | 追随/侧面/自由/电影四机位、时间滑块、车铃与鸣叫挥翅 |
| GPT-6.2 Sol | [打开 3D 场景](/notes/pelican-riding-a-bicycle/gpt-6.2-sol-3d.html) | 内嵌 Three.js r170（可离线） | 杂志风极简界面、踏板特写机位、实时车速与踏频仪表 |
| Gemini 4 Hydrogen | [打开 3D 场景](/notes/pelican-riding-a-bicycle/gemini-4-hydrogen-3d.html) | CDN importmap (Three.js r170) | W/S 调速与 A/D 压弯转向、两骨 IK 锁踏板、昼/昏/夜前大灯 |

单从这四组结果看，无论是 `MiniMax-M4`、`Claude Opus 5.5`、`GPT-6.2 Sol` 还是 `Gemini 4 Hydrogen`，现在都能一次输出结构完整、能跑能互动的 2D 与 3D 作品。当单文件 Three.js 场景也逐渐变成常规操作之后，往后的“鹈鹕测试”大概率还会继续加码——比如加上复杂物理碰撞、多物体协作，或者要求模型自己验证渲染画面有没有穿帮。
