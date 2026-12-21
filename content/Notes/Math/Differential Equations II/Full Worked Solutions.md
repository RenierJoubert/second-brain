#math #DifferentialEquationsII #PDEs

# Full Worked Solutions

Two practice problems from each crash course, written out the way I'd write them on the exam, with every step. Where the folder has no official solution, these answers were checked by computer (each one satisfies its equation, boundary conditions and initial conditions).

See also [[Series Solutions Crash Course]], [[Heat Equation Crash Course]], [[Wave Equation Crash Course]], [[Laplace Equation Crash Course]].

---

## Series solutions

### 1. April 2023 final, question 1 (ordinary point)

> [!question] Problem
> $(x^2-1)y''+xy'-y=0$
>
> (a) Classify the points $-\infty<x<\infty$. [3] (b) Use the appropriate series about $x=0$ to find two independent solutions, three nonzero terms each. [15] (c) What is the minimum radius of convergence? [2]

#### (a) Classify the points

Standard form: $p=\dfrac{x}{x^2-1}$ and $q=\dfrac{-1}{x^2-1}$. These blow up where $x^2-1=0$, so at $x=\pm1$.

At $x=1$:
$$
p_0=\lim_{x\to1}(x-1)\frac{x}{(x-1)(x+1)}=\lim_{x\to1}\frac{x}{x+1}=\frac12,\qquad q_0=\lim_{x\to1}(x-1)^2\frac{-1}{(x-1)(x+1)}=\lim_{x\to1}\frac{-(x-1)}{x+1}=0
$$
At $x=-1$:
$$
p_0=\lim_{x\to-1}\frac{x}{x-1}=\frac12,\qquad q_0=\lim_{x\to-1}\frac{-(x+1)}{x-1}=0
$$
Both limits are finite at both points, so $x=\pm1$ are **regular singular points**. Every other point is ordinary.

#### (b) Two solutions

$x=0$ is ordinary ($P(0)=-1\neq0$), so try $y=\sum_{n\ge0}a_nx^n$:
$$
y'=\sum_{n\ge1}na_nx^{n-1},\qquad y''=\sum_{n\ge2}n(n-1)a_nx^{n-2}
$$
Split $(x^2-1)y''$ into $x^2y''-y''$ and multiply in:
$$
\sum_{n\ge2}n(n-1)a_nx^n-\sum_{n\ge2}n(n-1)a_nx^{n-2}+\sum_{n\ge1}na_nx^n-\sum_{n\ge0}a_nx^n=0
$$
Shift the second sum with $n=m+2$ and rename $n\to m$ in the others:
$$
\sum_{m\ge2}m(m-1)a_mx^m-\sum_{m\ge0}(m+2)(m+1)a_{m+2}x^m+\sum_{m\ge1}ma_mx^m-\sum_{m\ge0}a_mx^m=0
$$
The first sum is $0$ at $m=0,1$ and the third at $m=0$, so all can start at $m=0$. The coefficient of $x^m$ is
$$
\big[m(m-1)+m-1\big]a_m-(m+2)(m+1)a_{m+2}=0
$$
The bracket is $m^2-1=(m-1)(m+1)$, so
$$
a_{m+2}=\frac{(m-1)(m+1)}{(m+2)(m+1)}\,a_m=\frac{m-1}{m+2}\,a_m
$$
**$y_1$: $a_0=1$, $a_1=0$.**
$$
\begin{aligned}m=0:&\quad a_2=\frac{-1}{2}a_0=-\frac12\\m=2:&\quad a_4=\frac14a_2=-\frac18\\m=4:&\quad a_6=\frac36a_4=-\frac1{16}\end{aligned}
$$
**$y_2$: $a_0=0$, $a_1=1$.**
$$
m=1:\quad a_3=\frac{0}{3}a_1=0
$$
so $a_5=a_7=\dots=0$ and $y_2=x$ exactly. It is a polynomial, so it only has one nonzero term.

