---
title: "HappyOyster 1.5：玩法、价格与实测体验记录"
date: 2026-12-16 13:53:09+0800
draft: false
---

参考：[HappyOyster 官网](https://www.happyoyster.cn/)、[量子位发布报道](https://www.qbitai.com/2026/12/517377.html)、[阿里云百炼文档](https://help.aliyun.com/zh/model-studio/happyoyster-overview)

## 功能和价格

阿里在 2026 年 12 月 15 日发布了 HappyOyster 1.5（快乐生蚝 1.5）。它和“写好提示词、等几分钟出一段固定视频”的常见工具不太一样，主打的是边生成边互动——支持文字、图片、语音输入，能带着声音连续跑出 3 分钟以上的 720p 画面。玩法分成三种：**世界探索（Adventure）** 像玩游戏，给一张图和一句话就能走进去逛、骑马、开车或打架；**实时导演（Directing）** 像现场拍片，1.5 新加了实时文本指令，视频播到一半随时打字加戏（比如“天上掉下一个贝果”或“前面雪地变成沙漠”），还能暂停和回退；**角色演绎（Acting）** 则是竖屏面对面和虚拟角色聊天，看对方用表情、动作和声音实时接话。

## 技术分析和推测

技术上，1.5 优化了游戏类实时视频模型的三个问题。第一是实时交互问题：现在控制移动或转视角大概半秒就有反馈，打字改剧情约 1 秒起效，而且模型会顺着当前动作自然过渡过去，不会硬切镜头。

第二是误差累积问题，官网上原话说 1.5 训练时直接从自身生成帧继续推演并纠偏，配合首帧画风锚定，抑制长程生成的光影偏移、闪烁和纹理漂移；这停下来是类似于 self-forcing, rolling-forcing 这一类方法的思路，所以可以猜测是使用了 HappyWan 最新的模型作为基模，然后通过 forcing 类的方法蒸馏获得。

第三是场景记忆问题，以前转个身再转回来，身后刚生成的场景可能就变样了，1.5 把看到过的物体和位置都记在同一个 3D 空间里，具体实现不太好推测，大概是维护了一个 3D 记忆，每次生成新帧时都根据当前视角和角色位置，从记忆中提取出相关信息，再根据这个信息生成新的画面。

## 实测视频与 Prompt

我主要测试了世界探索这个功能，首先说一下总体的体验；

- 对场景的想象力还是充足的，我让他想象的场景都能生成出来个大概，虽然存在一些细节上的偏差；
- 第二个是场景的稳定性相较于同类产品大幅提高，但是还是会有明显的偏移，比如我没有操作的时候画面会有偏移，以及同一个位置前后的画面会有差异，非主体物体的外观和形状偏移；
- 还是能明显感觉到有操作上的延迟。
- 画质有待提升，看着还比较糊
- 贵，1000积分就要花我一百人名币呀

**Case 1**

```text
Prompt: 火影忍者木叶村场景探索
```

<video src="/notes/happyoyster-1-5/demo-01.mp4" controls preload="metadata" playsinline style="width:100%; border-radius:8px; display:block; background:#000; margin:10px 0 20px;"></video>

**Case 2**

```text
Prompt: 在火影忍者木叶村中漫步
```

<video src="/notes/happyoyster-1-5/demo-02.mp4" controls preload="metadata" playsinline style="width:100%; border-radius:8px; display:block; background:#000; margin:10px 0 20px;"></video>

**Case 3**

```text
Prompt: 在进击的巨人中艾伦·耶格尔的家乡是希干希纳区城墙边上探索
```

<video src="/notes/happyoyster-1-5/demo-03.mp4" controls preload="metadata" playsinline style="width:100%; border-radius:8px; display:block; background:#000; margin:10px 0 20px;"></video>
