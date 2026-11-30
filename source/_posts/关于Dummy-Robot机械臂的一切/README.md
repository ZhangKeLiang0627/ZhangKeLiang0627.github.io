---
title: 关于「Dummy-Robot」机械臂的一切
excerpt: 今天！一起来手搓你的专属手子🙆！
tags: [机械臂, dummy, Ubuntu, mcu]
index_img: /images/关于Dummy-Robot机械臂的一切/image-0.jpg
banner_img: /images/关于Dummy-Robot机械臂的一切/image-0.jpg
categories: Project Page
comment: 'twikoo'
# hide: true
date: 2026-11-17 1:34:00
---

### 关于「Dummy-Robot」机械臂的一切
### Author: kkl

{% note warning %}

该笔记目前处于积极开发阶段。

{% endnote %}

**_-> 先来个成品展示：_**

{% gi 4 2-2 %}

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-0.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-1.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-4.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-5.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

{% endgi %}

{% note success %}

很久以前就有想要复刻dummy的想法了，但是那时候大学还没有毕业，钱包吃紧，于是还没开始就结束了。

这次刚好工作上没这么忙，也有一定固定的经济收入，加上想要学习比较前沿的VLA模型、经典运动学控制理论等，机械臂是一个非常不错的选择。作为一个完全开源的项目，dummy无论从技术含金量、性价比到生态来说都是非常值得的项目。过程中从零到一，电路布局、电机算法、结构设计、通信协议、姿态控制，对我而言都十分新颖，十分有参考意义。

That‘s enough！我大致是从国庆节那段时间开始做起的，本来想着趁着十一假期把所有需要用到的步进电机和控制板的pcb都焊接好，没想到物流和淘宝商家都放假了，等待永远在占用时间的大头（sad。后面陆陆续续做下来，一共8块pcb、6个步进电机、5个谐波减速。用pla打印了结构件验证了方案，然后因为材料刚性问题运动起来十分的抖动明显，最后换成了cnc，稳定性变得非常的好。精度还没有测试，目测还是很不错的，后续可以重复测试打一下千分表。

截至现在2026.11.12，目前已经实现了机械臂的基本功能，第一次复刻dummy，我是复刻的任同学的版本，给自己留了一些试错成本，总体花费大概在3k - 4k，开销大头主要还是在谐波减速器和cnc上。这一路上还是踩了不少坑的，打螺丝、装电机、装谐波的经历还历历在目，每次装配都手忙脚乱装配大半天，特别是换cnc的时候还要把原来装好的手子又全部拆下来，再装一次，现在闭眼都能装了（熟能生巧简直了...，其中记录了一些过程，一些tips，一些可以优化的点，后面会慢慢更新。

这个帖子主要还是为了记录学习运控相关算法、通信协议等的内容，同时后续加入深度视觉后，基于这个手子入坑一下其他更加深入的机械臂玩法：重力补偿、拖动示教、轨迹规划、柔顺、笛卡尔空间阻抗控制等等。可以期待一下嗷！

**-- 2026.11.12**

{% endnote %}

{% note info %}
...
{% endnote %}


---

### 写在前面

**_本篇文章将简述如何从零到一玩转「Dummy-Robot」。_**


- 机器人学导论教程视频（林沛群：https://www.bilibili.com/video/BV1v4411H7ez/

---

### Dummy-V2的DH参数

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-3.jpg" alt="机械臂结构描述" width = "" height = "" style="border-radius: 15px;">
<figcaption>机械臂DH参数含义描述</figcaption>
</figure>

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-2.jpg" alt="Dummy-V2的DH参数" width = "" height = "" style="border-radius: 15px;">
<figcaption>Dummy-V2的DH参数</figcaption>
</figure>

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-8.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

标准顺序是 θ,d,a,α：关节转角、连杆偏置、连杆长度、连杆扭角。

> DH四参数里只有θ是变量，其他都是结构确定的常量。

### 运动学

#### 旋转矩阵
##### 二维旋转矩阵

二维平面里，把一个点绕原点逆时针转 $\theta$，等价于把它的坐标左乘上一个矩阵，这就是标准的二维旋转矩阵（同时满足正交矩阵特性）：

$$R(\theta)=\begin{bmatrix} \cos\theta & -\sin\theta \\\\ \sin\theta & \cos\theta \end{bmatrix}$$

绕x轴，$x$ 不动，在 $(y,z)$ 里转（记作 $R_{x}(\theta)$）：

