# 附录D 二体轨道公式

## D.1 常用轨道公式

### 1. 地心距 r

$$
r = \frac{p}{1+e\cos f} = \frac{a(1-e^2)}{1+e\cos f} = \frac{h^2/\mu}{1+e\cos f} = a(1-e\cos E) = a\sqrt{1-e^2}\frac{\sin E}{\sin f}
\tag{D-1-1}
$$

#### 2. 速度 v

速度大小

$$
v = \sqrt{\mu\left(\frac{2}{r}-\frac{1}{a}\right)} = \frac{\sqrt{\mu a(1-e^2)}}{r\cos\Theta} = \sqrt{\frac{\mu(1+e^2+2e\cos f)}{a(1-e^2)}} = \sqrt{\frac{\mu(1+e\cos E)}{a(1-e\cos E)}}
\tag{D-1-2}
$$

径向速度

$$
v_r = \dot r = v\sin\Theta = \frac{h}{p}e\sin f = \frac{\mu}{h}e\sin f
\tag{D-1-3}
$$

周向速度

$$
v_f = r\dot f = v\cos\Theta = \frac{h}{r} = \frac{h}{p}(1+e\cos f) = \frac{\mu}{h}(1+e\cos f)
\tag{D-1-4}
$$

飞行路径角 $\Theta$

$$
\Theta = \arccos\frac{\sqrt{\mu a(1-e^2)}}{rv} = \arctan\frac{e\sin f}{1+e\cos f}
\tag{D-1-5}
$$

飞行路线角 $\gamma$

$$
\gamma + \Theta = \frac{\pi}{2} \quad (0 \leqslant \gamma \leqslant \pi)
\tag{D-1-6}
$$

#### 3. 半长轴 a

$$
a = \frac{\mu r}{2\mu-rv^2} = \frac{r_p+r_a}{2} = \frac{r_p}{1-e} = \frac{r_a}{1+e} = \frac{\mu}{v_a v_p}
\tag{D-1-7}
$$

#### 4. 偏心率 e

$$
e = 1-\frac{r_a v_a^2}{\mu} = \sqrt{1-\frac{r^2v^2\cos^2\Theta}{\mu}} = \frac{r_a}{a}-1 = 1-\frac{r_p}{a}
\tag{D-1-8}
$$

#### 5. 真近点角 f 与偏近点角 E 的关系

$$
r\sin f = a\sqrt{1-e^2}\sin E, \quad r\cos f = a(\cos E-e)
\tag{D-1-9}
$$

$$
\cos f = \frac{\cos E-e}{1-e\cos E}, \quad \sin f = \frac{\sqrt{1-e^2}\sin E}{1-e\cos E}
\tag{D-1-10}
$$

$$
\cos E = \frac{e+\cos f}{1+e\cos f}, \quad \sin E = \frac{\sqrt{1-e^2}\sin f}{1+e\cos f}
\tag{D-1-11}
$$

$$
\sqrt{r}\cos\frac{f}{2} = \sqrt{a(1-e)}\cos\frac{E}{2}, \quad \sqrt{r}\sin\frac{f}{2} = \sqrt{a(1+e)}\sin\frac{E}{2}, \quad \tan\frac{f}{2} = \sqrt{\frac{1+e}{1-e}}\tan\frac{E}{2}
\tag{D-1-12}
$$

$$
\begin{cases}
f = E + 2\arctan\left(\dfrac{e\sin E}{1+\sqrt{1-e^2}-e\cos E}\right) \\
E = f - 2\arctan\left(\dfrac{e\sin f}{1+\sqrt{1-e^2}+e\cos f}\right)
\end{cases}
\tag{D-1-13}
$$

#### 6. 飞行时间方程

抛物线轨道的巴克方程

$$
\tan^3\frac{f}{2} + 3\tan\frac{f}{2} = 2B, \quad B = 3\sqrt{\frac{\mu}{p^3}}(t-\tau)
\tag{D-1-14}
$$

椭圆轨道的开普勒方程

$$
M = \sqrt{\frac{\mu}{a^3}}(t-\tau) = E - e\sin E
\tag{D-1-15}
$$

椭圆轨道周期 $T$

$$
T = 2\pi\sqrt{\frac{a^3}{\mu}} = \frac{2\pi}{n}
\tag{D-1-16}
$$

双曲线轨道

$$
N = \sqrt{\frac{\mu}{-a^3}}(t-\tau) = e\sinh H - H
\tag{D-1-17}
$$

普适时间方程

$$
\sqrt{\mu}(t-t_0) = r_0 U_1(\chi;\alpha) + \sigma_0 U_2(\chi;\alpha) + U_3(\chi;\alpha)
\tag{D-1-18}
$$

## D.2 椭圆轨道参数换算

椭圆轨道的大小和形状可以用半长轴 $a$ 和偏心率 $e$ 描述，也可以用其它任意两个独立的参数描述，比如 $a$ 和 $r_p$、$r_a$ 和 $r_p$ 等，这些参数间的关系如表 D-1 所列。