#### (c) Radius

The nearest singular points to $0$ are $\pm1$, so $\rho\ge1$.

> [!success] Answer
> $$
> y=a_0\Big(1-\frac{x^2}2-\frac{x^4}8-\frac{x^6}{16}-\dots\Big)+a_1x,\qquad\rho\ge1
> $$

---

### 2. Assignment 3, problem 2 (Frobenius)

> [!question] Problem
> $3x^2(1+x)y''+4xy'-4(1+x)y=0$
>
> (a) Classify the points $0\le x<\infty$. (b) Find the exponents at $x=0$. (c) Find three nonzero terms of two independent solutions.

#### (a) Classify the points

Divide by $P=3x^2(1+x)$ and cancel:
$$
p=\frac{4x}{3x^2(1+x)}=\frac{4}{3x(1+x)},\qquad q=\frac{-4(1+x)}{3x^2(1+x)}=\frac{-4}{3x^2}
$$
$P=0$ at $x=0$ and $x=-1$, but $x=-1$ isn't in $0\le x<\infty$. At $x=0$:
$$
p_0=\lim_{x\to0}\frac{4}{3(1+x)}=\frac43,\qquad q_0=\lim_{x\to0}x^2\cdot\frac{-4}{3x^2}=-\frac43
$$
Both finite, so $x=0$ is a **regular singular point**. Every $x>0$ is ordinary.

#### (b) Exponents

$$
r(r-1)+\frac43r-\frac43=0\;\Rightarrow\;3r^2+r-4=0\;\Rightarrow\;(3r+4)(r-1)=0
$$
So $r_1=1$ and $r_2=-\frac43$. They differ by $\frac73$, not an integer, so each gives its own series.

#### (c) Two solutions

Try $y=\sum_{n\ge0}a_nx^{n+r}$ (all sums start at $n=0$):
$$
y'=\sum(n+r)a_nx^{n+r-1},\qquad y''=\sum(n+r)(n+r-1)a_nx^{n+r-2}
$$
Expand the equation into $3x^2y''+3x^3y''+4xy'-4y-4xy=0$ and multiply in. Three terms give $x^{n+r}$ and two give $x^{n+r+1}$:
$$
\sum_{n\ge0}\big[3(n+r)(n+r-1)+4(n+r)-4\big]a_nx^{n+r}+\sum_{n\ge0}\big[3(n+r)(n+r-1)-4\big]a_nx^{n+r+1}=0
$$
The first bracket is $F(s)=3s^2+s-4=(3s+4)(s-1)$ with $s=n+r$. Put $n=m-1$ in the second sum:
$$
\sum_{m\ge0}F(m+r)\,a_mx^{m+r}+\sum_{m\ge1}\big[3(m+r-1)(m+r-2)-4\big]a_{m-1}x^{m+r}=0
$$
$m=0$ gives $F(r)a_0=0$, the indicial equation again. For $m\ge1$:
$$
a_m=-\frac{3(m+r-1)(m+r-2)-4}{(3m+3r+4)(m+r-1)}\,a_{m-1}
$$
**$r=1$:** $a_m=-\dfrac{3m(m-1)-4}{(3m+7)\,m}\,a_{m-1}$
$$
\begin{aligned}m=1:&\quad a_1=-\frac{0-4}{10\cdot1}=\frac25\\m=2:&\quad a_2=-\frac{6-4}{13\cdot2}\,a_1=-\frac1{13}\cdot\frac25=-\frac2{65}\end{aligned}
$$
**$r=-\frac43$:** now $3m+3r+4=3m$, and $3(m-\frac73)(m-\frac{10}3)=\frac{(3m-7)(3m-10)}3$, $\;(m+r-1)=\frac{3m-7}3$:
$$
a_m=-\frac{\frac{(3m-7)(3m-10)}3-4}{m(3m-7)}\,a_{m-1}
$$
$$
\begin{aligned}m=1:&\quad a_1=-\frac{\frac{(-4)(-7)}3-4}{1\cdot(-4)}=-\frac{\frac{16}3}{-4}=\frac43\\m=2:&\quad a_2=-\frac{\frac{(-1)(-4)}3-4}{2\cdot(-1)}\,a_1=-\frac{-\frac83}{-2}\cdot\frac43=-\frac43\cdot\frac43=-\frac{16}9\end{aligned}
$$

