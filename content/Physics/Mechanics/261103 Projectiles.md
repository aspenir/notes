A projectile is an object that has an initial velocity and is subject to only weight thereafter.


It follows a parabolic arc, however this parabola is not ideal when air resistance is involved.
proof:
$$\begin{align}
a\triangleq\frac{f}{m} \\
f\triangleq mg \\
\implies a\equiv g \\
\frac{dg}{dt}=0\implies\frac{da}{dt}=0 \implies s=ut+\frac{1}{2}at^{2}\\
s_{x}&=(u\cos \theta )t \\
t&=\frac{s_{x}}{u\cos \theta} \\
s_{y}&=(u\sin \theta)t-\frac{1}{2}gt^2 \\
&=\frac{(u\sin \theta)s_{x}}{u\cos \theta}-\frac{1}{2}g\left( \frac{s_{x}}{u\cos \theta} \right)^{2} \\
&=s_{x}\tan \theta-\frac{1}{2}g\left( \frac{s_{x}}{u\cos \theta} \right)^{2} \\
&=\tan (\theta) s_{x}-\frac{g}{2(u\cos \theta)^{2}}x^{2} \\
&=Ax+Bx^{2}
\end{align}$$
```desmos-graph
top=8
bottom=-1
left=-1
right=8
width=450
height=450
hideAxisNumbers=true
degreeMode=degrees
---
\phi = 80
g = 9.81
u = 10
f(x)=-(g/(2*u^2*(\cos \phi)^2))x^2+x(\tan \phi) | #fd96a9
(1.74322,f(1.74322)) | #ef3054

b=2
x^2\{x>b*\sin(90-\phi)\}+y^2=b^2 | #f0f0f0 |  y > 0
10x | #64a9ca
```
eg. calculate the horizontal range of an object projected at $14ms^{-1}$ $70^\circ$ upwards from the horizontal
$$\begin{align}
u_{y}&=14\sin(70^\circ) \\
&=13.1557 ms^{-1} \\
s&=ut+\frac{1}{2}at^{2} \\
0&=u_{y}t+\frac{1}{2}gt^{2} \\
0&=u_{y}+\frac{1}{2}gt \\
&=13.1557ms^{-1}+\frac{1}{2}(9.81)t \\
t&=\frac{2(13.1557ms^{-1})}{9.81ms^{-2}} \\
&=2.6821s \\
  \\
u_{x}&=14\cos(70^\circ) \\
&=4.7883ms^{-1} \\
s_{x}&=u_{x}t \\
&=4.7883ms^{-1} \times 2.6821s \\
&=12.8427m \\
&\approx 13m
\end{align}$$

### Practice
37) A ball is thrown vertically upward at $19.6\text{ms}^{-1}$. Find its velocity after 1, 2, 3 and 4 seconds, its displacement after 2 and 4 seconds, and how far it travels after 4 seconds.

$$\begin{align}
v&=u+at \\
&=19.6-9.81t \\
v\Big\vert_{t=1}&=9.79\text{ms}^{-1} \\
v\Big\vert_{t=2}&=-0.02\text{ms}^{-1} \\
v\Big\vert_{t=3}&=-9.83\text{ms}^{-1} \\
v\Big\vert_{t=4}&=-19.64\text{ms}^{-1} \\

s&=ut+\frac{1}{2}at^{2} \\
&=19.6t+\frac{1}{2}(-9.81)t^2 \\
s\Big\vert_{t=2}&=19.58m \\
s\Big\vert_{t=4}&=-0.08m \\
 \\
0&=u+at \\
19.6&=9.81t \\
t&=1.997961\dots \\
s&=19.6t + \frac{1}{2}(9.81)t^{2} \\
&=58.74\text{m} \\
\therefore d&=2(58.74\text{m}) \\
&=117.48\text{m} \\
&\approx 117\text{m}
\end{align}$$

| t / $\text{s}$ | v / $\text{ms}^{-1}$ | calculation                                             |
| -------------- | -------------------- | ------------------------------------------------------- |
| 1              | 9.79                 | $$\begin{align}<br>v=19.6-9.81\times 1<br>\end{align}$$ |
| 2              | -0.02                | $$\begin{align}<br>v=19.6-9.81\times 2<br>\end{align}$$ |
| 3              | -9.83                | $$\begin{align}<br>v=19.6-9.81\times 3<br>\end{align}$$ |
| 4              | -19.64               | $$\begin{align}<br>v=19.6-9.81\times 4<br>\end{align}$$ |

