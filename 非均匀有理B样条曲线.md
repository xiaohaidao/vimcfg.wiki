# 非均匀有理B样条曲线

## 曲线曲面基础

### 幂基曲线

幂基曲线和Bezier两者在数学上是等价的。Bezier表示更适合计算机中形状的表示和操作。
计算幂基曲线上的点$C(u_0)$的最有效算法是Horner方法。

```c
Horner1(a, n, u0, &C) {
  C = a[n];
  for (i = n -1; i >= 0; i--) C = C * u0 + a[i];
  // 次数n等于1时，是直线，为2时是抛物线。
}
```

### Bezier

Bezier曲线：$C(u)=\sum^n_{i=0}B_{i,n}(u)P_i, 0 \le u \le 1$
其中基函数(混合函数)是n次Bernstein多项式:$B_{i,n}(u)=\frac{n!}{i!(n-i)!}u^i(1-u)^{n-i}$
$P_i$称为控制点。

deCasteljau算法得出Bezier曲线上的点$P_{k,i}(u_0)=(1-u_0)P_{k-1,i}(u_0)+u_0P_{k-1,i+1}(u_0),i=0,1,\cdots,n-k;k=1,2,\cdots,n$

```c
deCaseljau1(P,n,u,&C) {
    for (i = 0; i <= n; ++i) {
        Q[i] = P[i];
    }
    for (k = 1; k <= n; ++k) {
        for (i = 0; i <= n - k; ++i) {
            Q[i] = (1.0 - u) * Q[i] + u * Q[i + 1];
        }
    }
    C = Q[0];
}
```

### 有理Bezier曲线

非有理即多项式Bezier曲线。主要采用四维空间中的非有理Bezier曲线表示三维有理Bezier曲线。

n次有理Bezier曲线定义为：$C(u)=\frac{\sum^n_{i=0}B_{i,n}(u)w_iP_i}{\sum^n_{i=0}B_{i,n}(u)w_i}, 0\le u\le 1$。
其中$P_i$和$B_{i,n}(u)$同Beizer，$w_i$是标量，称为权因子。
也可写成：$C(u)=\sum^n_{i=0}R_{i,n}(u)P_i,0\le u\le 1$，其中$R_{i,n}(u)=\frac{w_iB_{i,n}(u)}{\sum^n_{j=0}w_jB_{j,n}(u)}$。

给定控制点$P_i$、权因子$w_i$构造带权控制点$P^w_i={w_ix,w_iy,w_iz,w_i}$，四维空间非有理Bezier曲线：$C^w(u)=\sum^n_{i=0}B_{i,n}(u)P^w_i$

### 张量积曲面

四维多项式Bezier曲面：$S^w(u,v)=\sum^n_{i=0}\sum^m_{j=0}B_{i,n}(u)B_{j,m}(v)P^w_{i,j}$
$S(u,v)$不是张量积曲面但$S^w(u,v)$是。

## B样条基函数

分段有理多项式曲线：$C^w(u)=\sum^n_{i=0}f_i(u)P^w_i$
有理的张量积曲面：$S^w(u,v)=\sum^n_{i=0}\sum^m_{j=0}f_i(u)g_j(v)P^w_{i,j}$

### B样条基函数定义和性质

