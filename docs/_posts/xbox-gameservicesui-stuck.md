---
title: Xbox 游戏一直卡在 GameServicesUI 进程启动阶段的问题解决方法
date: 2026-12-02 09:27:18
permalink: /post/xbox-gameservicesui-stuck
description: 被 Windows 坑了一把，于是分享一下解决方法
categories: 
  - 日常
tags: 
  - Windows
  - Xbox
  - 网络
sidebar: auto
---

最近 Minecraft 发了新的[雪傀儡披风](https://x.com/dungeonsgame/status/2127816848255164882)，所以打算上线领一下。
> 2026年12月31日前，在 Minecraft Dungeons II 输入兑换码`ALWAYSFROSTY`来领取，领取后直接到账。

但是我的 Minecraft Dungeons II 却死活也打不开。

首先我尝试了[适用于电脑的游戏服务修复工具](https://support.xbox.com/zh-CN/help/games-apps/troubleshooting/gaming-services-repair-tool)，这个工具的主要作用是安装、更新、重装各个 Xbox 所需的游戏组件。没有效果。

我的症状如下，分为以下几个阶段，每个阶段都会卡好几分钟：
+ 后台出现 游戏名 进程，大约 1.9MB 内存占用
+ 后台出现 GameServicesUI 进程，大约 19MB 内存占用
+ 前台出现 GameServicesUI 进程和一个黑色圆角窗口，这个进程包着 游戏名 进程，大约 21MB 内存占用
+ 之后一直卡在这里没有动作

## 梳理流程

通过[Xbox 游戏 SDK 文档](https://docs.xbox.com/zh-CN/build/gdk-and-engines/guides/pc-bootstrapper)可以得知，这个 GameServicesUI 其实是游戏启动器。

> PC Bootstrapper 是一个 Gaming Runtime 实用工具(**GamingServicesUI.exe**),它有助于在游戏进程开始之前确保 MSIXVC 打包的 PC 游戏处于健康状态。
> 
> 每当已安装的 MSIXVC 打包 PC 游戏被启动时(通过 XBOX 应用、开始菜单、桌面快捷方式或命令行工具),Gaming Runtime Services(GRTS)会首先调用 PC Bootstrapper。一旦 PC Bootstrapper 确认满足启动前的要求,PC Bootstrapper 进程就会启动游戏。

它能干什么呢？从文档更前面的介绍来看，说人话就是
+ 检查游戏更新
+ 同步云存档
+ 立即显示启动画面以免用户以为游戏没打开
+ 防止多次启动

看吧，前两步都要联网，所以启动游戏必须要联网，如果网络不通，要等到超时才有窗口出现。窗口出现也要能够联网才有进一步动作。

我当时不知道，折腾重装了一堆服务也没用。最后胡乱尝试才发现，是网卡的问题。

## 游戏服务可能不走系统网络规则

是的，我有两块网卡
+ 笔记本电脑内置的 WIFI 无线网卡
+ USB 转 RJ45 有线网卡

我的无线网卡走外网（手机无线热点），有线网卡走局域网，局域网连不上外网。并且我已经关掉了自动跃点，手动调整了两块网卡的跃点（IPv4 和 IPv6 都调了），使得无线网卡更优先。并配置了一些静态路由，让我能够走网线访问一些局域网服务的同时可以上外网。

结果是所有应用都能正常走这套规则，但是 Xbox 不走，不管是打开 Xbox 应用还是打开 Xbox 游戏，都打不开。

直到我将 USB 网卡拔掉，立马就能打开 Xbox 应用并且更新 Minecraft Dungeons II 了。此时，我真的很想给微软献上最美好的祝福。😅😅😅

早在九月 Minecraft Dungeons II 正式发布，我打不开游戏就初见端倪了，当时也是这种情况，过了俩月我把这事忘了，又重复了一遍之前的错误，才想起来之前是怎么解决的，一拔网线就好了，真是吃一堑吃一堑。

要是修复服务等等所有招数都试过了，不妨 Win+R 运行`ncpa.cpl`打开网络适配器设置，将用不上的、无法连接外网的网卡都禁用了再试试。

还是得写篇博客记录一下比较好。
