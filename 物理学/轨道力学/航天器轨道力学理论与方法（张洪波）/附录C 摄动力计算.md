# 附录C 摄动力计算

## C.1 地球非球形引力加速度的计算

根据第7章中的式(7-4-10)，地球非球形部分的引力位为

$$
V = \frac{\mu_e}{r}\left[\sum_{n=2}^{\infty}\left(\frac{a_e}{r}\right)^n C_{n,0}P_n(\sin\varphi) + \sum_{n=2}^{\infty}\sum_{m=1}^{n}\left(\frac{a_e}{r}\right)^n P_{n,m}(\sin\varphi)\left(C_{n,m}\cos m\lambda + S_{n,m}\sin m\lambda\right)\right]
\tag{C-1-1}
$$

在式(C-1-1)中，随着阶数 $n$ 的增大，$C_{n,0}$、$C_{n,m}$、$S_{n,m}$ 将迅速减小，但 $P_n(\sin\varphi)$ 和 $P_{n,m}(\sin\varphi)$ 的值会迅速增大。对不同的 $n$ 和 $m$，$P_{n,m}(\sin\varphi)$ 的值相差很大，球谐系数的值也相差很大，这给数值计算带来了不便。为此，将式(C-1-1)中的勒让德函数和球谐系数进行归一化处理。

勒让德函数的归一化公式为

$$
\bar{P}_{n,m}(\sin\varphi) = P_{n,m}(\sin\varphi)/N_{n,m}
\tag{C-1-2}
$$

其中

$$
N_{n,m} = \sqrt{\frac{(n+m)!}{(1+\delta)(2n+1)(n-m)!}}
\tag{C-1-3}
$$

$\delta$ 的取值为

$$
\delta = \begin{cases}
0, & m = 0 \\
1, & m \neq 0
\end{cases}
\tag{C-1-4}
$$

在此定义下，归一化的地球引力位函数可写成

$$
V = \frac{\mu_e}{r}\left[\sum_{n=2}^{\infty}\left(\frac{a_e}{r}\right)^n \bar{C}_{n,0}\bar{P}_n(\sin\varphi) + \sum_{n=2}^{\infty}\sum_{m=1}^{n}\left(\frac{a_e}{r}\right)^n \bar{P}_{n,m}(\sin\varphi)\left(\bar{C}_{n,m}\cos m\lambda + \bar{S}_{n,m}\sin m\lambda\right)\right]
\tag{C-1-5}
$$

其中

$$
\bar{C}_{n,m} = C_{n,m}N_{n,m}, \qquad \bar{S}_{n,m} = S_{n,m}N_{n,m}
\tag{C-1-6}
$$

已知某点在地心地球固联坐标系中的直角坐标 $\boldsymbol{r} = [x,y,z]^{\mathrm{T}}$ 后，式(C-1-5)中的相关函数计算如下：

$$
\sin\varphi = \frac{z}{r}, \quad \cos\varphi = \frac{\sqrt{x^2+y^2}}{r}, \quad \sin\lambda = \frac{y}{\sqrt{x^2+y^2}}, \quad \cos\lambda = \frac{x}{\sqrt{x^2+y^2}}
$$

$\sin m\lambda$ 和 $\cos m\lambda$ 的递推公式为

$$
\begin{cases}
\sin m\lambda = 2\cos\lambda\sin(m-1)\lambda - \sin(m-2)\lambda \\
\cos m\lambda = 2\cos\lambda\cos(m-1)\lambda - \cos(m-2)\lambda
\end{cases}
\quad (m \geqslant 2)
\tag{C-1-7}
$$

$\bar{P}_n(\sin\varphi)$ 的递推公式为

$$
\begin{cases}
\bar{P}_0(\sin\varphi) = 1,\ \bar{P}_1(\sin\varphi) = \sqrt{3}\sin\varphi \\
\bar{P}_n(\sin\varphi) = \dfrac{\sqrt{4n^2-1}}{n}\sin\varphi\,\bar{P}_{n-1}(\sin\varphi) - \dfrac{n-1}{n}\sqrt{\dfrac{2n+1}{2n-3}}\,\bar{P}_{n-2}(\sin\varphi)
\end{cases}
\quad (n \geqslant 2)
\tag{C-1-8}
$$

$\bar{P}_{n,m}(\sin\varphi)$ 的递推公式为

$$
\begin{cases}
\bar{P}_{1,1}(\sin\varphi) = \sqrt{3}\cos\varphi \\[4pt]
\bar{P}_{n,n}(\sin\varphi) = \sqrt{\dfrac{2n+1}{2n}}\cos\varphi\,\bar{P}_{n-1,n-1}(\sin\varphi) & (n \geqslant 2) \\[4pt]
\bar{P}_{n+1,n}(\sin\varphi) = \sqrt{2n+3}\sin\varphi\,\bar{P}_{n,n}(\sin\varphi) & (n \geqslant 1) \\[4pt]
\bar{P}_{n,m}(\sin\varphi) = \sqrt{\dfrac{4n^2-1}{n^2-m^2}}\sin\varphi\,\bar{P}_{n-1,m}(\sin\varphi) - \sqrt{\dfrac{(2n+1)\left[(n-1)^2-m^2\right]}{(2n-3)(n^2-m^2)}}\,\bar{P}_{n-2,m}(\sin\varphi) \\
\qquad\qquad\qquad (n \geqslant 2,\ n-1 \geqslant m \geqslant 1)
\end{cases}
\tag{C-1-9}
$$

