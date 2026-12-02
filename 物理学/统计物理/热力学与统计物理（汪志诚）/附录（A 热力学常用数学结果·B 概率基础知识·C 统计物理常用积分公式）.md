# 附录

## A 热力学常用的数学结果

### 1. 偏导数和全微分

设 $z$ 是独立变数 $x$、$y$ 的函数 $z=z(x,y)$。$z$ 对 $x$ 的偏导数

$$
\left(\frac{\partial z}{\partial x}\right)_y=\lim_{\Delta x\to 0}\frac{z(x+\Delta x,\,y)-z(x,\,y)}{\Delta x}\tag{A.1}
$$

描述在 $y$ 保持不变的条件下，$z$ 随 $x$ 的变化率。一般而言，$\left(\partial z/\partial x\right)_y$ 仍是 $x$、$y$ 的函数。如果偏导数中保持不变的变量是显然的，偏导数的下标可省略。同理有

$$
\left(\frac{\partial z}{\partial y}\right)_x=\lim_{\Delta y\to 0}\frac{z(x,\,y+\Delta y)-z(x,\,y)}{\Delta y}
$$

$z$ 的全微分

$$
dz=\left(\frac{\partial z}{\partial x}\right)_y dx+\left(\frac{\partial z}{\partial y}\right)_x dy\tag{A.2}
$$

给出当独立变数 $x$、$y$ 分别有 $dx$、$dy$ 的增量时，变量 $z$ 的增量。

### 2. 隐函数

函数 $z=z(x,y)$ 也可用隐函数的形式

$$
F(x,y,z)=0\tag{A.3}
$$

给出。当 $x$、$y$ 的数值给定后，$z$ 的数值必须满足式(A.3)，因而是 $x$、$y$ 的函数。不过在式(A.3)中，$x$、$y$、$z$ 三个变量的地位是平等的，因此也可将 $x$ 看作 $y$、$z$ 的函数，或者将 $y$ 看作 $z$、$x$ 的函数。

由式(A.3)知，$x$、$y$、$z$ 三个变量的增量 $dx$、$dy$、$dz$ 不是任意的，必须满足条件

$$
dF=\frac{\partial F}{\partial x}dx+\frac{\partial F}{\partial y}dy+\frac{\partial F}{\partial z}dz=0\tag{A.4}
$$

如果令 $y$ 保持不变，即在式(A.4)中令 $dy=0$，得

$$
\left(\frac{\partial z}{\partial x}\right)_y=-\frac{\left(\frac{\partial F}{\partial x}\right)_{y,z}}{\left(\frac{\partial F}{\partial z}\right)_{x,y}},\qquad
\left(\frac{\partial x}{\partial z}\right)_y=-\frac{\left(\frac{\partial F}{\partial z}\right)_{x,y}}{\left(\frac{\partial F}{\partial x}\right)_{y,z}}
$$

两式相比较，得

$$
\left(\frac{\partial z}{\partial x}\right)_y=1\Big/\left(\frac{\partial x}{\partial z}\right)_y\tag{A.5}
$$

式(A.5)是热力学常用的一个结果。

令式(A.4)中的 $\mathrm{d}z=0$，得

$$
\left(\frac{\partial y}{\partial x}\right)_z=-\frac{\left(\dfrac{\partial F}{\partial x}\right)_{y,z}}{\left(\dfrac{\partial F}{\partial y}\right)_{z,x}}
$$

同理，分别令式(A.4)中的 $\mathrm{d}y=0$ 和 $\mathrm{d}x=0$，得

$$
\left(\frac{\partial x}{\partial z}\right)_y=-\frac{\left(\dfrac{\partial F}{\partial z}\right)_{x,y}}{\left(\dfrac{\partial F}{\partial x}\right)_{y,z}},\qquad
\left(\frac{\partial z}{\partial y}\right)_x=-\frac{\left(\dfrac{\partial F}{\partial y}\right)_{z,x}}{\left(\dfrac{\partial F}{\partial z}\right)_{x,y}}
$$

三式相乘，得

$$
\left(\frac{\partial y}{\partial x}\right)_z\left(\frac{\partial x}{\partial z}\right)_y\left(\frac{\partial z}{\partial y}\right)_x=-1 \tag{A.6}
$$

式(A.6)给出，当 $x$、$y$、$z$ 三个变量存在一个函数关系时其偏导数之间的关系。这也是热力学常用的一个结果。

### 3. 复合函数

设 $z$ 是 $x$、$y$ 的函数 $z=z(x,y)$，而 $x$、$y$ 又都是独立变数 $t$ 的函数，则 $z$ 实际上是独立变数 $t$ 的函数，其导数

$$
\frac{\mathrm{d}z}{\mathrm{d}t}=\frac{\partial z}{\partial x}\frac{\mathrm{d}x}{\mathrm{d}t}+\frac{\partial z}{\partial y}\frac{\mathrm{d}y}{\mathrm{d}t} \tag{A.7}
$$

