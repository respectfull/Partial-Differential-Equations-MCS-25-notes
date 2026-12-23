# Lecture 1. Differential Equations: ODE Review and First-Order PDE

**Differential equations (DE)** split into two classes according to the number of independent variables of the unknown function:

| Type | Unknown function | Derivatives | Example |
|---|---|---|---|
| Ordinary (ODE) | $y = y(x)$, one variable | ordinary, $y'$ | $y' = 2y$ |
| Partial (PDE) | $z = z(x_1,\dots,x_n)$, $n \ge 2$ | partial, $\dfrac{\partial z}{\partial x_i}$ | $z_x + z_y = 0$ |

This matters because the "arbitrary element" in the answer changes. An ODE's general solution contains arbitrary **constants**; a PDE's contains arbitrary **functions**.

---

# Part 1. ODE review

## 1.1 Ordinary differential equation

**Definition 1.** An ODE relates the independent variable $x$, the unknown function $y = y(x)$, and its derivatives $y', y'', \dots, y^{(n)}$.

$$F\big(x, y, y', \dots, y^{(n)}\big) = 0 \qquad \text{(1.1.1, implicit form)}$$

$$y^{(n)} = f\big(x, y, y', \dots, y^{(n-1)}\big) \qquad \text{(1.1.2, explicit form)}$$

**Meaning.** The explicit form is solved for the highest derivative: give it the current state and it tells you how that state changes. The implicit form need not be solvable that way, or may give several branches.

**Example.** $(y')^2 = 4x^2$ is implicit. It splits into two explicit equations, $y' = 2x$ and $y' = -2x$.

## 1.2 Order

**Definition 2.** The order is the order of the highest derivative that appears.

**Why it matters.** It tells you how many constants the general solution usually has, and so how many conditions you need.

**Example.** $y''' + (y')^5 = x$ has order **3**. The power 5 changes the *degree* of that term, not the order.

## 1.3 Solution

**Definition 3.** A solution is a function that turns the equation into an identity on some interval $(a,b)$.

**Why the interval matters.** A formula can satisfy an equation and still break at some points.

**Example.** Check that $y = \dfrac{1}{1-x}$ solves $y' = y^2$:

$$y' = \frac{1}{(1-x)^2} = y^2 \quad \checkmark$$

It is a solution on $(-\infty, 1)$ or on $(1, \infty)$, not across $x = 1$. With $y(0)=1$ the solution lives only on $(-\infty,1)$: it blows up in finite time.

## 1.4 Cauchy problem (initial value problem)

**Definition 4.** Find a solution of (1.1.2) satisfying, at one point $x_0 \in (a,b)$,

$$y(x_0) = y_0,\quad y'(x_0) = y_1,\quad \dots,\quad y^{(n-1)}(x_0) = y_{n-1}.$$

First order (1.1.3) and second order (1.1.4):

$$\begin{cases} y' = f(x,y) \\ y(x_0) = y_0 \end{cases} \qquad \begin{cases} y'' = f(x,y,y') \\ y(x_0) = y_0 \\ y'(x_0) = y_1 \end{cases}$$

**Why.** The equation describes a whole family of curves; the initial data picks one. For second order you fix both position and slope.

**Example.** $y' = 2y$, $y(0) = 3$. The general solution is $y = Ce^{2x}$. From $y(0)=C=3$ we get $y = 3e^{2x}$.

**Addition to the lecture: existence and uniqueness.** A Cauchy problem does not automatically have exactly one solution. If $f$ is continuous near $(x_0,y_0)$, a solution exists. If $f$ is also Lipschitz in $y$ there, it is unique.

**Counterexample.** $y' = 3y^{2/3}$, $y(0)=0$ is solved by both $y \equiv 0$ and $y = x^3$. Here $f$ is not Lipschitz at $y = 0$.

## 1.5 Linear ODE

**Definition 5.** The function and its derivatives appear only to the first degree (no products among them), and the coefficients depend only on $x$:

$$a_n(x)y^{(n)} + a_{n-1}(x)y^{(n-1)} + \dots + a_1(x)y' + a_0(x)y = f(x) \qquad \text{(1.1.5)}$$

Here $a_i(x)$ are the **coefficients** and $f(x)$ is the **free term**.

| Equation | Linear? | Reason |
|---|---|---|
| $y'' + x^2 y = \sin x$ | yes | nonlinearity in $x$ is allowed |
| $y\,y' = 1$ | no | product $y\,y'$ |
| $y'' + \sin y = 0$ | no | $\sin y$ is nonlinear in $y$ |

**Why linearity is special.** Write the left side as an operator $L[y]$. Then $L[c_1y_1 + c_2y_2] = c_1L[y_1] + c_2L[y_2]$. Both theorems below follow from this.

## 1.6 Homogeneous and inhomogeneous

**Definition 6.** If $f(x) \equiv 0$, the equation is **homogeneous**. If $f(x) \not\equiv 0$ (not identically zero; it may still vanish at some points), it is **inhomogeneous**.

**Example.** $y'' + y = 0$ is homogeneous; $y'' + y = \sin x$ is not.

## 1.7 Theorem 1: structure of the homogeneous solution

If all $a_i(x)$ are continuous on $(a,b)$ **and $a_n(x) \ne 0$ there**, then the general solution of $L[y]=0$ is

$$y = C_1y_1(x) + C_2y_2(x) + \dots + C_ny_n(x),$$

where $y_1,\dots,y_n$ are linearly independent solutions.

> ⚠️ The condition $a_n(x) \ne 0$ is missing from the handwritten notes, and the theorem is false without it. For $x y' - 2y = 0$ on $\mathbb{R}$ (order 1), the function equal to $C_1x^2$ for $x<0$ and $C_2x^2$ for $x \ge 0$ is a solution: **two** constants instead of one.

**Meaning.** The solutions form an $n$-dimensional vector space, and $y_1,\dots,y_n$ are a basis.

**Example.** $y'' - 3y' + 2y = 0$. Try $y = e^{kx}$:

$$k^2 - 3k + 2 = 0 \;\Rightarrow\; k_1 = 1,\ k_2 = 2.$$

Independence, by the Wronskian:

$$W = \begin{vmatrix} e^x & e^{2x} \\ e^x & 2e^{2x} \end{vmatrix} = e^{3x} \ne 0.$$

So $y = C_1e^x + C_2e^{2x}$.

## 1.8 Theorem 2: structure of the inhomogeneous solution

Under the same conditions, with $f$ continuous,

$$y(x) = Y(x) + y^*(x),$$

where $Y$ is the **general** solution of the homogeneous equation and $y^*$ is any **particular** solution of the inhomogeneous one.

> ⚠️ The notes call $y^*$ a "singular solution". The correct term is **particular solution**. A *singular* solution is a different thing (a solution along which uniqueness fails).

**Why it works.** If $y$ and $y^*$ both solve $L[y]=f$, then $L[y - y^*] = f - f = 0$, so $y - y^*$ is a homogeneous solution.

**Example.** $y'' - 3y' + 2y = 2x$, $y(0)=0$, $y'(0)=0$.

1. From above, $Y = C_1e^x + C_2e^{2x}$.
2. Try $y^* = Ax + B$: $\;-3A + 2Ax + 2B = 2x \Rightarrow A = 1,\ B = \tfrac32$.
3. General solution: $y = C_1e^x + C_2e^{2x} + x + \tfrac32$.
4. Conditions: $C_1 + C_2 = -\tfrac32$ and $C_1 + 2C_2 = -1$, so $C_1 = -2$, $C_2 = \tfrac12$.

$$y = -2e^x + \tfrac12 e^{2x} + x + \tfrac32$$

---

# Part 2. First-order PDE

## 2.1 The equation

$$a_1\frac{\partial z}{\partial x_1} + \dots + a_n\frac{\partial z}{\partial x_n} = b \qquad (1)$$

where $a_1,\dots,a_n,b$ depend on $x_1,\dots,x_n,z$.

This is a **quasi-linear** equation: linear in the derivatives, but the coefficients may depend on $z$ itself.

## 2.2 Method of characteristics

Write the **characteristic system**

$$\frac{dx_1}{a_1} = \dots = \frac{dx_n}{a_n} = \frac{dz}{b} \qquad (2)$$

and find $n$ independent **first integrals**

$$\varphi_1(x_1,\dots,x_n,z) = C_1,\quad \dots,\quad \varphi_n(x_1,\dots,x_n,z) = C_n. \qquad (3)$$

A **first integral** is a function that stays constant along every solution curve of (2). **Independent** means none of them is a function of the others (their gradients are linearly independent).

The general solution in implicit form is

$$F(\varphi_1,\dots,\varphi_n) = 0, \qquad (4)$$

with $F$ an arbitrary differentiable function (such that (4) actually determines $z$).

If $z$ appears in only one first integral, say $\varphi_n$, then

$$\varphi_n = f(\varphi_1,\dots,\varphi_{n-1}), \qquad (5)$$

and solving for $z$ gives the explicit form.

**Why this works.** For two variables, (1) reads

$$(a_1, a_2, b)\cdot(z_x, z_y, -1) = 0.$$

The vector $(z_x, z_y, -1)$ is normal to the surface $z = z(x,y)$. So the field $(a_1,a_2,b)$ is **tangent** to every solution surface, and each such surface is woven from curves of (2), called **characteristics**. Choosing $F$ means choosing which curves to weave together.

**Denominator convention.** If some $a_i = 0$, then $dx_i/0$ is read as $dx_i = 0$, so $x_i = C$.

**Example.** $z_{x_1} + 2z_{x_2} = 3$.

$$\frac{dx_1}{1} = \frac{dx_2}{2} = \frac{dz}{3} \;\Rightarrow\; x_2 - 2x_1 = C_1,\quad z - 3x_1 = C_2.$$

So $z = 3x_1 + f(x_2 - 2x_1)$.

Check: $z_{x_1} + 2z_{x_2} = (3 - 2f') + 2f' = 3$ ✓

## 2.3 Cauchy problem: a surface through a given curve

Find the surface $z = z(x,y)$ satisfying

$$a_1(x,y,z)\,z_x + a_2(x,y,z)\,z_y = b(x,y,z) \qquad (6)$$

and passing through the curve

$$x = u(t),\quad y = v(t),\quad z = w(t). \qquad (7)$$

**Algorithm.**

1. Solve the system
$$\frac{dx}{a_1} = \frac{dy}{a_2} = \frac{dz}{b} \qquad (8)$$
for two independent first integrals
$$\varphi_1(x,y,z) = C_1,\qquad \varphi_2(x,y,z) = C_2. \qquad (9)$$
2. Substitute (7) into (9):
$$\Phi_1(t) = C_1,\qquad \Phi_2(t) = C_2. \qquad (10)$$
3. Eliminate $t$ to get a relation $F(C_1,C_2)=0$.
4. Replace $C_1, C_2$ with $\varphi_1, \varphi_2$.

**Idea.** Through each point of the initial curve take the characteristic. Together they sweep out the surface.

**Degenerate case.** If neither equation in (10) contains $t$, the curve (7) is itself a characteristic, and **infinitely many** solution surfaces pass through it.

**Addition: the no-solution case.** If $\Phi_1$ is constant but $\Phi_2$ is not (and $\varphi_2$ is the only integral containing $z$), then no surface $\varphi_2 = f(\varphi_1)$ fits: one argument of $f$ would need many values.

## 2.4 Main worked example

Find the general solution of

$$xz\,\frac{\partial z}{\partial x} + yz\,\frac{\partial z}{\partial y} = -xy \qquad (11)$$

and the integral surface through the curve $y = x^2,\ z = x^3 \qquad (12)$.

### Step 1. Characteristic system

$$\frac{dx}{xz} = \frac{dy}{yz} = \frac{dz}{-xy}$$

### Step 2. First integral number 1

Take the first two fractions and cancel $z$:

$$\frac{dx}{x} = \frac{dy}{y} \;\Rightarrow\; \ln|x| = \ln|y| + \text{const} \;\Rightarrow\; \boxed{\frac{x}{y} = C_1}$$

### Step 3. First integral number 2

Substitute $x = C_1y$ into the last two fractions:

$$\frac{dy}{yz} = \frac{dz}{-C_1y^2} \;\Rightarrow\; -C_1y\,dy = z\,dz \;\Rightarrow\; z^2 + C_1y^2 = C_2.$$

Since $C_1y^2 = xy$:

$$\boxed{z^2 + xy = C_2}$$

### Step 4. General solution

Implicit: $F\left(\dfrac{x}{y},\; z^2 + xy\right) = 0$.

Only the second integral contains $z$, so explicitly:

$$z^2 + xy = f\left(\frac{x}{y}\right) \;\Rightarrow\; z = \pm\sqrt{f\left(\frac{x}{y}\right) - xy}$$

### Step 5. Cauchy problem

Take $x$ as the parameter: $x = x,\ y = x^2,\ z = x^3$. Then

$$C_1 = \frac{1}{x},\qquad C_2 = x^6 + x^3.$$

Since $x = 1/C_1$:

$$C_2 = \frac{1}{C_1^6} + \frac{1}{C_1^3}.$$

Returning to the first integrals:

$$\boxed{z^2 + xy = \left(\frac{y}{x}\right)^6 + \left(\frac{y}{x}\right)^3}$$

**Check on the curve** ($y/x = x$): left side $x^6 + x^3$, right side $x^6 + x^3$ ✓

**Which sign?** The explicit form is $z = \pm\sqrt{(y/x)^6 + (y/x)^3 - xy}$. On the curve the root equals $|x|^3$, so $z = x^3$ needs **$+$ for $x>0$** and **$-$ for $x<0$**. The implicit answer hides this.

### Same equation, degenerate curves

- **Curve** $x = t,\ y = t,\ z = \sqrt{2 - t^2}$. Here $C_1 = 1$, $C_2 = 2$, with no $t$. It is a characteristic, so every $f$ with $f(1) = 2$ gives a solution: infinitely many.
- **Curve** $x = y = z = t$. Here $C_1 = 1$, $C_2 = 2t^2$. We would need $f(1) = 2t^2$ for all $t$: no solution.

---

# Test yourself

1. Solve $x z_x + y z_y = 2z$, then find the surface through $x = 1,\ z = y^2 + 1$.
2. Solve $y z_x - x z_y = 0$. What do the solution surfaces look like?
3. In problem 1, what happens with the Cauchy data $y = x,\ z = x^3$?

<details>
<summary>Answers</summary>

1. $\dfrac{y}{x} = C_1$, $\dfrac{z}{x^2} = C_2$, so $z = x^2 f(y/x)$. On $x=1$: $f(y) = y^2 + 1$, so $z = x^2 + y^2$.
2. $x^2 + y^2 = C_1$, $z = C_2$, so $z = f(x^2 + y^2)$: surfaces of revolution about the $z$-axis.
3. $C_1 = 1$, $C_2 = x$. This would need $f(1)$ to take every value, so there is no solution.

</details>