勒让德函数的递推流程如图 C-1 所示。

![图C-1](assets/C-1.png)

图 C-1 勒让德函数的递推计算流程

地球非球形引力加速度等于引力位的梯度

$$
\begin{aligned}
\boldsymbol{F}_U = \nabla V &= \frac{\partial V}{\partial \boldsymbol{r}(r,\varphi,\lambda)}\frac{\partial \boldsymbol{r}(r,\varphi,\lambda)}{\partial \boldsymbol{r}^{\mathrm{T}}(x,y,z)} \\
&= \frac{\partial V}{\partial r}\frac{\partial r}{\partial \boldsymbol{r}^{\mathrm{T}}(x,y,z)} + \frac{\partial V}{\partial \varphi}\frac{\partial \varphi}{\partial \boldsymbol{r}^{\mathrm{T}}(x,y,z)} + \frac{\partial V}{\partial \lambda}\frac{\partial \lambda}{\partial \boldsymbol{r}^{\mathrm{T}}(x,y,z)}
\end{aligned}
\tag{C-1-10}
$$

式中：

$$
\begin{cases}
\dfrac{\partial r}{\partial \boldsymbol{r}^{\mathrm{T}}(x,y,z)} = \left[\dfrac{x}{r},\ \dfrac{y}{r},\ \dfrac{z}{r}\right]^{\mathrm{T}} \\[10pt]
\dfrac{\partial \varphi}{\partial \boldsymbol{r}^{\mathrm{T}}(x,y,z)} = \left[-\dfrac{\sin\varphi\cos\lambda}{r},\ -\dfrac{\sin\varphi\sin\lambda}{r},\ \dfrac{\cos\varphi}{r}\right]^{\mathrm{T}} \\[10pt]
\dfrac{\partial \lambda}{\partial \boldsymbol{r}^{\mathrm{T}}(x,y,z)} = \left[-\dfrac{y}{x^2+y^2},\ \dfrac{x}{x^2+y^2},\ 0\right]^{\mathrm{T}}
\end{cases}
\tag{C-1-11}
$$

$$
\begin{cases}
\dfrac{\partial V}{\partial r} = -\dfrac{\mu_e}{r^2}\left[\sum\limits_{n=2}^{\infty}(n+1)\left(\dfrac{a_e}{r}\right)^n \bar{C}_{n,0}\bar{P}_n(\sin\varphi) + \sum\limits_{n=2}^{\infty}\sum\limits_{m=1}^{n}(n+1)\bar{P}_{n,m}T_{n,m}\right] \\[10pt]
\dfrac{\partial V}{\partial \varphi} = \dfrac{\mu_e}{r}\left[\sum\limits_{n=2}^{\infty}\left(\dfrac{a_e}{r}\right)^n \bar{C}_{n,0}\dfrac{\partial \bar{P}_n(\sin\varphi)}{\partial \varphi} + \sum\limits_{n=2}^{\infty}\sum\limits_{m=1}^{n}\dfrac{\partial \bar{P}_{n,m}(\sin\varphi)}{\partial \varphi}T_{n,m}\right] \\[10pt]
\dfrac{\partial V}{\partial \lambda} = \dfrac{\mu_e}{r}\left[\sum\limits_{n=2}^{\infty}\sum\limits_{m=1}^{n}\bar{P}_{n,m}(\sin\varphi)\dfrac{\partial T_{n,m}}{\partial \lambda}\right]
\end{cases}
\tag{C-1-12}
$$

$$
\begin{cases}
T_{n,m} = \left(\dfrac{a_e}{r}\right)^n\left(\bar{C}_{n,m}\cos m\lambda + \bar{S}_{n,m}\sin m\lambda\right) \\[8pt]
\dfrac{\partial T_{n,m}}{\partial \lambda} = m\left(\dfrac{a_e}{r}\right)^n\left(\bar{S}_{n,m}\cos m\lambda - \bar{C}_{n,m}\sin m\lambda\right)
\end{cases}
\tag{C-1-13}
$$

$\bar{P}_n(\sin\varphi)$ 微分的递推公式为

$$
\begin{cases}
\dfrac{\partial \bar{P}_0(\sin\varphi)}{\partial \varphi} = 0,\quad \dfrac{\partial \bar{P}_1(\sin\varphi)}{\partial \varphi} = \sqrt{3}\cos\varphi \\[10pt]
\dfrac{\partial \bar{P}_n(\sin\varphi)}{\partial \varphi} = \dfrac{\sqrt{4n^2-1}}{n}\sin\varphi\,\dfrac{\partial \bar{P}_{n-1}(\sin\varphi)}{\partial \varphi} + \\
\qquad \dfrac{\sqrt{4n^2-1}}{n}\cos\varphi\,\bar{P}_{n-1}(\sin\varphi) - \dfrac{n-1}{n}\sqrt{\dfrac{2n+1}{2n-3}}\,\dfrac{\partial \bar{P}_{n-2}(\sin\varphi)}{\partial \varphi}
\quad (n \geqslant 2)
\end{cases}
\tag{C-1-14}
$$

$\bar{P}_{n,m}(\sin\varphi)$ 微分的递推公式为