如果 $z$ 是 $x$、$y$ 的函数 $z=z(x,y)$，而 $x$、$y$ 又分别是 $u$、$v$ 的函数 $x=x(u,v)$，$y=y(u,v)$，则 $z$ 是 $u$、$v$ 的函数，其偏导数

$$
\begin{aligned}
\frac{\partial z}{\partial u}&=\frac{\partial z}{\partial x}\frac{\partial x}{\partial u}+\frac{\partial z}{\partial y}\frac{\partial y}{\partial u}\\
\frac{\partial z}{\partial v}&=\frac{\partial z}{\partial x}\frac{\partial x}{\partial v}+\frac{\partial z}{\partial y}\frac{\partial y}{\partial v}
\end{aligned}\tag{A.8}
$$

一个特殊情形是 $u=x$，即函数关系为

$$
z=z(x,y),\qquad y=y(x,v)
$$

在这情形下，

$$
\begin{aligned}
\left(\frac{\partial z}{\partial x}\right)_v&=\left(\frac{\partial z}{\partial x}\right)_y+\left(\frac{\partial z}{\partial y}\right)_x\left(\frac{\partial y}{\partial x}\right)_v\\
\left(\frac{\partial z}{\partial v}\right)_x&=\left(\frac{\partial z}{\partial y}\right)_x\left(\frac{\partial y}{\partial v}\right)_x
\end{aligned}\tag{A.9}
$$

式(A.9)中偏导数的下标不能省略。式(A.9)也是热力学的一个常用结果。

### 4. 雅可比行列式

雅可比行列式是热力学中进行导数变换运算的一个有用的工具。设 $u$、$v$ 是独立变数 $x$、$y$ 的函数：

$$
u=u(x,y),\qquad v=v(x,y)
$$

雅可比行列式的定义是

$$
\frac{\partial(u,v)}{\partial(x,y)}=
\begin{vmatrix}
\dfrac{\partial u}{\partial x} & \dfrac{\partial u}{\partial y}\\[6pt]
\dfrac{\partial v}{\partial x} & \dfrac{\partial v}{\partial y}
\end{vmatrix}
=\frac{\partial u}{\partial x}\frac{\partial v}{\partial y}-\frac{\partial u}{\partial y}\frac{\partial v}{\partial x}
\tag{A.10}
$$

下面列出雅可比行列式的几个性质，读者请自行证明。

（1）

$$
\left(\frac{\partial u}{\partial x}\right)_y=\frac{\partial(u,y)}{\partial(x,y)} \tag{A.11}
$$

（2）

$$
\frac{\partial(u,v)}{\partial(x,y)}=-\frac{\partial(v,u)}{\partial(x,y)} \tag{A.12}
$$

（3）

$$
\frac{\partial(u,v)}{\partial(x,y)}=\frac{\partial(u,v)}{\partial(r,s)}\frac{\partial(r,s)}{\partial(x,y)} \tag{A.13}
$$

（4）

$$
\frac{\partial(u,v)}{\partial(x,y)}=1\Big/\frac{\partial(x,y)}{\partial(u,v)} \tag{A.14}
$$

### 5. 完整微分条件和积分因子

如前所述，设 $z$ 是独立变数 $x$、$y$ 的函数 $z=z(x,y)$，则函数 $z$ 的全微分是

$$
dz=\frac{\partial z}{\partial x}dx+\frac{\partial z}{\partial y}dy \tag{A.2}
$$

可以将(A.2)写作

$$
dz=Xdx+Ydy \tag{A.15}
$$

其中 $X=\partial z/\partial x$，$Y=\partial z/\partial y$。一般来说，$X$、$Y$ 也是 $x$、$y$ 的函数，再次求导数，有

$$
\frac{\partial X}{\partial y}=\frac{\partial}{\partial y}\frac{\partial z}{\partial x}=\frac{\partial^2 z}{\partial y\,\partial x}
$$

$$
\frac{\partial Y}{\partial x}=\frac{\partial}{\partial x}\frac{\partial z}{\partial y}=\frac{\partial^2 z}{\partial x\,\partial y}
$$

对于足够规则的函数，求导次序可以交换，即 $\dfrac{\partial^2 z}{\partial x\partial y}=\dfrac{\partial^2 z}{\partial y\partial x}$，因此得

$$
\frac{\partial X}{\partial y}=\frac{\partial Y}{\partial x} \tag{A.16}
$$

反之，设有微分式

$$
dz=X(x,y)dx+Y(x,y)dy \tag{A.17}
$$

如果其中的 $X$、$Y$ 满足条件：

$$
\frac{\partial X}{\partial y}=\frac{\partial Y}{\partial x} \tag{A.18}
$$

则微分式(A.17)是某一函数 $z=z(x,y)$ 的全微分。满足条件(A.18)的微分式称为完整微分，条件(A.18)称为完整微分条件。

对于完整微分，存在以下结论：

(1) 积分

$$
\int_A^B dz=\int_A^B X(x,y)\,dx+Y(x,y)\,dy=z(B)-z(A) \tag{A.19}
$$

即积分只取决于积分的两个端点，与连结 $A$、$B$ 两点的积分路径无关。

