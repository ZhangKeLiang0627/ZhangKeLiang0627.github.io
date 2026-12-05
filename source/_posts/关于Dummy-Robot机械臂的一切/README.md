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

That’s enough！我大致是从国庆节那段时间开始做起的，本来想着趁着十一假期把所有需要用到的步进电机和控制板的pcb都焊接好，没想到物流和淘宝商家都放假了，等待永远在占用时间的大头（sad。后面陆陆续续做下来，一共8块pcb、6个步进电机、5个谐波减速。用pla打印了结构件验证了方案，然后因为材料刚性问题运动起来十分的抖动明显，最后换成了cnc，稳定性变得非常的好。精度还没有测试，目测还是很不错的，后续可以重复测试打一下千分表。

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

### 运动学

#### Dummy-V2的DH参数

{% note primary %}
Plus：因为Dummy代码里面使用的是标准DH，所以我们这里跟接下来的算法讲解的也会使用`Standard DH`。
{% endnote %}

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

标准的DH顺序是 θ, d, a, α：关节转角、连杆偏置、连杆长度、连杆扭角。

> DH四参数里只有θ是变量，其他都是结构确定的常量。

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

> **Pieper 准则讲的是**：6 自由度串联臂，只要**后三根轴交于一点**，逆解就能写成闭式解析式。

代价是解变多：肩2解 × 肘2解 × 腕2解 = **8 组**，对应代码里的 `config[8]`。所以下面分两块：**先解前三轴（位置），再解后三轴（姿态）**。

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-9.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

##### 前三轴

1. **求腕心。** 已知 $T_{6}^{0}$，第四列 $p$ 是**机械臂末端**，不是腕心，两者的距离长度就是沿工具尖 $z$ 方向那最后一段 $L_{WRIST}$：

$$p_{w}=p-R_{6}^{0}\begin{bmatrix}0\\\\ 0\\\\ L_{WRIST}\end{bmatrix}=p-L_{WRIST}\cdot R_{6}^{0}\begin{bmatrix}0\\\\ 0\\\\ 1\end{bmatrix}$$

$$p_{w}=p-L_{WRIST}\cdot z_{6}$$

2. **求 $\theta_{1}$。** 把腕心投影到 $xy$ 平面，它的方位角直接就是 $\theta_{1}$：

$$\theta_{1}=\operatorname{atan2}(p_{wy},\ p_{wx})$$

$$\theta_{1}^{\prime}=\operatorname{atan2}(-p_{wy},\ -p_{wx})=\theta_{1}+\pi$$

求出来的 $\theta_{1}$存在**两个解**，这俩就是把整条臂绕基座转180度，从另一侧绕过去够同一个点 -> 也就是常说的**肩左 / 肩右**。

代码里的 `qs[0]`、`qs[1]` 就是它们。

{% gi 2 2 %}

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-1.png" alt="" width = "400" height = "300" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>
<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image.png" alt="" width = "400" height = "300" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

{% endgi %}

{% note light %}

**这里藏着第一个奇异点**：腕心正好落在基座 $z$ 轴上时（$p_{wx}=p_{wy}=0$），$\operatorname{atan2}(0,0)$ 没有定义，$\theta_{1}$ 可以随便取 —— 整条臂绕基座怎么转，腕心都不动。固件的做法是**沿用上一时刻的 $\theta_{1}$** ，同时把整组解标成无效（`solFlag` 置 −1）。

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-3.png" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

{% endnote %}

3. **求 $\theta_{2}$。** 换到关节1坐标系，擦着前臂直切一刀。整个三角形都躺在这个平面里，所以先把腕心搬进去：

$$L_{sw}=(R_{1}^{0})^{\mathrm{T}}p_{w}-L_{1}$$

其中 $L_{1}=(D_{BASE},\ -L_{BASE},\ 0)$ 是肩关节 $S$ 在关节1里的位置。因为Pw在基座坐标系中，所以通过左乘旋转矩阵R01的转置让它们处在同一坐标系下，才可加减。

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-4.png" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-2.png" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

