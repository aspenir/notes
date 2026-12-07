### Motivation
Consider the equation $x^{2}+1=0$. This equation has no real roots, since $b^{2}-4ac=-4\implies\Delta<0$.

We can create a solution using a new set $\mathbb{C}$ such that $\mathbb{N}\subset \mathbb{Z}\subset \mathbb{Q}\subset \mathbb{R}\subset \mathbb{C}$, using a value $i$ such that $i^{2}=-1$. This set can be written as $\mathbb{C}=\{ a,b\in \mathbb{R}, a+bi \}$. If $z$ is of this form, $\mathrm{Re}(z)=a$ - the _real part_, and $\mathrm{Im}(z)=b$ - the _imaginary part_.

Using $\mathbb{C}$, _all_ quadratics with real or complex coefficients (see [[261106 Complex numbers#Example 5|Example 5]]) can be solved:
$$\begin{align}
x^{2}+1&=0 \\
x&=\frac{-0\pm \sqrt{ 0^{2}-4(1)(1) }}{2(1)} \\
&=\pm \frac{\sqrt{ -4 }}{2} \\
&=\pm \frac{2i}{2} \\
&=\pm i
\end{align}$$
$$\begin{align} \\
x^{2}+x+1&=0 \\
x&=\frac{-1\pm \sqrt{ 1^{2}-4(1)(1) }}{2(1)} \\
&=\frac{-1\pm \sqrt{ -3 }}{2} \\
&=\frac{-1\pm \sqrt{ 3 }i}{2} \\
&= -\frac{1}{2}\pm \frac{\sqrt{ 3 }}{2}i
\end{align}$$
Note how this is an example of a _conjugate pair_ - for a complex number $z=a+bi$, the conjugate $z^{*}=a-bi$. $zz^{*}=a^{2}+b^{2}$.

### Properties of the conjugate
##### The Conjugate Root Theorem
*Definition 1*: Given a complex number $z=a+bi$, the conjugate of $z$, $z*$ or $\bar{z}$ is given by $z^*=a-bi$.

*Lemma 2*: 
$$\begin{align}
\text{i}) \ &z=z* \iff z\in \mathbb{R} \\
\text{ii}) \ &(z*)*=z \\
\text{iii})\ &z+z* \in \mathbb{R} \\
\text{iv})\ &zz*\in \mathbb{R}
\end{align}$$

*Proof*:
$$\begin{align}
\text{i}) \ & z\in \mathbb{R} \iff b=0=-b \iff z=a=z*\\
\text{ii}) \ & \\
& \begin{aligned}
(z*)* &= (a-bi)* \\
&=a-(-b)i \\
&=a+bi=z\\
\end{aligned} \\
\text{iii}) \ & z+z* = a+bi + a-bi = 2a\in \mathbb{R} \\
\text{iv}) \ & zz* = (a+bi)(a-bi)=a^{2}+b^{2} \\
\end{align}$$

*Lemma 3*: Given two complex numbers $z_{1}=a_{1}+b_{1}i$ and $z_{2}=a_{2}+b_{2}i$
$$\begin{align}
\text{i})\ & (z_{1}+z_{2})^*=z_{1}^*+z_{2}^* \\
\text{ii})\ & (z_{1}z_{2})^*=z_{1}^*z_{2}^* \\
\text{iii})\ & \left( \frac{z_{1}}{z_{2}} \right)^*=\frac{z_{1}^*}{z_{2}^*} \\
\text{iv})\ & (z^n)^*=(z^*)^n, n\in \mathbb{Z}
\end{align}$$

