A radian is the angle subtended by an arc of length equal to its radius. It is denoted by $1^\mathrm{c}$.

Some common conversions:
$$\begin{align}
2\pi ^\mathrm{c}&=360^\circ \\
\pi c&=180^\circ \\
\frac{\pi}{6}^\mathrm{c}&=30^\circ \\
\frac{\pi}{4}^\mathrm{c}&=45^\circ \\
\frac{\pi}{2}^\mathrm{c}&=90^\circ
\end{align}$$
### Uses
##### Arc length
An arc's length is given by
$$
	s=r\theta
$$
##### Sector area
A sector with subtended angle $\theta ^\mathrm{c}$'s area is given by
$$\begin{align}
A=\pi r^{2}\times \frac{\theta}{2\pi}=\frac{1}{2}r^{2}\theta
\end{align}$$
##### Segment area
Using the aforementioned [[261105 Radians#Sector area|sector area formula]], we can find the area of a segment
$$\begin{align}
A_{\text{segment}}&=A_{\text{sector}}-A_{\text{triangle}} \\
&=\frac{1}{2}r^{2}\theta-\frac{1}{2}ab\sin C \\
&=\frac{1}{2}r^{2}\theta-\frac{1}{2}r^2\sin \theta \\
&=\frac{1}{2}r^{2}(\theta-\sin \theta)
\end{align}$$
##### Small angle approximation
As our angle approaches 0, its sine becomes roughly equal to it.
$$\begin{align}
\lim_{ h \to 0 } \frac{\sin h^\mathrm{c}}{h^\mathrm{c}}=1
\end{align}$$


### Examples
Given a sector with radius $8cm$ and angle $1.2^\mathrm{c}$ cut by a triangle with $a=5.2\text{cm},b=2.6cm,C=1.2^\mathrm{c}$, find its area and perimeter
$$\begin{align}
\frac{1}{2}r^{2}(1.2^\mathrm{c})&=38.4 \\
38.4 - \frac{1}{2}(5.2)(2.6)(\sin 1.2^\mathrm{c})&=32.09941577886\dots \\
A&\approx 32.1cm^2
 \\
P &= (8-5.2)+(8-2.6)+8(1.2^\mathrm{c}) \\
&=17.8cm
\end{align}$$
