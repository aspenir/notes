### Motivation
Consider a curve $y=f(x)$ at a point $A=(x,y)$. How could we find a gradient of $f$ at $A$?

Normally we would draw a chord line $AA'$ such that $A'=(x+\delta x,y+\delta y)$ - another point on $f$. This chord's gradient will approximate the gradient of $f$ at $A$

$$\begin{align}
m_{AB}\approx \frac{\delta x}{\delta y} \\
\end{align}$$
Note that $y=f(x)$ at $A$, and at $B$, $y=f(x+\delta x)$, so
$$\begin{align}
\frac{\delta y}{\delta x}&= \frac{f(x+\delta x)-f(x)}{\delta x}
\end{align}$$
This estimation improves as $\delta x$ tends toward $0$. If this limit exists, our function is _differentiable_ at $A$ like so:
$$\begin{align}
f'(x)=\frac{d}{dx}f(x)=\lim_{ \delta x \to 0 }  \frac{f(x+\delta x)-f(x)}{\delta x}
\end{align}$$
This is known as _differentiation from first principles_.
### Differentiating many times
We can consider differentiation a function itself - we input a function $f(x)$ and receive a new function $f'(x)$; a function from a set of differentiable functions $C^1(\Omega)$ (see [[Function spaces|here]]) to the set of functions $F$:
$$\begin{align}
\frac{d}{dx}:C^1(\Omega)\to F
\end{align}$$
This means we can find derivatives of derivatives:
$$\begin{align}
\frac{d}{dx}\left( \frac{d}{dx}(f(x)) \right)&=\frac{d^{2}}{dx^{2}}(f(x))=\frac{d^2f}{dx^2}=f''(x)
\end{align}$$
### Uses
##### Stationary and oblique points
We know that if $f'(x)>0$, $f(x)$ is increasing, if $f'(x)<0$, $f(x)$ is decreasing, and if $f'(x)=0$, $f(x)$ is stationary.

Stationary points come in three different kinds:
- Maxima - these are the largest local values of $f(x)$: $f''(x)<0$
- Minima - these are the smallest local values of $f(x)$: $f''(x)>0$
- Inflection - where the curve has been going in a direction, then becomes stationary, and then continues to increase: $f''(x)=0$

Note that if $f'(x)\neq 0$, $f''(x)$ can still equal $0$. This is an _oblique_ point.

##### Concavity and convexity
The sign of $f''(x)$ indicates another fact about the characteristic of our function;

If $f''(x)>0$, our function is _convex_ at $x$, and $f''(x)<0$, our function is _concave_ at $x$:
###### Example:
```desmos-graph
f(x)=x^3 | #fd96a9
f''(x) | #4a4a4f
```
When $x<0$, $x^3$ is concave and $x>0$, $x^3$ is convex.
### Examples
##### Example 1: Differentiating some common functions from first principles
$$\begin{align}
\frac{d}{dx}kx+c&=\lim_{ \delta x \to 0 } \frac{f(x+\delta x)-f(x)}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{k(x+\delta x)+c-kx-c}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{k(\delta x)}{\delta x} \\
&=k
\end{align}$$
$$\begin{align}
\frac{d}{dx}x^{2}&=\lim_{ \delta x \to 0 } \frac{f(x+\delta x)-f(x)}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{(x+\delta x)^{2}-x^{2}}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{2x\delta x +\delta x^{2}}{\delta x} \\
&=\lim_{ \delta x \to 0 } 2x +\delta x \\
&=2x
\end{align}$$
$$\begin{align}
\frac{d}{dx}x^n&=\lim_{ \delta x \to 0 } \frac{f(x+\delta x)-f(x)}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{(x+\delta x)^n-x^n}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{\sum_{m=0}^n \left(\binom{n}{m}x^m\delta x^{n-m}\right)-x^n}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{\sum_{m=0}^{n-1} \left(\binom{n}{m}x^m\delta x^{n-m}\right)}{\delta x} \\
&=\lim_{ \delta x \to 0 }\sum_{m=0}^{n-1} \left(\binom{n}{m}x^m\delta x^{n-m-1}\right)\\
&=\binom{n}{n-1}x^{n-1} \\
&=nx^{n-1}
\end{align}$$
>[!note] This applies to all $n\in \mathbb{R}$, however our proof only holds for $n\in \mathbb{N}$!

$$\begin{align}
\frac{d}{dx} af(x)&=\lim_{ \delta x \to 0 } \frac{f(x+\delta x)-f(x)}{\delta x} \\
&=\lim_{ \delta x \to 0 }  \frac{af(x+\delta x)-af(x)}{\delta x} \\
&=\lim_{ \delta x \to 0 }  a\left(\frac{f(x+\delta x)-f(x)}{\delta x}\right) \\
&=a\lim_{ \delta x \to 0 }  \frac{f(x+\delta x)-f(x)}{\delta x} \\
&=af'(x)
\end{align}$$
$$\begin{align}
\frac{d}{dx}f(x)+g(x)&= \lim_{ \delta x \to 0 } \frac{f(x+\delta x)+g(x+\delta x)-(f(x)+g(x))}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{f(x+\delta x)-f(x)}{\delta x}-\frac{g(x+\delta x)-g(x)}{\delta x} \\
&=\lim_{ \delta x \to 0 } \frac{f(x+\delta x)-f(x)}{\delta x}-\lim_{ \delta x \to 0 } \frac{g(x+\delta x)-g(x)}{\delta x} \\
&=f'(x)+g'(x)
\end{align}$$