$$\begin{bmatrix} y^{\prime} \\\\ z^{\prime} \end{bmatrix}=\begin{bmatrix} \cos\theta & -\sin\theta \\\\ \sin\theta & \cos\theta \end{bmatrix}\begin{bmatrix} y \\\\ z \end{bmatrix}=\begin{bmatrix} y\cos\theta-z\sin\theta \\\\ y\sin\theta+z\cos\theta \end{bmatrix}\qquad x^{\prime}=x$$

绕z轴，$z$ 不动，在 $(x,y)$ 里转（记作 $R_{z}(\theta)$）：

$$\begin{bmatrix} x^{\prime} \\\\ y^{\prime} \end{bmatrix}=\begin{bmatrix} \cos\theta & -\sin\theta \\\\ \sin\theta & \cos\theta \end{bmatrix}\begin{bmatrix} x \\\\ y \end{bmatrix}=\begin{bmatrix} x\cos\theta-y\sin\theta \\\\ x\sin\theta+y\cos\theta \end{bmatrix}\qquad z^{\prime}=z$$

绕y轴，$y$ 不动，在 $(x,z)$ 里转（记作 $R_{y}(\theta)$）：

$$\begin{bmatrix} x^{\prime} \\\\ z^{\prime} \end{bmatrix}=\begin{bmatrix} \cos\theta & \sin\theta \\\\ -\sin\theta & \cos\theta \end{bmatrix}\begin{bmatrix} x \\\\ z \end{bmatrix}=\begin{bmatrix} x\cos\theta+z\sin\theta \\\\ -x\sin\theta+z\cos\theta \end{bmatrix}\qquad y^{\prime}=y$$

{% note note %}
**在绕y轴的时候，需要稍微注意：**三维里我们习惯按 $(x,y,z)$ 的列式顺序写，可右手系三维坐标里，绕y轴逆时针旋转却是从x到z，这时候 $(z,x)$ 这两个行向量得对调一次位置 -> 行列式对调相当于集体乘上负号，`cos`为偶函数不变，`sin` 为奇函数于是符号就反过来了，这就是三维矩阵图里绕 $y$ 的那张看起来"歪"的原因，不是算错，是坐标排列顺序跟另外两个相反。看下图可以看出差异：

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-7.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>
{% endnote %}

##### 三维旋转矩阵

> 三维里绕单轴转，本质就是把这 2×2 塞进 3×3 的对应位置：被绕的轴在对角线上放 1、同列同行其余补 0，剩下四个格子填上面那张 2×2。

绕 $x$ 转（记作 $R_{x}(\alpha)$）：

$$\begin{bmatrix} x^{\prime} \\\\ y^{\prime} \\\\ z^{\prime} \end{bmatrix}=\begin{bmatrix} 1 & 0 & 0 \\\\ 0 & \cos\alpha & -\sin\alpha \\\\ 0 & \sin\alpha & \cos\alpha \end{bmatrix}\begin{bmatrix} x \\\\ y \\\\ z \end{bmatrix}=\begin{bmatrix} x \\\\ y\cos\alpha-z\sin\alpha \\\\ y\sin\alpha+z\cos\alpha \end{bmatrix}$$

绕 $y$ 转（记作 $R_{y}(\beta)$）：

$$\begin{bmatrix} x^{\prime} \\\\ y^{\prime} \\\\ z^{\prime} \end{bmatrix}=\begin{bmatrix} \cos\beta & 0 & \sin\beta \\\\ 0 & 1 & 0 \\\\ -\sin\beta & 0 & \cos\beta \end{bmatrix}\begin{bmatrix} x \\\\ y \\\\ z \end{bmatrix}=\begin{bmatrix} x\cos\beta+z\sin\beta \\\\ y \\\\ -x\sin\beta+z\cos\beta \end{bmatrix}$$

绕 $z$ 转（记作 $R_{z}(\gamma)$）：

$$\begin{bmatrix} x^{\prime} \\\\ y^{\prime} \\\\ z^{\prime} \end{bmatrix}=\begin{bmatrix} \cos\gamma & -\sin\gamma & 0 \\\\ \sin\gamma & \cos\gamma & 0 \\\\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} x \\\\ y \\\\ z \end{bmatrix}=\begin{bmatrix} x\cos\gamma-y\sin\gamma \\\\ x\sin\gamma+y\cos\gamma \\\\ z \end{bmatrix}$$

一个姿态，可以拆成"先绕 Z 转 $\gamma$、再绕 Y 转 $\beta$、最后绕 X 转 $\alpha$"这三次旋转 —— 注意这三次都是绕**物体自己身上**的轴转（动轴 / 内旋），航空里的 yaw-pitch-roll 就是这么定义的。三次连乘，就得到完整的三维旋转矩阵：