$$
\begin{cases}
\dfrac{\partial \bar{P}_{1,1}(\sin\varphi)}{\partial \varphi} = -\sqrt{3}\sin\varphi \\[10pt]
\dfrac{\partial \bar{P}_{n,n}(\sin\varphi)}{\partial \varphi} = \sqrt{\dfrac{2n+1}{2n}}\left[\cos\varphi\,\dfrac{\partial \bar{P}_{n-1,n-1}(\sin\varphi)}{\partial \varphi} - \sin\varphi\,\bar{P}_{n-1,n-1}(\sin\varphi)\right] \quad (n \geqslant 2) \\[10pt]
\dfrac{\partial \bar{P}_{n+1,n}(\sin\varphi)}{\partial \varphi} = \sqrt{2n+3}\left[\cos\varphi\,\bar{P}_{n,n}(\sin\varphi) + \sin\varphi\,\dfrac{\partial \bar{P}_{n,n}(\sin\varphi)}{\partial \varphi}\right] \quad (n \geqslant 1) \\[10pt]
\dfrac{\partial \bar{P}_{n,m}(\sin\varphi)}{\partial \varphi} = \sqrt{\dfrac{4n^2-1}{n^2-m^2}}\left[\cos\varphi\,\bar{P}_{n-1,m}(\sin\varphi) + \sin\varphi\,\dfrac{\partial \bar{P}_{n-1,m}(\sin\varphi)}{\partial \varphi}\right] \\
\qquad - \sqrt{\dfrac{(2n+1)\left[(n-1)^2-m^2\right]}{(2n-3)(n^2-m^2)}}\,\dfrac{\partial \bar{P}_{n-2,m}(\sin\varphi)}{\partial \varphi} \qquad (n \geqslant 2,\ n-1 \geqslant m \geqslant 1)
\end{cases}
\tag{C-1-15}
$$

## C.2 EGM2008 地球引力场系数

$\mu_e = 3.986004415\mathrm{e}{+14}\ \mathrm{m^3\cdot s^{-2}} \qquad a_e = 6.378136300\mathrm{e}{+06}\ \mathrm{m}$

| $n$ | $m$ | $\bar{C}_{n,m}$ | $\bar{S}_{n,m}$ |
|---:|---:|---:|---:|
| 2 | 0 | -4.8416931737e-04 | 0.0000000000e+00 |
| 2 | 1 | -2.0661550907e-10 | 1.3844138914e-09 |
| 2 | 2 | 2.4393835733e-06 | -1.4002737039e-06 |
| 3 | 0 | 9.5716120709e-07 | 0.0000000000e+00 |
| 3 | 1 | 2.0304620105e-06 | 2.4820041586e-07 |
| 3 | 2 | 9.0478789481e-07 | -6.1900547518e-07 |
| 3 | 3 | 7.2132175712e-07 | 1.4143492619e-06 |
| 4 | 0 | 5.3996586664e-07 | 0.0000000000e+00 |
| 4 | 1 | -5.3615738939e-07 | -4.7356734652e-07 |
| 4 | 2 | 3.5050162396e-07 | 6.6248002628e-07 |
| 4 | 3 | 9.9085676667e-07 | -2.0095672357e-07 |
| 4 | 4 | -1.8851963302e-07 | 3.0880388215e-07 |
| 5 | 0 | 6.8670291374e-08 | 0.0000000000e+00 |
| 5 | 1 | -6.2921192304e-08 | -9.4369807340e-08 |
| 5 | 2 | 6.5207804318e-07 | -3.2335319254e-07 |
| 5 | 3 | -4.5184715233e-07 | -2.1495540831e-07 |
| 5 | 4 | -2.9532876118e-07 | 4.9807055010e-08 |
| 5 | 5 | 1.7481179550e-07 | -6.6937993518e-07 |
| 6 | 0 | -1.4995392798e-07 | 0.0000000000e+00 |
| 6 | 1 | -7.5921008189e-08 | 2.6512259321e-08 |
| 6 | 2 | 4.8648892460e-08 | -3.7378932452e-07 |
| 6 | 3 | 5.7245161118e-08 | 8.9520113001e-09 |
| 6 | 4 | -8.6023793719e-08 | -4.7142557343e-07 |
| 6 | 5 | -2.6716642370e-07 | -5.3649315150e-07 |
| 6 | 6 | 9.4706874976e-09 | -2.3738235335e-07 |
| 7 | 0 | 9.0512084452e-08 | 0.0000000000e+00 |
| 7 | 1 | 2.8088755578e-07 | 9.5125936287e-08 |
| 7 | 2 | 3.3040799370e-07 | 9.2996929062e-08 |
| 7 | 3 | 2.5045840923e-07 | -2.1711828773e-07 |
| 7 | 4 | -2.7499393559e-07 | -1.2405840351e-07 |
| 7 | 5 | 1.6477325593e-09 | 1.7928178275e-08 |
| 7 | 6 | -3.5879842346e-07 | 1.5179825744e-07 |
| 7 | 7 | 1.5074647287e-09 | 2.4106876729e-08 |
| 8 | 0 | 4.9475600301e-08 | 0.0000000000e+00 |
| 8 | 1 | 2.3160799125e-08 | 5.8897454093e-08 |
| 8 | 2 | 8.0014360474e-08 | 6.5280504367e-08 |
| 8 | 3 | -1.9374538172e-08 | -8.5963933913e-08 |
| 8 | 4 | -2.4436048001e-07 | 6.9807250847e-08 |
| 8 | 5 | -2.5701147727e-08 | 8.9203489175e-08 |
| 8 | 6 | -6.5964868003e-08 | 3.0894673078e-07 |
| 8 | 7 | 6.7256975177e-08 | 7.4868606374e-08 |
| 8 | 8 | -1.2402277192e-07 | 1.2055188939e-07 |
| 9 | 0 | 2.8018075322e-08 | 0.0000000000e+00 |
| 9 | 1 | 1.4215137724e-07 | 2.1400466508e-08 |
| 9 | 2 | 2.1414438120e-08 | -3.1698419535e-08 |
| 9 | 3 | -1.6061235688e-07 | -7.4265878681e-08 |
| 9 | 4 | -9.3652955659e-09 | 1.9902674071e-08 |
| 9 | 5 | -1.6313405061e-08 | -5.4039484043e-08 |
| 9 | 6 | 6.2787949116e-08 | 2.2296237743e-07 |
| 9 | 7 | -1.1798392439e-07 | -9.6922212684e-08 |
| 9 | 8 | 1.8813618899e-07 | -3.0053897481e-09 |
| 9 | 9 | -4.7556843336e-08 | 9.6880421439e-08 |
| 10 | 0 | 5.3330438173e-08 | 0.0000000000e+00 |
| 10 | 1 | 8.3762311262e-08 | -1.3109233226e-07 |
| 10 | 2 | -9.3989476609e-08 | -5.1274677254e-08 |
| 10 | 3 | -7.0070999732e-09 | -1.5413992940e-07 |
| 10 | 4 | -8.4471538807e-08 | -7.9025552798e-08 |
| 10 | 5 | -4.9289404996e-08 | -5.0613728206e-08 |
| 10 | 6 | -3.7584902202e-08 | -7.9768861639e-08 |
| 10 | 7 | 8.2620928652e-09 | -3.0490370391e-09 |
| 10 | 8 | 4.0598162458e-08 | -9.1713862248e-08 |
| 10 | 9 | 1.2537663160e-07 | -3.7943658484e-08 |
| 10 | 10 | 1.0043599194e-07 | -2.3859620421e-08 |
| 11 | 0 | -5.0768378709e-08 | 0.0000000000e+00 |
| 11 | 1 | 1.5612767864e-08 | -2.7123537412e-08 |
| 11 | 2 | 2.0113525015e-08 | -9.9000395491e-08 |

