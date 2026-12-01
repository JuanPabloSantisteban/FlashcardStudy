---
category: School
course: Microeconomics
---

id: micro-marshallian-demand
topic: Consumer theory
front: What is the Marshallian demand for good $x$?
back: $x^*(p_x, p_y, m)$: the quantity of $x$ that **maximizes utility** given prices $p_x, p_y$ and fixed income $m$.
Plugging the Marshallian demands into the utility function gives the **indirect utility function**, $v(p_x, p_y, m)$.

===

id: micro-hicksian-demand
topic: Consumer theory
front: What is the Hicksian demand for good $x$?
back: $h_x(p_x, p_y, \bar{u})$: the quantity of $x$ that **minimizes the spending** needed to reach a fixed utility level $\bar{u}$.
Plugging the Hicksian demands into the expenditure $p_x x + p_y y$ gives the **expenditure function**, $e(p_x, p_y, \bar{u})$.

===

id: micro-slutsky-elasticity-derivation
topic: Consumer theory
front: Derive the Slutsky equation in elasticity form, starting from the identity linking Marshallian and Hicksian demand.
back: $$\begin{aligned}
& x^*\big(p_x, p_y, E(p_x, p_y, U^o)\big) \equiv x^H(p_x, p_y, U^o) \\
\Rightarrow\ & \frac{\partial x^*}{\partial p_x} + \frac{\partial x^*}{\partial I}\frac{\partial E}{\partial p_x} = \frac{\partial x^H}{\partial p_x} \\
\Rightarrow\ & \frac{\partial x^*}{\partial p_x} + x^o\frac{\partial x^*}{\partial I} = \frac{\partial x^H}{\partial p_x} \qquad \Big(\text{Shephard: } \tfrac{\partial E}{\partial p_x} = x^H = x^o\Big) \\
\Rightarrow\ & \frac{\partial x^*}{\partial p_x} = \frac{\partial x^H}{\partial p_x} - x^o\frac{\partial x^*}{\partial I} \\
\Rightarrow\ & \frac{p_x}{x}\frac{\partial x^*}{\partial p_x} = \frac{p_x}{x}\frac{\partial x^H}{\partial p_x} - \frac{p_x x^o}{I}\cdot\frac{I}{x}\frac{\partial x^*}{\partial I} \\
\Rightarrow\ & \varepsilon_x = \varepsilon_x^H - s_x^o\,\eta_x^I
\end{aligned}$$