**理想解：余弦定理先拿下 $\theta_{3}^{\ast}$。** 先假装前臂是一根直杆，从肘直接连到腕心。这样理想直杆的"完全伸直"就对应 $\theta_{3}^{\ast}=0$，肘部内角就是 $\angle E=\pi-\theta_{3}^{\ast}$：

$$\cos\angle E=\frac{a_{2}^{2}+a_{3}^{2}-L^{2}}{2a_{2}a_{3}},\qquad \pm\theta_{3}^{\ast}=\pi-\angle E$$

最终得出的应该为**两个解，$\pm$ 对应肘上 / 肘下**，所以这里是 $\pm\theta_{3}$.

**真实结构：前臂是折的。** 从肘出来先走 $D_{ELBOW}$，拐直角再走 $L_{FOREARM}$ 到腕心：

$$\alpha_{1}=\arctan\frac{L_{FOREARM}}{D_{ELBOW}},\qquad \alpha_{2}=\arctan\frac{D_{ELBOW}}{L_{FOREARM}}$$

所以零位并不是"完全伸直"。$\theta_{3}=0$ 时前臂已经偏了 $\alpha_{2}$，理想解要整体平移这个常数，**平移永远加 $\alpha_{2}$，** 

$$\theta_{3}=\alpha_{2}\pm\theta_{3}^{\ast}=\alpha_{2}\pm(\pi-\angle E)$$

{% gi 2 2 %}
<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-6.png" alt="" width = "" height = "400" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>
<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-5.png" alt="" width = "" height = "400" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>
{% endgi %}

4. **回代求 $\theta_{2}$。** 三角形形状定了，还差把这个三角形摆到正确方位。先确定腕心方位角 $\beta$：从肩 $S$ 看出去，腕心 $W$ 在剖面里偏了多少度。

$$\beta=\operatorname{atan2}(L_{sw,y},\ L_{sw,x})$$

大臂 $a_{2}$ 与腕心方向 $SW$ 的夹角就是 $\angle S$，则求解 $\theta_{2}$ 如下：

$$\theta_{2}=\beta\mp\angle S=\begin{cases}\beta+\angle S, & \theta_{3}^{\ast}<0\\\\ \beta-\angle S, & \theta_{3}^{\ast}>0\end{cases}$$

$\angle S$ 有现成的余弦定理版本：

$$\angle S=\arccos\frac{a_{2}^{2}+L^{2}-a_{3}^{2}}{2a_{2}L}$$

也可以绕开 $L$，直接用关节角一步算出来：

$$\angle S=\operatorname{atan2}\left(a_{3}\sin\theta_{3}^{\ast},\ a_{2}+a_{3}\cos\theta_{3}^{\ast}\right)$$

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-7.png" alt="" width = "" height = "400" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>

{% note light %}
**关于REF程式为什么在公式末尾还 $+\frac{\pi}{2}$ —— 那是它 DH 的事，不属于几何。** 上面 $\theta_{2}=\beta\mp\angle S$ 换任何一套参数都成立。固件非要再加 $90^{\circ}$，是因为它的 DH 把 $\theta_{2}=0$ 定义在大臂**竖直向上**的位置（$home_{2}=-90^{\circ}$），而 $\beta$ 是从剖面横轴 $e$ 量起的，两者正好差一个直角。换成以 $e$ 轴为零位的 DH，这一项直接消失。所以固件里实际写的是：

$$\theta_{2}^{\mathrm{fw}}=\beta\mp\angle S+\frac{\pi}{2}$$
{% endnote %}

##### 后三轴

1. **先把前三轴挖掉。** 前三轴已经确定，$R_{3}^{0}$ 就是已知量；目标位姿又给了 $R_{6}^{0}$。两者一除，剩下的正好是手腕自己的姿态：

$$R_{3}^{6}=(R_{3}^{0})^{\mathrm{T}}R_{6}^{0}$$

2. **标准 DH 展开，它就是 ZYZ。** $\alpha_{4}=-90^{\circ}$、$\alpha_{5}=90^{\circ}$、$\alpha_{6}=0^{\circ}$，中间那对 $R_{x}$ 是一次共轭，把绕 $z$ 的转轴搬到 $y$ 上：

