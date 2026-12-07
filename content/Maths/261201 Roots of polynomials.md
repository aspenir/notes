### Motivation
Given a quadratic equation $f(x)=ax^{2}+bx+c$ with roots $\alpha,\beta\in \mathbb{C}$, we know via the factor theorem, $f(x)=k(x-\alpha)(x-\beta)=kx^{2}-k(\alpha+\beta)x+k\alpha\beta$. Thus, by equating coefficients
$$\begin{align}
\begin{cases}
k&=a \\
-k(\alpha+\beta)&=b \implies \alpha+\beta&=-\frac{b}{a}\\
k\alpha\beta&=c  \implies \alpha\beta&=\frac{c}{a}
\end{cases}
\end{align}$$
Where:
- $\alpha+\beta$ is referred to as "the sum of the roots", or in a somewhat nonstandard shorthand $\sum\alpha$ (for $\sum_{k=1}^{n}\alpha_{k}$ for a polynomial of degree $n$ with coefficients $\alpha_{0},\alpha_{1},\alpha_{2},\dots,\alpha_{n}$)
- $\alpha\beta$ is referred to as "the product of the roots", or again in a somewhat nonstandard shorthand $\prod \alpha$ (for $\prod_{k=1}^n\alpha_{k}$ for a polynomial of degree $n$ with coefficients $\alpha_{0},\alpha_{1},\alpha_{2},\dots,\alpha_{n}$).

Note that both the sum and product are equal if we swap $\alpha$ and $\beta$, thus our polynomial is _symmetric in $\alpha$ and $\beta$_.

This means we can rewrite certain identities involving $\alpha$ and $\beta$ as coefficients of our quadratic, for example $\alpha^{2}+\beta^{2}=\left( -\frac{b}{a} \right)^{2}-2 \left(\frac{c}{a}\right)$,      $\frac{1}{\alpha}+\frac{1}{\beta}=\frac{\alpha+\beta}{\alpha\beta}$ and $\alpha^{2}\beta^{2}=\left( \frac{c}{a} \right)^{2}$.

### Examples
##### Example 1: Let $f(x)=3x^{2}-2x+8$ have roots $\alpha$ and $\beta$. Find a quadratic equation with integer coefficients whose roots are
1. $\alpha^{2}$ and $\beta^{2}$

$\sum\alpha$: $\alpha^{2}+\beta^{2}=(\alpha+\beta)^{2}-2\alpha\beta=\left( \frac{b}{a} \right)^{2}-2\left( \frac{c}{a} \right)=-\frac{44}{9}$

$\prod\alpha$: $\alpha^{2}\beta^{2}=(\alpha\beta)^{2}=\frac{c^{2}}{a^{2}}=\frac{64}{9}$

Thus, our quadratic is of form 
$$
	kx^{2}-\left( -\frac{44k}{9} \right)x+\frac{64k}{9}
$$
and we can let $k=9$ to provide integer coefficients:
$$\begin{align}
9x^{2}+44x+64
\end{align}$$
