1. The complex numbers $z=2+3i$ and $w=4-i$. Express each of the following in the form $x+yi$
a) $z+5w$
$$\begin{align}
z+5w&=(2+3i)+5(4-i) \\
&=2+3i+20-5i \\
&=22-2i
\end{align}$$
b) $z^*w$
$$\begin{align}
z^*w&=(2+3i)^*(4-i) \\
&=(2-3i)(4-i) \\
&=2(4)-4(3i)-2(i)+3i^{2} \\
&=8-12i-2i-3 \\
&=5-14i
\end{align}$$
2. Given $z=2+i$,
a) Find $z^{2}$
$$\begin{align}
z^{2}&=(2+i)^{2} \\
&=4+2(2i)+i^{2} \\
&=4+4i-1 \\
&=3+4i
\end{align}$$
b) Show that $4z-z^{2}=zz^*$ and $4z-z^{2}\in \mathbb{R}$
$$\begin{align}
4z-z^{2}&=4(2+i)-(2+i)^{2} \\
&=8+4i-(3+4i) \\
&=5+0i \\
\implies 4z-z^{2}&\in \mathbb{R} \\
zz^*&=(2+i)(2-i) \\
&=4+1 \\
&=5 \\
\implies 4z-z^{2}&=zz^*
\end{align}$$
c) Express $\frac{z+1}{z-1}$ in the form $x+iy$
$$\begin{align}
\frac{z+1}{z-1}&=\frac{2+i+1}{2+i-1} \\
&=\frac{3+i}{1+i} \times \frac{1-i}{1-i} \\
&=\frac{(3+i)(1-i)}{2} \\
&=\frac{3-2i+1}{2} \\
&=2-i
\end{align}$$
3) Solve $2z-z^*=\sqrt{ 3 }+9i$
$$\begin{align}
2z-z^*&=\sqrt{ 3 }+9i \\
\text{Let }z&=a+bi, a\in \mathbb{R}, b\in \mathbb{R} \\
2(a+bi)-(a-bi)&=\sqrt{ 3 }+9i \\
2a+2bi-a+bi&=\sqrt{ 3 }+9i \\
a+3bi&=\sqrt{ 3 }+9i \\
a+bi&=\sqrt{ 3 }+3i \\
z&=\sqrt{ 3 }+3i
\end{align}$$
4) Find $\sqrt{ 21-20i }$
$$\begin{align}
\text{Let }a,b \text{ such that }a+bi &= \sqrt{ 21-20i } \\
\implies (a+bi)(a+bi)&=21-20i \\
a^{2}+2abi-b^{2}&=21-20i \\
\implies &\begin{cases}
a^{2}-b^{2}&=21 \\
2ab&=-20
\end{cases} \\
2ab&=-20 \\
\implies b&=-\frac{20}{2a} \\
&=-\frac{10}{a} \\
\implies a^{2}-\left( -\frac{10}{a} \right)^{2}&=21 \\
a^{2}-\frac{100}{a^{2}}&=21 \\
a^4-100 &=21a^{2} \text{ assuming }a\neq 0 \\
\text{Let u }&=a^{2} \\
u^{2}-21u-100&=0 \\
(u-25)(u+4)&=0 \\
u&=-4 \text{ or }25 \\
\therefore a &= \pm 5 \text{ as }a \text{ must be real} \\
\therefore b &=-\frac{10}{-5} \text{ or }-\frac{10}{5} \\
&= 2 \text{ or }-2 \\
\therefore \sqrt{ 21-20i }&=-5+2i \text{ or }5-2i
\end{align}$$
5) 
a) Given that $z=1+i$ is a root of $z^3-2z+4=0$, find the other two roots.

$$\begin{align}
f(z)&=z^3-2z+4 \\
f(1+i)&=0 \iff f((1+i)^*)=0 \ \text{by the conjugate root theorem} \\
\therefore f(1-i)&=0 \\
\therefore (z-(1+i))(z-(1-i))&\text{ divides }z^3-2z+4 \\
(z-1-i)(z-1+i)&=((z-1)-i)((z-1)+i) \\
&=(z-1)^{2}-i^{2} \\
&=(z^{2}-2z+1)-(-1) \\
&=z^{2}-2z+2 \\
\therefore z^3-2z+4&=(z^{2}-2z+2)(z+a) \\
&=z^3+(-a-2)z^{2}+(2a+2)z-2a \\
&=-2 \\
1-i, -2
\end{align}$$
b) Solve $iz^{2}+z+2i=0$
$$\begin{align}
iz^{2}+z+2i&=0 \\
z&=\frac{-1\pm \sqrt{ 1^{2}-4(2i)(i) }}{2(i)} \\
&=\frac{-1\pm \sqrt{ 1--8 }}{2i} \\
&=\frac{-1\pm \sqrt{ 7 }i}{2i} \\
&=-\frac{1}{2i}\pm \frac{\sqrt{ 7}}{2} \\
&=-\frac{1}{2i}\times \frac{2i}{2i}\pm \frac{\sqrt{ 7 }}{2} \\
&=\frac{2i}{4}\pm \frac{\sqrt{ 7}}{2} \\ 
&= \pm \frac{\sqrt{ 7 }}{2}+\frac{1}{2}i
\end{align}$$
6) The loci $C_{1}$ and $C_{2}$ are given by $|z-2i|=2$ and $|z+i|=|z+1|$ respectively.
a) Sketch these on an Argand diagram

 ![InkDrawing](<Ink/Drawing/2026.11.21 - 12.36pm.svg>) [Edit Drawing](https://youtu.be/2arL1jh8ihA?type=inkDrawing&width=500&aspectRatio=1.778&viewBoxX=0&viewBoxY=0&viewBoxW=2000&viewBoxH=1125)
b) Solve $|z-2i|=2, |z+i|=|z+1|$
$$\begin{align}
\text{Let }z&=x+yi, x\in \mathbb{R}, y\in \mathbb{R} \\
&\begin{cases}

