[研究主页](https://github.com/studynumber) · [三维流形](https://github.com/studynumber/computational-topology/blob/main/THREE-MANIFOLDS.zh-CN.md) · [English](READING-GUIDE.md)

# 数学广义相对论
*Mathematical relativity*

## 公开预印本

**[A Construction of Cauchy Data for Trapped Surface Formation in the Massive Einstein–Klein–Gordon System](https://arxiv.org/abs/2611.14315)**  
Xueyi Yu · [arXiv:2611.14315v3 全文](https://arxiv.org/pdf/2611.14315v3)

固定标量场质量 $\mu>0$ 和初始内球面积半径 $r_0>0$。任给 $0<\delta<1/2$，存在光滑、球对称、渐近平坦的柯西初值，使

$$
\sup_{\Sigma}\frac{2m}{r}<\delta.
$$

初始面没有闭弱外陷获面，未来却形成严格陷获球。构造在内球使用收缩的 FLRW 数据，在远端精确接到 Schwarzschild 数据。在足够负的初始空间曲率下，沿中心共动测地线的时空标量曲率在有限固有时内趋于负无穷。

[定理 1.1、1.2 与推论 1.3](https://arxiv.org/pdf/2611.14315v3#page=3) · [命题 4.5](https://arxiv.org/pdf/2611.14315v3#page=22)

以下为供独立审阅的研究稿，按问题分组。计算机辅助论证的输入与误差假设见各篇正文。

## 无质量标量场与可见奇点

**[A naked singularity from smooth Cauchy data in spherical Einstein–scalar collapse](GR-01-smooth-collapse.pdf)** · 46 页

用 Reiterer–Trubowitz 的离散自相似解构造光滑、完备、渐近平坦的初值。文中将外区延拓化为一张类空截面上的严格不等式，再用带误差界的计算检验这些条件。中心曲率无界时，任意晚的中心事件仍可向同一未来零无穷远发出信号。

定理 1.1 区分几何判据与数值输入，推论 1.2 给出具体应用。第 8 节讨论 Bondi 时间的有限上端点。

**[Trapped spheres near a discretely self-similar scalar field](GR-02-trapped-spheres.pdf)** · 288 页

在文中的包围估计与算术条件下，构造同一列光滑扰动，保留指定球外的全部初值和 ADM 质量，并在每个固定有限阶的加权范数下收敛。扰动后出现严格未来陷获球，球的半径随扰动趋于零。

一般补全的局部判据见定理 1。针对指定的可见背景，附录 AD 的推论 33 给出 $2m/r>1.064$。这个界描述受扰动时空。

## 有质量标量场的初值与坍缩结局

**[Trapping and completeness with identical initial geometry](GR-03-identical-geometry.pdf)** · 87 页

比较第一、第二基本形式以及逐点能量密度、能流都相同的两组初值。一组形成严格未来陷获球，另一组未来因果测地完备。两组标量场数据不同，差别在初始几何中看不出来。

定理 T、U。可取固定的 $\mu L=30$ 和任意小的初始紧致度。

**[Gravitational collapse at fixed initial density](GR-04-fixed-density.pdf)** · 40 页

固定初始密度，考察改变速度剖面能否触发陷获。利用特征导数的两个积分，在引力收缩后的尺度上估计几何量。

**[Local stability of curvature blow-up for glued Einstein–Klein–Gordon collapse data](GR-05-curvature-blowup.pdf)** · 17 页

对含收缩 FLRW 内球的初值，在标量动量远离零且存在严格因果余量时，研究非球对称扰动下的有限固有时曲率爆破。二次势的附加源项在归一化的晚期切片上得到控制。

## 大初值与未来完备性

**[Infinite ADM energy and radial variation in the spherical Einstein–Klein–Gordon system](GR-06-infinite-adm.pdf)** · 29 页

在弱渐近欧氏端上，ADM 曲面积分趋于正无穷，物质能量和两种径向变差也发散。稿件构造的未来发展仍然因果测地完备，且在有界面积半径区域内衰减。

定理 1.1、1.2、1.4 还讨论有限质量截断，以及局部曲率和零测地聚焦的强度。

**[Future-complete Einstein–Klein–Gordon spacetimes with large mass and radial variation](GR-07-large-mass.pdf)** · 6 页

有限质量的短篇构造。将相互分离的球壳置于膨胀初始面上，使 ADM 质量和径向变差同时超过预设界，并保持未来类时及零测地完备。

## 陷获的必要条件与充分条件

**[An initial compactness threshold for trapping outside the first light cone from the centre](GR-08-compactness.pdf)** · 4 页

若普通极切片上一个环带的紧致度处处不超过 $(1-1/\sqrt{2})/2$，其直接未来依赖域内满足 $2m/r\leq 1/2$。该界只适用于由这段环带决定的区域。

**[A sharp two-stream comparison for trapping in massive scalar collapse](GR-09-two-streams.pdf)** · 34 页

同时存在入射与出射能量时，用初始质量、累计入射能量和切片倾斜建立单侧比较，分析阈值曲线对环带长度的依赖。

**[A variance law for arbitrary weak spherical scalar data](GR-10-variance.pdf)** · 30 页

将特征导数的方差按对数尺度累加，估计中心的时间流逝速率（lapse）。在文中归一化下，弱场早期严格陷获要求最大累计方差至少达到 $1/8-o(1)$。充分条件另需控制入射能量。

**[A trapping test through the center for massive scalar fields](GR-11-center.pdf)** · 24 页

处理信号通过正则中心并反射后的演化。每个光滑发展中的严格陷获事件，都对应某个能成功的有限检验。所需计算量没有统一上界。

**[A finite moment test for spherical massive scalar data](GR-12-moments.pdf)** · 22 页

在给定环带上，以带符号矩和二次矩近似陷获判据。当判据与零之间有预设余量且宏观量有界时，只需有限次测量。相同的有限读数仍可对应不同的全局结局。

**[A dual inequality for trapping from general spherical initial data](GR-13-dual-inequality.pdf)** · 27 页

比较必须到达一条出射光线的入射能量和非负膨胀允许的最大能量，给出严格未来陷获的充分条件。

[返回研究主页](https://github.com/studynumber)
