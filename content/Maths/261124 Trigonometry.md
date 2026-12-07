> [!note] This document will use only [[261105 Radians|radians]] to avoid ambiguity
### Extending beyond acute angles
Trigonometry, classically derived from right angled triangles ($0^\mathrm{c}<\theta< \frac{\pi}{4}^\mathrm{c}$), can be expanded to many other domains. Consider the unit circle $x^{2}+y^{2}=1$:
```desmos-graph
top = 1; bottom = -1;
left = -1; right = 1;
width = 300;
height = 300;
---
x^2+y^2=1 | #57b4a0
t_h = \pi / 4
a_x = \cos{t_h}
a_y = \sin{t_h}
y = a_y | dashed | #d6ccd3
x = a_x | dashed | #d6ccd3
y = - a_y | dashed | #d6ccd3
x = - a_x | dashed | #d6ccd3
y = x\tan{t_h} | #fd96a9
y = x (-\tan{t_h}) | #fd96a9
```
We can see in the first quadrant, $x=\cos \theta$, $y=\sin \theta$. Thus we can define $\cos \theta$ and $\sin \theta$ for non-acute angles as the values of $x$ and $y$ respectively:

$$\begin{align}
\cos \theta &= \cos -\theta&-\cos \theta=\cos(\pi ^\mathrm{c}-\theta) \\
\sin \theta &= \sin -\theta&-\sin \theta=\sin(\pi ^\mathrm{c}-\theta) \\
\end{align}$$
##### Periodicity
Because of this, these functions are periodic:
$$\begin{align}
\cos \theta &= \cos(2\pi ^\mathrm{c}+\theta) \\
\sin \theta &= \sin(2\pi ^\mathrm{c}+\theta)
\end{align}$$
And thus $\tan \theta$ is also periodic:
$$\begin{align}
\frac{\sin(\pi ^\mathrm{c}+\theta)}{\cos(\pi ^\mathrm{c}+\theta)}&=\frac{-\sin\theta}{-\cos \theta} \\
\frac{\sin(\pi ^\mathrm{c}+\theta)}{\cos(\pi ^\mathrm{c}+\theta)}&=\frac{\sin \theta}{\cos \theta} \\
\tan (\pi ^\mathrm{c}+\theta)&=\tan\theta
\end{align}$$
and also $\tan -\theta=-\tan \theta$.
##### Graphs
This allows us to define our three elementary trig functions except for $\tan \left(\frac{2n+1}{2}\pi\right), n\in \mathbb{Z}$:
$\sin x:$
```desmos-graph
left=-7*pi
right = 7*pi
bottom = -2*pi
top = 2*pi
width = 700
height = 200
---
y=\sin x | #fd96a9
```
$\cos x:$
```desmos-graph
left=-7*pi
right = 7*pi
bottom = -2*pi
top = 2*pi
width = 700
height = 200
---
y=\cos x | #fd96a9
```
$\tan x$:
```desmos-graph
left=-7*pi
right = 7*pi
bottom = -2*pi
top = 2*pi
width = 700
height = 200
---
y= \tan x | #fd96a9
```
Therefore,
$$\begin{align}
-\frac{\pi}{2}^\mathrm{c}&\leq \sin^{-1} x \leq \frac{\pi}{2}^\mathrm{c} \\
0^\mathrm{c}&\leq \cos^{-1} x \leq \pi ^\mathrm{c} \\
-\frac{\pi}{2}^\mathrm{c}&< \sin^{-1} x < \frac{\pi}{2}^\mathrm{c}
\end{align}$$
We can also see that $\sin \theta=\cos \left(\theta-\frac{\pi}{2}\right)$.
### Reciprocal functions
There is some ambiguity over the inverse function notation $\sin^{-1}(\theta)$ and the exponent notation $\sin^{n}(x)$, so we define additional names for reciprocal variations of our elementary trig functions, called the _secant_, the _cosecant_ and _cotangent_:
$$\begin{align}
\sec \theta&=\frac{1}{\cos \theta}, &\theta&\neq \frac{2k+1}{2}\pi, k\in \mathbb{Z} \\
\csc \theta&=\frac{1}{\sin \theta}, &\theta&\neq k\pi, k\in \mathbb{Z} \\
\cot \theta&=\frac{1}{\tan \theta}=\frac{\cos \theta}{\sin \theta}, &\theta&\neq k\pi, k\in \mathbb{Z}
\end{align}$$
We can also graph these reciprocal functions, albeit they are alot more discontinuous than our three elementary functions.
$\sec x$:
```desmos-graph
left=-7*pi
right = 7*pi
bottom = -2*pi
top = 2*pi
width = 700
height = 200
---
y= \sec x | #fd96a9
x = \pi/2 | #aaa5a5 | dashed
x = 3\pi/2 | #aaa5a5 | dashed
x = 5\pi/2 | #aaa5a5 | dashed
x = 7\pi/2 | #aaa5a5 | dashed
x = 9\pi/2 | #aaa5a5 | dashed
x = 11\pi/2 | #aaa5a5 | dashed
x = 13\pi/2 | #aaa5a5 | dashed
x = -\pi/2 | #aaa5a5 | dashed
x = -3\pi/2 | #aaa5a5 | dashed
x = -5\pi/2 | #aaa5a5 | dashed
x = -7\pi/2 | #aaa5a5 | dashed
x = -9\pi/2 | #aaa5a5 | dashed
x = -11\pi/2 | #aaa5a5 | dashed
x = -13\pi/2 | #aaa5a5 | dashed
```
$\csc x$:
```desmos-graph
left=-7*pi
right = 7*pi
bottom = -2*pi
top = 2*pi
width = 700
height = 200
---
y= 1/\sin(x) | #fd96a9
x=\pi | #aaa5a5 | dashed
x=2\pi | #aaa5a5 | dashed
x=3\pi | #aaa5a5 | dashed
x=4\pi | #aaa5a5 | dashed
x=5\pi | #aaa5a5 | dashed
x=6\pi | #aaa5a5 | dashed
x=7\pi | #aaa5a5 | dashed
x=8\pi | #aaa5a5 | dashed
x=9\pi | #aaa5a5 | dashed
x=-\pi | #aaa5a5 | dashed
x=-2\pi | #aaa5a5 | dashed
x=-3\pi | #aaa5a5 | dashed
x=-4\pi | #aaa5a5 | dashed
x=-5\pi | #aaa5a5 | dashed
x=-6\pi | #aaa5a5 | dashed
x=-7\pi | #aaa5a5 | dashed
x=-8\pi | #aaa5a5 | dashed
x=-9\pi | #aaa5a5 | dashed
x=0 | #aaa5a5 | dashed
```
$\cot x$:
```desmos-graph
left=-7*pi
right = 7*pi
bottom = -2*pi
top = 2*pi
width = 700
height = 200
---
y= \cot x | #fd96a9
x=\pi | #aaa5a5 | dashed
x=2\pi | #aaa5a5 | dashed
x=3\pi | #aaa5a5 | dashed
x=4\pi | #aaa5a5 | dashed
x=5\pi | #aaa5a5 | dashed
x=6\pi | #aaa5a5 | dashed
x=7\pi | #aaa5a5 | dashed
x=8\pi | #aaa5a5 | dashed
x=9\pi | #aaa5a5 | dashed
x=-\pi | #aaa5a5 | dashed
x=-2\pi | #aaa5a5 | dashed
x=-3\pi | #aaa5a5 | dashed
x=-4\pi | #aaa5a5 | dashed
x=-5\pi | #aaa5a5 | dashed
x=-6\pi | #aaa5a5 | dashed
x=-7\pi | #aaa5a5 | dashed
x=-8\pi | #aaa5a5 | dashed
x=-9\pi | #aaa5a5 | dashed
x=0 | #aaa5a5 | dashed

```
All 6 trigonometric functions can be modelled on the unit circle:
```desmos-graph
top=2
bottom=-2
left=-2
right=2
width=500
height=500
---
a_x=0.6
a_y = \sqrt{1-a_x^2}
m=\arctan{a_y/a_x}
x^2+y^2=1 | #d6ccd3
x=\left\{0<y<a_y:a_x\right\} | #ef3054
y=\left\{0<x<a_x:a_y\right\} | #00ff00
y=(a_y/a_x)x\{0<x<a_x:1\} | #d6ccd3
y=(a_y/a_x)x\{0<x<1\} | #ffff00
y=(a_y/a_x)x\{0<y<1\} | #64a9c0
x=\{0<y<\tan{m}:1\} | #0000ff
y=\{0<x<a_x/a_y:1\} | #fd96a9
```
Here:
- $\sin \theta$ is the red line
- $\cos \theta$ is the green line
- $\sec \theta$ is the yellow line (which is below the teal $\csc \theta$ line)
- $\tan \theta$ is the blue line
- $\cot \theta$ is the pink line
- $\csc \theta$ is the teal line
### Identities
##### Pythagoras
$$\begin{align}
(\cos \theta)^{2} +(\sin \theta)^{2}&\equiv 1 \quad &\forall\ \theta \\
1+(\tan \theta)^{2}&\equiv (\sec \theta)^{2} &\forall \ \theta \\
1+(\cot \theta)^{2}&\equiv (\csc \theta)^{2} &\forall\ \theta
\end{align}$$
##### Periodicity relationships
$$\begin{align}
\cot \theta&\equiv \tan\left( \frac{\pi}{2}-\theta \right) &\forall \ \theta \\
\cos \theta &\equiv\sin  \left( \frac{\pi}{2}-\theta \right) &\forall \ \theta \\
\sin \theta &\equiv \cos \left( \frac{\pi}{2}-\theta \right) &\forall \ \theta
\end{align}$$
### Examples
##### Example 1: $4\sin ^{2}(\theta+45^\circ)=2-7\cos(\theta+45^\circ), \quad -180^\circ\leq \theta\leq 180^\circ$
$$\begin{align}
4\sin ^{2}(\theta+45^\circ)&=2-7\cos(\theta+45^\circ), \quad -180^\circ\leq \theta\leq 180^\circ \\
4\sin ^{2}(\theta+45^\circ)+7\cos(\theta+45^\circ)-2&=0 \\
4(1-\cos^2(\theta+45^\circ))+7\cos(\theta+45^\circ)-2&=0 \\
4\cos ^{2}(\theta+45^\circ)-7\cos(\theta+45^\circ)-2&=0 \\
4x^{2}-7x-2&=0 \\
x&=\frac{7\pm \sqrt{ 49+32 }}{8} \\
&=\frac{7\pm 9}{8} \\
&= 2 \text{ or }-\frac{1}{4}  \\
\therefore \theta+45^\circ&=\arccos\left(-\frac{1}{4}\right) \\
&=104.477^\circ \text{ or } -104.477^\circ \\
\therefore \theta &= 59.477^\circ \text{ or }-159.477^\circ
\end{align}$$
##### Example 2: $\sec \theta \ \text{cosec}\ \theta-4 \text{cosec} \ \theta+\sec \theta - 4=0$, $0\leq \theta\leq 2\pi$
$$\begin{align}
\sec \theta \ \text{cosec}\ \theta-4 \text{cosec} \ \theta+\sec \theta - 4&=0 \\
\left(\frac{1}{\cos \theta}\right)\left(\frac{1}{\sin \theta}\right)-4\left( \frac{1}{\sin \theta} \right)+\frac{1}{\cos \theta}-4&=0 \\
\frac{1}{\cos \theta \sin \theta}-\frac{4}{\sin \theta}+\frac{1}{\cos \theta}-4&=0 \\
1-4\cos \theta+\sin \theta-4\sin \theta \cos \theta&=0 \\
\dots
\end{align}$$
or:
$$\begin{align}
\sec \theta \ \text{cosec}\ \theta-4 \text{cosec} \ \theta+\sec \theta - 4&=0 \\
(\sec \theta-4)(\text{cosec}\ \theta +1)&=0 \\
\therefore 
\sec \theta&=4 \\
\text{cosec} \ \theta&=-1
 \\