38) Ignoring air resistance, how long does it take an object to fall from rest a distance of a) $1\text{m}$ , b) $2\text{m}$
$$\begin{align}
s&=ut+\frac{1}{2}at^{2} \\
&=\frac{1}{2}at^{2} &\boxed{\text{as }u=0} \\
t&=\sqrt{ \frac{2s}{a} } \\
t\Big\vert_{s=1}&=\sqrt{ \frac{2(1)}{9.81} } \\
&=0.45152\dots \text{s}\\
&\approx 0.452\text{s} \\
t\Big\vert_{s=2}&=\sqrt{ \frac{2(2)}{9.81} } \\
&=0.638551\dots \text{s} \\
&\approx 0.639\text{s}
\end{align}$$
The time to fall $2\text{m}$ is not double the time taken to fall $1\text{m}$ as the object continues to accelerate after falling $1\text{m}$, and thus travels faster through the second meter than the first.
39) Explain how to measure $g$ using the distance an object travels from rest and the time it took.
$$\begin{align}
v_{\mu}&=\frac{s}{t} \\
v&=2v_{\mu}-u \\
&=2v_{\mu} \\
a&=\frac{v-u}{t} \\
&=\frac{v}{t} \\
&= \frac{2v_{\mu}}{t}  \\
&=\frac{2\left( \frac{s}{t} \right)}{t} \\
&=\frac{2s}{t^{2}}
\end{align}$$
40) A steel sphere is found to fall $456\text{mm}$ from rest in $301\text{ms}$. Calculate its average velocity, the velocity on impact with the ground, and its acceleration.
$$\begin{align}
v_{\mu}&=\frac{s}{t}\\
v_{\mu}&=\frac{456\text{mm}\times 10^{-3}\text{m/mm}}{301\text{ms}\times 10^{-3}\text{s/ms}} \\
&=1.51\text{ms}^{-1} \\
 \\
v_{\mu}&=\frac{u+v}{2} \\
&=\frac{0+v}{2} \\
\therefore v&=2v_{\mu} \\
&=2\times 1.51\text{ms}^{-1} \\
&=3.03\text{ms}^{-1} \\
 \\
v&=u+at \\
a&=\frac{v-u}{t} \\
&=\frac{3.03\text{ms}^{-1}}{301 \text{ms} \times 10^{-3}\text{s/ms}} \\
&=10.066445\dots \text{ms}^{-1} \\
&=10.07 \text{ms}^{-1}
 \end{align}$$
 ---
![[Pasted image 20261110103716.png]]

a. We must assume air resistance is negligible so that acceleration can be constant
$b$.  
 ![InkDrawing](<Ink/Drawing/2026.11.10 - 10.39am.svg>) [Edit Drawing](https://youtu.be/2arL1jh8ihA?type=inkDrawing&width=500&aspectRatio=1.778&viewBoxX=0&viewBoxY=0&viewBoxW=2000&viewBoxH=1125)
$c$. 
$$\begin{align}
u&\in \mathbb{R}^2 \\
\therefore u&= u_{x}\hat{i}+u_{y}\hat{j}  \text{ where }\hat{i}\cdot \hat{j}=0, ||\hat{i}||=1, ||\hat{j}|| =1\\ \\
||u||&=16.2, \theta =68.5^\circ \\
\implies u_{y}&=u\sin \theta \\
&=16.2\text{ms}^{-1} \sin 68.5^\circ \\
&=15.07 \text{ms}^{-1}\\ \\
0&=u_{y}t+\frac{1}{2}at^{2} \\
&=15.07\dots t+\frac{1}{2}(-9.81)t^{2} \\
&=15.07\dots+\frac{1}{2}(-9.81)t \\
t&=\frac{2(15.07\dots)}{9.81} \\
&=3.07293876\dots\text{s} \\
&\approx 3.07\text{s}
\end{align}$$


---

 ![InkDrawing](<Ink/Drawing/2026.11.10 - 10.52am.svg>) [Edit Drawing](https://youtu.be/2arL1jh8ihA?type=inkDrawing&width=500&aspectRatio=1.778&viewBoxX=0&viewBoxY=0&viewBoxW=2000&viewBoxH=1125)

 ![InkDrawing](<Ink/Drawing/2026.11.10 - 10.50am.svg>) [Edit Drawing](https://youtu.be/2arL1jh8ihA?type=inkDrawing&width=500&aspectRatio=1.778&viewBoxX=0&viewBoxY=0&viewBoxW=2000&viewBoxH=1125)
A typical VW Golf covers $24.0\text{m}$ when braking to a stop from $40.0\text{mph}$ ($17.8\text{m/s}$). Determine its average breaking acceleration:
$$\begin{align}
v^{2}&=u^{2}+2as \\
a&=\frac{v^{2}-u^{2}}{2s} \\
&=\frac{(17.8\text{ms}^{-1})^{2}}{2(24\text{m})} \\
&=6.6\text{ms}^{-2}
\end{align}$$