##### Example 2: Find $f'(3)$ for $f(x)=\frac{1}{3}x^3-5x+12$
$$\begin{align}
f(x)&=\frac{1}{3}x^3-5x+12 \\
f'(x)&=\frac{d}{dx}\left( \frac{1}{3}x^3 -5x+12\right) \\
&=\frac{d}{dx}\left( \frac{1}{3}x^3 \right)+\frac{d}{dx}(-5x)+\frac{d}{dx}(-12) \\
&=\frac{1}{3}\frac{d}{dx}\left(x^3 \right)-5\frac{d}{dx}(x) \\
&=\frac{1}{3}(3x^2)-5 \\
&=x^{2}-5 \\
\implies f'(3)&=4
\end{align}$$
##### Example 3: Find where $y=x^3-6x^{2}$ is convex
$$\begin{align}
y&=x^3-6x^{2} \\
\implies y'&=3x^{2}-12x \\
\implies y''&=6x-12 \\
\therefore 6x-12&>0 \\
6x&>12 \\
x&>2
\end{align}$$
##### Example 4: Sketching a function with an asymptote
$$\begin{align}
y&=\sqrt{ x }+\frac{1}{3}x^{-\frac{3}{2}} \\
&=x^\frac{1}{2}+\frac{1}{3}x^{-\frac{3}{2}} \\
y'&=\frac{1}{2}x^{-\frac{1}{2}}- \frac{1}{2}x^{-\frac{5}{2}} \\
0&=\frac{1}{2}x^{-\frac{1}{2}}- \frac{1}{2}x^{-\frac{5}{2}} \\
&=x^{2}-1 \\
x&=\pm 1 \\
y''&=-\frac{1}{4}x^{-\frac{3}{2}}+\frac{5}{4}x^{-\frac{7}{2}} \\
y''\Big\vert_{x=1}&=1 \\
y''\Big\vert_{x=-1}&=-\frac{1}{4}(-i)+\frac{5}{4}(-i) \\
&=\frac{i}{4}-\frac{5i}{4} \\
&=-\frac{4i}{4} \\
&=-i \\
y\Big\vert_{x=1}&=\sqrt{ 1}+\frac{1}{3}\left( \frac{1}{\sqrt{ 1 }}\right)^3 \\
&=1+\frac{1}{3} \\
&=\frac{4}{3} \\
0&=-\frac{1}{4}x^{-\frac{3}{2}}+\frac{5}{4}x^{-\frac{7}{2}} \\
x^{2}-5&=0 \\
x&=\sqrt{ 5 }
\end{align}$$

 ![InkDrawing](<Ink/Drawing/2026.11.20 - 10.03am.svg>) [Edit Drawing](https://youtu.be/2arL1jh8ihA?type=inkDrawing&width=500&aspectRatio=1.778&viewBoxX=0&viewBoxY=0&viewBoxW=2000&viewBoxH=1125)
##### Example 7: Consider a closed, right circular cylinder of base radius $r \text{ cm}$, height $h \text{ cm}$ has a volume of $54\pi \text{ cm}^3$. Show that the total surface area $S$ is given by $S=\frac{108\pi}{r}+2\pi r^{2}$ and use this to determine the minimum surface area:
$$\begin{align}
V&= \pi r^{2}h\\
54\pi&= \pi r^{2}h \\
54&=r^{2}h \\ 
h&=\frac{54}{r^{2}} \\
S&=2\pi rh+2\pi r^{2} \\
&=2\pi r\left( \frac{54}{r^{2}} \right)+2\pi r^{2} \\
&=\frac{108\pi r}{r^{2}}+2\pi r^{2} \\
&=\frac{108\pi}{r}+2\pi r^{2}
 \\
 \\
S&=108\pi r^{-1}+2\pi r^{2} \\
S'&=-108\pi r^{-2}+4\pi r \\
S''&=216\pi r^{-3}+4\pi \\
0&=-108\pi r^{-2}+4\pi r \\
108\pi r^{-2}&=4\pi r \\
108r^{-3}&=4 \\
r^3&=\frac{108}{4} \\
&=27 \\
r&=3 \\
S''&=\frac{216\pi}{27}+4\pi \\
&=12\pi \\
&>0 \implies \text{this is a local minima } \\
\implies h&=\frac{54}{9} \\
&=6 \\
\implies S&=\frac{108\pi}{3}+2\pi(3)^{2} \\
&=54\pi
\end{align}$$


