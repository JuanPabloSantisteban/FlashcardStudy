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

===

id: micro-slutsky-elasticity-terms
topic: Consumer theory
front: In the Slutsky elasticity equation $\varepsilon_x = \varepsilon_x^H - s_x^o\,\eta_x^I$, what does each term stand for?
back:
- $\varepsilon_x = \dfrac{p_x}{x}\dfrac{\partial x^*}{\partial p_x}$: the **Marshallian (uncompensated) price elasticity**. The % change in demand for $x$ when $p_x$ rises 1%, holding income fixed.
- $\varepsilon_x^H = \dfrac{p_x}{x}\dfrac{\partial x^H}{\partial p_x}$: the **Hicksian (compensated) price elasticity**. The same response, holding utility fixed: the pure substitution effect.
- $s_x^o = \dfrac{p_x x^o}{I}$: the **budget share** of $x$, the fraction of income spent on $x$.
- $\eta_x^I = \dfrac{I}{x}\dfrac{\partial x^*}{\partial I}$: the **income elasticity** of $x$. The % change in demand for $x$ when income rises 1%.

===

id: micro-slutsky-graphical-decomposition
topic: Consumer theory
front: When $p_x$ rises, how can the total change in demand for $x$ be decomposed (graphically)?
back: $$\Delta x = \Delta x^H + \Delta x^I = (x^* - x^o) + (x^1 - x^*)$$
- **Substitution effect** $(x^* - x^o)$: the move along the original indifference curve $U^o$ to the point tangent to the new, steeper price line. Always $\leq 0$.
- **Income effect** $(x^1 - x^*)$: the move along the income expansion path from $x^*$ to the new choice $x^1$, due to lower purchasing power. $\leq 0$ for a normal good.

$x^o$ is the original choice, $x^1$ the new choice, and $x^*$ the intermediate (Hicksian) point.
