# 附录E 数学知识

## E.1 矢量运算

### 1. 矢量的加法

交换律

$$
\boldsymbol{A} + \boldsymbol{B} = \boldsymbol{B} + \boldsymbol{A} \tag{E-1-1}
$$

结合律

$$
(\boldsymbol{A} + \boldsymbol{B}) + \boldsymbol{C} = \boldsymbol{A} + (\boldsymbol{B} + \boldsymbol{C}) \tag{E-1-2}
$$

逆矢量

$$
\boldsymbol{A} + \boldsymbol{B} = \boldsymbol{A} - (-\boldsymbol{B}) \tag{E-1-3}
$$

#### 2. 矢量的点乘

交换律

$$
\boldsymbol{A} \cdot \boldsymbol{B} = \boldsymbol{B} \cdot \boldsymbol{A} = AB\cos(\widehat{\boldsymbol{A},\boldsymbol{B}}) = \frac{x_A x_B + y_A y_B + z_A z_B}{\sqrt{x_A^2 + y_A^2 + z_A^2}\,\sqrt{x_B^2 + y_B^2 + z_B^2}} \tag{E-1-4}
$$

分配律

$$
\boldsymbol{A} \cdot (\boldsymbol{B} + \boldsymbol{C}) = \boldsymbol{A} \cdot \boldsymbol{B} + \boldsymbol{A} \cdot \boldsymbol{C} \tag{E-1-5}
$$

结合律

$$
m(\boldsymbol{A} \cdot \boldsymbol{B}) = (m\boldsymbol{A}) \cdot \boldsymbol{B} = \boldsymbol{A} \cdot (m\boldsymbol{B}) = (\boldsymbol{A} \cdot \boldsymbol{B})m \tag{E-1-6}
$$

矢量的模

$$
\boldsymbol{A} \cdot \boldsymbol{A} = A^2
$$

#### 3. 矢量的叉乘

$$
\boldsymbol{A} \times \boldsymbol{B} = -(\boldsymbol{B} \times \boldsymbol{A}) = AB\sin(\widehat{\boldsymbol{A},\boldsymbol{B}}) \cdot \boldsymbol{C}^0 = \begin{vmatrix} \boldsymbol{i} & \boldsymbol{j} & \boldsymbol{k} \\ x_A & y_A & z_A \\ x_B & y_B & z_B \end{vmatrix} \tag{E-1-7}
$$

$$
\boldsymbol{A} \times \boldsymbol{A} = 0
$$

分配律

$$
\boldsymbol{A} \times (\boldsymbol{B} + \boldsymbol{C}) = \boldsymbol{A} \times \boldsymbol{B} + \boldsymbol{A} \times \boldsymbol{C} \tag{E-1-8}
$$

结合律

$$
m(\boldsymbol{A} \times \boldsymbol{B}) = (m\boldsymbol{A}) \times \boldsymbol{B} = \boldsymbol{A} \times (m\boldsymbol{B}) = (\boldsymbol{A} \times \boldsymbol{B})m \tag{E-1-9}
$$

矢量混合积

$$
\boldsymbol{A} \cdot (\boldsymbol{B} \times \boldsymbol{C}) = \boldsymbol{C} \cdot (\boldsymbol{A} \times \boldsymbol{B}) = \boldsymbol{B} \cdot (\boldsymbol{C} \times \boldsymbol{A}) \tag{E-1-10}
$$

矢量三重积(公式的含义是将矢量 $\boldsymbol{A} \times (\boldsymbol{B} \times \boldsymbol{C})$ 分解到 $\boldsymbol{B}$ 与 $\boldsymbol{C}$ 确定的平面内)

$$
\boldsymbol{A} \times (\boldsymbol{B} \times \boldsymbol{C}) = (\boldsymbol{A} \cdot \boldsymbol{C})\boldsymbol{B} - (\boldsymbol{A} \cdot \boldsymbol{B})\boldsymbol{C}
$$

$$
(\boldsymbol{A} \times \boldsymbol{B}) \times \boldsymbol{C} = (\boldsymbol{A} \cdot \boldsymbol{C})\boldsymbol{B} - (\boldsymbol{B} \cdot \boldsymbol{C})\boldsymbol{A} \tag{E-1-11}
$$

#### 4. 函数矢量的微分

$$
\frac{\mathrm{d}\boldsymbol{A}}{\mathrm{d}t} = \left[\frac{\mathrm{d}x_A}{\mathrm{d}t} \quad \frac{\mathrm{d}y_A}{\mathrm{d}t} \quad \frac{\mathrm{d}z_A}{\mathrm{d}t}\right]^{\mathrm{T}}
$$