(2) 沿封闭路径的线积分为 $0$：

## B 概率基础知识

$$
\oint dz=\oint X\,dx+Y\,dy=0 \tag{A.20}
$$

上面的讨论可以推广到多个独立变量的情形。如果有 $n$ 个独立变量 $x_1, x_2, \cdots, x_n$，则函数 $f(x_1, x_2, \cdots, x_n)$ 的全微分是

$$
df=\sum_{i=1}^{n}X_i\,dx_i,\quad \text{其中}\ X_i=\frac{\partial f}{\partial x_i} \tag{A.21}
$$

$X_i$ 等满足

$$
\frac{\partial X_i}{\partial x_k}=\frac{\partial X_k}{\partial x_i}\qquad(i,k=1,2,\cdots) \tag{A.22}
$$

反之，如果微分式 $df=\sum_{i=1}^{n}X_i\,dx_i$ 满足完整微分条件（A.22），则微分式 $df$ 为完整微分。对于多个独立变数的情形，完整微分的积分同样有类似于式（A.19）和（A.20）的结果。

如果微分式

$$
dz=X(x,y)\,dx+Y(x,y)\,dy
$$

不满足完整微分条件（A.18），但存在函数 $\lambda(x,y)$ 使

$$
\lambda\,dz=\lambda X\,dx+\lambda Y\,dy
$$

满足完整微分条件，即

$$
\frac{\partial}{\partial x}(\lambda Y)=\frac{\partial}{\partial y}(\lambda X) \tag{A.23}
$$

则 $\lambda\,dz$ 是一个完整微分，$\lambda(x,y)$ 称作微分式 $dz$ 的积分因子。

如果 $\lambda$ 是微分式 $dz$ 的积分因子，使 $\lambda\,dz=ds$，则 $\lambda\psi(s)$ 也必是 $dz$ 的积分因子，其中 $\psi(s)$ 是 $s$ 的任意函数。因为

$$
\lambda\psi(s)\,dz=\psi(s)\,ds=d\phi
$$

其中 $\phi=\int\psi(s)\,ds$。这就是说，当微分式有一个积分因子时，它就有无穷多个积分因子。任意两个积分因子之比是 $s$ 的函数（$ds$ 是用积分因子乘微分式后所得的完整积分）。

### 1. 随机事件的概率

在一定条件下，如果一个事件可能发生也可能不发生，这事件称为随机事件。例如，在投掷骰子的游戏中，某一点例如 4 点出现是一个随机事件。

为了反映随机事件发生的可能性的大小，我们引入概率的概念。经验表明，在一次试验或观测中，一个随机事件是否发生是无法预言的，但当观测次数 $N$ 趋于无穷时，某一事件（事件 A）发生的次数 $N_A$ 与总观测次数的比值将趋于稳定的极限值。这极限值就称作事件 A 发生的概率 $P_A$：

$$
P_A=\lim_{N\to\infty}\frac{N_A}{N} \tag{B.1}
$$

由定义可知，$0 \leqslant P_{A} \leqslant 1$。例如，当投掷骰子的次数足够多时，某一点例如4点出现的次数与总投掷次数之比 $N_{4}/N$ 为 $\dfrac{1}{6}$。因此4点出现的概率是 $\dfrac{1}{6}$。

### 2. 互斥事件概率的加法定理

如果两个随机事件在一次观测中不可能同时发生，这两事件称为互斥事件。例如在投掷骰子时，1点出现与3点出现是互斥事件。

设 $A$、$B$ 是互斥事件，在 $N$ 次观测中，事件 $A$ 出现 $N_{A}$ 次，事件 $B$ 出现 $N_{B}$ 次，则事件 $A$ 或者事件 $B$ 出现的概率为

$$
P_{A+B}=\lim_{N\to\infty}\frac{N_{A}+N_{B}}{N}=P_{A}+P_{B} \tag{B.2}
$$

式（B.2）称为互斥事件的加法定理；两互斥事件中任意一个出现的概率等于两事件出现的概率之和。加法定理可以推广到多个互斥事件的情形：

$$
P_{A+B+C+\cdots}=P_{A}+P_{B}+P_{C}+\cdots \tag{B.3}
$$

例如，投掷骰子时，奇数点 $1$、$3$、$5$ 出现的概率为 $1/6+1/6+1/6=1/2$。

显然，全部互斥事件出现的概率为 $1$：

$$
\sum_{i}P_{i}=1 \tag{B.4}
$$

式（B.4）称为概率的规一化条件。它表明，在一次观测中全部互斥事件中总有一个是要发生的。例如，在投掷骰子时，$1$、$2$、$3$、$4$、$5$、$6$ 点中的一个总是要出现的。

### 3. 独立事件概率的乘法定理

如果两个随机事件彼此没有任何关联，一事件发生与否与另一事件发生与否毫不相关，这两事件称为独立事件。例如，同时投掷两颗骰子，第一颗骰子出现 $3$ 点、第二颗骰子出现 $5$ 点是两个独立事件。

