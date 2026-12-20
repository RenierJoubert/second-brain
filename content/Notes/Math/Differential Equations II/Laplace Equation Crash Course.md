#math #DifferentialEquationsII #PDEs

# Laplace Equation Crash Course

There is no time here. You know the temperature all the way around the edge of a region, and you want it inside. It is still separation of variables, but now you choose which direction gets the sines. The other direction gets sinh and cosh.

Interactive version: [Laplace Equation Crash Course](https://claude.ai/artifact/NBCr9GTmzMZE3inPHB24u6). See also [[Heat Equation Crash Course]] and [[Wave Equation Crash Course]].

## What the equation says

$$
u_{xx}+u_{yy}=0
$$

This is the 2D heat equation after everything has settled, when $u_t=0$. Each point sits at the average of its surroundings, so the hottest and coldest spots are always on the edge. You get four boundary conditions and no initial condition.

|  | Heat and wave | Laplace |
|---|---|---|
| Direction with the eigenfunctions | always $x$ | the one with two zero sides. You have to choose |
| The other ODE | in $t$: $T'+\alpha^2\mu^2T=0$ or $T''+c^2\mu^2T=0$ | in the other direction: $Y''-\mu^2Y=0$, which gives $\sinh$ and $\cosh$ |
| What fixes the coefficients | the initial conditions | the one side that is not zero |

> [!tip] What to expect on the exam
> The April 2023 final had two Laplace questions worth 35 of 100 marks: a rectangle and a half ring. The December 2018 final had one worth 20 marks: a half disc. So practise both rectangles and circles.

## How we solve it

The same five steps work for rectangles and for circular regions.

### 1. Split into pieces with one nonzero side

If two sides are nonzero, solve two problems and add them: $u=u^A+u^B$. In each piece, keep one nonzero side and set the other to zero.

### 2. Choose the eigenfunction direction

It is the direction whose *two ends are both zero* ($u=0$ or a zero derivative). Separate so that direction gets $-\mu^2$. For zeros at both $x$ ends:

$$
\frac{X''}X=-\frac{Y''}Y=-\mu^2
$$

### 3. Get the eigenfunctions

Same table as the heat and wave equations, using the length of that direction.

### 4. Solve the other direction

$Y''=\mu_n^2Y$ has $\sinh$ and $\cosh$ solutions. The one remaining zero condition tells you which combination to keep.

### 5. Match the nonzero side

Add up the modes, set the variable to the nonzero side, and match with a Fourier series.

> [!important] The formula
> If the nonzero side is $u=f(x)$ at $y=b$, the result is always this:
>
> $$
> u=\sum_nf_n\,\frac{Y_n(y)}{Y_n(b)}\,X_n(x)
> $$
>
> Here $f_n$ are the Fourier coefficients of $f$. Dividing by $Y_n(b)$ makes the fraction equal $1$ on the nonzero side. If that side gives $u_y=f$ instead, divide by $Y_n'(b)$.

## The decisions you make, in order

### Which direction gets the eigenfunctions?

Look for a pair of opposite sides that are both zero. On a circular region, that is usually the two straight edges, so $\theta$ gets them. On a full disc, $\theta$ also gets them, because $u$ must match up after one full turn.

| Its two ends | Eigenfunctions | $\mu_n$ |
|---|---|---|
| Value, value | $\sin\mu_nx$ | $\dfrac{n\pi}L$, $\,n\ge1$ |
| Slope, slope | $1,\ \cos\mu_nx$ | $\dfrac{n\pi}L$, $\,n\ge0$ |
| Value, slope | $\sin\mu_nx$ | $\dfrac{(2n-1)\pi}{2L}$, $\,n\ge1$ |
| Slope, value | $\cos\mu_nx$ | $\dfrac{(2n-1)\pi}{2L}$, $\,n\ge1$ |
| Full circle in $\theta$ | $1,\ \cos n\theta,\ \sin n\theta$ | $n$, $\,n\ge0$ |

"Value" means $u=0$ there and "slope" means the derivative is $0$. $L$ is the length of that direction. For a wedge, it is the angle.

### Rectangle: which hyperbolic function?

Use the zero side opposite the nonzero one, at $y=y_0$. Shifting by $y_0$ builds that condition in for free.

| Remaining condition | $Y_n$ | $Y_0$, if there is an $n=0$ mode |
|---|---|---|
| $Y(y_0)=0$ | $\sinh\mu_n(y-y_0)$ | $y-y_0$ |
| $Y'(y_0)=0$ | $\cosh\mu_n(y-y_0)$ | $1$ |
| Strip, bounded as $y\to\infty$ | $e^{-\mu_ny}$ | $1$ |

### Circle: which powers of $r$?

The $r$ equation is Cauchy-Euler, $r^2R''+rR'-\mu^2R=0$. Trying $R=r^\gamma$ gives $\gamma=\pm\mu$, and $\mu=0$ gives $1$ and $\ln r$.

| Region | $R_n$ | $R_0$, if there is an $n=0$ mode |
|---|---|---|
| Includes $r=0$ | $r^{\mu_n}$ | $1$ |
| Outside a circle, bounded as $r\to\infty$ | $r^{-\mu_n}$ | $1$ |
| Ring with $R(b)=0$ | $\Big(\dfrac rb\Big)^{\mu_n}-\Big(\dfrac br\Big)^{\mu_n}$ | $\ln\dfrac rb$ |
| Ring with $R'(b)=0$ | $\Big(\dfrac rb\Big)^{\mu_n}+\Big(\dfrac br\Big)^{\mu_n}$ | $1$ |

### What if a straight edge of a wedge isn't zero?

Subtract $w(\theta)=A\theta+B$ that matches the two straight edges, then solve for $v=u-w$. Remember to subtract $w$ from the curved edges as well.

## What to watch out for

> [!warning] Traps
> - **The sines go where the two zeros are**: If you give $\sin$ and $\cos$ to the direction with the nonzero side, you only get the trivial solution.
> - **Each piece has its own** $\mu_n$: Problem A uses the height and problem B uses the width, so their $\mu_n$ are usually different. Don't mix them in one sum.
> - **Divide by the value on the nonzero side**: Matching gives $A_n\sinh(\mu_nb)=f_n$, so $A_n=\dfrac{f_n}{\sinh(\mu_nb)}$. If the side gives a derivative, there is an extra $\mu_n$ underneath.
> - **Don't lose the** $n=0$ **mode**: With two zero-slope ends, include $Y_0$ or $R_0$. On a ring that is where $\ln r$ comes from.
> - **The** $r$ **equation is not constant-coefficient**: Try $R=r^\gamma$, not $e^{\gamma r}$.
> - **All four sides insulated or with given flux**: There is a solution only if the total flux is zero, $\int f=0$, and it is only known up to a constant.

## Example 1: a rectangle with two nonzero sides

This is the same kind of question as April 2023, with different numbers, so that one stays fresh for you to practise on.

> [!question] Problem
> $u_{xx}+u_{yy}=0$ on $0\lt x\lt2$, $\;0\lt y\lt1$
>
> $u_x(0,y)=0,\quad u(2,y)=\sin3\pi y$
>
> $u(x,0)=0,\quad u(x,1)=\cos\frac{\pi x}4$

### 1. Split into pieces

The right side and the top are both nonzero, so write $u=u^A+u^B$:

| Side | Problem A | Problem B |
|---|---|---|
| Left, $u_x$ | $0$ | $0$ |
| Right, $u$ | $\sin3\pi y$ | $0$ |
| Bottom, $u$ | $0$ | $0$ |
| Top, $u$ | $0$ | $\cos\frac{\pi x}4$ |

Add the two columns and you get the original conditions back.

### 2. Problem A: choose the direction

Bottom and top are both zero, so $y$ gets the eigenfunctions. Put $u=X(x)Y(y)$ into the PDE and divide by $XY$:

$$
X''Y+XY''=0\;\Rightarrow\;\frac{Y''}Y=-\frac{X''}X=-\mu^2
$$

In $y$: $Y''+\mu^2Y=0$ with $Y(0)=Y(1)=0$. From $Y=a\cos\mu y+b\sin\mu y$:

$$
\begin{aligned}Y(0)&=a=0\\ Y(1)&=b\sin\mu=0\;\Rightarrow\;\mu_n=n\pi\end{aligned}
$$

So $Y_n=\sin n\pi y$.

### 3. Problem A: the other direction, then match

In $x$: $X''=\mu^2X$, so $X=C\cosh\mu x+D\sinh\mu x$. The remaining zero condition is on the left:

$$
\begin{aligned}X'(x)&=\mu(C\sinh\mu x+D\cosh\mu x)\\ X'(0)&=\mu D=0\;\Rightarrow\;D=0\end{aligned}
$$

So $X_n=\cosh n\pi x$. Add up the modes and set $x=2$:

$$
u^A(2,y)=\sum A_n\cosh(2n\pi)\sin n\pi y=\sin3\pi y
$$

Only $n=3$ matches, so $A_3\cosh6\pi=1$:

$$
u^A=\frac{\cosh3\pi x}{\cosh6\pi}\sin3\pi y
$$

### 4. Problem B: choose the direction

Now left and right are both zero, so $x$ gets the eigenfunctions:

$$
\frac{X''}X=-\frac{Y''}Y=-\mu^2
$$

With $X'(0)=0$ and $X(2)=0$, start from $X=a\cos\mu x+b\sin\mu x$:

$$
\begin{aligned}X'(0)&=b\mu=0\;\Rightarrow\;b=0\\ X(2)&=a\cos2\mu=0\;\Rightarrow\;2\mu=\frac{(2n-1)\pi}2\end{aligned}
$$

So $\mu_n=\frac{(2n-1)\pi}4$ and $X_n=\cos\mu_nx$. This is a different $\mu_n$ from problem A.

### 5. Problem B: the other direction, then match

In $y$: $Y=C\cosh\mu y+D\sinh\mu y$. The bottom gives $Y(0)=C=0$, so $Y_n=\sinh\mu_ny$. Add up the modes and set $y=1$:

$$
u^B(x,1)=\sum B_n\sinh(\mu_n)\cos\mu_nx=\cos\frac{\pi x}4
$$

That is $n=1$, with $\mu_1=\frac\pi4$. So $B_1\sinh\frac\pi4=1$:

$$
u^B=\frac{\sinh(\pi y/4)}{\sinh(\pi/4)}\cos\frac{\pi x}4
$$

> [!success] Answer
> $$
> u=\frac{\cosh3\pi x}{\cosh6\pi}\sin3\pi y+\frac{\sinh(\pi y/4)}{\sinh(\pi/4)}\cos\frac{\pi x}4
> $$

### Check it

| Side | First term | Second term |
|---|---|---|
| Left, $u_x=0$ | $\sinh0=0$ | $\sin0=0$ |
| Right, $u=\sin3\pi y$ | $\sin3\pi y$ | $\cos\frac\pi2=0$ |
| Bottom, $u=0$ | $\sin0=0$ | $\sinh0=0$ |
| Top, $u=\cos\frac{\pi x}4$ | $\sin3\pi=0$ | $\cos\frac{\pi x}4$ |

## Example 2: part of a ring

> [!question] Problem
> $u_{rr}+\frac1ru_r+\frac1{r^2}u_{\theta\theta}=0$ on $1\lt r\lt2$, $\;0\lt\theta\lt\frac\pi2$
>
> $u_\theta(r,0)=0,\quad u_\theta(r,\frac\pi2)=0$
>
> $u(1,\theta)=3+\cos4\theta,\quad u(2,\theta)=0$

### 1. Check the sides

Only the inner curve is nonzero, so there is nothing to split. The two straight edges are both zero, so $\theta$ gets the eigenfunctions.

### 2. Separate

Put $u=R(r)\Theta(\theta)$ into the PDE:

$$
R''\Theta+\frac1rR'\Theta+\frac1{r^2}R\Theta''=0
$$

Multiply by $\frac{r^2}{R\Theta}$ and move the $\Theta$ part across:

$$
\frac{r^2R''+rR'}R=-\frac{\Theta''}\Theta=\mu^2
$$

### 3. Get the eigenfunctions in $\theta$

$\Theta''+\mu^2\Theta=0$, so $\Theta=a\cos\mu\theta+b\sin\mu\theta$. The straight edges give

$$
\begin{aligned}\Theta'(0)&=b\mu=0\;\Rightarrow\;b=0\\ \Theta'(\tfrac\pi2)&=-a\mu\sin\frac{\mu\pi}2=0\;\Rightarrow\;\frac{\mu\pi}2=n\pi\end{aligned}
$$

So $\mu_n=2n$ and $\Theta_n=\cos2n\theta$. Both ends are zero-slope, so the constant $\Theta_0=1$ with $\mu=0$ counts too.

### 4. Solve in $r$

Multiplying out gives a Cauchy-Euler equation:

$$
r^2R''+rR'-\mu^2R=0
$$

Try $R=r^\gamma$:

$$
\gamma(\gamma-1)+\gamma-\mu^2=\gamma^2-\mu^2=0\;\Rightarrow\;\gamma=\pm\mu
$$

**For** $\mu\gt0$, $R=Cr^\mu+Dr^{-\mu}$. The outer curve gives $R(2)=0$:

$$
C2^\mu+D2^{-\mu}=0\;\Rightarrow\;D=-C\,2^{2\mu}
$$

Factor out $C2^\mu$ and drop it, since it is just a constant:

$$
R_n=\Big(\frac r2\Big)^{\mu_n}-\Big(\frac2r\Big)^{\mu_n}
$$

**For** $\mu=0$, $\gamma=0$ is a double root, so $R=C+D\ln r$. Then $R(2)=0$ gives $C=-D\ln2$, so $R_0=\ln\frac r2$.

### 5. Match the nonzero side

Add up all the modes, with $\mu_n=2n$:

$$
u=A_0\ln\frac r2+\sum_{n\ge1}A_n\Big[\Big(\frac r2\Big)^{2n}-\Big(\frac2r\Big)^{2n}\Big]\cos2n\theta
$$

At $r=1$ this must equal $3+\cos4\theta$.

**Constant term:**

$$
A_0\ln\tfrac12=3\;\Rightarrow\;A_0=-\frac3{\ln2}
$$

**The** $\cos4\theta$ **term** is $n=2$:

$$
A_2\Big[\frac1{16}-16\Big]=1\;\Rightarrow\;A_2=-\frac{16}{255}
$$

Every other $A_n=0$. Use the minus signs to flip the logarithm and the bracket.

> [!success] Answer
> $$
> u=\frac{3\ln(2/r)}{\ln2}+\frac{16}{255}\Big[\Big(\frac2r\Big)^4-\Big(\frac r2\Big)^4\Big]\cos4\theta
> $$

### Check it

At $r=2$, $\ln1=0$ and $1-1=0$. At $r=1$, the first term is $3$ and the second is $\frac{16}{255}\cdot\frac{255}{16}\cos4\theta$. The $\theta$ derivative contains $\sin4\theta$, which is $0$ at both $\theta=0$ and $\theta=\frac\pi2$.

## Example 3: a full disc

> [!question] Problem
> $u_{rr}+\frac1ru_r+\frac1{r^2}u_{\theta\theta}=0$ for $r\lt2$, all $\theta$
>
> $u(2,\theta)=1+4\sin2\theta$, $\;u$ stays finite at the centre

### 1. Eigenfunctions in $\theta$

There are no straight edges. Instead, going once around must bring you back to the same value and slope. That gives

$$
1,\quad\cos n\theta,\quad\sin n\theta,\qquad\mu_n=n
$$

### 2. Solve in $r$

As in Example 2, $R=Cr^n+Dr^{-n}$, and $R_0=C+D\ln r$. At $r=0$, both $r^{-n}$ and $\ln r$ blow up, so drop them:

$$
u=A_0+\sum_{n\ge1}r^n\big(A_n\cos n\theta+B_n\sin n\theta\big)
$$

### 3. Match the edge

At $r=2$ this must equal $1+4\sin2\theta$. The constant gives $A_0=1$. The $\sin2\theta$ term is $n=2$:

$$
2^2B_2=4\;\Rightarrow\;B_2=1
$$

> [!success] Answer
> $$
> u=1+r^2\sin2\theta
> $$

**Same problem outside the circle?** For $r\gt2$ with $u$ bounded, drop $r^n$ and $\ln r$ instead and keep $r^{-n}$. Then $2^{-2}B_2=4$, so $B_2=16$ and $u=1+\dfrac{16}{r^2}\sin2\theta$.

## Start practising

Start with the set-ups, because choosing the direction is most of the work. Then do the full problems in order, and write out your solution before you open an answer.

### Set-ups: which functions go in each direction?

> [!example]- $u(0,y)=u(\pi,y)=0$, $\;u(x,0)=0$, $\;u(x,2)=f(x)$
> Left and right are zero, so $X_n=\sin nx$. The bottom is zero, so $Y_n=\sinh ny$. Divide by $\sinh2n$ when you match the top.

> [!example]- $u_x(0,y)=u_x(1,y)=0$, $\;u_y(x,1)=0$, $\;u(x,0)=f(x)$
> $X_n=\cos n\pi x$ for $n\ge0$. The top has zero slope, so $Y_n=\cosh n\pi(y-1)$, and $Y_0=1$.

> [!example]- Wedge $0\lt\theta\lt\frac\pi3$ including the centre, $\;u=0$ on both straight edges
> $\Theta_n=\sin3n\theta$ and $R_n=r^{3n}$. The $r^{-3n}$ is dropped because it blows up at the centre.

### Full problems

#### Assignment 9, problem 3

*A semi-infinite strip. The terms match, so there are no integrals.*

$u_{xx}+u_{yy}=0$, $\;0\le x\le2$, $\;y\ge0$

$u(0,y)=0$, $\;u_x(2,y)=0$, $\;u\to0$ as $y\to\infty$

$u(x,0)=2\sin\frac{3\pi x}4-3\sin\frac{7\pi x}4$

> [!success]- Answer
> $$
> u=2e^{-3\pi y/4}\sin\frac{3\pi x}4-3e^{-7\pi y/4}\sin\frac{7\pi x}4
> $$

#### April 2023 final, question 4

*A rectangle with two nonzero sides, 20 marks. Your folder has no official solution, so this answer is mine, checked numerically.*

$u_{xx}+u_{yy}=0$, $\;0\le x\le4$, $\;0\le y\le2$

$u_x(0,y)=0$, $\;u_x(4,y)=\sin\pi y$

$u(x,0)=0$, $\;u(x,2)=\cos\pi x$

> [!success]- Answer
> The right side gives a derivative, which is where the extra $\pi$ comes from:
>
> $$
> u=\frac{\cosh\pi x}{\pi\sinh4\pi}\sin\pi y+\frac{\sinh\pi y}{\sinh2\pi}\cos\pi x
> $$

#### April 2023 final, question 5

*A half ring, 15 marks. This answer is also mine, checked numerically.*

$u_{rr}+\frac1ru_r+\frac1{r^2}u_{\theta\theta}=0$, $\;a\lt r\lt b$, $\;0\lt\theta\lt\pi$

$u_\theta(r,0)=u_\theta(r,\pi)=0$

$u(a,\theta)=0$, $\;u(b,\theta)=\cos\theta+1$

> [!success]- Answer
> $$
> u=\frac{\ln(r/a)}{\ln(b/a)}+\frac{\frac ra-\frac ar}{\frac ba-\frac ab}\cos\theta
> $$

#### December 2018 final, question 2

*A half disc with mixed straight edges, 20 marks. The official solution is in your PastFinals folder.*

$u_{rr}+\frac1ru_r+\frac1{r^2}u_{\theta\theta}=0$, $\;0\lt r\lt1$, $\;0\lt\theta\lt\pi$

$u(r,0)=0$, $\;u_\theta(r,\pi)=0$

$u(1,\theta)=f(\theta)$, $\;u$ bounded as $r\to0$

> [!success]- Answer
> With $\mu_n=\frac{2n-1}2$:
>
> $$
> u=\sum_{n\ge1}A_nr^{\mu_n}\sin\mu_n\theta
> $$
>
> $$
> A_n=\frac2\pi\int_0^\pi f(\theta)\sin\mu_n\theta\,d\theta
> $$

#### Assignment 9, problem 1

*A rectangle with two nonzero sides, and real integrals. The full solution is in your PastFinals folder.*

$u_{xx}+u_{yy}=0$, $\;0\le x\le3$, $\;0\le y\le2$

$u_x(3,y)=0$, $\;u_y(x,0)=0$

$u(x,2)=x$ for $0\le x\lt1$ and $2-x$ for $1\le x\lt3$

$u(0,y)=y$ for $0\le y\lt1$ and $2-y$ for $1\le y\lt2$

> [!success]- Answer
> $u=u^A+u^B$. The left side gives, with $\mu_n=\frac{(2n-1)\pi}4$:
>
> $$
> u^A=\sum\frac{2\cos\mu_n-1}{\mu_n^2\cosh3\mu_n}\cosh\mu_n(x-3)\cos\mu_ny
> $$
>
> The top gives, with $\mu_n=\frac{(2n-1)\pi}6$:
>
> $$
> u^B=\sum\frac{4\sin\mu_n+2(-1)^n}{3\mu_n^2\cosh2\mu_n}\cosh\mu_ny\,\sin\mu_nx
> $$

#### Assignment 9, problem 2

*A quarter ring where a straight edge is not zero. The full solution is in your PastFinals folder.*

$a\le r\le b$, $\;0\le\theta\le\frac\pi2$

$v_\theta(r,0)=0$, $\;v(r,\frac\pi2)=2$

$v(a,\theta)=\cos2\theta$, $\;v(b,\theta)=2$

> [!success]- Answer
> Subtract $w=2$. Then the outer curve is zero, the inner curve is $\cos2\theta-2$, and $\mu_n=2n-1$:
>
> $$
> v=2+\sum_{n\ge1}c_n\frac{(r/b)^{\mu_n}-(b/r)^{\mu_n}}{(a/b)^{\mu_n}-(b/a)^{\mu_n}}\cos\mu_n\theta
> $$
>
> $$
> c_n=\frac{4(-1)^n}\pi\Big[\frac{2n-1}{(2n+1)(2n-3)}+\frac2{2n-1}\Big]
> $$

*Not covered here: the finite-difference version of Laplace's equation (Lecture 12).*

## Related notes
- [[10 Separation of Variables]]
- [[11 Standard Eigenvalue Problems]]
- [[Hyperbolic Functions]]
- [[01 Cauchy-Euler Equations]]
- [[12 Fourier Coefficients]]
- [[15 Inhomogeneous Boundary Conditions]]