\therefore \cos\theta&=0.25 \\
\sin \ \theta&=-1
 \\
\therefore \theta&=1.32, 2\pi-1.32, \frac{3\pi}{2} \\
&=1.32,4.97, \frac{3\pi}{2}
\end{align}$$
##### Example 3: Prove $\sec \theta-\cos \theta=\sin \theta \tan \theta$
$$\begin{align}
\sin ^{2}\theta+\cos ^{2}\theta&=1 \\
\frac{\sin ^{2}\theta}{\cos \theta}+\frac{\cos ^{2}\theta}{\cos \theta}&=\frac{1}{\cos \theta} \\
\sin \theta\left( \frac{\sin \theta}{\cos \theta} \right)+\cos \theta&=\sec \theta \\
\sin \theta \tan \theta+\cos \theta&=\sec \theta \\
\sin \theta \tan \theta&=\sec \theta-\cos \theta

\end{align}$$
##### Example 4: Prove that $\frac{\sin \theta}{1+\cos \theta}+\frac{1+\cos \theta}{\sin \theta}=2\csc \theta$
$$\begin{align}
\text{LHS}: \\
\frac{\sin \theta}{1+\cos \theta}+\frac{1+\cos \theta}{\sin \theta}&=\frac{\sin \theta}{1+\cos \theta}+\frac{1}{\sin \theta}+\frac{\cos \theta}{\sin \theta} \\
&=\frac{\sin \theta}{1+\cos \theta}+\csc \theta+\cot \theta \\ \\
& \\
\frac{\sin \theta}{1+\cos \theta}+\csc \theta+\cot \theta&=2\csc \theta \\
\frac{\sin \theta}{1+\cos \theta}+\cot \theta&=\csc \theta \\
\sin \theta+\frac{\cos \theta+\cos ^{2}\theta}{\sin \theta}&=\frac{1+\cos \theta}{\sin \theta} \\
\sin ^{2}\theta+\cos \theta+\cos ^{2} \theta&=1+\cos \theta \\
\sin ^{2}\theta+\cos ^{2}\theta&=1
\end{align}$$
or slightly more neatly:
$$\begin{align}
LHS: \\
\frac{\sin \theta}{1+\cos \theta}+\frac{1+\cos \theta}{\sin \theta}&=\frac{\sin ^{2}\theta+(1+\cos \theta)^{2}}{\sin \theta(1+\cos \theta)} \\
&=\frac{2+2\cos \theta}{\sin \theta(1+\cos \theta)} \\
&=\frac{2(1+\cos \theta)}{\sin \theta(1+\cos \theta)} \\
&=\frac{2}{\sin \theta} \\
&=2\csc \theta
\end{align}$$
##### Example 5: Prove $\sqrt{ \frac{1+\sin \theta}{1-\sin \theta} }=\sec \theta+\tan \theta, 0\leq \theta< \frac{\pi}{2}$
$$\begin{align}
\sqrt{ \frac{1+\sin \theta}{1-\sin \theta} }&=\sec \theta+\tan \theta \\
\frac{1+\sin \theta}{1-\sin \theta}&=(\sec\theta+\tan \theta)^{2} &\boxed{\text{thus }\theta\geq0^\mathrm{c}}\\
&=\sec ^{2}\theta+2\sec \tan \theta+\tan ^{2}\theta \\
&=\frac{1}{\cos ^{2} \theta}+\frac{2\sin \theta}{\cos ^{2}\theta}+\frac{\sin ^{2}\theta}{\cos ^{2}\theta} \\
&=\frac{1+2\sin \theta+\sin ^{2}\theta}{\cos ^{2}\theta} \\
&=\frac{(\sin \theta+1)^{2}}{\cos ^{2}\theta} \\
\frac{1}{1-\sin \theta}&=\frac{\sin \theta+1}{\cos ^{2}\theta} &\boxed{\text{thus }\theta< \frac{\pi}{2}^\mathrm{c}}\\
\cos ^{2}\theta&=(\sin \theta+1)(1-\sin \theta) \\
\cos ^{2}\theta&=1-\sin ^{2}\theta \\
\sin ^{2}\theta+\cos ^{2}\theta&=1
\end{align}$$
or more neatly:
$$\begin{align}
\sqrt{ \frac{1+\sin \theta}{1-\sin \theta} }&=\sec \theta+\tan \theta \\
\sqrt{ \frac{(1+\sin \theta)(1+\sin \theta)}{(1-\sin \theta)(1+\sin \theta)} }&=\sec \theta+\tan \theta \\
\sqrt{ \frac{(1+\sin \theta)^{2}}{1-\sin ^{2}\theta} }&=\sec \theta+\tan \theta \\
\frac{1+\sin \theta}{\sqrt{ 1-\sin ^{2}\theta }}&=\sec \theta+\tan \theta \\
\frac{1+\sin \theta}{\cos \theta}&=\sec \theta+\tan \theta &\boxed{\cos ^{2} \theta+\sin ^{2}\theta=1}\\ 
\frac{1}{\cos \theta}+\frac{\sin \theta}{\cos \theta}&=\sec \theta+\tan \theta \\
\sec \theta+\tan \theta&=\sec \theta+\tan \theta
\end{align}$$
