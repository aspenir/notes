1. Given $f(x)=3x^{2}-5x-2$, find $f'(x)$
$$\begin{align}
f(x)&=3x^{2}-5x-2 \\
f'(x)&=6x-5
\end{align}$$
2. It is given that $\frac{dy}{dx}=x^{2}-4+\frac{4}{x^{2}}$ where $x>0$, find $\frac{d^{2}y}{dx^{2}}$
$$\begin{align}
\frac{dy}{dx}&=x^{2}-4+\frac{4}{x^{2}} \\
\frac{d^{2}y}{dx^{2}}&=2x-\frac{8}{x^3}
\end{align}$$
3. Differentiate $2x^4+\frac{3}{x}$ wrt. $x$
$$\begin{align}
\frac{d}{dx}\left(2x^4
+\frac{3}{x}\right)&=8x^3-\frac{3}{x^{2}}\end{align}$$
4. 
a. Given that $f(x)=2x^3-x^{2}+x\sqrt{ x }+5$, find $f'(x)$
$$\begin{align}
f(x)&=2x^3-x^{2}+x^{1.5}+5 \\
f'(x)&=6x^{2}-2x+1.5x^{0.5} \\
&=6x^{2}-2x+\frac{3}{2}\sqrt{ x }
\end{align}$$
b. Find the gradient of the curve $y=f(x)$ at the point where $x=4$
$$\begin{align}
f'(4)&=6(4)^{2}-2(4)+\frac{3}{2}\sqrt{ 4 } \\
&=6\times 16-8+3 \\
&=91
\end{align}$$
5. 
a. Given that $y=x(x^{2}+4)$, find $\frac{dy}{dx}$
$$\begin{align}
y&=x(x^{2}+4) \\
&=x^3+4x \\
\implies \frac{dy}{dx}&=3x^{2}+4
\end{align}$$
$b$. Find the tangent in form $y=mx+c$ at $x=1$
$$\begin{align}
\frac{dy}{dx}\Big\vert_{x=1}&=3(1)^{2}+4 \\
&=7 \\
\implies 7(1)+c&=1^3+4(1) \\
7+c&=5 \\
c&=-2 \\
\therefore y&=7x-2
\end{align}$$
6. Differentiate $y=2x^3$ via first principles
$$\begin{align}
\frac{dy}{dx}&=\lim_{ \delta x \to 0 } \frac{2(x+\delta x)^3-2x^3}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{2(x^3+3x^2\delta x+3x\delta x^{2}+\delta x^3)-2x^3}{\delta x} \\
&=\lim_{ \delta \to 0 } \frac{6x^{2}\delta x+3x\delta x^{2}+2\delta x^3}{\delta x} \\
&=\lim_{ \delta \to 0 } 6x^{2}+3x\delta x+2\delta x^2 \\
&=6x^{2}+3x(0)+2(0)^2 \\
&=6x^{2}
\end{align}$$
7. Determine the set of values of $x$ for which $2x^3+5x^{2}-4x$ is decreasing
$$\begin{align}
2x^{3}+5x^{2}-4x\text{ is decreasing }&\iff f'(x)<0 \\
 \\
\frac{d}{dx}2x^3+5x^{2}-4x&=6x^{2}+10x-4 \\
\implies 6x^{2}+10x-4&<0 \\
\text{Find critical points}: \\
6x^{2}+10x-4&=0 \\
x&=\frac{-10\pm \sqrt{ 10^{2}-4(6)(-4) }}{2(6)} \\
&=\frac{-10\pm 14}{12} \\
&=\frac{1}{3} \text{ or }-2 \\
6x^{2}+10x-4 &\text{ has a positive }x^{2} \text{ coefficient, meaning} \\
-2<x<\frac{1}{3}
\end{align}$$
8. Consider a triangle $PQR$ with $PQ=(12-x) \mathrm{cm}$, $QR=x\mathrm{cm}$ and an angle $PQR=90^\circ$. The area of triangle is $A\mathrm{cm}^{2}$.
a. Show that $A=6x-\frac{1}{2}x^{2}$
$$\begin{align}
A&=\frac{1}{2}ab\sin C \\
&=\frac{1}{2}PQ \times QR \sin PQR \\
&=\frac{1}{2}(12-x)(x)\sin PQR \\
&=\frac{1}{2}x(12-x) \\
&=6x-\frac{1}{2}x^{2}
\end{align}$$
$b$. Find $\frac{dA}{dx}$
$$\begin{align}
A&=6x-\frac{1}{2}x^{2} \\
\frac{dA}{dx}&=6-\frac{1}{2}(2x) \\
&=6-x
\end{align}$$
$c$. Hence find the greatest possible area of $PQR$
$$\begin{align}
6-x&=0 \\
x&=6 \\
 \\