设 $A$、$B$ 是两个独立事件。这两事件同时（或依次）发生记为 $A\cdot B$。以 $N_{A}$ 表示在 $N$ 次观测中事件 $A$ 发生的次数，$N_{A\cdot B}$ 表示在 $N$ 次观测中事件 $A$ 和事件 $B$ 同时发生的次数，则事件 $A$ 和 $B$ 同时发生的概率为

$$
P_{A\cdot B}=\lim_{N\to\infty}\frac{N_{A\cdot B}}{N}=\lim_{N\to\infty}\frac{N_{A}}{N}\cdot\frac{N_{A\cdot B}}{N_{A}}=P_{A}\cdot P_{B} \tag{B.5}
$$

式（B.5）称作独立事件的乘法定理；两个独立事件同时发生的概率等于两事件各自发生的概率的乘积。例如，在同时投掷两个骰子时，第一颗骰子出现 $3$ 点、第二颗骰子出现 $5$ 点的概率是 $1/6\times1/6=1/36$。

### 4. 随机变量的概率分布

如果一变量以一定的概率取各种可能值，这变量称作随机变量。随机变量分为离散型和连续型两种。离散型随机变量所取的数值是可数的分立值。以 $X$ 表示随机变量，$x_{1}$，$\cdots$，$x_{i}$，$\cdots$，$x_{n}$ 表示离散型随机变量的可能取值，$P_{1}$，$\cdots$，$P_{i}$，$P_{n}$ 表示取相应值的概率：

$$
\begin{pmatrix}
x_{1}, \cdots, x_{i}, \cdots, x_{n} \\
P_{1}, \cdots, P_{i}, \cdots, P_{n}
\end{pmatrix} \tag{B.6}
$$

我们称 $\{P_{i}\}$ 为随机变量 $X$ 的概率分布。显然，$\{P_{i}\}$ 应满足条件

$$
P_{i}\geqslant 0,\ i=1,2,\cdots \tag{B.7}
$$

$$
\sum_i P_i = 1
$$

连续型随机变量可取某一区间内的一切数值。以 $X$ 表示连续型随机变量，假设它的取值 $x$ 在 $a$ 与 $b$ 之间。随机变量 $X$ 取值在 $x \sim x+\mathrm{d}x$ 内的概率 $\mathrm{d}P(x)$ 表示为

$$
\mathrm{d}P(x)=\rho(x)\,\mathrm{d}x \tag{B.8}
$$

$\rho(x)$ 称为概率密度，满足以下条件：

$$
\rho(x)\geqslant 0,\quad \int_a^b \rho(x)\,\mathrm{d}x=1 \tag{B.9}
$$

### 5. 统计平均值和涨落

先考虑离散型的随机变量 $X$。它的可能取值为 $x_1,x_2,\cdots,x_n$。设在 $N$ 次实验或观测中，测得取上述各值的次数相应为 $N_1,N_2,\cdots,N_n$，则 $X$ 的算术平均值为 $\sum_i x_iN_i/N$。当观测次数趋于无穷时，$X$ 的算术平均值趋于一定的极限，称作 $X$ 的统计平均值：

$$
\overline{X}=\lim_{N\to\infty}\frac{\sum_i x_iN_i}{N}=\sum_i x_iP_i \tag{B.10}
$$

对于连续型的随机变量，统计平均值为

$$
\overline{X}=\int x\rho(x)\,\mathrm{d}x \tag{B.11}
$$

积分遍及 $x$ 的取值范围。

参照式(B.10)和式(B.11)，可以写出随机变量 $X$ 的任意函数 $f(X)$ 的统计平均值公式。

统计平均值反映随机变量的平均大小，是一个很重要的量。各次观测结果一般来说当然并不一定等于统计平均值。我们引入一个量来描述 $X$ 在其统计平均值 $\overline{X}$ 上下涨落的平均幅度。因为

$$
\begin{aligned}
\overline{\Delta X}&=\overline{(x_i-\overline{X})}=\sum_i (x_i-\overline{X})P_i\\
&=\sum_i x_iP_i-\overline{X}\sum_i P_i=0
\end{aligned}
$$

显然不能用 $\overline{\Delta X}$ 来描述 $X$ 的涨落。$\overline{(x_i-\overline{X})^2}$ 是恒正的，可用它来描述 $X$ 涨落的平均幅度，称为 $X$ 的涨落或均方偏差（方差）：

$$
\begin{aligned}
\overline{(\Delta x)^2}&=\overline{(x_i-\overline{X})^2}=\sum_i (x_i^2-2\overline{X}x_i+\overline{X}^2)P_i\\
&=\sum_i x_i^2P_i-2\overline{X}\sum_i x_iP_i+\overline{X}^2\sum_i P_i\\
&=\overline{X^2}-(\overline{X})^2
\end{aligned} \tag{B.12}
$$

### 6. 多个随机变量的联合概率分布和相关矩

上面讨论了单个随机变量的概率分布、统计平均值和涨落。现在讨论多个随机变量的情形。为简单起见，只讨论两个随机变量的情形。

