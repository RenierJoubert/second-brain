#math #DifferentialEquationsII #PDEs

# Wave Equation Crash Course

You already know most of this. It is the heat equation method with one change: the time ODE is second order. So each mode oscillates instead of decaying, and you need two initial conditions instead of one.

Interactive version: [Wave Equation Crash Course](https://claude.ai/artifact/QH8YQafg23GZV4wQdkW8sB). See also [[Heat Equation Crash Course]] and [[Laplace Equation Crash Course]].

## What the equation says

$$
u_{tt} = c^2\,u_{xx}
$$

$u(x,t)$ is the height of a string at position $x$ and time $t$. The left side is acceleration and the right side is curvature, so a bent piece of string gets pulled back toward straight. It overshoots, and that is the vibration. The constant $c$ is the wave speed ($c=\sqrt{T/\rho}$, tension over density).

|  | Heat (you know this) | Wave |
|---|---|---|
| Time ODE | $T'+\alpha^2\mu_n^2T=0$ | $T''+c^2\mu_n^2T=0$ |
| Each mode | decays: $e^{-\alpha^2\mu_n^2t}$ | oscillates: $\cos c\mu_nt,\ \sin c\mu_nt$ |
| Initial conditions | one: $u(x,0)=f$ | two: position $u(x,0)=f$ and velocity $u_t(x,0)=g$ |
| Space part $X_n(x)$ | set by the boundary conditions | exactly the same |

> [!tip] What to expect on the exam
> Both past finals in your folder (December 2018 and April 2023) ask the same kind of wave question for 20 to 25 marks: a string with damping *and* a source, solved by eigenfunction expansion. Example 2 below is built to match it.

## How we solve it

These five steps work for every finite-string problem in the course.

### 1. Make the boundary conditions zero

If they aren't already, pick a simple $w(x,t)$ that satisfies them and write $u=w+v$. Then solve for $v$.

### 2. Get the eigenfunctions

The boundary conditions tell you $X_n(x)$ and $\mu_n$. They always satisfy $X_n''=-\mu_n^2X_n$.

If asked to separate variables, show $u=X(x)T(t)$ first:

$$
\frac{T''}{c^2T}=\frac{X''}{X}=-\mu^2
$$

### 3. Expand in those eigenfunctions

Write $u=\sum T_n(t)X_n(x)$. If there is a source, write $S=\sum S_n(t)X_n(x)$ too.

### 4. Solve one ODE per mode

Substitute into the PDE. Every $u_{xx}$ becomes $-\mu_n^2T_n$, so the PDE becomes an ODE in $t$:

$$
T_n''+c^2\mu_n^2T_n=S_n(t)
$$

Say why each mode separates: "the $X_n$ are linearly independent, so each coefficient must be zero."

### 5. Apply both initial conditions

With $f=\sum f_nX_n$ and $g=\sum g_nX_n$, use $T_n(0)=f_n$ and $T_n'(0)=g_n$. Then assemble $u=w+\sum T_nX_n$.

> [!important] The formula
> With no source and no damping, the result is always this:
>
> $$
> u=\sum_n\Big[f_n\cos(c\mu_nt)+\frac{g_n}{c\mu_n}\sin(c\mu_nt)\Big]X_n(x)
> $$
>
> Here $f_n=\frac2L\int_0^Lf\,X_n\,dx$, and the same for $g_n$. (Your lectures call these $b_n^f$ and $b_n^g$.)

## The decisions you make, in order

### Is the string infinite or finite?

Infinite, with no boundary conditions: use D'Alembert's formula and skip the five steps. Finite, with two boundary conditions: use the five steps.

### Which ends are fixed and which are free?

$u$ given means a fixed end and $u_x$ given means a free end. This one table gives you the eigenfunctions, and the $w$ you need if the boundary conditions aren't zero.

| Left end, right end | $X_n$ | $\mu_n$ | $w$, if the boundary values aren't zero |
|---|---|---|---|
| $u=a(t)$, $\;u=b(t)$ | $\sin\mu_nx$ | $\dfrac{n\pi}{L}$, $\,n\ge1$ | $a+(b-a)\dfrac xL$ |
| $u_x=a(t)$, $\;u_x=b(t)$ | $1,\ \cos\mu_nx$ | $\dfrac{n\pi}{L}$, $\,n\ge0$ | $ax+(b-a)\dfrac{x^2}{2L}$ |
| $u=a(t)$, $\;u_x=b(t)$ | $\sin\mu_nx$ | $\dfrac{(2n-1)\pi}{2L}$, $\,n\ge1$ | $a+bx$ |
| $u_x=a(t)$, $\;u=b(t)$ | $\cos\mu_nx$ | $\dfrac{(2n-1)\pi}{2L}$, $\,n\ge1$ | $b+a(x-L)$ |

If the source depends only on $x$ (like gravity, $-g$), let $w$ absorb it as well: solve $c^2w''+S(x)=0$ with the boundary conditions.

### What extra terms are in the PDE?

They only change the time ODE. The eigenfunctions stay the same.

| PDE | Time ODE | $T_n(t)$ |
|---|---|---|
| Plain: $u_{tt}=c^2u_{xx}$ | $T''+c^2\mu_n^2T=0$ | $A\cos c\mu_nt+B\sin c\mu_nt$ |
| Stiffness: $u_{tt}=c^2u_{xx}-\gamma u$ | $T''+(c^2\mu_n^2+\gamma)T=0$ | $A\cos\omega_nt+B\sin\omega_nt$, $\;\omega_n=\sqrt{c^2\mu_n^2+\gamma}$ |
| Damping: $u_{tt}+2\gamma u_t=c^2u_{xx}$ | $T''+2\gamma T'+c^2\mu_n^2T=0$ | $e^{-\gamma t}(A\cos\nu_nt+B\sin\nu_nt)$, $\;\nu_n=\sqrt{c^2\mu_n^2-\gamma^2}$ |
| Source: $\dots+S(x,t)$ | same left side $=S_n(t)$ | the above, plus a particular solution (for $e^{-2t}$, try $Ce^{-2t}$) |

### Can you read off the coefficients, or do you integrate?

If $f$, $g$ and $S$ are already made of your eigenfunctions, match terms. Only the modes that appear are nonzero, so you might solve just two ODEs. If something isn't on your list of eigenfunctions, integrate to get its coefficients. Exam questions are usually built so that you can match.

## What to watch out for

> [!warning] Traps
> - **Divide the velocity coefficient by the frequency**: Differentiating $\sin c\mu_nt$ brings out $c\mu_n$. So $c\mu_nB_n=g_n$, which means $B_n=\dfrac{g_n}{c\mu_n}$.
> - $w$ **changes both initial conditions**: Use $v(x,0)=f-w(x,0)$ and $v_t(x,0)=g-w_t(x,0)$. Put $w$ in the PDE too, and report $u=w+v$ at the end.
> - **One fixed end and one free end means odd multiples**: Use $\dfrac{(2n-1)\pi}{2L}$, not $\dfrac{n\pi}{L}$. Put in the actual $L$ before you compare with $f$ and $g$.
> - **Two free ends have an** $n=0$ **mode**: There $T''=0$, so $T_0=A+Bt$. With $u_t(x,0)=1-\cos2x$, the $1$ contributes a term $t$: the whole string drifts.
> - **Apply initial conditions last**: With a source, $T_n(0)$ and $T_n'(0)$ must include the particular solution. With damping, the derivative of $e^{-\gamma t}$ also adds $-\gamma A$.
> - **Check for** $\gamma u_t$ **or** $2\gamma u_t$: The 2018 final uses $2\gamma u_t$ and the 2023 final uses $\gamma u_t$. With $\gamma u_t$, the decay is $e^{-\gamma t/2}$ and $\nu_n=\sqrt{c^2\mu_n^2-\gamma^2/4}$.

## Example 1: boundary conditions that aren't zero

> [!question] Problem
> $u_{tt}=u_{xx}$ on $0\lt x\lt\pi$
>
> $u(0,t)=\pi t,\quad u(\pi,t)=2\pi t$
>
> $u(x,0)=\sin2x,\quad u_t(x,0)=\sin x+\pi+x$
>
> *2018 Midterm 2, section 101, question 2 (50 marks)*

### 1. Make the boundary conditions zero

**Find** $w$. Try a straight line in $x$, $w=A(t)\,x+B(t)$, and make it match both ends:

$$
\begin{aligned}w(0,t)=B&=\pi t\\ w(\pi,t)=A\pi+\pi t&=2\pi t\;\Rightarrow\;A=t\end{aligned}
$$

So $w=xt+\pi t=(\pi+x)t$. The first row of the table gives the same thing.

**Rewrite the PDE.** Put $u=w+v$ into $u_{tt}=u_{xx}$. Here $w_t=\pi+x$, so $w_{tt}=0$, and $w_x=t$, so $w_{xx}=0$:

$$
0+v_{tt}=0+v_{xx}\;\Rightarrow\;v_{tt}=v_{xx}
$$

**Rewrite the boundary conditions**, using $v=u-w$:

$$
\begin{aligned}v(0,t)&=\pi t-\pi t=0\\ v(\pi,t)&=2\pi t-2\pi t=0\end{aligned}
$$

**Rewrite both initial conditions.** At $t=0$, $w=0$ but $w_t=\pi+x$:

$$
\begin{aligned}v(x,0)&=\sin2x-0=\sin2x\\ v_t(x,0)&=(\sin x+\pi+x)-(\pi+x)=\sin x\end{aligned}
$$

The messy $\pi+x$ cancelled. That is a good sign you picked the right $w$.

### 2. Get the eigenfunctions

Put $v=X(x)T(t)$ into $v_{tt}=v_{xx}$ and divide by $XT$:

$$
XT''=X''T\;\Rightarrow\;\frac{T''}{T}=\frac{X''}{X}=-\mu^2
$$

The left side depends only on $t$ and the right side only on $x$, so both equal a constant. (A zero or positive constant gives only $X=0$ here.) The $x$ part is

$$
X''+\mu^2X=0,\qquad X(0)=X(\pi)=0
$$

with general solution $X=a\cos\mu x+b\sin\mu x$. Apply the two ends:

$$
\begin{aligned}X(0)&=a=0\\ X(\pi)&=b\sin\mu\pi=0\end{aligned}
$$

We need $b\ne0$, so $\sin\mu\pi=0$, which means $\mu\pi=n\pi$. So $\mu_n=n$ and $X_n=\sin nx$ for $n=1,2,3,\dots$

### 3. Expand

Add up all the modes, each with its own time function:

$$
v=\sum_{n\ge1}T_n(t)\sin nx
$$

### 4. Solve the time ODE

From $\frac{T''}{T}=-\mu_n^2=-n^2$:

$$
T_n''+n^2T_n=0
$$

Try $T=e^{rt}$. Then $r^2+n^2=0$, so $r=\pm in$, which gives cosines and sines:

$$
T_n=A_n\cos nt+B_n\sin nt
$$

### 5. Apply both initial conditions

Write $v$ and its time derivative first:

$$
\begin{aligned}v&=\sum(A_n\cos nt+B_n\sin nt)\sin nx\\ v_t&=\sum(-nA_n\sin nt+nB_n\cos nt)\sin nx\end{aligned}
$$

At $t=0$, every $\cos$ becomes $1$ and every $\sin nt$ becomes $0$.

**Position,** $v(x,0)=\sin2x$:

$$
A_1\sin x+A_2\sin2x+A_3\sin3x+\dots=\sin2x
$$

Match each sine on the left with the right: $A_2=1$ and every other $A_n=0$.

**Velocity,** $v_t(x,0)=\sin x$:

$$
1B_1\sin x+2B_2\sin2x+3B_3\sin3x+\dots=\sin x
$$

So $1\cdot B_1=1$, which gives $B_1=1$, and every other $B_n=0$. (If the right side had been $\sin3x$, you would have $3B_3=1$, so $B_3=\frac13$.)

**Put it together.** Only two modes survive:

$$
\begin{aligned}n=1:&\quad A_1=0,\;B_1=1\;\Rightarrow\;\sin t\,\sin x\\ n=2:&\quad A_2=1,\;B_2=0\;\Rightarrow\;\cos2t\,\sin2x\end{aligned}
$$

Then add $w$ back, because the question asks for $u$, not $v$.

> [!success] Answer
> $$
> u=(\pi+x)t+\cos2t\,\sin2x+\sin t\,\sin x
> $$

### Check it

| Condition | What the answer gives |
|---|---|
| $u(0,t)=\pi t$ | $\pi t+0+0$ |
| $u(\pi,t)=2\pi t$ | $(\pi+\pi)t+0+0$ |
| $u(x,0)=\sin2x$ | $0+1\cdot\sin2x+0$ |
| $u_t(x,0)=\sin x+\pi+x$ | $(\pi+x)-2\sin0\,\sin2x+\cos0\,\sin x$ |

## Example 2: damping and a source

I wrote this one to match the past finals, so that both of theirs stay fresh for you to practise on.

> [!question] Problem
> $u_{tt}+2\gamma u_t=u_{xx}+e^{-t}\sin3x$ on $0\lt x\lt\frac\pi2$, with $0\lt\gamma\lt1$
>
> $u(0,t)=0,\quad u_x(\frac\pi2,t)=0$
>
> $u(x,0)=\sin x,\quad u_t(x,0)=0$

### 1. Check the boundary conditions

Both right-hand sides are already $0$, so no $w$ is needed. Work with $u$ directly.

### 2. Get the eigenfunctions

Use the PDE *without* the source. Put $u=X(x)T(t)$ into $u_{tt}+2\gamma u_t=u_{xx}$ and divide by $XT$:

$$
\frac{T''+2\gamma T'}{T}=\frac{X''}{X}=-\mu^2
$$

The damping stays on the $T$ side, so the $x$ problem is the usual one:

$$
X''+\mu^2X=0,\qquad X(0)=0,\quad X'(\tfrac\pi2)=0
$$

Start from $X=a\cos\mu x+b\sin\mu x$. The left end gives $X(0)=a=0$, so $X=b\sin\mu x$ and $X'=b\mu\cos\mu x$. The right end gives

$$
b\mu\cos\frac{\mu\pi}2=0
$$

Cosine is zero at odd multiples of $\frac\pi2$, so

$$
\frac{\mu\pi}2=\frac{(2n-1)\pi}2\;\Rightarrow\;\mu_n=2n-1
$$

So $X_n=\sin(2n-1)x$, and the list is $\sin x,\ \sin3x,\ \sin5x,\dots$

### 3. Expand and substitute

Let $u=\sum T_n(t)\sin\mu_nx$. Differentiate term by term:

$$
\begin{aligned}u_t&=\sum T_n'\sin\mu_nx\\ u_{tt}&=\sum T_n''\sin\mu_nx\\ u_{xx}&=\sum-\mu_n^2T_n\sin\mu_nx\end{aligned}
$$

Write the source as $\sum S_n(t)\sin\mu_nx$, put everything into the PDE, and move it all to one side:

$$
\sum_n\big[T_n''+2\gamma T_n'+\mu_n^2T_n-S_n\big]\sin\mu_nx=0
$$

The $\sin\mu_nx$ are linearly independent, so each bracket is zero:

$$
T_n''+2\gamma T_n'+\mu_n^2T_n=S_n(t)
$$

**Find what each mode has to work with.** A *mode* is one term of the sum: one shape $\sin\mu_nx$ multiplied by its own $T_n(t)$. Each mode now has its own ODE, and to solve it you need three things: its source $S_n(t)$, its starting value $T_n(0)$ and its starting velocity $T_n'(0)$.

To get them, write each function you were given as a sum of the same sines, then match coefficients.

**Source.** Match with $e^{-t}\sin3x$:

$$
S_1\sin x+S_2\sin3x+\dots=e^{-t}\sin3x
$$

Only the $\sin3x$ term is there, so $S_2=e^{-t}$ and every other $S_n=0$. (Careful: $\sin3x$ is mode $n=2$, because $\mu_2=2(2)-1=3$.)

**Starting position.** Put $t=0$ into $u=\sum T_n(t)\sin\mu_nx$ and match with $u(x,0)=\sin x$:

$$
T_1(0)\sin x+T_2(0)\sin3x+\dots=\sin x
$$

So $T_1(0)=1$ and every other $T_n(0)=0$.

**Starting velocity.** Do the same with $u_t(x,0)=0$:

$$
T_1'(0)\sin x+T_2'(0)\sin3x+\dots=0
$$

So every $T_n'(0)=0$.

**Collect the results,** one row per mode. Each row is now its own separate problem:

| Mode | $S_n$ | $T_n(0)$ | $T_n'(0)$ | What happens |
|---|---|---|---|---|
| $n=1$: $\sin x$ | $0$ | $1$ | $0$ | starts displaced, then is left alone |
| $n=2$: $\sin3x$ | $e^{-t}$ | $0$ | $0$ | starts flat, then the source pushes it |
| $n\ge3$ | $0$ | $0$ | $0$ | starts flat with no push, so it never moves |

So $T_n=0$ for every $n\ge3$, and the infinite sum shrinks to two terms. Put $\mu_1^2=1$ and $\mu_2^2=9$ into the ODE for the two that are left:

$$
\begin{aligned}T_1''+2\gamma T_1'+T_1&=0\\ T_2''+2\gamma T_2'+9T_2&=e^{-t}\end{aligned}
$$

### 4. Solve the time ODEs

**Homogeneous part, both modes.** Try $T=e^{rt}$:

$$
r^2+2\gamma r+\mu_n^2=0
$$

$$
\begin{aligned}r&=\frac{-2\gamma\pm\sqrt{4\gamma^2-4\mu_n^2}}2\\&=-\gamma\pm\sqrt{\gamma^2-\mu_n^2}\end{aligned}
$$

Since $\gamma\lt1$ and every $\mu_n\ge1$, the number under the root is negative. That is why they tell you $\gamma\lt1$. Pull out an $i$:

$$
r=-\gamma\pm i\nu_n,\qquad\nu_n=\sqrt{\mu_n^2-\gamma^2}
$$

Roots $-\gamma\pm i\nu$ give $e^{-\gamma t}(A\cos\nu t+B\sin\nu t)$. Here $\nu_1=\sqrt{1-\gamma^2}$ and $\nu_2=\sqrt{9-\gamma^2}$.

**Particular part, mode 2 only.** The source is $e^{-t}$, so try $T_p=Ce^{-t}$. Then $T_p'=-Ce^{-t}$ and $T_p''=Ce^{-t}$:

$$
Ce^{-t}+2\gamma(-Ce^{-t})+9Ce^{-t}=e^{-t}
$$

Divide by $e^{-t}$:

$$
C(1-2\gamma+9)=1\;\Rightarrow\;C=\frac1{10-2\gamma}
$$

**General solutions:**

$$
\begin{aligned}T_1&=e^{-\gamma t}(A\cos\nu_1t+B\sin\nu_1t)\\ T_2&=e^{-\gamma t}(A\cos\nu_2t+B\sin\nu_2t)+Ce^{-t}\end{aligned}
$$

Each mode has its own $A$ and $B$.

### 5. Apply both initial conditions

**Do the derivative once.** By the product rule, $T=e^{-\gamma t}(A\cos\nu t+B\sin\nu t)$ has

$$
\begin{aligned}T'={}&-\gamma e^{-\gamma t}(A\cos\nu t+B\sin\nu t)\\&+e^{-\gamma t}(-\nu A\sin\nu t+\nu B\cos\nu t)\end{aligned}
$$

At $t=0$ this becomes

$$
T(0)=A,\qquad T'(0)=-\gamma A+\nu B
$$

**Mode 1,** with $T_1(0)=1$ and $T_1'(0)=0$:

$$
\begin{aligned}A&=1\\-\gamma(1)+\nu_1B&=0\;\Rightarrow\;B=\frac\gamma{\nu_1}\end{aligned}
$$

**Mode 2,** with $T_2(0)=0$ and $T_2'(0)=0$. Now $Ce^{-t}$ adds $C$ to the value and $-C$ to the derivative:

$$
A+C=0\;\Rightarrow\;A=-C
$$

$$
\begin{aligned}-\gamma A+\nu_2B-C&=0\\ \gamma C+\nu_2B-C&=0\\ \nu_2B&=C(1-\gamma)\\ B&=\frac{C(1-\gamma)}{\nu_2}\end{aligned}
$$

**Substitute back** into $T_2$ and factor out $C$:

$$
\begin{aligned}T_2&=e^{-\gamma t}\Big({-C}\cos\nu_2t+\frac{C(1-\gamma)}{\nu_2}\sin\nu_2t\Big)+Ce^{-t}\\&=C\Big[e^{-t}-e^{-\gamma t}\Big(\cos\nu_2t-\frac{1-\gamma}{\nu_2}\sin\nu_2t\Big)\Big]\end{aligned}
$$

> [!success] Answer
> $$
> u=T_1(t)\sin x+T_2(t)\sin3x
> $$
>
> $$
> T_1=e^{-\gamma t}\Big[\cos\nu_1t+\frac\gamma{\nu_1}\sin\nu_1t\Big]
> $$
>
> $$
> T_2=C\Big[e^{-t}-e^{-\gamma t}\Big(\cos\nu_2t-\frac{1-\gamma}{\nu_2}\sin\nu_2t\Big)\Big]
> $$
>
> with $C=\dfrac1{10-2\gamma}$, $\;\nu_1=\sqrt{1-\gamma^2}$ and $\nu_2=\sqrt{9-\gamma^2}$.

### Check it

At $t=0$, $T_1=1$ and $T_2=C[1-1]=0$, so $u(x,0)=\sin x$. At $x=0$ both sines are $0$. At $x=\frac\pi2$, the slopes $\cos\frac\pi2$ and $3\cos\frac{3\pi}2$ are both $0$. As $t$ grows everything dies out, which makes sense with damping and a fading source.

## D'Alembert: the other way to solve it

On an infinite string there are no boundary conditions, so there are no eigenfunctions. Use this instead. It is on your formula sheet.

$$
u=\tfrac12\big[f(x-ct)+f(x+ct)\big]+\frac1{2c}\int_{x-ct}^{x+ct}g(s)\,ds
$$

To find $u$ at one point, walk back to $t=0$ along the two characteristic lines. They land at two feet, $x-ct$ and $x+ct$. Average $f$ at the two feet, then add $\frac1{2c}$ times the area under $g$ between them.

### Example 3: a box-shaped pulse (Lecture 25)

> [!question] Problem
> $u_{tt}=u_{xx}$ on $-\infty\lt x\lt\infty$
>
> $u(x,0)=f(x)=1$ for $|x|\le1$ and $0$ elsewhere, $\;u_t(x,0)=0$

#### 1. Put it in the formula

Here $c=1$ and $g=0$, so the integral disappears:

$$
u=\tfrac12\,f(x-t)+\tfrac12\,f(x+t)
$$

Each half is worth $\frac12$ when its foot is inside the pulse and $0$ when it isn't.

#### 2. Find where each half is nonzero

The **right-moving half** needs its foot $x-t$ between $-1$ and $1$. Add $t$ to all three parts:

$$
-1\le x-t\le1\;\Rightarrow\;t-1\le x\le t+1
$$

The **left-moving half** needs $x+t$ between $-1$ and $1$. Subtract $t$:

$$
-1\le x+t\le1\;\Rightarrow\;-t-1\le x\le-t+1
$$

The four edges $x=t\pm1$ and $x=-t\pm1$ are the characteristic lines.

#### 3. Find where they overlap

Both halves are on when $x$ is at least $t-1$ and at most $1-t$:

$$
t-1\le x\le1-t
$$

This is only possible while $t-1\le1-t$, so $t\le1$. After $t=1$ the halves have separated. So:

$$
u=\begin{cases}1&\text{both halves on}\\ \tfrac12&\text{exactly one on}\\ 0&\text{neither on}\end{cases}
$$

#### 4. Put in times and sketch

| Time | Right half on | Left half on | Shape of the string |
|---|---|---|---|
| $t=0$ | $[-1,1]$ | $[-1,1]$ | $1$ on $[-1,1]$ |
| $t=\frac12$ | $[-\frac12,\frac32]$ | $[-\frac32,\frac12]$ | $1$ on $[-\frac12,\frac12]$, then $\frac12$ out to $\pm\frac32$ |
| $t=1$ | $[0,2]$ | $[-2,0]$ | $\frac12$ on $[-2,2]$, about to split |
| $t=\frac32$ | $[\frac12,\frac52]$ | $[-\frac52,-\frac12]$ | two boxes of height $\frac12$, with a gap between $-\frac12$ and $\frac12$ |

To see this for any point, use the x-t diagram on the [interactive page](https://claude.ai/artifact/QH8YQafg23GZV4wQdkW8sB).

To draw this by hand, start a line of slope $\pm\frac1c$ from each edge of the pulse. Those four lines cut the plane into regions, and $u$ has one expression in each. The two halves separate at $t=\frac1c$.

### On a finite string

The same formula works if you first extend $f$ and $g$ past the ends: **odd** about a fixed end, **even** about a free end. With two fixed or two free ends, the extension has period $2L$.

Questions often ask you to compare the two methods. Take the $v$ problem from Example 1, with $c=1$. Both ends are fixed, so we need odd extensions with period $2\pi$. Both $f=\sin2x$ and $g=\sin x$ already are, so plug them straight in:

$$
\begin{aligned}v={}&\tfrac12[\sin(2x-2t)+\sin(2x+2t)]\\&+\tfrac12\int_{x-t}^{x+t}\sin s\,ds\end{aligned}
$$

**First part.** Expand both sines with $\sin(\alpha\pm\beta)$. The $\cos2x\sin2t$ terms cancel:

$$
\begin{aligned}&\tfrac12[\sin2x\cos2t-\cos2x\sin2t\\&\quad+\sin2x\cos2t+\cos2x\sin2t]=\sin2x\cos2t\end{aligned}
$$

**Second part.** Integrate, then expand both cosines with $\cos(\alpha\pm\beta)$. The $\cos x\cos t$ terms cancel:

$$
\begin{aligned}\tfrac12\big[-\cos s\big]_{x-t}^{x+t}&=\tfrac12[\cos(x-t)-\cos(x+t)]\\&=\tfrac12[2\sin x\sin t]=\sin x\sin t\end{aligned}
$$

So $v=\cos2t\,\sin2x+\sin t\,\sin x$, the same as Example 1. Both identities are on the formula sheet.

## Start practising

Start with the set-ups, because choosing the right $X_n$ and time ODE is most of the work. Then do the full problems in order, and write out your solution before you open an answer.

### Set-ups: give $X_n$, $\mu_n$ and the time ODE

> [!example]- $u_{tt}=4u_{xx}$, $\;u(0,t)=u(3,t)=0$
> $X_n=\sin\frac{n\pi x}3$, $\mu_n=\frac{n\pi}3$, $\;T''+4\mu_n^2T=0$. Here $c=2$, so the frequency is $\frac{2n\pi}3$.

> [!example]- $u_{tt}+2\gamma u_t=u_{xx}$, $\;u_x(0,t)=0$, $\;u(\frac\pi2,t)=0$
> $X_n=\cos(2n-1)x$, $\mu_n=2n-1$, $\;T''+2\gamma T'+(2n-1)^2T=0$.

> [!example]- $u_{tt}=u_{xx}-5u$, $\;u_x(0,t)=u_x(\pi,t)=0$
> $X_n=\cos nx$ for $n\ge0$, $\mu_n=n$, $\;T''+(n^2+5)T=0$. The $n=0$ mode now oscillates at $\sqrt5$ instead of drifting, because of the stiffness.

### Full problems

#### Assignment 8, problem 1

*Like Example 1, with a constant boundary value.*

$u_{tt}=u_{xx}$, $\;0\le x\le1$

$u(0,t)=0$, $\;u(1,t)=1$

$u(x,0)=\sin\pi x+x$, $\;u_t(x,0)=\sin3\pi x$

> [!success]- Answer
> $w=x$, then match modes 1 and 3.
>
> $$
> u=x+\cos\pi t\,\sin\pi x+\frac{\sin3\pi t}{3\pi}\sin3\pi x
> $$

#### 2018 Midterm 2, section 102, question 2

Stiffness. Then set $\gamma=0$ and compare with D'Alembert.

$u_{tt}=u_{xx}-\gamma u$, $\;0\lt x\lt\pi$, $\;\gamma\ge0$

$u(0,t)=u(\pi,t)=0$

$u(x,0)=\sin x$, $\;u_t(x,0)=\sin2x$

> [!success]- Answer
> $$
> u=\cos(\sqrt{1+\gamma}\,t)\sin x+\frac{\sin(\sqrt{4+\gamma}\,t)}{\sqrt{4+\gamma}}\sin2x
> $$
>
> With $\gamma=0$ this is $\cos t\sin x+\frac12\sin2t\sin2x$, which matches D'Alembert.

#### Assignment 8, problem 3

D'Alembert on an infinite string. Sketch $t=0,\frac12,1,2$.

$c=1$, $\;g=0$, $\;f=1-|x|$ for $|x|\le1$ and $0$ elsewhere

> [!success]- Answer
> $t=0$: a triangle with peak $1$ at $x=0$.
>
> $t=\frac12$: flat at height $\frac12$ for $|x|\le\frac12$, then straight down to $0$ at $x=\pm\frac32$.
>
> $t=1$: two triangles with peak $\frac12$ at $x=\pm1$, just touching at $x=0$.
>
> $t=2$: the same two triangles at $x=\pm2$, with a flat gap for $|x|\le1$.

#### 2023 Midterm 2, question 2

*Two free ends, a step in velocity, and D'Alembert at a point. You have to integrate here.*

$u_{tt}=u_{xx}$, $\;0\le x\le2$, $\;u_x(0,t)=u_x(2,t)=0$

$u(x,0)=0$, $\;u_t(x,0)=0$ for $0\le x\lt1$ and $1$ for $1\le x\le2$

(a) Solve by separation of variables. (c) Find $u(1,4)$ with D'Alembert.

> [!success]- Answer
> $$
> u=\frac t2-\sum_{n\ge1}\frac4{(n\pi)^2}\sin\frac{n\pi}2\,\sin\frac{n\pi t}2\,\cos\frac{n\pi x}2
> $$
>
> The $\frac t2$ is the $n=0$ mode. For (c), extend $g$ evenly with period $4$ and integrate from $-3$ to $5$: $u(1,4)=\frac12(2+2)=2$.

#### December 2018 final, question 3

*Damping and a source, 20 marks. The official solution is in your PastFinals folder.*

$u_{tt}+2\gamma u_t=u_{xx}+e^{-2t}\cos5x$, $\;0\lt x\lt\frac\pi2$, $\;0\lt\gamma\lt1$

$u_x(0,t)=0$, $\;u(\frac\pi2,t)=0$

$u(x,0)=0$, $\;u_t(x,0)=\cos3x$

> [!success]- Answer
> With $\nu_2=\sqrt{9-\gamma^2}$ and $\nu_3=\sqrt{25-\gamma^2}$:
>
> $$
> u=T_2(t)\cos3x+T_3(t)\cos5x
> $$
>
> $$
> T_2=\frac{e^{-\gamma t}}{\nu_2}\sin\nu_2t
> $$
>
> $$
> T_3=\frac1{29-4\gamma}\Big[e^{-2t}-e^{-\gamma t}\Big(\cos\nu_3t-\frac{2-\gamma}{\nu_3}\sin\nu_3t\Big)\Big]
> $$

#### April 2023 final, question 3

*Damping and a source, 25 marks. Your folder has no official solution, so this answer is mine, checked numerically.*

$u_{tt}+\gamma u_t=u_{xx}+e^{-2t}\sin\frac{3x}2$, $\;0\le x\le\pi$, $\;0\lt\gamma\lt1$

$u(0,t)=0$, $\;u_x(\pi,t)=0$

$u(x,0)=\sin\frac{5x}2$, $\;u_t(x,0)=0$

> [!success]- Answer
> It is $\gamma u_t$, not $2\gamma u_t$. With $\nu_2=\frac12\sqrt{9-\gamma^2}$ and $\nu_3=\frac12\sqrt{25-\gamma^2}$:
>
> $$
> u=T_2(t)\sin\tfrac{3x}2+T_3(t)\sin\tfrac{5x}2
> $$
>
> $$
> T_2=\frac4{25-8\gamma}\Big[e^{-2t}-e^{-\gamma t/2}\Big(\cos\nu_2t-\frac{4-\gamma}{2\nu_2}\sin\nu_2t\Big)\Big]
> $$
>
> $$
> T_3=e^{-\gamma t/2}\Big[\cos\nu_3t+\frac\gamma{2\nu_3}\sin\nu_3t\Big]
> $$

*Not covered here: the string derivation (Lecture 23) and the finite-difference scheme for the wave equation (Lecture 12).*

## Related notes
- [[10 Separation of Variables]]
- [[11 Standard Eigenvalue Problems]]
- [[12 Fourier Coefficients]]
- [[13 Extensions and Convergence]]
- [[17 Eigenfunction Expansions]]
- [[08 Intro to PDEs - Heat and Wave Equations]]
- [[09 Numerical Methods for PDEs]]