> [!success] Answer
> $$
> y=c_1\,x\Big(1+\frac{2x}5-\frac{2x^2}{65}+\dots\Big)+c_2\,x^{-4/3}\Big(1+\frac{4x}3-\frac{16x^2}9+\dots\Big)
> $$

---

## Heat equation

### 3. Assignment 7, problem 4 (heat loss, a source, a moving end)

> [!question] Problem
> $u_t=u_{xx}-u+e^{-t}\sin x,\quad0<x<\frac\pi2$
>
> $u(0,t)=0,\quad u_x(\frac\pi2,t)=e^{-t},\quad u(x,0)=x$

#### 1. Make the boundary conditions zero

Try $w=A(t)x+B(t)$:
$$
w(0,t)=B=0,\qquad w_x=A=e^{-t}\;\Rightarrow\;w=xe^{-t}
$$
Let $u=w+v$. Then $u_t=-xe^{-t}+v_t$, $u_{xx}=v_{xx}$ and $-u=-xe^{-t}-v$:
$$
-xe^{-t}+v_t=v_{xx}-xe^{-t}-v+e^{-t}\sin x\;\Rightarrow\;v_t=v_{xx}-v+e^{-t}\sin x
$$
The heat loss on $w$ cancels $w_t$. The new conditions are
$$
v(0,t)=0,\qquad v_x(\tfrac\pi2,t)=e^{-t}-e^{-t}=0,\qquad v(x,0)=x-x=0
$$

#### 2. Eigenfunctions

$X''+\mu^2X=0$ with $X(0)=0$, $X'(\frac\pi2)=0$ (mixed A, $L=\frac\pi2$):
$$
\mu_n=\frac{(2n-1)\pi}{2\cdot\pi/2}=2n-1,\qquad X_n=\sin(2n-1)x
$$

#### 3. Expand and get one ODE per mode