设有随机变量 $X$ 和 $Y$。以 $\mathrm{d}P(x,y)$ 表示 $X$ 取值在 $x \sim x+\mathrm{d}x$，$Y$ 取值在 $y \sim y+\mathrm{d}y$ 之间的概率：

$$
\mathrm{d}P(x,y)=\rho(x,y)\,\mathrm{d}x\,\mathrm{d}y \tag{B.13}
$$

$\rho(x,y)$ 称为联合概率密度，满足以下条件：

$$
\rho(x,y)\ge 0,\quad \iint \rho(x,y)\,dx\,dy=1 \tag{B.14}
$$

积分遍及 $X$、$Y$ 的取值范围。

如果不问 $Y$ 的取值为何，$X$ 取值在 $x\sim x+dx$ 之间的概率为

$$
\rho(x)\,dx = dx\int \rho(x,y)\,dy \tag{B.15}
$$

积分遍及 $Y$ 的取值范围。

如果随机变量 $X$ 和 $Y$ 是统计独立的，根据独立事件概率的乘法定理，有

$$
\rho(x,y)=\rho(x)\rho(y) \tag{B.16}
$$

由式(B.16)可以证明下面(B.17)和(B.18)两个常用公式。

$$
\overline{XY}=\int x\rho(x)\,dx\int y\rho(y)\,dy=\overline{X}\cdot\overline{Y} \tag{B.17}
$$

即，两个独立的随机变量的乘积的平均等于两个随机变量的平均的乘积。

随机变量 $X$ 和 $Y$ 之和的偏差为

$$
(X+Y)-\overline{(X+Y)}=(X-\overline{X})+(Y-\overline{Y})=\Delta X+\Delta Y
$$

均方偏差为

$$
\overline{(\Delta X+\Delta Y)^2}=\overline{(\Delta X)^2}+2\,\overline{\Delta X\cdot\Delta Y}+\overline{(\Delta Y)^2}
$$

如果 $X$ 和 $Y$ 是统计独立的，有

$$
\overline{\Delta X\cdot\Delta Y}=\overline{\Delta X}\cdot\overline{\Delta Y}=0
$$

因此

$$
\overline{(\Delta X+\Delta Y)^2}=\overline{(\Delta X)^2}+\overline{(\Delta Y)^2} \tag{B.18}
$$

即，两个独立的随机变量之和的均方偏差等于各自的均方偏差之和。

如果随机变量 $X$ 和 $Y$ 不是统计独立的，可以引入相关矩来描述其关联程度。相关矩的定义为

$$
\overline{(X-\overline{X})\cdot(Y-\overline{Y})}=\overline{XY}-\overline{X}\cdot\overline{Y} \tag{B.19}
$$

### 7. 二项分布

我们通过最简单的一维随机行走问题介绍二项分布。醉汉行走，忽前忽后，每步长 $l$，求在走了 $N$ 步之后，离出发点距离为 $x$ 的概率。

取出发点为坐标的原点。假设在 $N$ 步之中，有 $N_1$ 步向前、$N_2$ 步向后（$N_1+N_2=N$），则

$$
x=(N_1-N_2)\,l
$$

求距离原点为 $x$ 的概率就是求在 $N$ 步之中有 $N_1$ 步向前、$N_2$ 步向后的概率。

假设步与步间没有关联，向前走一步的概率为 $p$，向后走一步的概率为 $q=1-p$。根据独立事件概率的乘法定理，向前走了 $N_1$ 步、向后走了 $N_2$ 步的一种给定走法的概率为 $p^{N_1}q^{N_2}$。但给定 $N_1$ 和 $N_2$ 之后，可以有 $N!/(N_1!\,N_2!)$ 种不同的走法。这些不同的走法是互斥事件。因此，根据互斥事件概率的加法定理，$N_1$ 步向前、$N_2$ 步向后的概率为

$$
\frac{N!}{N_1!\,N_2!}\,p^{N_1}q^{N_2} \tag{B.20}
$$

式(B.20)称为二项分布。为以后书写方便起见，我们将式(B.20)改写为

$$
P_N(n)=\frac{N!}{n!\,(N-n)!}\,p^n q^{N-n} \tag{B.21}
$$

其中 $n=N_1$。

容易证明，二项分布满足归一化条件：

$$
\sum_{n=0}^{N}\frac{N!}{n!\,(N-n)!}\,p^n q^{N-n}=(p+q)^N=1
$$

$n$ 的平均值为

$$
\bar n=\sum_{n=0}^{N}\frac{N!}{n!\,(N-n)!}\,np^n q^{N-n}
$$

$$
=p\frac{\partial}{\partial p}\sum_{n=0}^{N}\frac{N!}{n!\,(N-n)!}\,p^n q^{N-n}
$$

$$
=p\frac{\partial}{\partial p}(p+q)^N=pN(p+q)^{N-1}=pN \tag{B.22}
$$

类似地

$$
\overline{n^2}=\sum_{n=0}^{N}\frac{N!}{n!\,(N-n)!}\,n^2p^n q^{N-n}
$$

