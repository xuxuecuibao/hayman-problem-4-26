# A solution to F. Holland’s problem

**Xuecuibao Xu**  
School of Mathematics, Shandong University, Jinan, China

**[Read the preprint (PDF, 19 pages)](Holland_problem.pdf)** · [中文介绍](README.zh-CN.md) · December 2026

How large can the mean square of a nonnegative trigonometric polynomial be if its mean is one? Fejér’s kernel has the highest possible peak. Yet in degree two, lowering that peak slightly raises the mean square from $\frac{19}{9}$ to $\frac{15}{7}$.

This preprint gives a convergent formula for the maximum in every degree. The same coefficient polynomials work for all degrees, and a single error bound tells us where to truncate the series. The paper also identifies the maximizer up to rotation and proves two strict inequalities comparing consecutive degrees.

## Holland’s question

[F. Holland’s Problem 4.26](https://doi.org/10.1112/blms/9.2.129) appeared in the 1977 collection of Anderson, Barth and Brannan and again in [Hayman and Lingham’s *Research Problems in Function Theory*](https://arxiv.org/pdf/1809.07200#page=80). For complex polynomials of degree at most $n$ with $p(0)=1$ and $\operatorname{Re}p(z)>0$ in the open unit disc, determine

$$
I_n=\max_p\int_0^{2\pi}|p(e^{i\theta})|^2\,d\theta.
$$

The boundary real part $f(\theta)=\operatorname{Re}p(e^{i\theta})$ ranges over all nonnegative trigonometric polynomials of degree at most $n$ and mean one. Parseval’s identity connects the two normalizations used in the literature (p. 2).

$$
\Lambda_n=\max_f\frac{1}{2\pi}\int_0^{2\pi}f(\theta)^2\,d\theta,
\qquad I_n=2\pi(2\Lambda_n-1).
$$

For a concrete example, take

$$
f_a(\theta)=\left|\sqrt a+\sqrt{1-2a}\,e^{i\theta}+\sqrt a\,e^{2i\theta}\right|^2,
\qquad 0\le a\le\frac{1}{2}.
$$

The mean square is $1+8a-14a^2$. The Fejér choice is $a=\frac{1}{3}$. The maximum of this quadratic occurs at $a=\frac{2}{7}$ and achieves the known global optimum $\Lambda_2=\frac{15}{7}$. Holland’s integral is therefore $I_2=\frac{46\pi}{7}$.

## A formula for every degree

**Theorem 3, pp. 4 and 13–16.** Set $s=n+1$ and $x=s^{-2}$. With $H$ and $K$ given explicitly in (1.8), the paper obtains

$$
\Lambda_n=s\frac{K(x)}{H(x)^2}
\left(1+\sum_{k=2}^{\infty}\frac{P_k(x)}{(k-1)K(x)^k}\right).
$$

Each $P_k$ has rational coefficients and degree at most $5k$. Once these polynomials are known, changing $n$ only changes $s$ and the evaluation point $x$. Section 5 gives two ways to construct the auxiliary series $A(u)$. One uses a recurrence in (5.3)–(5.4), the other a determinant formula in (5.13). The following identities then generate the coefficients.

$$
\begin{aligned}
Q(t)&=uA'(u)-A(u),\\
u&=t\bigl(1-A(u)-uA'(u)\bigr),\qquad u(0)=0,\\
P_k(x)&=[t^k]\bigl(1-(1+Q(t))^{-2}\bigr).
\end{aligned}
$$

Here $[t^k]$ extracts the coefficient of $t^k$. Truncation after $k=m$ gives the uniform relative error estimate

$$
\frac{|\Lambda_n-\Lambda_n^{(m)}|}{\Lambda_n}
\le\frac{1}{31m}\left(\frac{4}{7}\right)^{m+1}
\qquad(n\ge0,\ m\ge2).
$$

For example, $m=20$ bounds the relative error in $\Lambda_n$ by $1.28\times10^{-8}$ for every $n$. Page 16 works out the first correction for $n=2$ using rational arithmetic.

## Why consecutive degrees matter

[Goldstein and McDonald (1984)](https://doi.org/10.1112/jlms/s2-29.1.81) studied small degrees and observed a pattern in $\frac{\Lambda_n}{n}$. [Brown, Goldstein and McDonald (1988)](https://doi.org/10.1016/0022-247X%2888%2990330-7) proved

$$
sC\le\Lambda_n<sC+1,\qquad C\approx0.686981293.
$$

The constant $C$ comes from the [continuous extremal problem of Garsia, Rodemich and Rumsey](https://doi.org/10.1512/iumj.1969.18.18060). This estimate settles the limit. An error of size one still leaves room for oscillations between consecutive degrees. [Belov (2013)](https://www.mathnet.ru/eng/tm3439) reduced the upper error to $\frac{1}{3}$ and proved the existence of a positive symmetric unimodal maximizing factor.

**Theorem 1** shows that $\frac{\Lambda_n}{n}$ decreases strictly for $n\ge1$ and sharpens the estimate to

$$
0\le\Lambda_n-sC\le\frac{1}{3\Lambda_n}\le\frac{1}{2s}.
$$

[Armitage (1994, p. 8)](https://www.irishmathsoc.org/bull33/bull33_4-9.pdf#page=3) asked about the more delicate ratio $\frac{\Lambda_n}{n+1}$. He proved $\frac{\Lambda_{ks-1}}{ks}\le\frac{\Lambda_{s-1}}{s}$ for integers $k\ge2$. **Theorem 4** compares every pair of neighboring lengths and quantifies the gap.

$$
\frac{\Lambda_{n-1}}{n}-\frac{\Lambda_n}{n+1}>\frac{9}{64n^2(n+1)}\qquad(n\ge1).
$$

Section 2 proves the first comparison by interpolating autocorrelations. For the second, it interpolates the coefficients of a spectral factor and uses the extremal equation to evaluate the leading error. Section 6 gives the expansion to every order, beginning with $\Lambda_n=sC+\frac{c_1}{s}+O(s^{-3})$.

## What happens to the extremizer?

[Armitage’s §3.4](https://www.irishmathsoc.org/bull32/bull32_19-31.pdf#page=5) highlighted the missing general formula and asked how the extremal harmonic polynomials behave inside the disc.

**Theorem 2, pp. 3 and 9–13.** The maximizing polynomial is unique up to rotation. The positive spectral factor of its boundary real part has symmetric coefficients that increase strictly towards the middle. Rotate the variable so that the boundary maximum of $\operatorname{Re}p_n$ occurs at $1$. For every fixed $0<r<1$, uniformly on $|z|\le r$,

$$
p_n(z)=\frac{1+z}{1-z}-\frac{z}{s(1-z)^2}+O_r(s^{-2}).
$$

Taking real parts gives local uniform convergence to the Poisson kernel $\frac{1-|z|^2}{|1-z|^2}$. The expansion also gives the first correction, whose coefficient is half that for the analytic completion of Fejér’s kernel.

The degree-two gain over Fejér’s kernel was just $\frac{2}{63}$. The last page returns to this example at large degree. The gain grows linearly, with slope $C-\frac{2}{3}$.

## Citation

Xuecuibao Xu, *A solution to F. Holland’s problem*, preprint, December 2026.