（续）

| $n$ | $m$ | $\bar{C}_{n,m}$ | $\bar{S}_{n,m}$ |
|---:|---:|---:|---:|
| 11 | 3 | -3.0577353161e-08 | -1.4883534505e-07 |
| 11 | 4 | -3.7949901509e-08 | -6.3766989749e-08 |
| 11 | 5 | 3.7419240705e-08 | 4.9590816027e-08 |
| 11 | 6 | -1.5642912869e-09 | 3.4273509988e-08 |
| 11 | 7 | 4.6546166145e-09 | -8.9825219492e-08 |
| 11 | 8 | -6.3017404986e-09 | 2.4544655112e-08 |
| 11 | 9 | -3.1072799369e-08 | 4.2068258541e-08 |
| 11 | 10 | -5.2244492209e-08 | -1.8421638316e-08 |
| 11 | 11 | 4.6234057148e-08 | -6.9671125152e-08 |
| 12 | 0 | 3.6436192261e-08 | 0.0000000000e+00 |
| 12 | 1 | -5.3585627045e-08 | -4.3165603723e-08 |
| 12 | 2 | 1.4266593683e-08 | 3.1093716290e-08 |
| 12 | 3 | 3.9621127141e-08 | 2.5062262896e-08 |
| 12 | 4 | -6.7728461810e-08 | 3.8382346958e-09 |
| 12 | 5 | 3.0877541091e-08 | 7.5906641679e-09 |
| 12 | 6 | 3.1342110099e-09 | 3.8980186815e-08 |
| 12 | 7 | -1.9051795748e-08 | 3.5726862067e-08 |
| 12 | 8 | -2.5886687122e-08 | 1.6936253860e-08 |
| 12 | 9 | 4.1914766417e-08 | 2.4962563601e-08 |
| 12 | 10 | -6.1995507988e-09 | 3.0939817158e-08 |
| 12 | 11 | 1.1364495209e-08 | -6.3855111914e-09 |
| 12 | 12 | -2.4237723565e-09 | -1.1099369869e-08 |

## C.3 Jacchia-Roberts 大气模型计算公式

Jacchia-Roberts 大气模型适用于 90km 高度以上的地球大气，计算过程如下：

### 1. 计算大气温度

无地磁活动时，夜间大气顶层的最低温度为

$$
T_c = 379^{\circ} + 3^{\circ}.24\bar{F}_{10.7} + 1^{\circ}.3\left(F_{10.7} - \bar{F}_{10.7}\right)
\tag{C-3-1}
$$

式中：$F_{10.7}$ 和 $\bar{F}_{10.7}$ 分别为太阳 10.7cm 辐射流量的日平均值和 81 天平均值。由于大气顶层温度的变化相对于太阳辐射的变化有 1d 的延迟，所以式中的 $F_{10.7}$ 和 $\bar{F}_{10.7}$ 均应取 $t$ 时刻之前 1d 的数值。

考虑温度的周日变化，修正大气顶层温度

$$
T_E = T_c\left\{1 + 0.3\left[\sin^2 2\theta + \left(\cos^2 2\eta - \sin^2 2\theta\right)\cos^{3.0}\frac{\tau}{2}\right]\right\}
\tag{C-3-2}
$$