$$
=p\frac{\partial}{\partial p}\,p\frac{\partial}{\partial p}\sum_{n=0}^{N}\frac{N!}{n!\,(N-n)!}\,p^n q^{N-n}
$$

$$
=p\frac{\partial}{\partial p}\,p\frac{\partial}{\partial p}(p+q)^N
$$

$$
=p\frac{\partial}{\partial p}\left[Np(p+q)^{N-1}\right]
$$

$$
=p\left[N(p+q)^{N-1}+N(N-1)p(p+q)^{N-2}\right]
$$

$$
=N^2p^2+Npq
$$

$$
=(\bar n)^2+Npq
$$

因此

$$
\overline{(\Delta n)^2}=\overline{(n-\bar n)^2}=\overline{n^2}-(\bar n)^2=Npq \tag{B.23}
$$

相对涨落为

$$
\frac{\overline{(\Delta n)^2}}{(\bar n)^2}=\frac{Npq}{N^2p^2}=\frac{q}{Np} \tag{B.24}
$$

### 8. 泊松分布

泊松(Poisson)分布是 $N\gg1$ 和 $p\ll1$（或 $q\ll1$）的情形下，二项分布的近似表达式。在 $p\ll1$ 的情形下，由于 $P_N(n)$ 中含有因子 $p^n$，当 $n$ 足够大时 $P_N(n)$ 将趋于零。仅当 $n\ll N$ 时，$P_N(n)$ 才具有可观的数值。

将式(B.21)改写为

$$
P_N(n)=\frac{1}{n!}\,N(N-1)\cdots(N-n+1)\,p^n q^{N-n}
$$

在 $N\gg1$ 和 $n\ll N$ 时，可作近似：

$$
N(N-1)\cdots(N-n+1)\approx N^n
$$

注意 $q=1-p$，在 $p\ll 1$ 时可作近似：

$$
\ln q^{N-n} = (N-n)\ln(1-p) \approx -Np
$$

即

$$
q^{N-n} \approx e^{-Np} = e^{-\bar{n}}
$$

其中最后一步用了式(B.22)即 $\bar{n}=Np$。这样式(B.21)就可近似为

$$
P_N(n) = \frac{(\bar{n})^n}{n!}e^{-\bar{n}} \tag{B.25}
$$

式(B.25)称为泊松分布。图B.1画出不同 $\bar{n}$ 下泊松分布的图形。

![图B.1](assets/B.1.png)

图 B.1

泊松分布的均方涨落为

$$
\overline{(\Delta n)^2} = Npq \approx Np = \bar{n} \tag{B.26}
$$

### 9. 高斯分布

高斯(Gauss)分布是 $N\gg 1$ 且 $p$ 和 $q$ 相差不大的情形下，二项分布的近似表达式。

在 $N$ 很大，且 $p$、$q$ 相差不大的情形下，二项分布将在某一相当大的 $\bar{n}$ 处有尖锐的极大值。对于明显偏离 $\bar{n}$ 的 $n$，概率分布 $P_N(n)$ 趋近于零。换句话说，仅在 $\bar{n}$ 附近概率分布 $P_N(n)$ 才有可观的数值。

在 $N$ 和 $\bar{n}$ 都很大的情形下，对于在 $\bar{n}$ 附近的 $n$，当 $n$ 的值由 $n$ 变到 $n+1$ 时，$P_N(n)$ 的改变是相对微小的，即

$$
|P_N(n+1)-P_N(n)| \ll P_N(n)
$$

因此可以将 $n$ 看作连续变量，且认为 $P_N(n)$ 或 $\ln P_N(n)$ 是 $n$ 的足够规则的函数，对它进行导数运算。

使 $P_N(n)$ 取极大的 $\bar{n}$ 值由条件 $\mathrm{d}P_N(n)/\mathrm{d}n=0$ 确定。由于 $\ln P_N(n)$ 随 $n$ 的变化较慢，且随 $P_N(n)$ 单调变化，可等价地由条件

$$
\frac{\mathrm{d}}{\mathrm{d}n}\ln P_N(n) = 0 \tag{B.27}
$$

确定 $\bar{n}$ 的值。

根据式（B.21），有

$$
\ln P_N(n)=\ln N!-\ln n!-\ln(N-n)!+n\ln p+(N-n)\ln q
$$

当 $n\gg1$ 时可作如下的近似：

$$
\frac{d\ln n!}{dn}\approx\frac{\ln(n+1)!-\ln n!}{1}=\ln\frac{(n+1)!}{n!}=\ln(n+1)\approx\ln n
$$

在这一近似下，式（B.27）为

$$
\frac{d}{dn}\ln P_N(n)=-\ln n+\ln(N-n)+\ln p-\ln q=0
$$

由上式解得

$$
\tilde{n}=Np \tag{B.28}
$$

与式（B.22）比较可知，$\tilde{n}=\bar{n}$。这就是说，在 $n=\bar{n}$ 处，$P_N(n)$ 具有极大值。