$\sin x$ is already $X_1$, so $S_n(t)=e^{-t}\delta_{n1}$. The IC is $0$, so $v_n(0)=0$. With $v=\sum v_n\sin\mu_nx$:
$$
\sum\big[v_n'+(\mu_n^2+1)v_n-e^{-t}\delta_{n1}\big]\sin\mu_nx=0
$$
The $\sin\mu_nx$ are linearly independent, so each bracket is zero:
$$
v_n'+(\mu_n^2+1)v_n=e^{-t}\delta_{n1},\qquad v_n(0)=0
$$
Every $n\neq1$ has no source and starts at $0$, so $v_n=0$.

#### 4. Solve mode 1

$\mu_1^2+1=2$, so $v_1'+2v_1=e^{-t}$. Multiply by $e^{2t}$:
$$
\big(e^{2t}v_1\big)'=e^{t}\;\Rightarrow\;e^{2t}v_1-0=e^t-1\;\Rightarrow\;v_1=e^{-t}-e^{-2t}
$$

> [!success] Answer
> $$
> u=xe^{-t}+\big(e^{-t}-e^{-2t}\big)\sin x
> $$
> Check: $u(0,t)=0$, $u_x(\frac\pi2,t)=e^{-t}+(\dots)\cos\frac\pi2=e^{-t}$, $u(x,0)=x$.

---

### 4. 2018 Midterm 2, section 102, question 1 (slopes at both ends)

> [!question] Problem
> $u_t=u_{xx}+e^{-\beta t}\cos3x-2,\quad0<x<\pi$, with $\beta>0$ not an integer
>
> $u_x(0,t)=\pi,\quad u_x(\pi,t)=3\pi,\quad u(x,0)=\cos x+x^2$

#### 1. Make the boundary conditions zero

Both ends give a slope, and the slopes differ, so a straight line won't work. Use $w=ax+(b-a)\frac{x^2}{2L}$ with $a=\pi$, $b=3\pi$, $L=\pi$:
$$
w=\pi x+\frac{2\pi}{2\pi}x^2=\pi x+x^2,\qquad w_x(0)=\pi,\quad w_x(\pi)=3\pi
$$
$w_t=0$ and $w_{xx}=2$. With $u=w+v$:
$$
v_t=2+v_{xx}+e^{-\beta t}\cos3x-2=v_{xx}+e^{-\beta t}\cos3x
$$
The $w_{xx}=2$ cancels the $-2$. The new conditions are $v_x(0,t)=v_x(\pi,t)=0$ and
$$
v(x,0)=\cos x+x^2-\pi x-x^2=\cos x-\pi x
$$

#### 2. Eigenfunctions

Zero slope at both ends: $X_n=\cos nx$ for $n\ge0$, $\mu_n=n$.

#### 3. Expand the source and the IC

Source: $S_n(t)=e^{-\beta t}\delta_{n3}$.

IC: the $\cos x$ adds $1$ to $c_1$. For $-\pi x$, the constant term is the average:
$$
c_0=\frac1\pi\int_0^\pi(-\pi x)\,dx=-\int_0^\pi x\,dx=-\frac{\pi^2}2
$$
and for $n\ge1$, using $\int_0^\pi x\cos nx\,dx=\Big[\frac{x\sin nx}n\Big]_0^\pi+\Big[\frac{\cos nx}{n^2}\Big]_0^\pi=\frac{(-1)^n-1}{n^2}$:
$$
\frac2\pi\int_0^\pi(-\pi x)\cos nx\,dx=-2\cdot\frac{(-1)^n-1}{n^2}=\begin{cases}\dfrac4{n^2}&n\text{ odd}\\0&n\text{ even}\end{cases}
$$
So $c_0=-\frac{\pi^2}2$, $\;c_1=1+4=5$, $\;c_n=\frac4{n^2}$ for odd $n\ge3$, and $0$ for even $n$.

#### 4. One ODE per mode

With $v=\sum v_n\cos nx$, linear independence gives
$$
v_n'+n^2v_n=e^{-\beta t}\delta_{n3},\qquad v_n(0)=c_n
$$
- $n=0$: $v_0'=0$, so $v_0=-\frac{\pi^2}2$.
- $n=1$: $v_1=5e^{-t}$.
- odd $n\ge5$: $v_n=\frac4{n^2}e^{-n^2t}$.
- $n=3$: multiply by $e^{9t}$ and integrate from $0$ to $t$:
$$
\big(e^{9t}v_3\big)'=e^{(9-\beta)t}\;\Rightarrow\;e^{9t}v_3-\frac49=\frac{e^{(9-\beta)t}-1}{9-\beta}\;\Rightarrow\;v_3=\frac49e^{-9t}+\frac{e^{-\beta t}-e^{-9t}}{9-\beta}
$$
This needs $\beta\neq9$, which is why the question says $\beta$ is not an integer.

> [!success] Answer
> $$
> \begin{aligned}u={}&\pi x+x^2-\frac{\pi^2}2+5e^{-t}\cos x+\Big[\frac49e^{-9t}+\frac{e^{-\beta t}-e^{-9t}}{9-\beta}\Big]\cos3x\\&+\sum_{n\text{ odd}\ge5}\frac4{n^2}e^{-n^2t}\cos nx\end{aligned}
> $$

---

## Wave equation

### 5. April 2023 final, question 3 (damping and a source)

> [!question] Problem
> $u_{tt}+\gamma u_t=u_{xx}+e^{-2t}\sin\frac{3x}2,\quad0\le x\le\pi,\quad0<\gamma<1$
>
> $u(0,t)=0,\quad u_x(\pi,t)=0,\quad u(x,0)=\sin\frac{5x}2,\quad u_t(x,0)=0$

Note it is $\gamma u_t$, not $2\gamma u_t$.

#### 1. Eigenfunctions

The BCs are already zero. $X(0)=0$, $X'(\pi)=0$ is mixed A with $L=\pi$:
$$
\mu_n=\frac{2n-1}2,\qquad X_n=\sin\mu_nx
$$
So $\sin\frac{3x}2$ is $n=2$ and $\sin\frac{5x}2$ is $n=3$.

#### 2. One ODE per mode

$S_n=e^{-2t}\delta_{n2}$, $T_n(0)=\delta_{n3}$, $T_n'(0)=0$. Substituting $u=\sum T_nX_n$, linear independence gives
$$
T_n''+\gamma T_n'+\mu_n^2T_n=e^{-2t}\delta_{n2}
$$
Every $n$ other than $2$ and $3$ has no source and starts at rest, so $T_n=0$.

#### 3. Homogeneous part

$r^2+\gamma r+\mu_n^2=0$ gives
$$
r=-\frac\gamma2\pm i\nu_n,\qquad\nu_n=\sqrt{\mu_n^2-\frac{\gamma^2}4}=\frac12\sqrt{4\mu_n^2-\gamma^2}
$$
so $\nu_2=\frac12\sqrt{9-\gamma^2}$ and $\nu_3=\frac12\sqrt{25-\gamma^2}$. Both are real since $\gamma<1$. At $t=0$, a homogeneous part $e^{-\gamma t/2}(A\cos\nu t+B\sin\nu t)$ has value $A$ and derivative $-\frac\gamma2A+\nu B$.

#### 4. Mode 3 (no source)

$$
T_3(0)=A=1,\qquad T_3'(0)=-\frac\gamma2+\nu_3B=0\;\Rightarrow\;B=\frac\gamma{2\nu_3}
$$

#### 5. Mode 2 (source)

Guess $Ce^{-2t}$:
$$
C\Big(4-2\gamma+\frac94\Big)=1\;\Rightarrow\;C=\frac4{25-8\gamma}
$$
Apply both ICs to $T_2=e^{-\gamma t/2}(A\cos\nu_2t+B\sin\nu_2t)+Ce^{-2t}$:
$$
\begin{aligned}T_2(0)&=A+C=0\;\Rightarrow\;A=-C\\T_2'(0)&=-\frac\gamma2A+\nu_2B-2C=\frac\gamma2C+\nu_2B-2C=0\;\Rightarrow\;B=\frac{(4-\gamma)C}{2\nu_2}\end{aligned}
$$

> [!success] Answer
> $$
> u=T_2(t)\sin\frac{3x}2+T_3(t)\sin\frac{5x}2
> $$
> $$
> T_2=\frac4{25-8\gamma}\Big[e^{-2t}-e^{-\gamma t/2}\Big(\cos\nu_2t-\frac{4-\gamma}{2\nu_2}\sin\nu_2t\Big)\Big],\qquad T_3=e^{-\gamma t/2}\Big[\cos\nu_3t+\frac\gamma{2\nu_3}\sin\nu_3t\Big]
> $$
> with $\nu_2=\frac12\sqrt{9-\gamma^2}$ and $\nu_3=\frac12\sqrt{25-\gamma^2}$.

---

### 6. 2023 Midterm 2, question 2 (free ends, a step in velocity)

> [!question] Problem
> $u_{tt}=u_{xx},\quad0\le x\le2,\quad u_x(0,t)=u_x(2,t)=0$
>
> $u(x,0)=0$, and $u_t(x,0)=0$ for $0\le x<1$, $\;1$ for $1\le x\le2$
>
> (a) Solve by separation of variables. (c) Find $u(1,4)$ with D'Alembert.

#### (a) Separation of variables

Zero slope at both ends, $L=2$: $X_n=\cos\frac{n\pi x}2$ for $n\ge0$, $\mu_n=\frac{n\pi}2$. The time parts are
$$
T_0=A_0+B_0t,\qquad T_n=A_n\cos\mu_nt+B_n\sin\mu_nt
$$
$u(x,0)=0$ makes every $A_n=0$. Then
$$
u_t(x,0)=B_0+\sum_{n\ge1}\mu_nB_n\cos\mu_nx=g(x)
$$
The constant is the average of $g$:
$$
B_0=\frac12\int_0^2g\,dx=\frac12\int_1^2dx=\frac12
$$
For $n\ge1$:
$$
\mu_nB_n=\frac22\int_0^2g\cos\frac{n\pi x}2\,dx=\int_1^2\cos\frac{n\pi x}2\,dx=\frac2{n\pi}\Big[\sin\frac{n\pi x}2\Big]_1^2=-\frac2{n\pi}\sin\frac{n\pi}2
$$
Divide by $\mu_n=\frac{n\pi}2$:
$$
B_n=-\frac4{(n\pi)^2}\sin\frac{n\pi}2
$$

> [!success] Answer (a)
> $$
> u=\frac t2-\sum_{n\ge1}\frac4{(n\pi)^2}\sin\frac{n\pi}2\,\sin\frac{n\pi t}2\,\cos\frac{n\pi x}2
> $$

#### (c) D'Alembert at $(1,4)$

$c=1$ and $f=0$, so $u(1,4)=\frac12\int_{1-4}^{1+4}g(s)\,ds=\frac12\int_{-3}^5g(s)\,ds$. Both feet are past the ends, so extend $g$ **evenly** (free ends) with period $2L=4$. On one period $[-2,2]$ the even extension is $1$ on $[1,2]$ and on $[-2,-1]$, so it integrates to $2$. The interval $[-3,5]$ is exactly two periods:
$$
u(1,4)=\frac12\cdot2\cdot2=2
$$
This matches (a): at $t=4$ every $\sin\frac{n\pi\cdot4}2=\sin2n\pi=0$, leaving $\frac t2=2$.

> [!success] Answer (c)
> $u(1,4)=2$

---

## Laplace's equation

### 7. April 2023 final, question 4 (rectangle, two nonzero sides)

> [!question] Problem
> $u_{xx}+u_{yy}=0,\quad0\le x\le4,\quad0\le y\le2$
>
> $u_x(0,y)=0,\quad u_x(4,y)=\sin\pi y,\quad u(x,0)=0,\quad u(x,2)=\cos\pi x$

Two sides are nonzero (right and top), so split $u=u^A+u^B$.

#### Problem A: only the right side

Conditions: $u_x(0,y)=0$, $u_x(4,y)=\sin\pi y$, $u(x,0)=0$, $u(x,2)=0$. Top and bottom are both zero, so $y$ gets the eigenfunctions. With $u=X(x)Y(y)$:
$$
\frac{Y''}Y=-\frac{X''}X=-\mu^2,\qquad Y(0)=Y(2)=0\;\Rightarrow\;\mu_n=\frac{n\pi}2,\quad Y_n=\sin\mu_ny
$$
In $x$: $X''=\mu^2X$, so $X=C\cosh\mu x+D\sinh\mu x$. $X'(0)=\mu D=0$ gives $X_n=\cosh\mu_nx$. So
$$
u^A=\sum A_n\cosh(\mu_nx)\sin(\mu_ny)
$$
The right side gives a **derivative**, so differentiate first, then set $x=4$:
$$
u^A_x(4,y)=\sum A_n\,\mu_n\sinh(4\mu_n)\sin(\mu_ny)=\sin\pi y
$$
$\sin\pi y$ is $\mu=\pi$, so $n=2$: $A_2\,\pi\sinh4\pi=1$.
$$
u^A=\frac{\cosh\pi x}{\pi\sinh4\pi}\sin\pi y
$$

#### Problem B: only the top

Conditions: $u_x(0,y)=u_x(4,y)=0$, $u(x,0)=0$, $u(x,2)=\cos\pi x$. Left and right are both zero slope, so $x$ gets the eigenfunctions:
$$
X_n=\cos\frac{n\pi x}4,\quad n\ge0
$$
In $y$: $Y''=\mu_n^2Y$ with $Y(0)=0$ gives $Y_n=\sinh\mu_ny$. For $n=0$, $Y''=0$ with $Y(0)=0$ gives $Y_0=y$. So
$$
u^B=B_0y+\sum_{n\ge1}B_n\sinh(\mu_ny)\cos(\mu_nx)
$$
At $y=2$ this must equal $\cos\pi x$. That has no constant, so $B_0=0$. $\cos\pi x$ is $\frac{n\pi}4=\pi$, so $n=4$: $B_4\sinh2\pi=1$.
$$
u^B=\frac{\sinh\pi y}{\sinh2\pi}\cos\pi x
$$

> [!success] Answer
> $$
> u=\frac{\cosh\pi x}{\pi\sinh4\pi}\sin\pi y+\frac{\sinh\pi y}{\sinh2\pi}\cos\pi x
> $$

---

### 8. April 2023 final, question 5 (half ring)

> [!question] Problem
> $u_{rr}+\frac1ru_r+\frac1{r^2}u_{\theta\theta}=0,\quad a<r<b,\quad0<\theta<\pi$
>
> $u_\theta(r,0)=u_\theta(r,\pi)=0,\quad u(a,\theta)=0,\quad u(b,\theta)=\cos\theta+1$

#### 1. Separate

Put $u=R(r)\Theta(\theta)$ in and multiply by $\frac{r^2}{R\Theta}$:
$$
\frac{r^2R''+rR'}R=-\frac{\Theta''}\Theta=\mu^2
$$

#### 2. Eigenfunctions in $\theta$

Both straight edges have zero slope: $\Theta'(0)=\Theta'(\pi)=0$, so
$$
\Theta_n=\cos n\theta,\quad\mu_n=n,\quad n\ge0
$$

#### 3. Solve in $r$

$r^2R''+rR'-n^2R=0$ is Cauchy-Euler. Trying $R=r^\gamma$ gives $\gamma^2=n^2$.

**$n\ge1$:** $R=Cr^n+Dr^{-n}$. The inner circle gives $R(a)=0$:
$$
Ca^n+Da^{-n}=0\;\Rightarrow\;D=-Ca^{2n}\;\Rightarrow\;R=Ca^n\Big[\Big(\frac ra\Big)^n-\Big(\frac ar\Big)^n\Big]
$$
**$n=0$:** $\gamma=0$ is a double root, so $R=C+D\ln r$. $R(a)=0$ gives $C=-D\ln a$, so $R_0=\ln\frac ra$.
$$
u=A_0\ln\frac ra+\sum_{n\ge1}A_n\Big[\Big(\frac ra\Big)^n-\Big(\frac ar\Big)^n\Big]\cos n\theta
$$

#### 4. Match the outer circle

At $r=b$ this must equal $1+\cos\theta$:
$$
A_0\ln\frac ba=1\;\Rightarrow\;A_0=\frac1{\ln(b/a)},\qquad A_1\Big(\frac ba-\frac ab\Big)=1\;\Rightarrow\;A_1=\frac1{\frac ba-\frac ab}
$$
Every other $A_n=0$.

> [!success] Answer
> $$
> u=\frac{\ln(r/a)}{\ln(b/a)}+\frac{\frac ra-\frac ar}{\frac ba-\frac ab}\cos\theta
> $$
> Check: at $r=a$ both terms are $0$. At $r=b$ both fractions are $1$, giving $1+\cos\theta$. The $\theta$ derivative has $\sin\theta$, which is $0$ at $\theta=0$ and $\pi$.
