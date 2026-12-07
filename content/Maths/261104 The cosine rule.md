$$\begin{align}
BC^{2}&\equiv AC^{2}+AB^{2}-2ACAB\cos(\angle BAC) \\
\cos \angle BAC &\equiv  \frac{AC^{2}+AB^{2}-BC^{2}}{2ACAB}
\end{align}$$
### Example
$$\begin{align}
a&=8 \\
b&=5 \\
A&=40^\circ \\
\frac{\sin B}{b}&=\frac{\sin A}{a} &\boxed{\frac{\sin A}{a}=\frac{\sin B}{b}=\frac{\sin C}{c}}\\
B&=\arcsin \left( \frac{5\sin 40}{8} \right) \\
&=23.68714\dots ^\circ \\
\therefore C&=180^\circ - B-A &\boxed {ABC+BAC+ACB=180^\circ}\\
&=116.31285\dots ^\circ \\
\therefore c^{2}&=a^{2}+b^{2}-2ab\cos C&\boxed{a^{2}=b^{2}+c^{2}-2bc \cos A} \\
&= 8^{2}+5^{2}- 2(8)(5)\cos (116.31285\dots^\circ) \\
&=124.46\dots \\
c&=11.156\dots \\
&\approx 11.2
\end{align}$$
### Proof
Given a triangle $\triangle ABC$ with internal perpendicular $BD$, we know that:
$$\begin{align}
\overline{BD}^2&\equiv \overline{BC}^{2}-\overline{CD}^{2}\equiv \overline{AB}^{2}-\overline{AD}^{2} \\
\implies \overline{BC}^{2}&=\overline{AB}^{2}+\overline{BC}^{2}-\overline{AD}^{2} \\
&= \overline{AB}^{2}+(\overline{BC}-\overline{AD})(\overline{BC}+\overline{AD}) \\
&=\overline{AB}^{2}+(\overline{BC}-\overline{AD})\overline{CA} \\
 \\
\cos \angle BAC&= \frac{\overline{DA}}{\overline{BD}}\implies \overline{DA}=\overline{BD}\cos \angle BAC
 \\ \\

\implies \overline{BC}^{2}&=\overline{AB}^{2}-(2\overline{AB}\cos \angle BAC - \overline{CA})\overline{CA} \\
&=\overline{AB}^{2}+\overline{CA}^{2}-2\overline{AB}\ \overline{CA} \cos \angle BAC  \ \blacksquare
\end{align}$$
