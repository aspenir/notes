The thermodynamic $\beta$, or _coldness_ is defined by the rate of change of the logarithm of a system's multiplicity ($\Omega$) with respect to its internal energy ($E$) given a constant volume ($V$) and particle number $(N)$.
$$\begin{align}
\beta&\equiv\left(\frac{\partial\ln(\Omega)}{\partial E}\right)_{V,N} \\
[\beta]&= \text{nats}\ \text{J}^{-1} &\boxed{1 \text{ nat} = \log_{2}(e)\text{ bits}}\\
S&=k_{B}\ln \Omega & \boxed{\text{Boltzmann's entropy formula}}\\
\implies d\ln \Omega&=\frac{1}{k_{B}}dS \\
\beta&=\frac{1}{k_{B}}\left(\frac{\partial S}{\partial E}\right)_{V,N} \\
&=\frac{1}{k_{B}} \frac{1}{T} \\
&= \frac{1}{k_{B}T} \\
[\beta]&= \text{J}^{-1}
\end{align}$$
### Analogy
When an object has very little energy, giving it a little more provides many more ways for it to vibrate, whilst giving a little more to an object with alot of energy does not provide as many ways.

### Examples
Consider two isolated systems, $A$ and $B$ with fixed volume and particle number, separated by a diathermal wall. Describe the relationship between $\beta_{A}$ and $\beta_{B}$.
$$\begin{align}
E_{\Sigma}&=E_{A}+E_{B} \implies \frac{dE_{B}}{dt}=-\frac{dE_{A}}{dt} \\
\Omega_{\Sigma}(E_{A},E_{B})&=\Omega_{A}(E_{A})\Omega_{B}(E_{B}) \\
 \\
\frac{d(\ln\Omega_{\Sigma})}{dt}&=\frac{d(\ln\Omega_{A})}{dt}+\frac{d(\ln\Omega_{B})}{dt}=0 \\
0&=\left(\frac{\partial\ln\Omega_{A}}{\partial E_{A}} \right)_{V_{A},N_{A}} \frac{dE_{A}}{dt} +\left(\frac{\partial \ln\Omega_{B}}{\partial E_{B}}\right)_{V_{B},N_{B}} \frac{dE_{B}}{dt} \\
&=\beta_{A} \frac{dE_{A}}{dt}+\beta_{B} \frac{dE_{B}}{dt} \\
&=\beta_{A} \frac{dE_{A}}{dt}-\beta_{B} \frac{dE_{A}}{dt} \\
&=(\beta_{A}-\beta_{B}) \frac{dE_{A}}{dt} \\
\implies \beta_{A}&=\beta_{B}\quad \text{for } \frac{dE_{A}}{dt}\neq 0
\end{align}$$
Consider a system of $N$ non-interacting two-level particles (such as spin $\frac{1}{2}$ particles in a magnetic field), where each particle occupies a ground state $-\epsilon$ or excited state $+\epsilon$ of energy, with $n$ excited particles; how can we determine its coldness for a given amount of particles and total energy?
$$\begin{align}
E(n)&=(2n-N)\epsilon\implies n=\frac{N}{2}+\frac{E}{2\epsilon} \\
\Omega(n)&=\binom{N}{n}=\frac{N!}{n!(N-n)!} \\
\implies \ln(\Omega(n))&\approx N \ln N - n \ln n- (N-n)\ln(N-n) & \boxed{\text{Stirling's approximation}} \\
\implies \frac{\partial\ln \Omega}{\partial n}&=\ln\left( \frac{N-n}{n} \right), \frac{dn}{dE}=\frac{1}{2\epsilon} \\
\implies \beta(E)&=\frac{1}{2\epsilon}\ln\left( \frac{N\epsilon-E}{N\epsilon+E} \right)
\end{align}$$