x^{2}+(y+2)^{2}&=2 \\
x^{2}+(y-1)^{2}&=(x-1)^{2}+y^{2}
\end{cases} \\
x^{2}+(y+2)^{2}&=2 \\
x^{2}+y^{2}+4y+4&=2 \\
x^{2}+y^{2}+4y&=-2 \\
 \\
x^{2}+(y-1)^{2}&=(x-1)^{2}+y^{2} \\
x^{2}+y^{2}-2y+1&=x^{2}-2x+1+y^{2} \\
-2y+1&=-2x+1 \\
-2y&=-2x \\
y&=x \\
 \\
\therefore x^{2}+x^{2}+4x&=-2 \\
2x^{2}+4x+2&=0 \\
x^{2}+2x+1&=0 \\
(x+1)(x+1)&=0 \\
x&=-1 \\
\therefore z&=-1-i
\end{align}$$
7) A point $P$ represents $z=x+yi$ and $A$ represents $a=4-3i$.
a) Sketch an Argand diagram representing $a$ and find $|a|$ and $\arg a$

 ![InkDrawing](<Ink/Drawing/2026.11.21 - 12.55pm.svg>) [Edit Drawing](https://youtu.be/2arL1jh8ihA?type=inkDrawing&width=500&aspectRatio=1.778&viewBoxX=0&viewBoxY=0&viewBoxW=2000&viewBoxH=1125)
$$\begin{align}
|a|&=\sqrt{ \mathrm{Re}(a)^2+\mathrm{Im}(a)^2 } \\
&=\sqrt{ 4^{2}+(-3)^{2} } \\
&=\sqrt{ 25 } \\
&=5 \\
& \\
\arg a&=\tan^{-1}\left(\frac{-3}{2}\right) \\
&=2.1588^\mathrm{c} \\
&= 2.1588^\mathrm{c} - \pi ^\mathrm{c} \\
&=-0.9828^\mathrm{c}
\end{align}$$
b) Sketch the locus $|z-a|=|a|$

 ![InkDrawing](<Ink/Drawing/2026.11.21 - 13.06pm.svg>) [Edit Drawing](https://youtu.be/2arL1jh8ihA?type=inkDrawing&width=500&aspectRatio=1.778&viewBoxX=0&viewBoxY=0&viewBoxW=2000&viewBoxH=1125)
c) Find $z$ on $|z-a|=|a|$ such that $\mathrm{Re}(z)=0$ and $z\neq 0$
$$\begin{align}
(x-4)^{2}+(y+3)^{2}&=5^2 \\
(-4)^{2}+(y+3)^2&=25 \\
(y+3)^{2}&=9 \\
y^{2}+6y&=0 \\
y^{2}&=-6y \\
y&=-6 \\
\therefore z&=-6i
\end{align}$$
d) Find $z$ on $|z-a|=|a|$ such that $\arg a=\arg z$ and $z\neq 0$
$$\begin{align}\arg a &=\arg z \iff z=ka, k\in \mathbb{R}, k>0 \\
\therefore |ka-a|&=|a| \\
(k(4)-4)^{2}+(k(-3)+3)^{2}&=5^{2} \\
(4(k-1))^{2}+(-3(k-1))^{2}&=25 \\
16(k-1)^{2}+9(k-1)^{2}&=25 \\
25(k-1)^{2}&=25 \\
(k-1)^{2}&=1 \\
k^{2}-2k&=0 \\
k^{2}&=2k \\
k&=2 \\
\therefore z&=2a \\
&=8-6i
\end{align}$$
8) Given that $w_{1}=-1-i\sqrt{ 3 }$,
a) Find $|w_{1}|$ and $\arg w_{1}$
$$\begin{align}
|w_{1}|&= (-1)^{2}+(-\sqrt{ 3 })^{2} \\
&=1+3 \\
&=4 \\
& \\
\arg w_{1}&=\tan^{-1}\left( \frac{-1}{-1} \right) \\
&=\tan^{-1}(1) \\
&=\frac{\pi}{4}
\end{align}$$
b) Show that $w_{1}^3-8=0$
$$\begin{align}
w_{1}^{3}-8&=0 \\
(-1-i\sqrt{ 3 })^3-8&=0 \\
(-1)^{3}+3(-1)^{2}(-i\sqrt{ 3 })+3(1)(-i\sqrt{ 3 })^2+(-i\sqrt{ 3 })^3-8&=0 \\
-1+3i\sqrt{ 3 }+9-3i\sqrt{ 3 }-8&=0 \\
-1+9-8&=0 \\
8-8&=0 \\
0&=0
\end{align}$$
c) Find the other two roots of $w^3-8=0$
$$\begin{align}
f(w)&=w^3-8 \\
f(w_{1})&=0\iff f(w_{1}^*)=0 \text{ by the conjugate root theorem} \\
\implies f(-1+i\sqrt{ 3 })&=0 \\
\implies (w+1+i\sqrt{ 3 })(w+1-i\sqrt{ 3 }) & \text{ divides } w^3-8 \\
(w+1+i\sqrt{ 3 })(w+1-i\sqrt{ 3 })&=((w+1)+i\sqrt{ 3 })((w+1)-i\sqrt{ 3 }) \\
&=(w+1)^{2}-(i\sqrt{ 3 })^{2} \\
&=w^{2}+2w+1--3 \\
&=w^{2}+2w+4 \\
\implies w^{2}+2w+4 &\text{ divides }w^3-8 \\
\implies w^3-8&= (w^{2}+2w+4)(w+w_{3}) \\
w^3-2^3&=(w^{2}+2w+4)(w-2) \text{ difference of two cubes} \\
\therefore w_{2}=-1+i\sqrt{ 3 }, w_{2}&=2+0i
\end{align}$$
9. Given that $f(z)=z^4+az^3+6z^{2}+bz+65$, $a\in \mathbb{R}$, $b\in \mathbb{R}$, $f(3+2i)=0$:
a) State another root of $f$
$$\begin{align}
f(3+2i)=0\iff f((3+2i)^*)&=0 \\
\therefore f(3-2i)&= 0 \\
3-2i
\end{align}$$
b) Show that $z^{2}-6z+13$ is a factor of $f$
$$\begin{align}
f(3+2i)&=0 \iff (z-(3+2i)) \text{ divides }f \\
f(3-2i)&=0 \iff (z-(3-2i)) \text{ divides }f \\
\implies& (z-(3+2i))(z-(3-2i)) \text{ divides }f \\
&=(z-3-2i)(z-3+2i) \\
&=z^{2}-z(3-2i)-z(3+2i)+(3+2i)(3-2i) \\
&=z^{2}-3z-3z+(9+4) \\
&=z^{2}-6z+13 \\
\implies& z^{2}-6z+13 \text{ divides }f
\end{align}$$
c) Given the other factor of $f$ is $z^{2}+gz+h$, find $g,h,a,b$ and solve $f(z)=0$
$$\begin{align}
(z^{2}+gz+h)(z^{2}-6z+13)&=z^4+az^3+6z^{2}+bz+65 \\
\begin{cases}
z^{2}z^{2}&=z^4 \\
-6z^3+gz^3&=az^3 \\
hz^{2}+13z^{2}-6gz^{2}&=6z^{2} \\
13gz-6hz&=bz \\
13h&=65
\end{cases} \\
\begin{cases}
g-6&=a \\
h+13-6g&=6 \\
13g-6h&=b \\
13h&=65
\end{cases} \\
13h&=65 \\
h&=\frac{65}{13} \\
&=5 \\
\begin{cases}
g-6&=a \\
6g&=12 \\
13g-30&=b
\end{cases} \\
6g&=12 \\
g&=\frac{12}{6} \\
&=2 \\
\implies 2-6&=a \\
a&=-4 \\
\implies 13(2)-30&=b \\
26-30&=b \\
b&=-4 \\
a=-4,b=-4,h=5,g&=2 \\ \\
f(z)=0\iff z^{2}+2z+5&=0 \text{ or }z^{2}-6z+13=0 \\
 \\
z^{2}+2z+5&=0 \\
z&=\frac{-2\pm \sqrt{ 2^{2}-4(5)(1) }}{2(1)} \\
&=\frac{-2\pm \sqrt{ -16 }}{2} \\
&=-1\pm 2i \\
\therefore z&=-1+2i \text{ or }-1-2i \text{ or } 3-2i \text{ or }3+2i
\end{align}$$