**表 D-1 椭圆轨道参数换算表**

| 已知量／需求量 | $a$ | $b$ | $r_a$ | $r_p$ | $e$ | $c$ | $p$ | $v_a^2$ | $v_p^2$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $a,b$ |  |  | $a+\sqrt{a^2-b^2}$ | $a-\sqrt{a^2-b^2}$ | $\sqrt{1-\frac{b^2}{a^2}}$ | $\sqrt{a^2-b^2}$ | $\frac{b^2}{a}$ | $\mu\frac{a-\sqrt{a^2-b^2}}{a^2+a\sqrt{a^2-b^2}}$ | $\mu\frac{a+\sqrt{a^2-b^2}}{a^2-a\sqrt{a^2-b^2}}$ |
| $a,r_a$ |  | $\sqrt{2r_a a-r_a^2}$ |  | $2a-r_a$ | $\frac{r_a-a}{a}$ | $r_a-a$ | $\frac{2r_a a-r_a^2}{a}$ | $\mu\frac{2a-r_a}{a r_a}$ | $\mu\frac{r_a}{a(2a-r_a)}$ |
| $a,r_p$ |  | $\sqrt{2r_p a-r_p^2}$ | $2a-r_p$ |  | $\frac{a-r_p}{a}$ | $a-r_p$ | $\frac{2r_p a-r_p^2}{a}$ | $\frac{\mu}{a}\cdot\frac{r_p}{2a-r_p}$ | $\mu\frac{2a-r_p}{a r_p}$ |
| $a,e$ |  | $a\sqrt{1-e^2}$ | $a(1+e)$ | $a(1-e)$ |  | $ea$ | $a(1-e^2)$ | $\frac{\mu}{a}\cdot\frac{1-e}{1+e}$ | $\frac{\mu}{a}\cdot\frac{1+e}{1-e}$ |
| $a,p$ |  | $\sqrt{ap}$ | $a\left(1+\sqrt{1-\frac{p}{a}}\right)$ | $\frac{p}{1+\sqrt{1-p/a}}$ | $\sqrt{1-\frac{p}{a}}$ | $a\sqrt{1-\frac{p}{a}}$ |  | $\frac{\mu}{p}\left(1-\sqrt{\frac{a-p}{a}}\right)^2$ | $\frac{\mu}{p}\left(1+\sqrt{\frac{a-p}{a}}\right)^2$ |
| $b,r_a$ | $\frac{1}{2}\cdot\frac{b^2+r_a^2}{r_a}$ |  |  | $\frac{b^2}{r_a}$ | $\frac{r_a^2-b^2}{r_a^2+b^2}$ | $\frac{r_a^2-b^2}{2r_a}$ | $\frac{2r_a b^2}{r_a^2+b^2}$ | $\frac{\mu}{r_a}\cdot\frac{2b^2}{r_a^2+b^2}$ | $\frac{2\mu}{b^2}\cdot\frac{r_a^3}{r_a^2+b^2}$ |
| $b,r_p$ | $\frac{1}{2}\cdot\frac{b^2+r_p^2}{r_p}$ |  | $\frac{b^2}{r_p}$ |  | $\frac{b^2-r_p^2}{b^2+r_p^2}$ | $\frac{b^2-r_p^2}{2r_p}$ | $\frac{2r_p b^2}{r_p^2+b^2}$ | $\frac{2\mu r_p^3}{b^2(r_p^2+b^2)}$ | $\frac{2\mu b^2}{r_p(r_p^2+b^2)}$ |
| $b,e$ | $\frac{b}{\sqrt{1-e^2}}$ |  | $b\sqrt{\frac{1+e}{1-e}}$ | $b\sqrt{\frac{1-e}{1+e}}$ |  | $\frac{be}{\sqrt{1-e^2}}$ | $b\sqrt{1-e^2}$ | $\frac{\mu\sqrt{1-e^2}}{b}\cdot\frac{1-e}{1+e}$ | $\frac{\mu\sqrt{1-e^2}}{b}\cdot\frac{1+e}{1-e}$ |
| $b,p$ | $\frac{b^2}{p}$ |  | $\frac{bp}{b-\sqrt{b^2-p^2}}$ | $\frac{bp}{b+\sqrt{b^2-p^2}}$ | $\sqrt{1-\left(\frac{p}{b}\right)^2}$ | $\frac{b}{p}\sqrt{b^2-p^2}$ |  | $\frac{\mu}{p}\left(1-\sqrt{1-\frac{p^2}{b^2}}\right)^2$ | $\frac{\mu}{p}\left(1+\sqrt{1-\frac{p^2}{b^2}}\right)^2$ |

**表 D-1 椭圆轨道参数换算表（续）**