*Proof*:
$$\begin{align}
\text{i}) \ &  \\
&\begin{aligned}
(z_{1}+z_{2})^*&=(a_{1}+a_{2}+b_{1}i+b_{2}i)^*\\
&=a_{1}+a_{2}-i(b_{1}+b_{2})\\
&= a_{1}-b_{1}i+a_{2}-b_{2}i\\
&=z_{1}^*+z_{2}^*
\end{aligned} \\
\text{ii}) \ & \\ 
&\begin{aligned}
(z_{1}z_{2})^*&=(a_{1}a_{2}-b_{1}b_{2}+(a_{1}b_{2}+a_{2}b_{1})i)^*\\
&=a_{1}a_{2}-b_{1}b_{2}-(a_{1}b_{2}+a_{2}b_{1})i\\
&=a_{1}(a_{2}-b_{2}i)-b_{1}i(a_{2}-b_{2}i)\\
&=(a_{1}-b_{1}i)(a_{2}-b_{2}i)\\
&=z_{1}^*z_{2}^*
\end{aligned} \\
\text{iii}) \ &  \\
&\begin{aligned}
\frac{1}{z_{2}}&=\frac{z_{2}^*}{z_{2}z_{2}^*}\\
&=kz_{2}^*  \text{      where } k=\frac{1}{z_{2}z_{2}^*}\in \mathbb{R} \text{ by Lemma 2(iv)}\\
k\in \mathbb{C} & \text{ and thus we can apply Lemma 3(ii)}:\\
(kz_{2}^*)^*&=k^*(z^*z_{2}^*)^*\\
&=kz_{2} \text{     by Lemma 2(i), since }k\in \mathbb{R}\text{, and by Lemma 2(ii)}\\
\therefore \left( \frac{1}{z_{2}} \right)^*&=kz_{2}\\
&=\frac{z_{2}}{z_{2}z_{2}^*}\\
&=\frac{1}{z_{2}^*}\\
\left( \frac{z_{1}}{z_{2}} \right)^* &= \left( \frac{1}{z_{2}}z_{1} \right)*\\
&=\left( \frac{1}{z_{2}} \right)^* z_{1}^*\\
&= \frac{1}{z_{2}^*}z_{1}^*\\
&= \frac{z_{1}^*}{z_{2}^*}
\end{aligned} \\
\text{iv})  \\
&\begin{aligned}
\text{Let }n&=1\\
(z^1)^* &= z^* = (z^*)^1\\
\text{Assume }(z^*)^n &= (z^n)^*\\
(z^{n+1})^*&=(z^n\times z)^*\\
&=(z^n)^{*} \times z^{*} \text{ by Lemma 3(ii)}\\
&=(z^*)^n \times z^* \text{ by inductive hypothesis}\\
&=(z^*)^{n+1}\\
\therefore (z^n)^* &= (z^*)^n
\end{aligned}
\end{align}$$

*Theorem 4*:
Let $P(z)=\sum_{0}^na_{k}z^k$, where $a_{k}\in \mathbb{R} \ \forall\  k$ - a "real" polynomial, and let $\alpha\in \mathbb{C}$ be a root of $P(z)$. Then $P(\alpha^*)=0$.

*Proof*:
Consider $(P(z))^*=\left( \sum_{0}^n a_{k}z^k \right)^*$:
$$\begin{align}
(P(z))^*&=\left( \sum_{0}^n a_{k}z^k \right)^* \\
&=\sum_{0}^n(a_{k}z^k)^* \text{ by Lemma 3(i)}\\
&=\sum_{0}^n(a_{k})^*(z^k)^* \text{ by Lemma 3(ii)}\\
&=\sum_{0}^na_{k}(z^k)^* \text{ by Lemma 2(i)}\\
&=\sum_{0}^na_{k}(z^*)^k \text{ by Lemma 3(iv)}\\
&=P(z^*) \\
\text{Let }z&=\alpha \\
P(\alpha^*)&=(P(\alpha))^*=0=0^*
\end{align}$$
### Operations
Most basic operations on complex numbers are fairly simple, we just treat $i$ like any algebraic term:
##### Addition
$$\begin{align}
(a+bi)+(c+di)&=(a+c)+(b+d)i
\end{align}$$
##### Subtraction
$$\begin{align}
(a+bi)-(c+di)&=(a-c)+(b-d)i
\end{align}$$
##### Multiplication
$$\begin{align}
(a+bi)(c+di)&=ac+bci+adi+bdi^{2} \\
&=(ac-bd)+(bc+ad)i
\end{align}$$
##### Division
Division is slightly different - we must _rationalise_ our denominator using the complex conjugate.
$$\begin{align}
\frac{a+bi}{c+di}&=\frac{a+bi}{c+di}\times \frac{(c+di)^{*}}{(c+di)^{*}} \\
&=\frac{(a+bi)(c-di)}{(c+di)(c-di)} \\
&=\frac{ac+bci-adi+bd}{c^{2}-d^{2}i^{2}} \\
&=\frac{ac+bci-adi+bd}{c^{2}+d^{2}} \\
&=\frac{ac+bd}{c^{2}+d^{2}}+\frac{bc-ad}{c^{2}+d^{2}}i
\end{align}$$
> [!info] You should never remember this! Just remember to rationalise your denominator
##### Equality
$$\begin{align}
a+bi=c+di\iff a=c \ \wedge\  b=d 
\end{align}$$
*Proof*:
$$\begin{align}
a+bi=c+di &\iff a-c=bi-di \\
&\iff(a-c)^{2}=-(b-d)^{2} \\
&\iff (a-c)^{2}+(b-d)^{2}=0 \\
&\iff a=c \ \wedge\  b=d
\end{align}$$
##### Square root
$$\begin{align}
\sqrt{ a+bi }=c+di \iff a+bi &=  (c+di)^{2} \\
&= c^{2}+2cdi -d ^{2} \\
\begin{cases}
a&=c^{2}-d^{2} \\
b&=2cd
\end{cases}
\end{align}$$
##### Conjugation
$$\begin{align}
(a+bi)^*&\equiv a-bi
\end{align}$$