\text{For }x&=6 \text{ to be a maximum, } \frac{d^2A}{dx^{2}}<0 \\
\frac{d^2A}{dx^{2}}&=\frac{d}{dx} \frac{dA}{dx} \\
&=\frac{d}{dx}(6-x) \\
&=-1
\therefore x=6 \text{ is a maximum} \\
\therefore A &= 6x-\frac{1}{2}x^{2} \\
&=6(6)-\frac{1}{2}(6)^{2} \\
&=36-18 \\
&=18
\end{align}$$
9. A curve $C$ has the equation $y=2x^3-12x^{2}+18x+2$
a. Find the values of $x$ such that $C$ is concave or convex 

Concave:
$$\begin{align}
y''&<0 \\
y'&=\frac{d}{dx} (2x^{3}-12x^{2}+18x+2) \\
&=6x^{2}-24x+18 \\
\implies y''&=\frac{d}{dx}(6x^{2}-24x+18) \\
&=12x-24 \\
\implies 12x-24&<0 \\
12x&<24 \\
x&<2
\end{align}$$
Convex:
$$\begin{align}
y''&>0 \\
y'&=\frac{d}{dx} (2x^{3}-12x^{2}+18x+2) \\
&=6x^{2}-24x+18 \\
\implies y''&=\frac{d}{dx}(6x^{2}-24x+18) \\
&=12x-24 \\
\implies 12x-24&>0 \\
12x&>24 \\
x&>2
\end{align}$$
$b$. Find the point of inflection
$$\begin{align}
y''&=0 \\
\implies 12x-24&=0 \\
12x&=24 \\
x&=2 \\
y&=2x^3-12x^{2}+18x+2 \\
&=2(2)^3-12(2)^{2}+18(2)+2 \\
&=6 \\
(2,6)
\end{align}$$
$c$. Determine whether this point is stationary
$$\begin{align}
y'&=6(2)^{2}-24(2)+18 \\
&=24-48+18 \\
&=-6 \\
\therefore & \text{ our point is not stationary}
\end{align}$$
10. 
a. Given that $y=x^3-6x^{2}+9x+2$, find $\frac{dy}{dx}$
$$\begin{align}
\frac{dy}{dx}&=\frac{d}{dx}x^3-6x^{2}+9x+2 \\
&=3x^{2}-12x+9
\end{align}$$
$b$. Hence find the stationary points of the curve and determine their characteristics
$$\begin{align}
3x^{2}-12x+9&=0 \\
x&=\frac{12\pm \sqrt{ 144-4(3)(9) }}{2(3)} \\
&=\frac{12\pm 6 }{6} \\
&=1 \text{ or }3
\end{align}$$
$c$. The tangent to the curve at $(a,b)$ is parallel to the tangent at $(-1,-14)$. Show that the distance between $(a,b)$ and $(-1,-14)$ is $6\sqrt{ 37 }$.
$$\begin{align}
y'&=3(-1)^2-12(-1)+9 \\
&=3+12+9 \\
&=24 \\
\implies24&=3x^{2}-12x+9 \\
0&=3x^{2}-12x-15 \\
x&=\frac{12\pm \sqrt{ 12^{2}-4(3)(-15) }}{2(3)} \\
&=\frac{12\pm 18}{6} \\
&=-1 \text{ or }5
 \\
\implies y&=(5)^3-6(5)^{2}+9(5)+2 \\
&=22 \\
 \\
\sqrt{ (22--14)^{2}+(5--1)^{2} }&=\sqrt{ 1332 } \\
&=\sqrt{ 36 }\sqrt{ 37 } \\
&=6\sqrt{ 37 }
\end{align}$$
