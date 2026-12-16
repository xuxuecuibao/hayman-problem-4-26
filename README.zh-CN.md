# F. Holland 问题的一个解答

**Xuecuibao Xu · 山东大学数学学院**  
[英文预印本（PDF，19 页，2026 年 12 月）](Holland_problem.pdf) · [English overview](README.md)

一个三角多项式在圆周上能达到的峰值越高，它的均方值也越大吗？二次情形就能看出两者的区别。考虑均值为 $1$ 的非负三角多项式

$$
f_a(\theta)=\left|\sqrt a+\sqrt{1-2a}\,e^{i\theta}+\sqrt a\,e^{2i\theta}\right|^2,\qquad 0\le a\le\frac{1}{2}.
$$

它的均方值是 $1+8a-14a^2$。取 $a=\frac{1}{3}$ 就得到峰值最大的 Fejér 核。把 $a$ 减到 $\frac{2}{7}$，峰值下降，均方值却从 $\frac{19}{9}$ 升到二次情形的最大值 $\frac{15}{7}$。次数任意时，怎样精确计算这个最大值？

## 第 4.26 题

F. Holland 的问题载于 [Anderson、Barth 和 Brannan 1977 年的问题集](https://doi.org/10.1112/blms/9.2.129)，后收入 [Hayman 和 Lingham 2019 年的《Research Problems in Function Theory》](https://doi.org/10.1007/978-3-030-25165-9)第 92 页。设多项式 $p$ 的次数不超过 $n$，满足 $p(0)=1$ 且在单位圆盘内有 $\operatorname{Re}p>0$。Holland 要求确定

$$
I_n=\max_p\int_0^{2\pi}|p(e^{i\theta})|^2\,d\theta.
$$

令 $f(\theta)=\operatorname{Re}p(e^{i\theta})$，则 $f$ 恰好遍历次数不超过 $n$、均值为 $1$ 的非负三角多项式。由 Parseval 恒等式，

$$
\Lambda_n=\max_f\frac{1}{2\pi}\int_0^{2\pi} f(\theta)^2\,d\theta,\qquad I_n=2\pi(2\Lambda_n-1).
$$

因此 $\Lambda_2=\frac{15}{7}$ 对应的原问题答案是 $I_2=\frac{46\pi}{7}$。

## 从已知极限到任意次数

[Goldstein 和 McDonald（1984）](https://doi.org/10.1112/jlms/s2-29.1.81)研究了低次情形，提出了关于 $\frac{\Lambda_n}{n}$ 单调性和极值因子形状的猜想。[Brown、Goldstein 和 McDonald（1988）](https://doi.org/10.1016/0022-247X%2888%2990330-7)证明了 $(n+1)C\le\Lambda_n<(n+1)C+1$，其中 $C=0.686981293\ldots$。这确定了极限，但误差仍足以掩盖相邻两项之差的符号。

Armitage 在 [1994 年 3 月文章的第 3.4 节](https://www.irishmathsoc.org/bull32/bull32_19-31.pdf#page=5)指出一般公式仍然欠缺，并询问极值函数与 Poisson 核的关系。他在[同年 12 月的文章](https://www.irishmathsoc.org/bull33/bull33_4-9.pdf#page=3)中比较了长度成整数倍的情形，进而问 $\frac{\Lambda_n}{n+1}$ 是否也随次数逐次下降。[Belov（2013）](https://doi.org/10.1134/S0081543813010021)将上述误差上界改进到 $\frac{1}{3}$，并证明存在正、对称、单峰的极值因子。

## 预印本的四个定理

以下记 $s=n+1$。定理陈述见第 3–4 页。

### 定理 1　相邻次数的比较（第 5–6 页）

对 $n\ge2$，有 $n\Lambda_{n-1}-(n-1)\Lambda_n>\frac{1}{4}$，因此 $\frac{\Lambda_n}{n}$ 严格递减到 $C$。对一切 $n\ge0$，误差满足

$$
0\le\Lambda_n-sC\le\frac{1}{3\Lambda_n}\le\frac{1}{2s}.
$$

这里的关键是对极值因子的自相关序列作分段线性插值，再用稍大的步长重新取样。次数降低一次时，均方值的损失可以写成一阶差分平方的加权和，极值方程则逐项控制这些差分。

### 定理 2　极值多项式与 Poisson 核（第 9–13 页）

旋转自变量，使 $\operatorname{Re}p_n$ 在 $z=1$ 处取得边界最大值，极值多项式 $p_n$ 就唯一确定。其边界实部的正系数谱因子关于中点对称，系数从两端向中间严格增加。对每个固定的 $0<r<1$，在 $|z|\le r$ 上一致地有

$$
p_n(z)=\frac{1+z}{1-z}-\frac{z}{s(1-z)^2}+O_r\left(\frac{1}{s^2}\right).
$$

取实部即得 Poisson 核极限 $\frac{1-|z|^2}{|1-z|^2}$ 及其一阶修正。

### 定理 3　统一的收敛级数（第 13–16 页）

令 $x=s^{-2}$。所有次数共用一组有理系数多项式 $H,K,P_k$，改变次数只需改变 $s$ 和代入点 $x$。式 (1.8) 给出 $H,K$，第 5 节用递推和生成函数构造 $P_k$。

$$
\Lambda_n=s\frac{K(x)}{H(x)^2}\left(1+\sum_{k=2}^{\infty}\frac{P_k(x)}{(k-1)K(x)^k}\right).
$$

系数的构造从辅助级数 $A(u)=\sum_{j\ge2}a_j(x)u^j$ 出发。每个 $a_j$ 都可由式 (5.3)–(5.4) 递推，也可由式 (5.13) 的行列式公式求得。令 $u(0)=0$，联立

$$
Q(t)=uA'(u)-A(u),\qquad u=t\bigl(1-A(u)-uA'(u)\bigr).
$$

则 $P_k(x)$ 就是 $1-(1+Q(t))^{-2}$ 中 $t^k$ 的系数。

截断至 $k=m\ge2$ 所得的 $\Lambda_n^{(m)}$ 满足

$$
\frac{|\Lambda_n-\Lambda_n^{(m)}|}{\Lambda_n}\le\frac{1}{31m}\left(\frac{4}{7}\right)^{m+1}.
$$

取 $m=20$，对任意次数，截断相对误差都小于 $1.28\times10^{-8}$。

### 定理 4　更强的单调性与全阶渐近展开（第 6–8、16–18 页）

对每个 $n\ge1$，直接比较相邻长度可得

$$
\frac{\Lambda_{n-1}}{n}-\frac{\Lambda_n}{n+1}>\frac{9}{64n^2(n+1)}.
$$

这一结论蕴含定理 1 中的严格单调性，因为当 $n\ge1$ 时，$\frac{\Lambda_n}{n}$ 是两个正数 $\frac{\Lambda_n}{n+1}$ 与 $\frac{n+1}{n}$ 的乘积，二者都严格递减。论文在这里转而对谱因子本身插值，利用极值方程消去主导误差项。

对任意固定整数 $\ell\ge0$，存在可计算的常数 $c_j$，使得

$$
\Lambda_n=\sum_{j=0}^{\ell}c_js^{1-2j}+O_\ell(s^{-2\ell-1}),\qquad c_0=C,\qquad c_1>\frac{7}{12}-\frac{1}{2\sqrt{2}}.
$$

由此可见，线性主项 $sC$ 之后的首个修正项是 $\frac{c_1}{s}$，而其后的各项依次按 $s$ 的负奇次幂出现。

回到开头的问题。第 19 页将极值与 Fejér 核的均方值相减，得到

$$
\Lambda_n-\frac{2s^2+1}{3s}=\left(C-\frac{2}{3}\right)s+\frac{c_1-\frac{1}{3}}{s}+O(s^{-3}).
$$

二次情形中仅为 $\frac{2}{63}$ 的差距，随着次数增大，最终以斜率 $C-\frac{2}{3}>0$ 线性增长。
