---
title: "OpenAI 发布 Skydive，核心功能是什么？"
date: 2026-12-15 19:00:00+0800
draft: false
---

参考：[OpenAI 发布页：Meet Skydive](https://openai.com/index/meet-skydive/)

Skydive 是 ChatGPT macOS 桌面端里的新电脑操控界面，说话或打字就能让它看屏幕、点击、输入、在各个应用里操作。本质上是 CUA（Computer-Using Agent）的产品化升级。官方称它比 ChatGPT 现有的电脑操控快 10 倍以上，响应时间 Default 档快 17 倍、Fastest 档快 26 倍；从官方提供的相应视频中，平均的响应频率是 5Hz，响应间隔在 170ms 到 300ms 之间。

这个改变和 [GPT-6.3 Astra](https://1zeryu.github.io/notes/#gpt-6-3-astra) 的原生多模态能力相关，之前的 CUA 操控电脑是"截图、发给模型、再截图"的循环，模型看到的是离散的静态图。Skydive 把整个桌面的实时视频流直接送给模型，语音也直接作为音频 Token 输入，不再先转写成文字。于是它在执行动作的过程中也能持续看到屏幕，能感知时间的流逝，也能边听边做、不必等一句话说完。

用法是把 macOS 的 ChatGPT 桌面端更新到最新版本，点左下角头像右边的新图标，首次使用从这里开启。之后可以点 ChatGPT 里的图标、Dock 里的同款图标，或者用快捷键开始会话，直接说或打字下指令就行。语音和文字可以随时切换，它不等你把一句话说完就开始做第一步，中途也能打断、改方向。屏幕上还会浮一层叠加内容，可以写字、画简单图形、给应用做标注，比如教你用图层蒙版时，它直接把该点下去的位置圈出来。

目前的使用额度如下：

- Pro 100: 5 hours/week
- Pro 200: 10 hours/week
- Pro 500 (Default): 25 hours/week
- Pro 500 (Fastest): 2.7 hours/week
- Business Premium: 5 hours/week

从目前来看，这个产品基本解决了 CUA 问题。并且 CUA 和 RUA（Robot-Using Agent）其实是同一类问题，那这次的意义就不止于电脑操控，目前已经有人用 Skydive 在真机上跑起来了。大模型大人无敌了。