其中

$$
\eta = \frac{1}{2}\left|B - \delta_{\odot}\right|, \quad \theta = \frac{1}{2}\left|B + \delta_{\odot}\right|
\tag{C-3-3}
$$

$$
\tau = H_{\odot} - 37^{\circ}.0 + 6^{\circ}.0\sin\left(H_{\odot} + 43^{\circ}.0\right)
\tag{C-3-4}
$$

式中：$B$ 为航天器的地理纬度；$\delta_{\odot}$ 为太阳的赤纬；$H_{\odot}$ 为太阳的时角。

若设地心坐标系中航天器位置与太阳方向的单位矢量分别为 $\boldsymbol{r} = [x\ \ y\ \ z]^{\mathrm{T}}$，$\boldsymbol{r}_{\odot} = [x_{\odot}\ \ y_{\odot}\ \ z_{\odot}]^{\mathrm{T}}$，则

$$
H_{\odot} = \frac{\left(x_{\odot}y - y_{\odot}x\right)}{\left|x_{\odot}y - y_{\odot}x\right|}\cdot\arccos\left[\frac{x_{\odot}x + y_{\odot}y}{\sqrt{\left(x_{\odot}^2 + y_{\odot}^2\right)\left(x^2 + y^2\right)}}\right]
\tag{C-3-5}
$$

考虑地磁热效应影响后，大气顶层温度为

$$
T_{\infty} = T_E + \Delta T_{\infty}
\tag{C-3-6}
$$

其中

$$
\Delta T_{\infty} = \begin{cases}
28^{\circ}.0K_p + 0^{\circ}.03\exp(K_p) & (h \geqslant 200\mathrm{km}) \\
14^{\circ}.0K_p + 0^{\circ}.02\exp(K_p) & (h < 200\mathrm{km})
\end{cases}
\tag{C-3-7}
$$

式中：$K_p$ 为地磁活动指数（见第 2 章）。由于大气顶层温度的变化相对于地磁活动有 6.7h 的延迟，所以式中 $K_p$ 应取 $t$ 时刻之前 6.7h 的数值。

计算拐点处（125km）的大气温度为

$$
T_x = 371^{\circ}.6678 + 0^{\circ}.0518806T_{\infty} - 294^{\circ}.3505\exp\left(-0.00216222T_{\infty}\right)
\tag{C-3-8}
$$

#### 2. 125km 以下大气标准密度的计算公式

首先计算当前高度 $h$ 处的大气温度 $T(h)$

$$
T(h) = T_x + \frac{T_x - T_{90}}{35^4}\sum_{n=0}^{4}C_n h^n
\tag{C-3-9}
$$

$T_{90} = 183.0\mathrm{K}$，是 90km 高度处的大气温度。各系数为

$C_0 = -89284375.0$，$C_1 = 3542400.0\ \mathrm{km^{-1}}$，$C_2 = -52687.5\ \mathrm{km^{-2}}$，$C_3 = 340.5\ \mathrm{km^{-3}}$，$C_4 = -0.8\ \mathrm{km^{-4}}$

对 $90\mathrm{km} \leqslant h \leqslant 100\mathrm{km}$ 的高度范围，Jacchia-Roberts 大气模型假定气体处于混合状态，将温度剖面(C-3-9)代入气压微分方程，积分可得大气标准密度的表达式

$$
\rho_s(h) = \left(\frac{\rho_{90}T_{90}}{M_{90}}\right)\frac{M(h)}{T(h)}F_1^k\exp\left(kF_2\right)
\tag{C-3-10}
$$

式中：$\rho_{90} = 3.46 \times 10^{-6}\mathrm{kg/m^3}$，$M_{90} = 28.82678$ 分别为下边界 90km 处的大气密度和平均分子质量；$M(h)$ 为高度 $h$ 处的平均分子质量

$$
M(h) = \sum_{n=0}^{6}A_n h^n
\tag{C-3-11}
$$

各系数分别为

$A_0 = -435093.363387$，$\qquad A_1 = 28275.5646391\ \mathrm{km^{-1}}$，$\qquad A_2 = -765.33466108\ \mathrm{km^{-2}}$

$A_3 = 11.043387545\ \mathrm{km^{-3}}$，$\qquad A_4 = -0.08958790995\ \mathrm{km^{-4}}$，$\qquad A_5 = 0.00038737586\ \mathrm{km^{-5}}$

$A_6 = -0.000000697444\ \mathrm{km^{-6}}$

式(C-3-10)中常数 $k$ 的计算公式为

$$
k = -\frac{35^4 g_0 R_a^2}{C_4 R\left(T_x - T_0\right)}
\tag{C-3-12}
$$

式中：$g_0 = 9.80665\mathrm{m/s^2}$ 为海平面的重力加速度；$R_a = 6356.766\mathrm{km}$，$R = 8.31432\mathrm{J/K}$ 为气体常数。

式(C-3-10)中，函数 $F_1$、$F_2$ 的表达式为

