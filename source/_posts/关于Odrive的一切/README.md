---
title: 关于「Odrive」的一切
excerpt: 今天！一起来手搓你的高性能FOC驱动🙆！
tags: [Odrive, Ubuntu, mcu]
index_img: /images/关于Odrive的一切/image-0.jpg
banner_img: /images/关于Odrive的一切/image-0.jpg
categories: Project Page
comment: 'twikoo'
# hide: true
date: 2026-12-15 14:48:00
---

### 关于「Odrive」的一切
### Author: kkl

{% note warning %}

该笔记目前处于积极开发阶段，又给自己挖坑了哈（笑。

{% endnote %}

{% note success %}

其实在两年前我就有开始接触FOC，当时设计过一款小功率的FOC电机驱动器叫做**EasyFOC**，软硬件都完全开源：https://github.com/ZhangKeLiang0627/EasyFOC.

这里给它专门写了一篇Blog去介绍已经实现的功能 [->ClickMe](https://zhangkeliang0627.github.io/2024/12/27/基于STM32和SimpleFOC的EasyFOC矢量控制器/README/).

<figure>
<img src="/images/关于Odrive的一切/image-2.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

使用的是广为人知的`SimpleFOC`进行的控制，我也是从这个库开始入门，了解了基本FOC的算法，**克拉克变换、帕克变换、SVPWM**，这里推荐`DengFOC`的开源教程，讲的非常的生动形象，对新手蛮友好 [->ClickMe](https://dengfoc.com/#/).

<figure>
<img src="/images/关于Odrive的一切/image-1.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

现在机器人具身智能行业越发的火热，各种以高性能伺服电机为核心的机器人关节模组层出不穷，大量踊跃的控制美学，让我对这块再次点燃了学习的兴趣，但这一切都离不开一个重要的基础，那就是对电机的像素级控制：FOC。

当初我也只是设计了一个电机控制的小玩具，在这里块可以说只是浅尝辄止，最近正在设计一款夹爪**EasyPicker**，在使用SimpleFOC的时候发现心有余而力不足了，当前的功率满足不了需求。不如从今天开始深入专研一番，目标是做出一款高性能大功率的FOC电机驱动器，深入了解下硬件和算法，性能和优雅，我全都要（笑。

所以，目标很明确，目前这块被大量使用验证的高性能的FOC算法，无疑是非Odrive莫属的，它也被运用在不少大型的机器人项目当中，有着很好的广泛的生态的支持，MIT开源许可，那还等什么呢！

——2026/11/29

{% endnote %}

{% note info %}
...
{% endnote %}


---

### 写在前面

**_本篇文章将简述如何从零到一玩转「Odrive」，同时记录我学习FOC算法的一些细节和内容笔记，让我们开启古法学习的新篇章。_**

Github：https://github.com/odriverobotics/ODrive
Guides：https://docs.odriverobotics.com/v/latest/guides/getting-started.html

---


### 克拉克变换


### 帕克变换


### SVPWM


### 电流采样

- 上桥臂电阻采样
- 下桥臂电阻采样（low-side）
- 相线采样（inline）

### MOS


...

---

### 写在后面

...


#### 鸣谢

- Odrive：https://odriverobotics.com