##### Modulus
$$\begin{align}
|(a+bi)|&\equiv \sqrt{ (a+bi)(a+bi)^*} \\
&=\sqrt{  (a+bi)(a-bi)} \\
&=\sqrt{ a^{2}-b^{2} }
\end{align}$$
##### Argument
$$\begin{align}
\arg (a+bi)&\equiv \pi -\tan^{-1}\left( \frac{b}{a} \right)
\end{align}$$
### Argand Diagrams
The form $z=a+bi$ has two independent aspects: $\mathrm{Re}(z)=a$, and $\mathrm{Im}(z)=b$. We can thus associate $z$ with a point $Z=(a,b)$.

We refer to the $x$-axis as the Real axis, and the $y$-axis as the Imaginary axis. This is known as an Argand diagram.
##### Graphical operations
In this context, we can see that $\sqrt{ a^{2}+b^{2} }$ is the magnitude of the vector $\vec{OZ}$. This is called the modulus of $z$, $|z|$.

The direction of $\vec{OZ}$ is known as the argument of $z$ ($\arg z$). It is the angle made with the positive $x$-axis in the range $-\pi ^\mathrm{c}<\arg z\leq \pi ^\mathrm{c}$.
##### Polar form ($r\angle \theta$)
If $|z|=r$ and $\arg z =\theta$, $\mathrm{Re}(z)=r\cos \theta$ and $\mathrm{Im}(z)=r\sin \theta$.

We can thus represent $z$ as $r(\cos \theta+i\sin \theta)$ or $|z|e^{i\theta}$. Some common shorthands are $[r,\theta]$ and $r \text{ cis } \theta$.

> [!note]  This is related to $e^{i\pi}+1=0$
##### Link to geometry
###### Reflection across an axis
- The function $z\to z^*$ can be graphically represented as reflection across the Real axis
- The function $z\to -z^*$ can be graphically represented as reflection across the Imaginary axis
###### Loci
- The locus of points satisfying $\{ z:\mathrm{Re}(z)=k \}$ is a vertical line through $(k,0)$
- The locus of points satisfying $\{ z:\mathrm{\mathrm{Im}}(z)=k \}$ is a vertical line through $(0,k)$
###### Subtraction
- If $z_{1}$ corresponds to point $Z_{1}$ and $z_{2}$ to $Z_{2}$, $z_{2}-z_{1}$ can be represented by the vector $\vec{Z_{1}Z_{2}}$. $|z_{2}-z_{1}|$ is thus equivalent to the magnitude of $\vec{Z_{1}Z_{2}}$.
###### Circles
- The locus of points satisfying $\{z:|z-a|=r\}$ is a circle of radius $r$ and center $A$
*Proof*:
$$\begin{align}
z&\equiv x+yi \\
a&\equiv u+vi \\

|z-a|&=r \\
|z-a|^{2}&=r^{2} \\
(z-a)(z-a)^*&=r^{2} \\
(z-a)(z^*-a^*)&=r^{2} \\
zz^*-az^*-a^*z+aa^*&=r^{2} \\
x^{2}+y^{2}-ux-vy-i(xv-uy)-ux-vy-i(uy-xv)+u^{2}+v^{2}&=r^{2} \\
x^{2}+y^{2}-2(ux+vy)+u^{2}+v^{2}&=r^{2} \\
(x-u)^{2}+(y-v)^{2}&=r
\end{align}$$