令$U=\{u_0,u_1,\cdots,u_m\}$是一个单调不减的实数序列，即$u_i\le u_{i+i},i=0,1,\cdots,m-1$,
其中$u_i$称为节点，U称为节点矢量,用$N_{i,p}(u)$表示第i个p次(p+1阶)B样条基函数，定义为：
$$N_{i,0}(u)=\left\{\begin{matrix}
1, & u_i\le u\le u_{i+1} \\
0, & other\end{matrix}\right.$$
$$N_{i,p}(u)=\frac{u-u_i}{u_{i+p}-u_i}N_{i,p-1}(u)+\frac{u_{i+p+1}-u}{u_{i+p+1}-u_{i+1}}N_{i+1,p-1}(u)$$

一旦次数已给定，则节点矢量完全决定了基函数$N_{i,p}(u)$节点矢量的类型有几种。本书只考虑非周期节点矢量$U=\{\underbrace{a,\cdots,a}_{p+1},u_{p+1},\cdots,u_{m-m-1},\underbrace{b,\cdots,b}_{p+1}\}$，即第一个和最后一个节点具有重复度p+1。

定义在节点矢量$U=\{\underbrace{0,\cdots,0}_{p+1},\underbrace{1,\cdots,1}_{p+1}\}$上的p次B样条就是p次Bernstein多项式，即Bezier基函数

设节点个数是m+1，则存在n+1个基函数，这里n=m-p-1

### B样条基函数的导数

$N'_{i,p}=\frac{p}{u_{i+p}-u_i}N_{i,p-1}(u)+\frac{p}{u_{i+p+1}-u_{i+1}}N_{i+1,p-1}(u)$


## B样条曲线曲面

p次Bezier曲线是定义在$U={0,\cdots,0,1,\cdots,1}$(没有内节点)上的B样条曲线,n=p

### B样条曲面定义和性质

B样条曲面由两个方向的控制点网络、两个节点矢量和单变量B样条基函数的乘积来定义。

## 有理B样条曲线曲面

### NURBS曲线定义和性质

一条p次NURBS曲线：$C(u)=\frac{\sum^n_{i=0}N_{i,p}(u)w_iP_i}{\sum^n_{i=0}N_{i,p}(u)w_i},a\le u\le b$
$P_i$是控制点，$w_i$是权因子，$N_{i,p}(u)$是定义在非周期且非均匀节点矢量U上的p次B样条基函数，
其中：$U=\{\underbrace{a,\cdots,a}_{p+1},u_{p+1},\cdots,u_{m-p-1},\underbrace{b,\cdots,b}_{p+1}\}$

## 基本几何算法

### 节点插入

节点插入可用于计算曲线上的点及其导矢。

所有新控制点Q的公式，$Q^w_i=a_iP^w_i+(1-a_i)P^w_{i-1}$，式中
$$a_i=\left\{\begin{array}{c}
1, & i\le k-p \\
\frac{\bar u-u_i}{u_{i+p}-u_i}, & k-p+1\le i \le k\\
0, &i\ge k+1
\end{array}\right.$$

节点插入算法类似于Bezier曲线的deCasteljau算法，对于没有内部节点的曲线(即Bezier曲线)他们是等价的。

新控制点的数量为p-s+r+1,s是重复度$0\le s\le p-1$,r为插入节点r次

### 节点细化

应用包括：
- 将B样条曲线、曲面转换为分段Bezier形式
- 将两个或多个节点矢量合并，以得到定义在相同节点矢量上的一簇曲线。
- 可以用来得到曲线(曲面)的多边形(多面体)逼近

步骤为：
- 找出下标a和b，石凳对所有的i，$u_a\leqslant x_i \lt u_b$
- 将原有控制点复制到合适的位置，并为r+p+b-a-1个控制点留出空间
- 记新节点矢量为$\overline U$(由U和X合并得到)，复制两端没有改变的节点
- 进入循环
    - 计算新的控制点
    - 将U和X中的元素合并到$\overline U$中

### 节点去除

节点的去除是节点插入的逆过程。

算法必须包含两点：
- 确定一个节点是否可消去及可消去几次
- 计算新的控制点

节点消去应用工具：
- 将用幂基形式表示的样条曲线或曲面转化为B样条形式标准方法：
    - 将曲线段(或曲面片)转化为Bezier形式
    - 通过吧各Bezier段拼合在一起，并在节点矢量中令所有内部节点的重复都都等于次数p，来得到B样条表示形式
    - 消去样条曲线(曲面)满足连续性要求之外的多余的节点(以及相应的控制点)
- 当交互设计B样条曲线曲面形状时，通过插入节点来增加可以修改控制点个数、移动控制点，修改完成以后条用节点消去来得到更紧凑的表示。
- 需要将几条B样条曲线首尾相连生成组合曲线


### 升阶

主要应用：
- 若要构造张量积曲面，需要曲线具有相同次数，因此需要对其中某些曲线进行升阶
- 一系列首位相连的NURBS曲线，可以组成一条单独的NURBS曲线，其中一个重要步骤就是将曲线升阶到统一次数。

### 降阶

降阶的主要应用是对执行升阶操作的曲线进行简化。每条曲线都可以升阶但并非都可降阶

## 高级几何算法

### 曲线曲面上点的反求和投影

## 圆锥截线和圆

## 一般曲面的构造

双线性曲面、一般柱面或拉伸曲面、直纹面、旋转面

曲面的非均匀缩放

三边球面片

## 曲线曲面拟合

拟合的方式可分为两类：插值和逼近

## 高级曲面构造技术

摆转(swung)、蒙面(skinned)、扫掠(swept)、戈登(Gordon)曲面和孔斯(Coons)曲面

## 形状修改工具

移动控制点、修改权因子、形状操作(局部变形、平整、弯曲)

## 数据交换及其标准

IGES、STEP、PHIGS

## B样条程序设计

NLib

**Reference**:
- [An Introduction to NURBS](http://www.nar-associates.com/nurbs/c_code.html)
- [CS3621 Introduction to Computing with Geometry Notes](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/)