$$
\begin{cases}
F_1 = \left(\dfrac{h + R_a}{90 + R_a}\right)^{p_1}\left(\dfrac{h - r_1}{90 - r_1}\right)^{p_2}\left(\dfrac{h - r_2}{90 - r_2}\right)^{p_3}\left(\dfrac{h^2 - 2Xh + X^2 + Y^2}{90^2 - 180X + X^2 + Y^2}\right)^{p_4} \\[10pt]
F_2 = (h - 90)\left[A_6 + \dfrac{p_5}{\left(h + R_a\right)\left(90 + R_a\right)}\right] + \dfrac{p_6}{Y}\arctan\left[\dfrac{Y(h - 90)}{Y^2 + (h - X)(90 - X)}\right]
\end{cases}
\tag{C-3-13}
$$

$r_1$、$r_2$ 为四次多项式(C-3-14)的两个实根，$X$、$Y$ 为多项式复根的实部和虚部，四次多项式为

$$
\sum_{n=0}^{4}C_n^* h^n = 0
\tag{C-3-14}
$$

多项式的系数为

$$
C_0^* = \frac{35^4 T_x}{C_4\left(T_x - T_{90}\right)} + \frac{C_0}{C_4}, \quad C_n^* = \frac{C_n}{C_4}\ (1 \leqslant n \leqslant 4)
\tag{C-3-15}
$$

表达式(C-3-13)中，$p_i$ 为

$$
\begin{cases}
p_1 = B_5 - 2p_4 - p_3 - p_2 \\[6pt]
p_2 = \dfrac{S(r_1)}{U(r_1)},\quad p_3 = \dfrac{-S(r_2)}{U(r_2)},\quad p_5 = \dfrac{S(-R_a)}{V} \\[10pt]
p_4 = \dfrac{1}{X^*}\left\{B_0 - r_1r_2R_a^2\left[B_4 + B_5\left(2X + r_1 + r_2 - R_a\right)\right] + W(r_1)p_2 - r_1r_2B_5R_a\left(X^2 + Y^2\right) + W(r_2)p_3 + r_1r_2\left(R_a^2 - X^2 - Y^2\right)p_5\right\} \\[10pt]
p_6 = B_4 + B_5\left(2X + r_1 + r_2 - R_a\right) - p_5 - 2\left(X + R_a\right)p_4 - \left(r_2 + R_a\right)p_3 - \left(r_1 + R_a\right)p_2
\end{cases}
\tag{C-3-16}
$$

其中

$$
\begin{cases}
X^* = -2r_1r_2R_a\left(R_a^2 + 2XR_a + X^2 + Y^2\right) \\[6pt]
V = \left(r_1 + R_a\right)\left(r_2 + R_a\right)\left(R_a^2 + 2XR_a + X^2 + Y^2\right) \\[6pt]
U(r_i) = \left(r_i + R_a\right)^2\left(r_i^2 - 2Xr_i + X^2 + Y^2\right)\left(r_1 - r_2\right) \\[6pt]
W(r_i) = r_1r_2R_a\left(r_i + R_a\right)\left(R_a + \dfrac{X^2 + Y^2}{r_i}\right) \\[10pt]
S(r_i) = \sum\limits_{n=0}^{5}B_n r_i^n
\end{cases}
\tag{C-3-17}
$$

$B_n$ 的表达式为

$$
B_n = \alpha_n + \beta_n\frac{T_x}{T_x - T_{90}}
\tag{C-3-18}
$$

式(C-3-18)中，$\alpha_i$、$\beta_i$ 的值见表 C-1。

表 C-1 $B_n$ 的计算系数

| $i$ | $\alpha_i$ | $\beta_i$ |
|---:|---:|---:|
| 0 | 3144902516.672729 | -52864482.17910969 |
| 1 | -123774885.4832917 | -16632.50847336828 |
| 2 | 1816141.096520398 | -1.308252378125 |
| 3 | -11403.31079489267 | 0.0 |
| 4 | 24.36498612105595 | 0.0 |
| 5 | 0.008957502869707995 | 0.0 |

对 $100\mathrm{km} < h \leqslant 125\mathrm{km}$ 的高度范围，Jacchia-Roberts 大气模型假定气体处于扩散平衡状态，则将温度剖面式(C-3-9)代入扩散微分方程，积分可得大气标准密度的表达式

$$
\rho_s(h) = \sum_{i=1}^{5}\rho_i(h)
\tag{C-3-19}
$$

其中，$\rho_i(h)$ 表示 N、Ar、He、$\mathrm{O_2}$、O 五种气体成分的密度，H 的影响可以忽略，计算公式为

$$
\rho_i(h) = \rho_{100}\frac{M_i}{M_0}\mu_i\left[\frac{T_{100}}{T(h)}\right]^{1+\alpha_i}F_3^{M_ik}\exp\left(M_ikF_4\right)
\tag{C-3-20}
$$

$M_0 = 28.96\mathrm{g/mol}$，是海平面的平均分子量；$k$ 根据式(C-3-12)计算；$T_{100}$、$\rho_{100}$ 分别为 100km 高度处的温度和大气密度

$$
T_{100} = T_x - 0.94585589\left(T_x - T_{90}\right)
\tag{C-3-21}
$$

$$
\rho_{100} = M_0\sum_{n=0}^{6}\zeta_n T_{\infty}^n
\tag{C-3-22}
$$

系数为

$\zeta_0 = 0.1985549 \times 10^{-10}$，$\qquad \zeta_1 = -0.183349 \times 10^{-14}$，$\qquad \zeta_2 = 0.1711735 \times 10^{-17}$

$\zeta_3 = -0.1021474 \times 10^{-20}$，$\qquad \zeta_4 = 0.3727894 \times 10^{-24}$，$\qquad \zeta_5 = -0.7734110 \times 10^{-28}$

