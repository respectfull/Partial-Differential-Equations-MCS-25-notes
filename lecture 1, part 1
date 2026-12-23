# Lecture 1

## Section 1.1. What is a Partial Differential Equation?

**Definition.** A **PDE** is an equation containing partial derivatives of an unknown multivariable function (instead of a single-variable function as for ODEs).

**Examples.**

General form of a first-order PDE:

$$F\big(x, y, u(x,y), u_x(x,y), u_y(x,y)\big) = F(x, y, u, u_x, u_y) = 0$$

General form of a second-order PDE:

$$F(x, y, u, u_x, u_y, u_{xx}, u_{xy}, u_{yy}) = 0$$

First-order ODE, implicit form (not defined / not specified):

$$F\big(x, y(x), y'(x)\big) = 0$$

First-order ODE, explicit form (defined, determined):

$$y'(x) = f(x, y)$$

$n$-th order ODE, general forms:

$$F\big(x, y, y', \dots, y^{(n)}\big) = 0$$

$$y^{(n)} = f\big(x, y, y', \dots, y^{(n-1)}\big)$$

**Definition.** The **order** of an equation is the highest derivative that appears.

**Definition.** A **solution** to the PDE is a function $u(x, y, \dots)$ that satisfies the given equation identically, at least in some region of the independent variable space.

When solving an ODE, one sometimes reverses the roles of the independent and the dependent variables. For example,

$$\frac{du}{dx} = u^3$$

For PDEs, the distinction between the independent variables and the dependent variable (the unknown) is always maintained.

**Definition.** The **operator $L$ is linear** if

$$L(au + bv) = aL(u) + bL(v)$$

or

$$L(u+v) = L(u) + L(v), \qquad L(au) = aL(u)$$

for any functions $u, v$ and any constants $a, b$.

**Definition.** If $L(u) = 0$, the equation is called **homogeneous**. If $L(u) = g$, where $g \neq 0$, then the equation is **inhomogeneous**.

**Definition.** Any linear combination of solutions of a homogeneous linear PDE is again a solution. This is called the **superposition principle**.

### Examples

**1.** $u_x = 0$

- ODE: $u(x) \Rightarrow u = c$, where $c$ is a constant.
- PDE: $u(x,y) \Rightarrow$ the "constant" can be any function $f(y)$ of $y$. The general solution is

$$u(x,y) = f(y), \quad \forall f(y)$$

**2.** $u_{xx} = 0$

$$\Rightarrow u_x = f(y) \Rightarrow u = f(y)\,x + g(y), \quad \forall f(y), g(y)$$

**3.** $u_{xx} + u = 0$

- ODE: $u = a\cos x + b\sin x$, where $a, b$ are constants.
- PDE: $u(x,y) = f(y)\cos x + g(y)\sin x$, $\forall f, g$.

**4.** $u_{xy} = 0$

$$\int u_{xy}\,dy = \int 0\,dy \Rightarrow u_x = h(x)$$

$$\int u_x\,dx = \int h(x)\,dx + g(y) \Rightarrow u = H(x) + g(y)$$

where $H'(x) = h(x)$, $\forall H, g$.

**Exercises 1–3, p. 5.** (Homework: Ex. 2(c, d), 3(b, d))

---

## Section 1.2. First-Order Linear Equations

We only treat the case of two independent variables

$$a(x,y)\,u_x + b(x,y)\,u_y + p(x,y)\,u = q(x,y)$$

although similar methods work in general.

First assume $p = q = 0$.

### Case 1. Constant coefficients

$$au_x + bu_y = 0 \qquad (a, b \neq 0)$$

There are two approaches.

#### Coordinate method

Change variables (or "make a change of coordinates"):

$$v = ax + by, \qquad w = bx - ay$$

Replace all $x$ and $y$ derivatives by $v$ and $w$ derivatives. By the Chain Rule,

$$u_x = \frac{\partial u}{\partial x} = \frac{\partial u}{\partial v}\cdot\frac{\partial v}{\partial x} + \frac{\partial u}{\partial w}\cdot\frac{\partial w}{\partial x} = au_v + bu_w$$

$$u_y = \frac{\partial u}{\partial y} = \frac{\partial u}{\partial w}\cdot\frac{\partial w}{\partial y} + \frac{\partial u}{\partial v}\cdot\frac{\partial v}{\partial y} = bu_v - au_w$$

Therefore

$$au_x + bu_y = a(au_v + bu_w) + b(bu_v - au_w) = (a^2 + b^2)\,u_v$$

Since $a^2 + b^2 \neq 0$, we get $u_v = 0$. The solution is

$$\boxed{u = f(w) = f(bx - ay)}, \quad \forall f(w) \qquad \blacksquare$$

#### Geometric method (method of characteristics)

$$au_x + bu_y = 0 \qquad (a, b \neq 0)$$

The expression $au_x + bu_y$ is the directional derivative $\nabla_{(a,b)}u$ of $u$ in the direction $(a,b)$, so the PDE says $u$ is constant along all lines parallel to $(a,b)$, the so-called **characteristic lines** of the equation. These lines (parallel to the $w$-axis) have equations

$$bx - ay = c \quad \text{(constant)}$$

so the solution is of the form

$$\boxed{u = f(c) = f(bx - ay)}$$

as we found above. $\blacksquare$

**Example 1.** Solve the PDE

$$4u_x - 3u_y = 0, \qquad u(0,y) = y^3$$

*Solution.* By $u(x,y) = f(bx - ay)$ with $a = 4$, $b = -3$, the general solution is

$$u(x,y) = f(-3x - 4y)$$

From the auxiliary condition, at $x = 0$:

$$y^3 = f(-4y)$$

Letting $w = -4y$ gives $y = -\dfrac{w}{4}$, so $y^3 = -\dfrac{w^3}{64}$ and $f(w) = -\dfrac{w^3}{64}$. Hence

$$u(x,y) = \frac{(3x + 4y)^3}{64} \qquad \blacksquare$$

**Example 2.** Find $u(x,t)$ satisfying the initial value problem

$$2u_t + 3u_x = 0, \qquad u(x,0) = \sin x$$

*Solution.* We rewrite the given equation, because $x$ is the first and $t$ is the second variable:

$$3u_x + 2u_t = 0, \qquad u(x,0) = \sin x$$

With $a = 3$, $b = 2$, the general solution is

$$u(x,t) = f(2x - 3t)$$

Then $u(x,0) = f(2x) = \sin x$. Letting $w = 2x$ gives $f(w) = \sin\dfrac{w}{2}$, so the unique solution is

$$u(x,t) = \sin\left(x - \frac{3t}{2}\right) \qquad \blacksquare$$

### Case 2. Variable coefficients

$$a(x,y)\,u_x + b(x,y)\,u_y = 0$$

The coordinate method would require a nonlinear change of variables, so we use the geometric method instead.

**Example.** Consider the linear homogeneous equation

$$\boxed{u_x + y\,u_y = 0} \qquad (*)$$

or equivalently

$$\nabla_{(1,y)}u = 0 \qquad \big(D_{(1,y)}u = 0\big)$$

What curves have $(1, y)$ as tangent vectors? Curves with slope $y$, i.e. curves satisfying the ODE

$$\frac{dy}{dx} = \frac{y}{1} = y$$

$$\Rightarrow y\,dx = dy \Rightarrow \int \frac{dy}{y} = \int dx + c \Rightarrow \ln|y| = x + c \Rightarrow y = \pm e^{c}e^{x} = Ce^{x}$$

These are called the **characteristic curves** of the PDE. As $C$ is changed, the curves fill out the $xy$-plane perfectly without intersecting.

Now $u(x,y)$ is constant on each curve, because (by the Chain Rule)

$$\frac{d}{dx}u(x, Ce^{x}) = \frac{\partial u}{\partial x}\cdot 1 + Ce^{x}\frac{\partial u}{\partial y} = u_x + y\,u_y = 0$$

If we use the point of intersection with the $y$-axis, then

$$u(x, Ce^{x}) = u(0, Ce^{0}) = u(0, C)$$

which can be an arbitrary function $f(C)$.

Putting $y = Ce^{x}$ gives $C = ye^{-x}$, so $u(x,y) = u(0, e^{-x}y)$, and the general solution is

$$\boxed{u(x,y) = f(e^{-x}y)}, \quad \forall f$$