将 $\ln P_N(n)$ 在 $\bar{n}$ 附近作泰勒展开，只取头两项（注意展开的一级项为零），有

$$
\ln P_N(n)=\ln P_N(\bar{n})+\frac{1}{2}\frac{d^2}{dn^2}\ln P_N(n)\bigg|_{n=\bar{n}}(n-\bar{n})^2
$$

但

$$
\frac{d^2}{dn^2}\ln P_N(n)\bigg|_{n=\bar{n}}=-\frac{N}{\bar{n}(N-\bar{n})}=-\frac{1}{Npq}
$$

因此得

$$
\ln P_N(n)=\ln P_N(\bar{n})-\frac{1}{2Npq}(n-\bar{n})^2
$$

上式可表示为

$$
P(n)=\frac{1}{\sqrt{2\pi(\Delta n)^2}}\,e^{-\frac{(n-\bar{n})^2}{2(\Delta n)^2}} \tag{B.29}
$$

式中已将 $P_N(n)$ 写作 $P(n)$，并利用了式（B.23）即 $\overline{(\Delta n)^2}=Npq$。前面的系数是由规一化条件定出的。式（B.29）称为高斯分布。图 B.2 画出了高斯分布的图形。

![图B.2](assets/B.2.png)

图 B.2

## C 统计物理学常用的积分公式

### 1. 积分

$$
I=\int_{-\infty}^{\infty}e^{-x^2}dx
$$

的计算.

$I^2$ 可表示为

$$
I^2=\int_{-\infty}^{\infty}e^{-x^2}dx\int_{-\infty}^{\infty}e^{-y^2}dy=\int_{-\infty}^{+\infty}\int_{-\infty}^{+\infty}e^{-(x^2+y^2)}dxdy
$$

上式是 $xy$ 平面上的积分，可用平面极坐标将 $I^2$ 表示为

$$
I^2=\int_0^{2\pi}\int_0^{\infty}e^{-r^2}rdrd\theta=2\pi\int_0^{\infty}e^{-r^2}rdr=\pi
$$

因此得

$$
I=\int_{-\infty}^{\infty}e^{-x^2}dx=\sqrt{\pi}
$$

注意被积函数是偶函数，故有

$$
\int_0^{\infty}e^{-x^2}dx=\frac{\sqrt{\pi}}{2}\tag{C.1}
$$

### 2. 积分

$$
\Gamma(n)=\int_0^{\infty}e^{-x}x^{n-1}dx
$$

的计算.

分部积分给出

$$
\begin{aligned}\Gamma(n)&=-\left[e^{-x}x^{n-1}\right]_0^{\infty}+(n-1)\int_0^{\infty}e^{-x}x^{n-2}dx\\&=(n-1)\Gamma(n-1)\end{aligned}\tag{C.2}
$$

重复利用式(C.2)，并注意

$$
\Gamma(1)=\int_0^{\infty}e^{-x}dx=1
$$

$$
\Gamma\left(\frac{1}{2}\right)=\int_0^{\infty}e^{-x}x^{-\frac{1}{2}}dx=2\int_0^{\infty}e^{-y^2}dy=\sqrt{\pi}
$$

其中 $y^2=x$，最后一步用了式(C.1)。当 $n$ 为正整数时有

$$
\Gamma(n)=(n-1)(n-2)\cdots1\cdot\Gamma(1)=(n-1)!\tag{C.3}
$$

$$
\begin{aligned}\Gamma\left(n+\frac{1}{2}\right)&=\left(n-\frac{1}{2}\right)\left(n-\frac{3}{2}\right)\cdots\frac{1}{2}\Gamma\left(\frac{1}{2}\right)\\&=\left(n-\frac{1}{2}\right)\left(n-\frac{3}{2}\right)\cdots\frac{1}{2}\cdot\sqrt{\pi}\end{aligned}\tag{C.4}
$$

**3. 积分**

$$
I(n)=\int_0^\infty e^{-\alpha x^2}x^n\,\mathrm{d}x\qquad(\text{$n$ 是零或正整数})
$$

的计算。

作变数代换，$y=\alpha^{1/2}x$，有

$$
I(0)=\alpha^{-\frac12}\int_0^\infty e^{-y^2}\,\mathrm{d}y=\frac{\sqrt{\pi}}{2\alpha^{\frac12}}\tag{C.5}
$$

$$
I(1)=\alpha^{-1}\int_0^\infty e^{-y^2}y\,\mathrm{d}y=\frac{1}{2\alpha}\tag{C.6}
$$

其它的 $I(n)$ 可通过求 $I(0)$ 或 $I(1)$ 对 $\alpha$ 的导数而得到

$$
I(n)=-\frac{\partial}{\partial\alpha}\int_0^\infty e^{-\alpha x^2}x^{n-2}\,\mathrm{d}x=-\frac{\partial}{\partial\alpha}I(n-2)\tag{C.7}
$$

例如

$$
I(2)=\int_0^\infty e^{-\alpha x^2}x^2\,\mathrm{d}x=\frac{\sqrt{\pi}}{4\alpha^{\frac32}}\tag{C.8}
$$