函数矢量加法的微分

$$
\frac{\mathrm{d}(\boldsymbol{A} \pm \boldsymbol{B})}{\mathrm{d}t} = \frac{\mathrm{d}\boldsymbol{A}}{\mathrm{d}t} \pm \frac{\mathrm{d}\boldsymbol{B}}{\mathrm{d}t} \tag{E-1-12}
$$

函数矢量乘法的微分

$$
\frac{\mathrm{d}(\lambda \boldsymbol{A})}{\mathrm{d}t} = \frac{\mathrm{d}\lambda}{\mathrm{d}t}\boldsymbol{A} + \lambda \frac{\mathrm{d}\boldsymbol{A}}{\mathrm{d}t} \tag{E-1-13}
$$

$$
\frac{\mathrm{d}(\boldsymbol{A} \cdot \boldsymbol{B})}{\mathrm{d}t} = \frac{\mathrm{d}\boldsymbol{A}}{\mathrm{d}t} \cdot \boldsymbol{B} + \boldsymbol{A} \cdot \frac{\mathrm{d}\boldsymbol{B}}{\mathrm{d}t} \tag{E-1-14}
$$

$$
\frac{\mathrm{d}(\boldsymbol{A} \times \boldsymbol{B})}{\mathrm{d}t} = \frac{\mathrm{d}\boldsymbol{A}}{\mathrm{d}t} \times \boldsymbol{B} + \boldsymbol{A} \times \frac{\mathrm{d}\boldsymbol{B}}{\mathrm{d}t} \tag{E-1-15}
$$

若设函数 $\boldsymbol{f}(\boldsymbol{A}) = [f_x(\boldsymbol{A}) \quad f_y(\boldsymbol{A}) \quad f_z(\boldsymbol{A})]^{\mathrm{T}}$ 是矢量 $\boldsymbol{A} = [x_A \quad y_A \quad z_A]^{\mathrm{T}}$ 的函数矢量，则

$$
\frac{\mathrm{d}\boldsymbol{f}(\boldsymbol{A})}{\mathrm{d}\boldsymbol{A}} = \frac{\mathrm{d}\boldsymbol{f}(\boldsymbol{A})}{\mathrm{d}\boldsymbol{A}^{\mathrm{T}}} = \left[\frac{\mathrm{d}^{\mathrm{T}}\boldsymbol{f}(\boldsymbol{A})}{\mathrm{d}\boldsymbol{A}}\right]^{\mathrm{T}} = \begin{bmatrix} \dfrac{\partial f_x}{\partial x_A} & \dfrac{\partial f_x}{\partial y_A} & \dfrac{\partial f_x}{\partial z_A} \\[2mm] \dfrac{\partial f_y}{\partial x_A} & \dfrac{\partial f_y}{\partial y_A} & \dfrac{\partial f_y}{\partial z_A} \\[2mm] \dfrac{\partial f_z}{\partial x_A} & \dfrac{\partial f_z}{\partial y_A} & \dfrac{\partial f_z}{\partial z_A} \end{bmatrix} \tag{E-1-16}
$$

## E.2 球面三角公式

将球面上的三个点用三个大圆弧连接所围成的图形称为球面三角形。这三个点称为球面三角形的顶点；大圆弧称为球面三角形的边，长短用所张成的球心角表示；两条大圆弧所在平面之间的夹角称为球面三角形的角。如果每条边均小于半圆周，则称为简单球面三角形，如图 E-1 所示。

图 E-1 球面三角形

### 1. 正弦定理

表示球面三角形的两个边和它们对应的两个角之间的正弦关系。

$$
\frac{\sin a}{\sin A} = \frac{\sin b}{\sin B} = \frac{\sin c}{\sin C} \tag{E-2-1}
$$

#### 2. 边的余弦定理

表示某边的余弦和该边所对的角的余弦及其它两边之间的关系。

$$
\begin{cases}
\cos a = \cos b \cos c + \sin b \sin c \cos A \\
\cos b = \cos c \cos a + \sin c \sin a \cos B \\
\cos c = \cos a \cos b + \sin a \sin b \cos C
\end{cases} \tag{E-2-2}
$$

#### 3. 角的余弦定理

表示某角的余弦和该角所对的边的余弦及其它两角之间的关系。

