#math #DifferentialEquationsII #PDEs

# Heat Equation Crash Course

Break the temperature into shapes that each fade at their own rate. The boundary conditions give you the shapes, the PDE gives you the rates, and the initial condition tells you how much of each shape you start with.

Interactive version: [Heat Equation Crash Course](https://claude.ai/artifact/8YjeNbb2UYhrXFBhP49jtc). See also [[Wave Equation Crash Course]] and [[Laplace Equation Crash Course]].

## What the equation says

$$
u_t=\alpha^2\,u_{xx}
$$

$u(x,t)$ is the temperature at position $x$ and time $t$. The left side is how fast it changes and the right side is curvature. A spot that is hotter than its neighbours cools down, and a spot that is colder warms up, so bumps flatten out. The constant $\alpha^2$ says how quickly heat spreads.

| What you are given | Meaning |
|---|---|
| $u=$ a number at an end | that end is held at a fixed temperature |
| $u_x=0$ at an end | that end is insulated, so no heat gets through |
| $u_x=$ a number at an end | heat flows through that end at a fixed rate |
| $u(x,0)=f(x)$ | the starting temperature. You need only one, because there is only one time derivative |
| $+S(x,t)$ in the PDE | a heat source inside the rod |
| $-\beta^2u$ in the PDE | heat leaking out along the sides |

> [!tip] What to expect on the exam
> Both past finals in your folder have a 20-mark heat question where the boundary conditions aren't zero. In December 2018 they depend on time, and in April 2023 there is a steady state. Both questions also include a finite-difference part worth 5 or 6 marks.

## How we solve it

These five steps work for every heat problem in the course.

### 1. Make the boundary conditions zero

If they aren't already, pick a $w$ that satisfies them and write $u=w+v$. Then solve for $v$. If nothing depends on time, let $w(x)$ be the steady state.

### 2. Get the eigenfunctions

The boundary conditions tell you $X_n(x)$ and $\mu_n$. They always satisfy $X_n''=-\mu_n^2X_n$.

If asked to separate variables, show $u=X(x)T(t)$ first:

$$
\frac{T'}{\alpha^2T}=\frac{X''}{X}=-\mu^2
$$

### 3. Expand in those eigenfunctions

Write $v=\sum T_n(t)X_n(x)$. If there is a source, write $S=\sum S_n(t)X_n(x)$ too.

### 4. Solve one ODE per mode

Substitute into the PDE. Every $u_{xx}$ becomes $-\mu_n^2T_n$:

$$
T_n'+\alpha^2\mu_n^2T_n=S_n(t)
$$

Say why each mode separates: "the $X_n$ are linearly independent, so each coefficient must be zero."

### 5. Apply the initial condition

Write $f(x)-w(x,0)=\sum c_nX_n$ and use $T_n(0)=c_n$. Then assemble $u=w+\sum T_nX_n$.

> [!important] The formula
> With no source left over, the result is always this:
>
> $$
> u=w+\sum_nc_n\,e^{-\alpha^2\mu_n^2t}\,X_n(x)
> $$
>
> Here $c_n=\frac2L\int_0^L\big(f-w(x,0)\big)X_n\,dx$. For the constant mode $X_0=1$, use the average, $\frac1L\int_0^L$.

## The decisions you make, in order

### Does the source or either boundary condition depend on time?

**No:** use the steady state. Solve $\alpha^2w''+S(x)=0$ with the given boundary conditions. This $w(x)$ absorbs the boundary conditions and the source together, so $v$ is a plain problem with no source.

**Yes:** take the simplest $w(x,t)$ from the table below. It only fixes the boundary conditions, so a source is usually left over for $v$.

### Which ends are held and which are insulated?

$u$ given means held at a temperature, and $u_x$ given means a set heat flow. This table gives you the eigenfunctions and the simplest $w$.

| Left end, right end | $X_n$ | $\mu_n$ | $w$, if the boundary values aren't zero |
|---|---|---|---|
| $u=a(t)$, $\;u=b(t)$ | $\sin\mu_nx$ | $\dfrac{n\pi}{L}$, $\,n\ge1$ | $a+(b-a)\dfrac xL$ |
| $u_x=a(t)$, $\;u_x=b(t)$ | $1,\ \cos\mu_nx$ | $\dfrac{n\pi}{L}$, $\,n\ge0$ | $ax+(b-a)\dfrac{x^2}{2L}$ |
| $u=a(t)$, $\;u_x=b(t)$ | $\sin\mu_nx$ | $\dfrac{(2n-1)\pi}{2L}$, $\,n\ge1$ | $a+bx$ |
| $u_x=a(t)$, $\;u=b(t)$ | $\cos\mu_nx$ | $\dfrac{(2n-1)\pi}{2L}$, $\,n\ge1$ | $b+a(x-L)$ |
| Ring, $-L$ joined to $L$ | $1,\ \cos\mu_nx,\ \sin\mu_nx$ | $\dfrac{n\pi}{L}$, $\,n\ge0$ | not needed |

### What is left in the $v$ problem?

Put $u=w+v$ into the PDE. The source for $v$ is $F=S-w_t+\alpha^2w_{xx}$. Work this out before anything else, because exam questions are usually built so that most of it cancels. Then solve one ODE per mode, where $k_n=\alpha^2\mu_n^2$:

| Source on mode $n$ | ODE | $T_n(t)$, with $T_n(0)=c_n$ |
|---|---|---|
| None | $T'+k_nT=0$ | $c_ne^{-k_nt}$ |
| Constant $A$ | $T'+k_nT=A$ | $\dfrac A{k_n}+\Big(c_n-\dfrac A{k_n}\Big)e^{-k_nt}$ |
| $Ae^{-bt}$ | $T'+k_nT=Ae^{-bt}$ | $c_ne^{-k_nt}+\dfrac A{k_n-b}\big(e^{-bt}-e^{-k_nt}\big)$ |
| $Ae^{-bt}$ with $b=k_n$ | $T'+k_nT=Ae^{-k_nt}$ | $(c_n+At)e^{-k_nt}$ |

With heat loss, $u_t=\alpha^2u_{xx}-\beta^2u$, the only change is $k_n=\alpha^2\mu_n^2+\beta^2$. Every mode fades faster.

### Can you read off the coefficients, or do you integrate?

If a function is already made of your eigenfunctions, match terms. If not, integrate. The two you meet most often are $1$ and $x$ on $[0,L]$:

| Eigenfunctions | Coefficients of $1$ | Coefficients of $x$ |
|---|---|---|
| $\sin\frac{n\pi x}L$ | $\dfrac{2(1-(-1)^n)}{n\pi}$ | $\dfrac{2L(-1)^{n+1}}{n\pi}$ |
| $1,\ \cos\frac{n\pi x}L$ | just the constant $1$ | constant $\dfrac L2$, then $\dfrac{2L((-1)^n-1)}{(n\pi)^2}$ |
| $\sin\mu_nx$, odd multiples | $\dfrac2{L\mu_n}$ | $\dfrac{2(-1)^{n+1}}{L\mu_n^2}$ |
| $\cos\mu_nx$, odd multiples | $\dfrac{2(-1)^{n+1}}{L\mu_n}$ | $\dfrac{2(-1)^{n+1}}{\mu_n}-\dfrac2{L\mu_n^2}$ |

## What to watch out for

> [!warning] Traps
> - **Subtract** $w$ **from the initial condition**: Use $v(x,0)=f(x)-w(x,0)$, not $f(x)$. Report $u=w+v$ at the end, not $v$.
> - **A moving** $w$ **leaves something behind**: If $w$ depends on $t$, then $w_t$ is not zero and goes into the source for $v$.
> - **One held end and one insulated end means odd multiples**: Use $\dfrac{(2n-1)\pi}{2L}$, not $\dfrac{n\pi}L$. Put in the actual $L$ before you compare with $f$ and $S$.
> - **Two insulated ends have an** $n=0$ **mode**: The constant shape never fades. With no source, the rod ends up at its average starting temperature, $\frac1L\int_0^Lf\,dx$.
> - **Include the particular solution at** $t=0$: With a source, $T_n(0)=c_n$ applies to the whole $T_n$. If $T=Ce^{-k_nt}+\frac{e^{-bt}}{k_n-b}$, then $C=c_n-\frac1{k_n-b}$, not $c_n$.
> - **Sometimes there is no steady state**: If heat flows in at one end faster than it leaves at the other, the rod keeps warming up. Use the $\frac{x^2}{2L}$ row of the table instead.

## Example 1: a steady state

This is the same kind of question as April 2023, with different numbers, so that one stays fresh for you to practise on.

> [!question] Problem
> $u_t=u_{xx}+4\sin2x$ on $0\lt x\lt\pi$
>
> $u(0,t)=0,\quad u(\pi,t)=\pi$
>
> $u(x,0)=x+1$

### 1. Make the boundary conditions zero

Nothing on the right-hand sides depends on $t$, so use the steady state. Set $u_t=0$ and solve for $w(x)$:

$$
\begin{aligned}w''&=-4\sin2x\\ w'&=2\cos2x+A\\ w&=\sin2x+Ax+B\end{aligned}
$$

Apply the two ends:

$$
\begin{aligned}w(0)&=B=0\\ w(\pi)&=A\pi=\pi\;\Rightarrow\;A=1\end{aligned}
$$

So $w=x+\sin2x$. Now put $u=w+v$ into the PDE:

$$
v_t=\underbrace{w''+4\sin2x}_{0}+v_{xx}=v_{xx}
$$

The source is gone. The boundary conditions for $v=u-w$ are

$$
\begin{aligned}v(0,t)&=0-0=0\\ v(\pi,t)&=\pi-\pi=0\end{aligned}
$$

and the initial condition is

$$
v(x,0)=(x+1)-(x+\sin2x)=1-\sin2x
$$

### 2. Get the eigenfunctions

Put $v=X(x)T(t)$ into $v_t=v_{xx}$ and divide by $XT$:

$$
\frac{T'}T=\frac{X''}X=-\mu^2
$$

Then $X''+\mu^2X=0$ gives $X=a\cos\mu x+b\sin\mu x$. Apply the ends:

$$
\begin{aligned}X(0)&=a=0\\ X(\pi)&=b\sin\mu\pi=0\;\Rightarrow\;\mu\pi=n\pi\end{aligned}
$$

So $\mu_n=n$ and $X_n=\sin nx$ for $n=1,2,3,\dots$

### 3. Expand

$$
v=\sum_{n\ge1}T_n(t)\sin nx
$$

### 4. Solve the time ODE

From $\frac{T'}T=-n^2$:

$$
T_n'+n^2T_n=0\;\Rightarrow\;T_n=c_ne^{-n^2t}
$$

### 5. Apply the initial condition

At $t=0$ every exponential is $1$:

$$
\sum c_n\sin nx=1-\sin2x
$$

**Match what you can.** $-\sin2x$ is already mode 2, so it adds $-1$ to $c_2$.

**Integrate the rest.** The $1$ is not a sine, so it needs the sine series formula with $L=\pi$:

$$
\begin{aligned}\frac2\pi\int_0^\pi1\cdot\sin nx\,dx&=\frac2\pi\Big[-\frac{\cos nx}n\Big]_0^\pi\\&=\frac{2(1-(-1)^n)}{n\pi}\end{aligned}
$$

This is $\frac4{n\pi}$ when $n$ is odd and $0$ when $n$ is even. Altogether:

$$
c_2=-1,\qquad c_n=\frac4{n\pi}\ (n\text{ odd}),\qquad\text{the rest are }0
$$

> [!success] Answer
> $$
> \begin{aligned}u={}&x+\sin2x-e^{-4t}\sin2x\\&+\sum_{n\text{ odd}}\frac4{n\pi}e^{-n^2t}\sin nx\end{aligned}
> $$

### Check it

At $x=0$ everything is $0$. At $x=\pi$ only the first term is left, giving $\pi$. At $t=0$ the two $\sin2x$ terms cancel and the sum is the sine series of $1$, so you get $x+1$. As $t\to\infty$ only $w=x+\sin2x$ survives, which is the steady state.

## Example 2: everything depends on time

> [!question] Problem
> $u_t=u_{xx}+e^{-2t}(\sin5x-2x)$ on $0\lt x\lt\frac\pi2$
>
> $u(0,t)=1,\quad u_x(\frac\pi2,t)=e^{-2t}$
>
> $u(x,0)=1+\sin x$
>
> *2018 Midterm 2, section 101, question 1 (50 marks)*

### 1. Make the boundary conditions zero

The right end depends on $t$, so there is no steady state. Try $w=A(t)\,x+B(t)$:

$$
\begin{aligned}w(0,t)&=B=1\\ w_x(\tfrac\pi2,t)&=A=e^{-2t}\end{aligned}
$$

So $w=1+xe^{-2t}$, with $w_t=-2xe^{-2t}$ and $w_{xx}=0$. Put $u=w+v$ into the PDE:

$$
\begin{aligned}-2xe^{-2t}+v_t&=v_{xx}+e^{-2t}\sin5x-2xe^{-2t}\\ v_t&=v_{xx}+e^{-2t}\sin5x\end{aligned}
$$

The $-2xe^{-2t}$ cancelled. That is a good sign you picked the right $w$. The boundary conditions are now $v(0,t)=0$ and $v_x(\frac\pi2,t)=0$, and

$$
v(x,0)=(1+\sin x)-(1+x)=\sin x-x
$$

### 2. Get the eigenfunctions

Held on the left, insulated on the right, $L=\frac\pi2$. From $X=a\cos\mu x+b\sin\mu x$:

$$
\begin{aligned}X(0)&=a=0\\ X'(\tfrac\pi2)&=b\mu\cos\frac{\mu\pi}2=0\end{aligned}
$$

Cosine is zero at odd multiples of $\frac\pi2$, so $\mu_n=2n-1$ and $X_n=\sin(2n-1)x$. The list is $\sin x,\ \sin3x,\ \sin5x,\dots$

### 3. Expand and substitute

Let $v=\sum T_n(t)\sin\mu_nx$ and move everything to one side:

$$
\sum_n\big[T_n'+\mu_n^2T_n-S_n\big]\sin\mu_nx=0
$$

The $\sin\mu_nx$ are linearly independent, so each bracket is zero:

$$
T_n'+\mu_n^2T_n=S_n(t)
$$

**Source.** $e^{-2t}\sin5x$ is mode $n=3$, because $\mu_3=5$. So $S_3=e^{-2t}$ and every other $S_n=0$.

**Starting values.** Let $T_n(0)=c_n$, so $\sum c_n\sin\mu_nx=\sin x-x$. The $\sin x$ is mode 1. The $x$ is not on the list, so integrate by parts, with $\frac2L=\frac4\pi$:

$$
\begin{aligned}&\int_0^{\pi/2}x\sin\mu_nx\,dx\\&\quad=\Big[-\frac{x\cos\mu_nx}{\mu_n}\Big]_0^{\pi/2}+\frac1{\mu_n}\int_0^{\pi/2}\cos\mu_nx\,dx\\&\quad=0+\frac{\sin(\mu_n\pi/2)}{\mu_n^2}=\frac{(-1)^{n+1}}{(2n-1)^2}\end{aligned}
$$

So the starting values are

$$
c_n=-\frac{4(-1)^{n+1}}{\pi(2n-1)^2},\quad\text{plus an extra }1\text{ when }n=1
$$

### 4. Solve the time ODEs

**Every mode except 3** has no source:

$$
T_n=c_ne^{-(2n-1)^2t}
$$

**Mode 3** has $\mu_3^2=25$:

$$
T_3'+25T_3=e^{-2t}
$$

Multiply by the integrating factor $e^{25t}$, so the left side becomes one derivative:

$$
\big(e^{25t}T_3\big)'=e^{25t}e^{-2t}=e^{23t}
$$

Integrate from $0$ to $t$:

$$
e^{25t}T_3-c_3=\frac{e^{23t}-1}{23}
$$

Multiply by $e^{-25t}$:

$$
T_3=c_3e^{-25t}+\frac{e^{-2t}-e^{-25t}}{23}
$$

### 5. Put it together

The initial condition is already built in through $c_n$. Add up the modes, and keep the extra $1$ from mode 1 and the forced part of mode 3 as separate terms. Then add $w$ back.

> [!success] Answer
> $$
> \begin{aligned}u={}&1+xe^{-2t}+e^{-t}\sin x+\frac{e^{-2t}-e^{-25t}}{23}\sin5x\\&-\sum_{n\ge1}\frac{4(-1)^{n+1}}{\pi(2n-1)^2}e^{-(2n-1)^2t}\sin(2n-1)x\end{aligned}
> $$

### Check it

At $x=0$ you get $1$. At $t=0$ the $\sin5x$ term is zero and the sum is the series for $x$, so $u=1+x+\sin x-x=1+\sin x$. At $x=\frac\pi2$ every $\cos(2n-1)x$ is zero, so the slope is just $e^{-2t}$.

## The finite-difference part

This part asks you to replace derivatives with differences and step forward by hand. Write $u_n^k$ for the value at position $x_n$ and time $t_k$.

$$
\begin{aligned}u_t&\approx\frac{u_n^{k+1}-u_n^k}{\Delta t}\\ u_{xx}&\approx\frac{u_{n+1}^k-2u_n^k+u_{n-1}^k}{\Delta x^2}\end{aligned}
$$

Put these into $u_t=\alpha^2u_{xx}+S$ and solve for the one new value:

> [!important] The formula
> $$
> \begin{aligned}u_n^{k+1}={}&u_n^k+s\,\big(u_{n+1}^k-2u_n^k+u_{n-1}^k\big)\\&+\Delta t\,S(x_n,t_k)\end{aligned}
> $$
>
> with $s=\dfrac{\alpha^2\Delta t}{\Delta x^2}$. It is stable only if $s\le\frac12$, and the error is $O(\Delta t,\Delta x^2)$.

### Example 3: one step by hand

> [!question] Problem
> $u_t=u_{xx}$ with $\Delta x=1$ and $\Delta t=\frac14$
>
> At $t=0$, three neighbouring values are $0,\ 4,\ 2$. Find the middle value at $t=\frac14$.

#### 1. Find $s$ and check stability

$$
s=\frac{1\cdot\frac14}{1^2}=\frac14\le\frac12
$$

So the scheme is stable.

#### 2. Plug in the old values

$$
u_{\text{new}}=4+\tfrac14\big(2-2(4)+0\big)=4-\tfrac64=2.5
$$

The hot spot cooled toward its neighbours, as it should.

### If an end gives $u_x$

Add one imaginary point just past the end and use a centred difference. For $u_x(L,t)=q$ at the last point $N$:

$$
\frac{u_{N+1}^k-u_{N-1}^k}{2\Delta x}=q\;\Rightarrow\;u_{N+1}^k=u_{N-1}^k+2\Delta x\,q
$$

Then use the main formula at $n=N$ with this value for $u_{N+1}^k$.

## Start practising

Start with the set-ups, then do the full problems in order. Write out your solution before you open an answer.

### Set-ups

> [!example]- Give $X_n$, $\mu_n$ and the time ODE: $\;u_t=9u_{xx}$, $\;u(0,t)=0$, $\;u_x(\pi,t)=0$
> $X_n=\sin\mu_nx$ with $\mu_n=\frac{2n-1}2$, and $\;T'+9\mu_n^2T=0$. The decay rate is $\frac{9(2n-1)^2}4$.

> [!example]- Give $X_n$, $\mu_n$ and the time ODE: $\;u_t=u_{xx}-3u$, $\;u_x(0,t)=u_x(2,t)=0$
> $X_n=\cos\frac{n\pi x}2$ for $n\ge0$, and $\;T'+(\mu_n^2+3)T=0$. The $n=0$ mode now fades like $e^{-3t}$, because heat leaks out along the sides.

> [!example]- Find $w$ and the source for $v$: $\;u_t=u_{xx}$, $\;u(0,t)=t$, $\;u_x(1,t)=2$
> $w=t+2x$. Then $w_t=1$ and $w_{xx}=0$, so $v_t=v_{xx}-1$.

### Full problems

#### Assignment 6, problem 4

*A steady state with mixed ends.*

$u_t=u_{xx}$, $\;0\lt x\lt1$

$u_x(0,t)=1$, $\;u(1,t)=0$, $\;u(x,0)=0$

> [!success]- Answer
> $w=x-1$ and $v(x,0)=1-x$. With $\mu_n=\frac{(2n-1)\pi}2$:
>
> $$
> u=x-1+\sum_{n\ge1}\frac2{\mu_n^2}e^{-\mu_n^2t}\cos\mu_nx
> $$

#### Assignment 7, problem 4

*Heat loss, a source and a time-dependent end.*

$u_t=u_{xx}-u+e^{-t}\sin x$, $\;0\lt x\lt\frac\pi2$

$u(0,t)=0$, $\;u_x(\frac\pi2,t)=e^{-t}$, $\;u(x,0)=x$

> [!success]- Answer
> $w=xe^{-t}$, and the heat loss on $w$ cancels $w_t$. Only mode 1 is left, with $k=1+1=2$:
>
> $$
> u=xe^{-t}+\big(e^{-t}-e^{-2t}\big)\sin x
> $$

#### 2018 Midterm 2, section 102, question 1

Heat flowing at both ends, so use the $x^2$ row of the table. Assume $\beta\gt0$ is not an integer.

$u_t=u_{xx}+e^{-\beta t}\cos3x-2$, $\;0\lt x\lt\pi$

$u_x(0,t)=\pi$, $\;u_x(\pi,t)=3\pi$, $\;u(x,0)=\cos x+x^2$

> [!success]- Answer
> $w=\pi x+x^2$, and $w_{xx}=2$ cancels the $-2$. Then $v(x,0)=\cos x-\pi x$:
>
> $$
> \begin{aligned}u={}&\pi x+x^2-\frac{\pi^2}2+e^{-t}\cos x\\&+\frac{e^{-\beta t}-e^{-9t}}{9-\beta}\cos3x+\sum_{n\text{ odd}}\frac4{n^2}e^{-n^2t}\cos nx\end{aligned}
> $$

#### December 2018 final, question 4(a)

*Time-dependent end, 14 marks. Part (b), 6 marks, asks for the finite-difference scheme. The official solution is in your PastFinals folder.*

$u_t=u_{xx}$, $\;0\lt x\lt\frac\pi2$

$u(0,t)=1-t$, $\;u_x(\frac\pi2,t)=1$, $\;u(x,0)=x$

> [!success]- Answer
> $w=x+1-t$, which leaves a source of $1$ and $v(x,0)=-1$. With $\mu_n=2n-1$:
>
> $$
> u=x+1-t+\frac4\pi\sum_{n\ge1}\frac{1-(1+\mu_n^2)e^{-\mu_n^2t}}{\mu_n^3}\sin\mu_nx
> $$

#### April 2023 final, question 2

*Steady state, then one finite-difference step, 20 marks. Your folder has no official solution, so this answer is mine, checked numerically.*

$u_t=u_{xx}+\sin x$, $\;0\lt x\lt\pi$

$u(0,t)=1$, $\;u(\pi,t)=0$, $\;u(x,0)=-\frac x\pi$

(d) With $\Delta t=0.1$ and $\Delta x=\frac\pi4$, estimate $u(\frac\pi4,0.1)$.

> [!success]- Answer
> $w=\sin x+1-\frac x\pi$ and $v(x,0)=-1-\sin x$:
>
> $$
> \begin{aligned}u={}&\sin x+1-\frac x\pi-e^{-t}\sin x\\&-\frac4\pi\sum_{n\text{ odd}}\frac{e^{-n^2t}}n\sin nx\end{aligned}
> $$
>
> (d) The starting profile is a straight line, so its second difference is zero: $-\frac14+0.1\sin\frac\pi4\approx-0.179$. This takes $u(0,0)=0$ from the initial condition. The boundary condition says $1$ there, which would give about $-0.017$, so state which one you use.

*Not covered here: deriving the heat equation, and proofs about Fourier series convergence.*

## Related notes
- [[10 Separation of Variables]]
- [[11 Standard Eigenvalue Problems]]
- [[12 Fourier Coefficients]]
- [[15 Inhomogeneous Boundary Conditions]]
- [[16 Heat Loss]]
- [[17 Eigenfunction Expansions]]
- [[18 Time-Dependent Boundary Conditions]]
- [[Integrating Factor for Mode ODEs]]
- [[09 Numerical Methods for PDEs]]