###### Perpendicular bisection
- The locus of points satisfying $\{  z:|z-a|=|z-b|\}$ is the perpendicular bisector of the line $AB$, as it states that the magnitude of $\vec{AZ}$ must be equal to the magnitude of $\vec{BZ}$. 
*Proof*:
$$\begin{align}
|z-a|&=|z-b| \\
|z-a|^{2}&=|z-b|^{2} \\
(x-u_{1})^{2}+(y-v_{1})^{2}&=(x-u_{2})^{2}+(y-v_{2})^{2} \\
x^{2}-2u_{1}x+u_{1}^{2}+y^{2}-2v_{1}y+v_{1}^{2}&=x^{2}-2u_{2}x+u_{2}^{2}+y^{2}-2u_{2}y+v_{2}^{2} \\
-2u_{1}x+u_{1}^{2}-2v_{1}y+v_{1}^{2}&=-2u_{2}x+u_{2}^{2}-2v_{2}y+v_{2}^{2} \\
2u_{2}x-2u_{1}x+u_{1}^{2}+v_{1}^{2}&=2v_{1}y-2v_{2}y+u_{2}^{2}+v_{2}^{2} \\
x(2u_{2}-2u_{1})&=y(2v_{1}-2v_{2})+u_{2}^{2}-u_{1}^{2}+v_{2}^{2}-v_{1}^{2} \\
\frac{2u_{2}-2u_{1}}{2v_{1}-2v_{2}}x+\frac{u_{2}^{2}-u_{1}^{2}+v_{2}^{2}-v_{1}^{2}}{2v_{1}-2v_{2}}&=y \\
mx+c&=y
\end{align}$$
###### Half line
- The locus of points satisfying $\{ z:\arg(z-a)=\theta \}$ represents a half-line from $A$ at an angle $\theta$ to the positive Real axis. Note that since $\arg 0$ is undefined, this line does not begin at $a$.
*Proof*:
$$\begin{align}
z&=x+yi \\
a&=u+vi \\
\arg(z-a)&=\theta \\
\tan^{-1}\left( \frac{\mathrm{Im}(z-a)}{\mathrm{Re}(z-a)} \right)&=\theta \\
\tan^{-1}\left( \frac{y-v}{x-u} \right)&=\theta \\
\frac{y-v}{x-u}&=\tan \theta \\
y-v&=(x-u)\tan \theta \\
y-y_{1}&=m(x-x_{1})
\end{align}$$
###### Rotation
- Multiplying one complex value $z_{1}=r_{1}\text{cis }\theta_{1}$ by another $z_{2}=r_{2}\text{cis }\theta_{2}$ scales $OZ_{1}$ by a scale factor $r_{2}$ and rotates it by $\theta_{2}$. 
*Proof*:
$$\begin{align}
z_{1}z_{2}&=r_{1}r_{2}(\cos \theta_{1}+i\sin \theta_{1})(\cos \theta_{2}+i\sin \theta_{2}) \\
&=r_{1}r_{2}(\cos (\theta_{1}+\theta_{2})+i\sin(\theta_{1}+\theta_{2})) \\
&=r_{1}r_{2}\text{cis}(\theta_{1}+\theta_{2})
\end{align}$$
###### Equilateral triangles
Let distinct $a,b,c\in \mathbb{C}$ be represented by points $A$, $B$, $C$. Then $\triangle ABC$ is an equilateral triangle if and only if
$$\begin{align}
a^{2}+b^{2}+c^{2}-(ab+bc+ca)&=0
\end{align}$$
*Proof*:
$\triangle ABC$ is equilateral if and only if rotating $\vec{AB}$ by $\frac{2\pi}{3}^\mathrm{c}$ clockwise or anticlockwise gives $\vec{BC}$. We will consider the anticlockwise case first.