$$
\begin{cases}
\cos A = -\cos B \cos C + \sin B \sin C \cos a \\
\cos B = -\cos C \cos A + \sin C \sin A \cos b \\
\cos C = -\cos A \cos B + \sin A \sin B \cos c
\end{cases} \tag{E-2-3}
$$

#### 4. 边的五元素公式

这是三个边和两个角共 5 个元素之间的关系，表示边的正弦与角的余弦乘积与其它元素的关系。

$$
\begin{cases}
\sin a \cos B = \cos b \sin c - \sin b \cos c \cos A \\
\sin a \cos C = \cos c \sin b - \sin c \cos b \cos A \\
\sin b \cos A = \cos a \sin c - \sin a \cos c \cos B \\
\sin b \cos C = \cos c \sin a - \sin c \cos a \cos B \\
\sin c \cos A = \cos a \sin b - \sin a \cos b \cos C \\
\sin c \cos B = \cos b \sin a - \sin b \cos a \cos C
\end{cases} \tag{E-2-4}
$$

#### 5. 角的五元素公式

这是三个角和两个边共 5 个元素之间的关系，表示角的正弦与边的余弦乘积与其它元素的关系。

$$
\begin{cases}
\sin A \cos b = \cos B \sin C + \sin B \cos C \cos a \\
\sin A \cos c = \cos C \sin B + \sin C \cos B \cos a \\
\sin B \cos a = \cos A \sin C + \sin A \cos C \cos b \\
\sin B \cos c = \cos C \sin A + \sin C \cos A \cos b \\
\sin C \cos a = \cos A \sin B + \sin A \cos B \cos c \\
\sin C \cos b = \cos B \sin A + \sin B \cos A \cos c
\end{cases} \tag{E-2-5}
$$

#### 6. 轨道力学中常遇到的球面三角问题

(1) 已知两边 $b$、$c$ 及其夹角 $A$，求第三边 $a$ 及另一角 $B$。

求 $a$

$$
\cos a = \cos b \cos c + \sin b \sin c \cos A
$$

求 $B$

$$
\begin{cases}
\sin a \sin B = \sin A \sin b \\
\sin a \cos B = \cos b \sin c - \sin b \cos c \cos A
\end{cases}
$$

(2) 已知三边 $a$，$b$，$c$，求角 $A$。

$$
\cos A = \frac{\cos a - \cos b \cos c}{\sin b \sin c}
$$

(3) 在直角球面三角形中($C = 90^\circ$)，已知斜边 $c$ 及另一角 $A$，求另两边 $a$、$b$。

$$
\sin a = \sin c \sin A
$$

$$
\begin{cases}
\cos a \cos b = \cos c \\
\cos a \sin b = \sin c \cos A
\end{cases}
$$

## E.3 连分数与超几何函数 F(3,1;5/2;z) 的计算

### 1. 连分数的计算

对如下形式的连分数

$$
\cfrac{a_0}{b_0 - \cfrac{a_1}{b_1 - \cfrac{a_2}{b_2 - \ddots}}} \tag{E-3-1}
$$

计算其值的方法为：

(1) 令 $\delta_0 = 1$，$u_0 = \Sigma_0 = \dfrac{a_0}{b_0}$；

(2) 计算

$$
\delta_n = \frac{1}{1 - \dfrac{a_n}{b_{n-1}b_n}\delta_{n-1}} \tag{E-3-2}
$$

$$
u_n = u_{n-1}(\delta_n - 1) \tag{E-3-3}
$$

$$
\Sigma_n = \Sigma_{n-1} + u_n \tag{E-3-4}
$$

(3) 重复步骤(2)，直至

$$
|u_n| < \varepsilon \tag{E-3-5}
$$

#### 2. 超几何函数 F(3,1;5/2;z) 的计算

超几何函数 $F\left(3,1;\dfrac{5}{2};z\right)$ 可以展开为连分数的形式

$$
F\left(3,1;\frac{5}{2};z\right) = \cfrac{1}{1 - \cfrac{\gamma_1 z}{1 - \cfrac{\gamma_2 z}{1 - \cfrac{\gamma_3 z}{1 - \ddots}}}} \tag{E-3-6}
$$

其中

$$
\gamma_n =
\begin{cases}
\dfrac{(n+2)(n+5)}{(2n+1)(2n+3)}, & n\ \text{为奇数} \\[3mm]
\dfrac{n(n-3)}{(2n+1)(2n+3)}, & n\ \text{为偶数}
\end{cases} \tag{E-3-7}
$$