$\zeta_6 = 0.7026942 \times 10^{-32}$

在式(C-3-20)中，$M_i$ 为各气体成分的摩尔质量，$M_i$ 及系数 $\alpha_i$、$\mu_i$ 见表 C-2。

表 C-2 大气成分及相关参数

| 参数 | N | Ar | He | $\mathrm{O_2}$ | O | H |
|---|---:|---:|---:|---:|---:|---:|
| $M_i$ | 28.0134 | 39.948 | 4.0026 | 31.9988 | 15.9994 | 1.00797 |
| $\alpha_i$ | 0 | 0 | -0.38 | 0 | 0 | 0 |
| $\mu_i$ | 0.78110 | $0.93432 \times 10^{-2}$ | $0.61471 \times 10^{-5}$ | 0.161778 | $0.95544 \times 10^{-1}$ | — |

式(C-3-20)中，$F_3$、$F_4$ 的表达式为

$$
\begin{cases}
F_3 = \left(\dfrac{h + R_a}{100 + R_a}\right)^{q_1}\left(\dfrac{h - r_1}{100 - r_1}\right)^{q_2}\left(\dfrac{h - r_2}{100 - r_2}\right)^{q_3}\left(\dfrac{h^2 - 2Xh + X^2 + Y^2}{100^2 - 200X + X^2 + Y^2}\right)^{q_4} \\[10pt]
F_4 = \dfrac{q_5(h - 100)}{\left(h + R_a\right)\left(100 + R_a\right)} + \dfrac{q_6}{Y}\arctan\left[\dfrac{Y(h - 100)}{Y^2 + (h - X)(100 - X)}\right]
\end{cases}
\tag{C-3-23}
$$

其中，$q_i$ 的表达式为

$$
\begin{cases}
q_1 = -2q_4 - q_3 - q_2 \\[6pt]
q_2 = \dfrac{1}{U(r_1)},\quad q_3 = \dfrac{-1}{U(r_2)},\quad q_5 = \dfrac{1}{V} \\[10pt]
q_4 = \dfrac{1 + r_1r_2\left(R_a^2 - X^2 - Y^2\right)q_5 + W(r_1)q_2 + W(r_2)q_3}{X^*} \\[10pt]
q_6 = -q_5 - 2\left(X + R_a\right)q_4 - \left(r_2 + R_a\right)q_3 - \left(r_1 + R_a\right)q_2
\end{cases}
\tag{C-3-24}
$$

公式(C-3-20)中的其它参数与式(C-3-10)中的参数相同。

#### 3. 125km 以上大气标准密度的计算公式

当 $h > 125\mathrm{km}$ 时，大气温度按下式计算

$$
T(h) = T_\infty - (T_\infty - T_x)\exp\left[-\left(\frac{T_x - T_{90}}{T_\infty - T_x}\right)\left(\frac{h - 125}{35}\right)\left(\frac{l}{R_a + h}\right)\right] \tag{C-3-25}
$$

参数 $l$ 用下式计算：

$$
l = \sum_{n=1}^{5} l_n T_\infty^{\,n-1} \tag{C-3-26}
$$

拟合系数为

$$
l_1 = 0.1031445 \times 10^{5},\quad l_2 = 0.2341230 \times 10^{1},\quad l_3 = 0.1579202 \times 10^{-2}
$$

$$
l_4 = -0.1252487 \times 10^{-5},\quad l_5 = 0.2462708 \times 10^{-9}
$$

高度 $h$ 处的大气标准密度根据式(C-3-19)计算，其中各气体成分的密度计算公式为

$$
\rho_i(h) = \rho_i(125)\left[\frac{T_x}{T(h)}\right]^{1+\alpha_i+\gamma_i}\left[\frac{T_\infty - T(h)}{T_\infty - T_x}\right]^{\gamma_i} \quad (i = 1 \sim 5) \tag{C-3-27}
$$

$\alpha_i$ 的值见表 C-2，$\gamma_i$ 的表达式为

$$
\gamma_i = \frac{M_i g_0 R_a^2}{R\,l\,T_\infty}\left(\frac{T_\infty - T_x}{T_x - T_{90}}\right)\left(\frac{35}{6481.766}\right) \tag{C-3-28}
$$

$\rho_i(125)$ 为 125km 高度处各大气成分的密度

$$
\lg[\rho_i(125)] = \lg(A_{VR}M_i) + \sum_{j=0}^{6}\delta_{ij}T_\infty^{\,j} \tag{C-3-29}
$$

$A_{VR}$ 为阿伏伽德罗常数的倒数，$\delta_{ij}$ 为单位体积中各气体成分分子个数拟合多项式的系数，见表 C-3。

表 C-3  125km 高度处气体成分密度的多项式系数