| 已知量／需求量 | $a$ | $b$ | $r_a$ | $r_p$ | $e$ | $c$ | $p$ | $v_a^2$ | $v_p^2$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $r_a,r_p$ | $\frac{r_a+r_p}{2}$ | $\sqrt{r_a r_p}$ |  |  | $\frac{r_a-r_p}{r_a+r_p}$ | $\frac{r_a-r_p}{2}$ | $\frac{2r_a r_p}{r_a+r_p}$ | $\frac{2\mu r_p}{r_a(r_a+r_p)}$ | $\frac{2\mu r_a}{r_p(r_a+r_p)}$ |
| $r_a,e$ | $\frac{r_a}{1+e}$ | $r_a\sqrt{\frac{1-e}{1+e}}$ |  | $\frac{r_a(1-e)}{1+e}$ |  | $\frac{r_a e}{1+e}$ | $r_a(1-e)$ | $\frac{\mu}{r_a}(1-e)$ | $\frac{\mu(1+e)^2}{r_a(1-e)}$ |
| $r_a,p$ | $\frac{r_a^2}{2r_a-p}$ | $r_a\sqrt{\frac{p}{2r_a-p}}$ |  | $\frac{r_a p}{2r_a-p}$ | $1-\frac{p}{r_a}$ | $\frac{r_a(r_a-p)}{2r_a-p}$ |  | $\mu\frac{p}{r_a^2}$ | $\frac{\mu}{p}\left(2-\frac{p}{r_a}\right)^2$ |
| $r_p,e$ | $\frac{r_p}{1-e}$ | $r_a\sqrt{\frac{1+e}{1-e}}$ | $\frac{r_p(1+e)}{1-e}$ |  |  | $\frac{r_p e}{1-e}$ | $r_p(1+e)$ | $\frac{\mu(1-e)^2}{r_p(1+e)}$ | $\frac{\mu}{r_p}(1+e)$ |
| $r_p,p$ | $\frac{r_p^2}{2r_p-p}$ | $r_p\sqrt{\frac{p}{2r_p-p}}$ | $\frac{r_p p}{2r_p-p}$ |  | $\frac{p}{r_p}-1$ | $\frac{r_p(p-r_p)}{2r_p-p}$ |  | $\frac{\mu}{p}\left(2-\frac{p}{r_p}\right)^2$ | $\mu\frac{p}{r_p^2}$ |
| $e,c$ | $\frac{c}{e}$ | $\frac{c}{e}\sqrt{1-e^2}$ | $\frac{c}{e}+c$ | $\frac{c}{e}-c$ |  |  | $\frac{c}{e}(1-e^2)$ | $\frac{\mu e}{c}\cdot\frac{1-e}{1+e}$ | $\frac{\mu e}{c}\cdot\frac{1+e}{1-e}$ |
| $e,p$ | $\frac{p}{1-e^2}$ | $\frac{p}{\sqrt{1-e^2}}$ | $\frac{p}{1-e}$ | $\frac{p}{1+e}$ |  | $\frac{pe}{1-e^2}$ |  | $\frac{\mu}{p}(1-e)^2$ | $\frac{\mu}{p}(1+e)^2$ |
| $r_p,v_p$ | $\frac{\mu r_p}{2\mu-r_p v_p^2}$ | $\sqrt{\frac{r_p^3 v_p^2}{2\mu-r_p v_p^2}}$ | $\frac{r_p^2 v_p^2}{2\mu-r_p v_p^2}$ |  | $\frac{r_p v_p^2}{\mu}-1$ | $\frac{r_p^2 v_p^2-\mu r_p}{2\mu-r_p v_p^2}$ | $\frac{r_p^2 v_p^2}{\mu}$ | $\left(\frac{2\mu-r_p v_p^2}{r_p v_p}\right)^2$ |  |
| $r_a,v_a$ | $\frac{\mu r_a}{2\mu-r_a v_a^2}$ | $\sqrt{\frac{r_a^3 v_a^2}{2\mu-r_a v_a^2}}$ |  | $\frac{r_a^2 v_a^2}{2\mu-r_a v_a^2}$ | $1-\frac{r_a v_a^2}{\mu}$ | $\frac{\mu r_a-r_a^2 v_a^2}{2\mu-r_a v_a^2}$ | $\frac{r_a^2 v_a^2}{\mu}$ |  | $\left(\frac{2\mu-r_a v_a^2}{r_a v_a}\right)^2$ |
| $v_a,v_p$ | $\frac{\mu}{v_a v_p}$ | $\frac{2\mu}{(v_a+v_p)\sqrt{v_a v_p}}$ | $\frac{2\mu}{v_a(v_a+v_p)}$ | $\frac{2\mu}{v_p(v_a+v_p)}$ | $\frac{v_p-v_a}{v_p+v_a}$ | $\frac{\mu(v_p-v_a)}{v_a v_p(v_p+v_a)}$ | $\frac{4\mu}{(v_a+v_p)^2}$ |  |  |