$$R=R_{z}(\gamma)R_{y}(\beta)R_{x}(\alpha)=\begin{bmatrix} \cos\gamma\cos\beta & \cos\gamma\sin\beta\sin\alpha-\sin\gamma\cos\alpha & \cos\gamma\sin\beta\cos\alpha+\sin\gamma\sin\alpha \\\\ \sin\gamma\cos\beta & \sin\gamma\sin\beta\sin\alpha+\cos\gamma\cos\alpha & \sin\gamma\sin\beta\cos\alpha-\cos\gamma\sin\alpha \\\\ -\sin\beta & \cos\beta\sin\alpha & \cos\beta\cos\alpha \end{bmatrix}$$

#### 正解SovleFK

$A_{i}$叫**连杆齐次变换矩阵**，由 4 个 DH 参数按固定顺序搭出来：

$$A_{i}=R_{z}(\theta_{i})T_{z}(d_{i})T_{x}(a_{i})R_{x}(\alpha_{i})$$

$$R_{i}=R_{z}(\theta_{i})R_{x}(\alpha_{i})=\begin{bmatrix} c\theta & -s\theta c\alpha & s\theta s\alpha \\\\ s\theta & c\theta c\alpha & -c\theta s\alpha \\\\ 0 & s\alpha & c\alpha \end{bmatrix}$$

$$A_{i}=\begin{bmatrix} c\theta & -s\theta c\alpha & s\theta s\alpha & a c\theta \\\\ s\theta & c\theta c\alpha & -c\theta s\alpha & a s\theta \\\\ 0 & s\alpha & c\alpha & d \\\\ 0 & 0 & 0 & 1 \end{bmatrix}=\left[\begin{array}{c|c} R_{i3\times3} & P_{i3\times1}\\\\ \hline \mathbf{0}_{1\times3} & 1 \end{array}\right]$$

整个过程就是把每一节的变换乘起来表示为总变换$T_{6}^{0}$：

$$T_{6}^{0}=A_{1}A_{2}A_{3}A_{4}A_{5}A_{6}$$

{% note success %}
得到$T_{6}^{0}$也就意味着正解完成了。

把里面的`R3x3`提取出来就是一个标识机械臂末端在基座坐标系下的方位的三维旋转矩阵，此时你可以用我们刚刚说过的三维旋转矩阵的公式，把里面的**欧拉角**给解出来。然后第四列的位置矢量`P3x1`即为标识着基座原点到末端的**XYZ**的距离。
{% endnote %}

{% note light %}
**在REF的程式里其实没有连乘齐次变换矩阵A4x4，它把其中的旋转和平移拆开算，省计算量**：

- 旋转：每节只算一个R3×3，五次相乘得到 $R_{6}^{0}$，也就是三维旋转矩阵：

$$R_{6}^{0}=R_{1}R_{2}R_{3}R_{4}R_{5}R_{6}$$

- 平移：把每根连杆的位移写成自己坐标系里的**常量向量**，各自用「到那一节为止的累计旋转」转回基座，最后相加得到p，也就是XYZ的列向量：

$$p=R_{1}^{0}L_{1}+R_{2}^{0}L_{2}+R_{3}^{0}L_{3}+R_{6}^{0}L_{6}$$

<div style="width:fit-content;max-width:100%;margin:0 auto">

| 向量 | 在自己那节的坐标 | 含义 |
|---|---|---|
| L1 | (D_BASE, −L_BASE, 0) | 基座到肩 |
| L2 | (L_ARM, 0, 0) | 大臂 |
| L3 | (−D_ELBOW, 0, L_FOREARM) | 肘到腕心 |
| L6 | (0, 0, L_WRIST) | 腕到末端 |

</div>

{% endnote %}

#### 逆解SovleIK

因为Dummy手子是`满足Pieper准则的构型`，于是我们运动学的逆解采用方法为解析解。


### tips

#### 右手定则

机械臂的关节呈直角垂直分布时，可以使用右手定则去判断α的正负：

**大拇指指向重合轴的方向，顺着四指方向移动角度为正。**

Ps：当然，如果对机械臂的方向有误，其实可以通过设置参数正负值来纠正，不必太过于纠结是顺逆时针。一开始在方向上纠结只会玩死自己哈。

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-6.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

...


---

### 写在后面

#### 资源获取

**DUMMY 机械臂 V2版本视频中展示模型全部资料，任同学整理：**
链接：https://pan.quark.cn/s/48411f1e7d93
提取码：UvkP


#### 鸣谢

- 稚晖君：https://github.com/peng-zhihui/Dummy-Robot
- 不爱学习任同学：https://www.bilibili.com/video/BV18x421Q7Td/
- 木子晓汶：https://gitee.com/switchpi/dummy
- arthur-zhu：https://www.bilibili.com/video/BV1Gy421h7MS/