$$R_{3}^{6}=R_{z}(\theta_{4})R_{x}(-90^{\circ})R_{z}(\theta_{5})R_{x}(90^{\circ})R_{z}(\theta_{6})=R_{z}(\theta_{4})R_{y}(\theta_{5})R_{z}(\theta_{6})$$

记 $c_{i}=\cos\theta_{i}$、$s_{i}=\sin\theta_{i}$，展开：

$$R_{3}^{6}=\begin{bmatrix}c_{4}c_{5}c_{6}-s_{4}s_{6} & -c_{4}c_{5}s_{6}-s_{4}c_{6} & c_{4}s_{5}\\\\ s_{4}c_{5}c_{6}+c_{4}s_{6} & -s_{4}c_{5}s_{6}+c_{4}c_{6} & s_{4}s_{5}\\\\ -s_{5}c_{6} & s_{5}s_{6} & c_{5}\end{bmatrix}$$

3. **求 $\theta_{5}$** ，第9个元素落单。$r_{33}$ 里只剩一个 $\theta_{5}$：

$$\theta_{5}=\pm\arccos r_{33}$$

这里 $\theta_{5}$ 有**两个解** ，两个符号就是**腕上 / 腕下**：同一个腕点，手爪朝前翻还是朝后翻。REF程式里取的就是 `R36[8]`。

4. **$\theta_{4}$、$\theta_{6}$ 看第三列和第三行。** 第三列挂着 $\theta_{4}$，第三行挂着 $\theta_{6}$，两处都带着 $s_{5}$：

$$\theta_{4}=\operatorname{atan2}\left(\frac{r_{23}}{s_{5}},\ \frac{r_{13}}{s_{5}}\right),\qquad \theta_{6}=\operatorname{atan2}\left(\frac{r_{32}}{s_{5}},\ -\frac{r_{31}}{s_{5}}\right)$$

5. **$\theta_{5}=0^{\circ}$ 或 $180^{\circ}$ 时退化成万向锁。** $s_{5}=0$，分母没了，$\theta_{4}$ 与 $\theta_{6}$ 变成绕同一根轴转，只有和 / 差能定：

$$\theta_{5}=0^{\circ}:\ \ \theta_{4}+\theta_{6}=\operatorname{atan2}(r_{21},\ r_{11})$$

$$\theta_{5}=180^{\circ}:\ \ \theta_{4}-\theta_{6}=\operatorname{atan2}(-r_{21},\ -r_{11})$$

REF程式里面的做法是**沿用上一时刻的 $\theta_{4}$** ，再回代算出 $\theta_{6}$，同时把这组标成无效（`solFlag` 置 −1）。

> 最后得出**总共 8 组解。** 肩左右 × 肘上下 × 腕上下。全部回代正解，挑误差最小的那组为最终解。

### tips

#### 右手定则

机械臂的关节呈直角垂直分布时，可以使用右手定则去判断α的正负：

**大拇指指向重合轴的方向，顺着四指方向移动角度为正。**

Ps：当然，如果对机械臂的方向有误，其实可以通过设置参数正负值来纠正，不必太过于纠结是顺逆时针。一开始在方向上纠结只会玩死自己哈。

<figure>
<img src="/images/关于Dummy-Robot机械臂的一切/image-6.jpg" alt="" width = "" height = "" style="border-radius: 15px;">
<figcaption></figcaption>
</figure>


### 术语补充

#### TCP

这里的TCP(Tool Center Point, 工具中心点)其实就是指的是机械臂的末端工具尖的位姿。

比方说我们常看到的TCP测试，定点姿态扫描，让工具尖固定在一个定点，然后整条机械臂绕着这个定点转动，但是工具尖始终保持不动。

<div style="position: relative; width: 100%; height: 0; padding-bottom: 50%;">
    <iframe src="//player.bilibili.com/player.html?isOutside=true&aid=117727553395350&bvid=BV1SqkszGEa6&cid=44164124062&p=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" style="position:absolute; height: 100%; width: 100%;"></iframe>
</div>

<br></br>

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