| $\delta_{ij}$ | $j=0$ | $j=1$ | $j=2$ | $j=3$ | $j=4$ | $j=5$ | $j=6$ |
|---|---|---|---|---|---|---|---|
| $\mathrm{N_2}$ | $0.1093155\times10^{+2}$ | $0.1186783\times10^{-2}$ | $-0.1677341\times10^{-5}$ | $0.1420228\times10^{-8}$ | $-0.7139785\times10^{-12}$ | $0.1969715\times10^{-15}$ | $-0.2296182\times10^{-19}$ |
| $\mathrm{Ar}$ | $0.8049405\times10^{+1}$ | $0.2382822\times10^{-2}$ | $-0.3391366\times10^{-5}$ | $0.2909714\times10^{-8}$ | $-0.1481702\times10^{-11}$ | $0.4127600\times10^{-15}$ | $-0.4837461\times10^{-19}$ |
| $\mathrm{He}$ | $0.7646886\times10^{+1}$ | $-0.4383486\times10^{-3}$ | $0.4694319\times10^{-6}$ | $-0.2894886\times10^{-9}$ | $0.9451989\times10^{-13}$ | $-0.1270838\times10^{-16}$ | $0.0$ |
| $\mathrm{O_2}$ | $0.9924237\times10^{+1}$ | $0.1600311\times10^{-2}$ | $-0.2274761\times10^{-5}$ | $0.1938454\times10^{-8}$ | $-0.9782183\times10^{-12}$ | $0.2698450\times10^{-15}$ | $-0.3131808\times10^{-19}$ |
| $\mathrm{O}$ | $0.1097083\times10^{+2}$ | $0.6118742\times10^{-4}$ | $-0.1165003\times10^{-6}$ | $0.9239354\times10^{-10}$ | $-0.3490739\times10^{-13}$ | $0.5116298\times10^{-17}$ | $0.0$ |

根据式(C-3-27)计算出 He 的密度后，还需作季节和纬度的变化修正

$$
(\Delta \lg \rho)_{\mathrm{He}} = 0.65\left|\frac{\delta_\odot}{\varepsilon}\right|\left[\sin^3\left(\frac{\pi}{4} - \frac{B\delta_\odot}{2|\delta_\odot|}\right) - 0.35355\right] \tag{C-3-30}
$$

$\varepsilon$ 为黄赤交角。在式(C-3-27)中，应有

$$
[\rho_3(h)]_{\mathrm{corr}} = \rho_3(h)\,10^{(\Delta \lg \rho)_{\mathrm{He}}} \tag{C-3-31}
$$

当 $h > 500\mathrm{km}$ 时，大气成分除上述 5 种气体外，还有要考虑氢(H)，其密度计算公式为

$$
\rho_6(h) = \rho_6(500)\left[\frac{T_{500}}{T(h)}\right]^{1+\alpha_6+\gamma_6}\left[\frac{T_\infty - T(h)}{T_\infty - T_{500}}\right]^{\gamma_6} \tag{C-3-32}
$$

式中：$\rho_6(500)$ 为 500km 高度处 H 的密度

$$
\rho_6(500) = A_{VR}M_6\,10^{\left\{73.13 - \left[39.4 - 5.5\lg(T_{500})\right]\lg(T_{500})\right\}} \tag{C-3-33}
$$

$T_{500}$ 为 500km 高度处的大气温度，根据式(C-3-25)计算。

考虑 H 的影响后，密度计算式(C-3-19)中的 $i = 6$，即 500km 以上的密度计算公式为

$$
\rho_s(h) = \sum_{i=1}^{6}\rho_i(h) \tag{C-3-34}
$$

#### 4. 大气密度的修正

由式(C-3-10)、式(C-3-19)、式(C-3-34)计算得到的仅是大气标准密度，还要修正地磁活动、半年周期变化、季节纬度变化等因素的影响后，才能得到最终的大气密度。

1) 地磁效应修正

对 200km 高度以下的大气，地磁效应除对大气温度的影响外，还存在另一种影响

$$
(\Delta \lg \rho)_G = 0.012K_p + 1.2 \times 10^{-5}\exp(K_p) \tag{C-3-35}
$$

2) 半年周期变化修正

修正项为

$$
(\Delta \lg \rho)_{\mathrm{SA}} = f(h)g(t) \tag{C-3-36}
$$

其中

$$
f(h) = (5.876 \times 10^{-7}h^{2.331} + 0.06328)\exp(-0.002868h)
$$

$$
g(t) = 0.02835 + [0.3817 + 0.17829\sin(2\pi\tau_{\mathrm{SA}} + 4.137)]\sin(4\pi\tau_{\mathrm{SA}} + 4.259)
$$

$$
\tau_{\mathrm{SA}} = \Phi + 0.09544\left\{\left[\frac{1}{2} + \frac{1}{2}\sin(2\pi\Phi + 6.035)\right]^{1.65} - \frac{1}{2}\right\} \tag{C-3-37}
$$

$$
\Phi = \frac{JD_{1958}}{365.2422},\quad JD_{1958}\ \text{是}\ t\ \text{时刻对应的从 1958 年 1 月 0 日起算的儒略日。}
$$

3) 季节变化修正

当 $h < 200\mathrm{km}$ 时，热层低层大气的标准密度需作季节纬度修正

$$
(\Delta \lg \rho)_{\mathrm{LT}} = 0.014(h - 90)\exp\left[-0.0013(h - 90)^2\right]\sin(2\pi\Phi + 1.72)\sin B|\sin B| \tag{C-3-38}
$$

综合上述步骤，修正后的最终大气密度为

$$
\rho(h) = \rho_s(h)\,10^{(\Delta \lg \rho)_{\mathrm{corr}}} \tag{C-3-39}
$$

其中

$$
(\Delta \lg \rho)_{\mathrm{corr}} = (\Delta \lg \rho)_G + (\Delta \lg \rho)_{\mathrm{SA}} + (\Delta \lg \rho)_{\mathrm{LT}} \tag{C-3-40}
$$