$$
I(3)=\int_0^\infty e^{-\alpha x^2}x^3\,\mathrm{d}x=\frac{1}{2\alpha^2}\tag{C.9}
$$

$$
I(4)=\int_0^\infty e^{-\alpha x^2}x^4\,\mathrm{d}x=\frac{3\sqrt{\pi}}{8\alpha^{\frac52}}\tag{C.10}
$$

$$
I(5)=\int_0^\infty e^{-\alpha x^2}x^5\,\mathrm{d}x=\frac{1}{\alpha^3}\tag{C.11}
$$

**4. 积分**

$$
I(n)=\int_0^\infty\frac{x^{n-1}}{e^x-1}\,\mathrm{d}x\qquad\left(n=2,3,4,\frac32\text{及}\frac52\right)
$$

的计算。

因为

$$
\frac{x^{n-1}}{e^x-1}=\frac{x^{n-1}e^{-x}}{1-e^{-x}}=x^{n-1}e^{-x}\left(1+e^{-x}+e^{-2x}+\cdots\right)=\sum_{k=1}^\infty x^{n-1}e^{-kx}
$$

故

$$
I(n)=\int_0^\infty\frac{x^{n-1}}{e^x-1}\,\mathrm{d}x=\sum_{k=1}^\infty\int_0^\infty x^{n-1}e^{-kx}\,\mathrm{d}x=\sum_{k=1}^\infty\frac{1}{k^n}\int_0^\infty y^{n-1}e^{-y}\,\mathrm{d}y
$$

例如

$$
I(2)=\int_0^\infty\frac{x\,\mathrm{d}x}{e^x-1}=\sum_{k=1}^\infty\frac{1}{k^2}\int_0^\infty ye^{-y}\,\mathrm{d}y=\sum_{k=1}^\infty\frac{1}{k^2}=\frac{\pi^2}{6}\approx1.645\tag{C.12}
$$

$$
\begin{aligned}
I(3)&=\int_0^\infty\frac{x^2\,dx}{e^x-1}=\sum_{k=1}^\infty\frac{1}{k^3}\int_0^\infty y^2e^{-y}\,dy\\
&=2\sum_{k=1}^\infty\frac{1}{k^3}=2\times1.202
\end{aligned}
\tag{C.13}
$$

$$
\begin{aligned}
I(4)&=\int_0^\infty\frac{x^3\,dx}{e^x-1}=\sum_{k=1}^\infty\frac{1}{k^4}\int_0^\infty y^3e^{-y}\,dy\\
&=6\sum_{k=1}^\infty\frac{1}{k^4}=6\times\frac{\pi^4}{90}=6\times1.082
\end{aligned}
\tag{C.14}
$$

$$
\begin{aligned}
I\left(\frac{3}{2}\right)&=\int_0^\infty\frac{x^{1/2}\,dx}{e^x-1}=\sum_{k=1}^\infty\frac{1}{k^{3/2}}\int_0^\infty y^{1/2}e^{-y}\,dy\\
&=2\sum_{k=1}^\infty\frac{1}{k^{3/2}}\int_0^\infty t^2e^{-t^2}\,dt\\
&=\frac{\sqrt{\pi}}{2}\sum_{k=1}^\infty\frac{1}{k^{3/2}}=\frac{\sqrt{\pi}}{2}\times2.612
\end{aligned}
\tag{C.15}
$$

$$
\begin{aligned}
I\left(\frac{5}{2}\right)&=\int_0^\infty\frac{x^{3/2}\,dx}{e^x-1}=\sum_{k=1}^\infty\frac{1}{k^{5/2}}\int_0^\infty y^{3/2}e^{-y}\,dy\\
&=2\sum_{k=1}^\infty\frac{1}{k^{5/2}}\int_0^\infty t^4e^{-t^2}\,dt\\
&=\frac{3\sqrt{\pi}}{4}\sum_{k=1}^\infty\frac{1}{k^{5/2}}=\frac{3\sqrt{\pi}}{4}\times1.341
\end{aligned}
\tag{C.16}
$$

### 5. 积分

$$
I=\int_0^\infty\frac{x\,dx}{e^x+1}
$$

的计算.

$$
\begin{aligned}
\frac{x}{e^x+1}&=\frac{xe^{-x}}{1+e^{-x}}=xe^{-x}\left(1-e^{-x}+e^{-2x}-\cdots\right)\\
&=\sum_{k=1}^\infty(-1)^{k-1}xe^{-kx}
\end{aligned}
$$

故

$$
\begin{aligned}
I&=\int_0^\infty\frac{x\,dx}{e^x+1}=\sum_{k=1}^\infty(-1)^{k-1}\int_0^\infty xe^{-kx}\,dx\\
&=\sum_{k=1}^\infty(-1)^{k-1}\frac{1}{k^2}\int_0^\infty ye^{-y}\,dy\\
&=\sum_{k=1}^\infty(-1)^{k-1}\frac{1}{k^2}=\frac{\pi^2}{12}
\end{aligned}
\tag{C.17}
$$