We know that [[261106 Complex numbers#Rotation|multiplication]] by $\omega =\text{cis} \left(\frac{2\pi}{3}^\mathrm{c}\right)=-\frac{1}{2}+\frac{\sqrt{ 3 }}{2}i$ will provide a rotation by $\frac{2\pi}{3}^\mathrm{c}$.

Note that $\omega^{2}=\text{cis} \left(\frac{4\pi}{3}^\mathrm{c}\right)=-\frac{1}{2}-\frac{\sqrt{ 3 }}{2}i=\omega^*=\omega^{-1}$, so $\omega^3=1$ and $1+\omega+\omega^{2}=0$.

This means that:
$$\begin{align}
c-b&=\omega(b-a) \\
0&=c-b-\omega b+\omega a \\
&=\omega a+(-1-\omega)b+c \\
&=\omega a+\omega^{2}b+c &\text{Using the above }1+\omega+\omega^{2}=0\implies -1-\omega=\omega^{2} \\
&=\omega^{3}a+\omega^{4}b+\omega^{2}c \\
&=a+\omega b+\omega^{2}c &\text{Using the above }\omega^{3}=1 \\
\end{align}$$

We now consider the clockwise case, where we rotate by $-\frac{2\pi}{3}^\mathrm{c}$.
$$\begin{align}
0&=a+\omega^{2}b+\omega^4c \\
&=a+\omega^{2}b+\omega c & \text{Using the above }\omega^{3}=1 \\
\end{align}$$

Thus for $\triangle ABC$ to be equilateral, $a+\omega b+\omega^{2}c=0$ or $a+\omega^{2}b+\omega c=0$:
$$\begin{align}
\implies 0&=(a+\omega b+\omega^{2}c)(a+\omega^{2}b+\omega c) \\
&=a^{2}+\omega^3b^{2}+\omega^3c^{2}+(\omega^{2}+\omega)ab+(\omega^{2}+\omega)bc+(\omega^{2}+\omega)ac \\
&=a^{2}+b^{2}+c^{2}+(\omega^{2}+\omega)(ab+bc+ca) \text{ Since }\omega^{3}=1 \\
&=a^{2}+b^{2}+c^{2}-(ab+bc+ca) \text{ Since }\omega^{2}+\omega+1=0\implies\omega^{2}+\omega=-1
\end{align}$$

### Inequalities
Consider $i>0$:
$$\begin{align}
i&>0 \\
\implies i^{2}&>0 \\
\implies -1&>0 \ \#
\end{align}$$
And $i<0$:
$$\begin{align}
i&<0 \\
\implies i\times i&>0\times i & \text{multiplying by negative means we must flip sign} \\
\implies -1&>0
\end{align}$$

### Examples
##### Example 1: Basic complex operations
Let $z=4-2i$ and $w=3+i$. Find $iz-2w$ and $wz$:
1. $$\begin{align}
iz-2w &= i(4-2i)-2(3+i) \\
&=4i-2(-1)-(6+2i) \\
&=4i+2-6-2i \\
&=2i-4
\end{align}$$
2. $$\begin{align}
wz&=(3+i)(4-2i) \\
&=12+4i-6i-2(-1) \\
&=14-2i
\end{align}$$
Show that $w^{*}z^{*}=(wz)^{*}$
$$\begin{align}
w^{*}z^{*}&=(3+i)^{*}(4-2i)^{*} \\
&=(3-i)(4+2i) \\
&=12-4i+6i-2(-1) \\
&=14+2i \\
 \\
(wz)^{*}&=(14-2i)^{*} \\
&=14+2i \\
& \\
14+2i&=14+2i \\
\therefore w^{*}z^{*}&=(wz)^{*}
\end{align}$$
Find $a\in \mathbb{R}$ such that $z+aw$ is imaginary.
$$\begin{align}
(4-2i)+a(3+i)&=4-2i+3a+ai \\
\text{For }z+aw& \text{ to be imaginary, } 4+3a=0 \\
4+3a&=0 \\
3a&=-4 \\
a&=-\frac{4}{3}
\end{align}$$
For $z+aw$ to be complex, $a\neq-\frac{4}{3 } \text{ or } 2$, or $a\neq\frac{1\pm5}{3}$.
Find $a\in \mathbb{C}$ such that $z+aw\in i\mathbb{R}$
$$\begin{align}
(4-2i)+a(3+i)&=4-2i+(x+yi)(3+i) \\
&=4-2i+3x+3yi+xi-y \\
&=(4+3x-y)+(3y+x -y)i \\
4+3x-y&=0 \\
y&=3x-4 \\
a&\in \{ x\in \mathbb{R},x+3xi-4i \}
\end{align}$$
##### Example 2: Conjugation
Solve $4(z+i)=1+(3-2i)z^{*}$
$$\begin{align}
4(z+i)&=1+(3-2i)z^{*} \\
4z+4i&=1+3z^{*}-2z^{*}i \\
4(a+bi)+4i&=1+3(a-bi)-2(a-bi)i \\
4a+4bi+4i&=1+3a-3bi-2ai-2b \\
&\begin{cases}
4a&=1+3a-2b \\
4bi+4i&=-3bi-2ai
\end{cases} \\
4a&=1+3a-2b \\
a&=1-2b \\
\implies 4bi+4i&=-3bi-2(1-2b)i \\
4b+4&=-3b-2+4b \\
4b+4&=b-2 \\
3b&=-6 \\
&\boxed{b=-2} \\
\implies a&=1-2(-2) \\
&=1-5 \\
&\boxed{a=-5} \\
z&=5-2i
\end{align}$$
##### Example 3: Linear systems of equations with complex solutions
Solve $\begin{cases}(2-i)s+3z&=-4+6i \\ 5s+(2+3i)z&=-2 \end{cases}$
$$\begin{align}
&\begin{cases}
s(2-i)+3z&=-4+6i \\
5s+(2+3i)z&=-2
\end{cases} \\
s(2-i)+3z&=-4+6i \\
2(a+bi)-i(a+bi)+3(x+yi)&=-4+6i \\
2a+2bi-ai-b+3x+3yi&=-4+6i \\
\begin{cases}
2a-b+3x&=-4 \\
2b-a+3y&=6
\end{cases} \\
5s+(2+3i)z&=-2 \\
5(a+bi)+(2+3i)(x+yi)&=-2 \\
5a+5bi+2x-3y+2yi+3xi &=-2 \\
\begin{cases}
2a-b+3x&=-4 \\
2b-a+3y&=6 \\
5a+2x-3y&=-2 \\
5b+2y+3x&=0
\end{cases} \\
\dots
\end{align}$$
##### Example 4: Square root of a complex number
Find $\sqrt{ 3-4i }$
$$
	\begin{align}
	z^{2}&=a^{2}-b^{2}+2abi \\
&\begin{cases}
a^{2}-b^{2}&=3 \\
2ab&=-4
\end{cases} \\
a^4-a^{2}b^{2}&=3a^{2} \\
a^4-\left( \frac{2ab}{2} \right)^{2}&=3a^{2} \\
a^4-4&=3a^{2} \\
a^4-3a^{2}-4&=0 \\
(a^{2}-4)(a^{2}+1)&=0 \\
a^{2}&\in \{ 4, -1 \} \\
\text{However for }z\in \mathbb{C}, a&\in \mathbb{R} \\
\therefore a&=\pm \sqrt{ 4 } \\
&=\pm 2 \\
\implies b&=-\frac{4}{2(\pm_{2})} \\
&\in \left\{  -\frac{4}{4}, -\frac{4}{-4}  \right\} \\ \\
\therefore z&=2-i \text{ or }-2+i
	\end{align}
$$
##### Example 5: Complex solutions to a complex quadratic
Solve $z^{2}+(-5+i)z+8-i=0$
$$\begin{align}
z^{2}+z(-5+i)+(8-i)&=0 \\
z&=\frac{-(-5+i)\pm \sqrt{ (-5+i)^{2}-4(1)(8-i) }}{2(1)} \\
&=\frac{(5-i)\pm \sqrt{ (25-10i-1)-32+4i }}{2} \\
&=\frac{5-i}{2}\pm \frac{\sqrt{ -8-6i }}{2} \\
\text{let }s&=\sqrt{ -8-6i } \\
s^{2}&=-8-6i \\
(a+bi)^{2}&=-8-6i \\
&\begin{cases}
a^{2}-b^{2}&=-8 \\
ab&=-3
\end{cases} \\
a^{2}-b^{2}&=-8 \\
a^4-a^{2}b^{2}&=-8a^{2} \\
a^4-(-3)^{2}&=-8a^{2} \\
a^4-9&=-8a^{2} \\
a^4+8a^{2}-9&=0 \\
a^{2}&=1 \text{ or }-9\\
a&=\pm 1 \text{ (for }s\in \mathbb{C}, a\in \mathbb{R}\text{. therefore }a^{2}\neq-9\text{)}\\
\implies b&= -\frac{3}{1} \text{ or } -\frac{3}{-1} \\
&=\pm 3 \\
\implies s &=-1+3i \text{ or } 1-3i \\ \\
\therefore z&=\frac{5-i}{2}\pm \frac{-1+3i}{2} \text{ or } \frac{5-i}{2}\pm \frac{1-3i}{2} \\
&=2+i\text{ or } 3-2i \text{ or } 3-2i \text{ or } 2+i \\
&=2+i \text{ or }3-2i
\end{align}$$

##### Example 6: Complex solutions to a cubic
Show that $3-i$ is a root of $P(z)=z^3-3z^{2}-8z+30$ and hence find other roots
$$\begin{align}
P(3-i)&=(3-i)^3-3(3-i)^{2}-8(3-i)+30 \\
&=3^{3}+3(3^{2})(-i)+3(3^1)(-i)^{2}+(-i)^{3}-3(3^{2}-6i+i^{2})-8(3-i)+30 \\
&=27-27i-9+i-27+18i+3-24+8i+30 \\
&=27-9-27+3-24+30-27i+18i+i+8i \\
&=0 \\
\implies 3-i& \text{ is a root of }P(z) \\
\implies (3-i)^*&= 3+i \text{ is also a root of }P(z) \quad \boxed{\text{Conjugate root theorem}} \\
 \\
\end{align}$$
Method A:
$$\begin{align}
(z-(3-i))(z-(3+i))&=z^{2}-(3-i+3+i)z+(3-i)(3+i) \\
&=z^{2}-6z+10 \\
 \\
\implies P(z)&=(z^{2}-6z+10)(z+a) \\
&=(z^{2}-6z+10)(z+3) \\
\implies 3& \text{ is a root of }P(z)
\end{align}$$
Method $B$:
$$\begin{align}
\alpha&=3-i \\
\beta&=3+i \\
-\alpha\beta\gamma&=30 \\
\implies\gamma &=\frac{30}{-(3+i)(3-i)} \\
&=\frac{30}{-10} \\
&=-3
\end{align}$$

##### Example 7: Complex solutions to a quartic
Given that $2+3i$ is a root of $P(z)=z^4-2z^3+10z^{2}+6z+65$, solve the equation.

$$\begin{align}
P(2+3i)&=0 \iff P((2+3i)^*) =0 \quad \boxed{\text{Conjugate root theorem}} \\
\implies P(2-3i)&=0 \\
 \\
\therefore (z-(2-3i))(z-(2+3i))&|P \\
(z-(2-3i))(z-(2+3i))&=z^{2}-(2-3i)z-(2+3i)z+(2-3i)(2+3i) \\
&=z^{2}-2z+3zi-2z-3zi+4+9 \\
&=z^{2}-4z+13 \\
\implies(z^{2}-4z+13)&|P \\
\end{align}$$

 ![InkDrawing](<Ink/Drawing/2026.11.12 - 11.40am.svg>) [Edit Drawing](https://youtu.be/2arL1jh8ihA?type=inkDrawing&width=500&aspectRatio=1.778&viewBoxX=0&viewBoxY=0&viewBoxW=2000&viewBoxH=1125)
$$\begin{align}
\therefore (z^{2}+2z+5)&|P \\
z^{2}+2z+5&=0 \\
z&= \frac{-2\pm \sqrt{ 2^{2}-4(1)(5) }}{2(1)}\\
&= \frac{-2\pm \sqrt{ -16 }}{2}\\
z&=-1\pm 2i \\
\end{align}$$
##### Example 8: Argument and modulus
1. Given $z=2+i$, $w=2-i$, find $|z|$, $|w|$, $\arg z$ and $\arg w$:

$$\begin{align}
|z|&=\sqrt{ zz^* } \\
&=\sqrt{ 2^{2}-1^{2} } \\
&=\sqrt{ 3 } \\
|w|&=\sqrt{ ww^* } \\
&=\sqrt{ 2^{2}-(-1)^{2} } \\
&=\sqrt{ 5 } \\
 \\
\arg z&=\pi-\tan^{-1} \left( \frac{1}{2} \right) \\
&=0.14758\pi^\mathrm{c} \\
\arg w&=\pi-\tan^{-1} \left( -\frac{1}{2} \right) \\
&=\pi-0.14758\pi ^\mathrm{c}
\end{align}$$
2. Find $|\sqrt{ 3 }+i|$ and $\arg (\sqrt{ 3 }+i)$
$$\begin{align}
|\sqrt{ 3 }+i| &= \sqrt{ (\sqrt{ 3 })^{2}+1^{2} } \\
&=2 \\
\arg z &= \tan^{-1}\left( \frac{1}{\sqrt{ 3 }} \right)=\frac{\pi}{6} \\
\therefore \sqrt{ 3 }+i&=2\text{ cis }\frac{\pi}{6}
\end{align}$$
##### Example 9: Inequalities
State the geometric meaning of each intersected set:
$$\begin{align}
\{ z:\mathrm{Re}(z)\geq 1 \} \cap \left\{  z:\arg(z-1-i)\geq \frac{\pi}{4}  \right\} \cap \{ z:|z-2-2i|< 2\sqrt{ 2 } \}  \\
\cap\  \{ z:|z| \geq |z-3-3i| \} \\
\end{align}$$
1. $x\geq 1$
2. $(x,y)$ is above or on the half line $y=x$ where $x>1$
3. $(x,y)$ is inside the circle $(x-2)^{2}+(y-2)^{2}=2\sqrt{ 2 }$
4. $(x,y)$ is above or on the line $y=-x+3$

```desmos-graph
left=0
bottom=0
---
x<1 | #f0f0f0
y< -x+3 | #f0f0f0
y<x | #f0f0f0
(x-2)^2+(y-2)^2>=2*\sqrt{2} | #f0f0f0
(1.5,1.5) | #f0f0f0 | label:(1.5, 1.5)
(1,2) | #f0f0f0 | label:(1,2)
(1,2+\sqrt{2*\sqrt{2}-1}) | #f0f0f0
```

##### Example 10: Loci
Given $w_{1}=3+2i$ and $w_{2}=-3+2i$. Describe the loci of $z$ if
1. $\frac{z-w_{1}}{z-w_{2}}\in \mathbb{R}$
Let $z=a+bi$
$$\begin{align}
\frac{z-w_{1}}{z-w_{2}}\in \mathbb{R} \implies& \frac{(a-3)+(b-2)i}{(a+3)+(b-2)i}\times \frac{a+3-(b-2)i}{a+3-(b-2)i}\in \mathbb{R} \\
=&\frac{(a-3)(a+3)+(b-2)^{2}+(a-3)(2-b)i+(a+3)(b-2)i}{(a+3)^{2}+(b-2)^{2}} \\
=&\frac{(a^{2}-9)+(b^{2}-4b+4)+(3b+2a-6)i+(3b-2a-6)i}{a^{2}+6a+9+b^{2}-4b+4} \\
=& \frac{a^{2}+b^{2}-4b-5-12i+6bi}{a^{2}+b^{2}+6a-4b+13} \\
\implies \frac{6b-12}{a^{2}+b^{2}+6a-4b+13}=&\ 0 \\
\implies 6b-12 =& \ 0 \\
\therefore b =& \ 2
\end{align}$$
2. $\frac{z-w_{1}}{z-w_{2}}\in \mathbb{I}$ (a geometric interpretation)
$$\begin{align}
\frac{z-w_{1}}{z-w_{2}}\in \mathbb{I} \implies \arg(z-w_{1})-\arg(z-w_{2})&=\pm\frac{\pi}{2} \\
\implies \angle W_{1}ZW_{2}&=\frac{\pi}{2}
\end{align}$$
```desmos-graph
x^2+(y-2)^2=3^2 |#fd96a9
y=2 |#fd96a9
a = 1
b = \sqrt{3^2 - a^2} + 2
(y-2)/(b-2)=(x+3)/(a+3) | #f6637f
(y-2)/(b-2)=(x-3)/(a-3) | #f6637f
```
$$\begin{align}
\therefore z\in \{  x\in \mathbb{R}:(\sqrt{ 9-x^{2} }+xi) \}
\end{align}$$
##### Example 11: $|z-2-4i|=5$. Find the maximum and minimum values of $|z|$
 
 ![InkDrawing](<Ink/Drawing/2026.11.27 - 10.24am.svg>) [Edit Drawing](https://youtu.be/2arL1jh8ihA?type=inkDrawing&width=500&aspectRatio=1.778&viewBoxX=0&viewBoxY=0&viewBoxW=2000&viewBoxH=1125)

We know that the minimum and maximum values of $|z|$ must lie on a diameter, since they must be as far apart as possible while still lying on our circle.



