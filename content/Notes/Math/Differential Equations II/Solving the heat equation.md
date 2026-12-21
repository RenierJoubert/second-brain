#math #DifferentialEquationsII #PDEs

The heat equation is $u_t = \alpha^2 u_{xx}$, plus maybe some extra terms. It only has **one** initial condition, $f = u(x,0)$ (the starting temperature), and every mode **decays** instead of oscillating.

### What extra terms are in the PDE?

They only change the time ODE. The eigenfunctions stay the same.

| PDE | Time ODE | $T_n(t)$ with no source |
|---|---|---|
| Plain: $u_t=\alpha^2u_{xx}$ | $T'+\alpha^2\mu_n^2T=0$ | $c_n e^{-\alpha^2\mu_n^2t}$ |
| Heat loss: $u_t=\alpha^2u_{xx}-\beta u$ | $T'+(\alpha^2\mu_n^2+\beta)T=0$ | $c_n e^{-(\alpha^2\mu_n^2+\beta)t}$ |
| Source: $\dots+S(x,t)$ | same left side $=S_n(t)$ | use the integrating factor (step 5) |

With heat loss, put the $\beta$ on the $T$ side when you separate, so the $X$ problem stays the normal one.

### Steady state or just $w$?

Both are a function you subtract so that $v$ has zero boundary conditions. Pick based on the problem:

| Problem looks like | Subtract | What it does |
|---|---|---|
| Constant BCs, and the source depends on $x$ only (or there's no source) | the **steady state** $u_\infty(x)$: solve $0=\alpha^2u_\infty''+S(x)-\beta u_\infty$ with the BCs | fixes the ends **and** cancels the source, so $v$ has no source |
| BCs that depend on $t$, or a source that depends on $t$ | $w=A(t)x+B(t)$ matching the ends | only fixes the ends. Everything else goes into $v$'s source |
| Slope given at **both** ends, $u_x=a(t)$ and $u_x=b(t)$ | $w=ax+(b-a)\dfrac{x^2}{2L}$ | a straight line can't have two different slopes |

A straight line is only the steady state when there's no source. If the question says "find the steady state", it means $u_\infty$, not just a line through the ends.

# The process

1. **Make the BCs zero.** Write $u=w+v$ (or $u=u_\infty+v$). Then rewrite **all three** things for $v$:
	- PDE: $v$'s source is $S+\alpha^2w_{xx}-w_t$ (and $-\beta w$ with heat loss). A $w$ that moves in time, like $w=t$, leaves a $-1$ here.
	- BCs: now all zero.
	- IC: $v(x,0)=f(x)-w(x,0)$.
2. **Find the eigenfunctions** from the zero BCs, using separation of variables on $X$.

## Possible Eigen functions / values

| BCs on $X$                       | Physical setup                         | $\mu_n$                | $X_n$                           | $n$           |
| -------------------------------- | -------------------------------------- | ---------------------- | ------------------------------- | ------------- |
| $X(0) = X(L) = 0$                | both ends in ice (Dirichlet)           | $\frac{n\pi}{L}$       | $\sin\mu_nx$                    | $1, 2, \dots$ |
| $X'(0) = X'(L) = 0$              | both ends insulated (Neumann)          | $\frac{n\pi}{L}$       | $1$ and $\cos\mu_nx$            | $0, 1, \dots$ |
| $X(-L) = X(L)$, $X'(-L) = X'(L)$ | thin ring (periodic)                   | $\frac{n\pi}{L}$       | $1$, $\cos\mu_nx$, $\sin\mu_nx$ | $0, 1, \dots$ (sines from $1$) |
| $X(0) = 0$, $X'(L) = 0$          | ice at $0$, insulated at $L$ (mixed A) | $\frac{(2n-1)\pi}{2L}$ | $\sin\mu_nx$                    | $1, 2, \dots$ |
| $X'(0) = 0$, $X(L) = 0$          | insulated at $0$, ice at $L$ (mixed B) | $\frac{(2n-1)\pi}{2L}$ | $\cos\mu_nx$                    | $1, 2, \dots$ |

3. **Write everything in the eigenfunctions.** $v=\sum T_n(t)X_n(x)$, the source $S=\sum S_n(t)X_n(x)$, and the IC $v(x,0)=\sum c_nX_n(x)$.
	- If a function is already one of my $X_n$ (like $e^{-t}\sin 3x$), read the coefficient off.
	- Otherwise integrate: $c_n=\frac{2}{L}\int_0^L f\,X_n\,dx$. With cosines, the constant term is $\frac{a_0}{2}$, the **average** of $f$.
	- Check the function is really in my family first. $\sin x$ is **not** in $\sin\frac{(2n-1)x}{2}$, so it needs the integral.
	- Handy one: on $(0,\pi)$, $-1=-\frac{4}{\pi}\sum_{n\text{ odd}}\frac{\sin nx}{n}$. A constant hits **every odd mode**.
4. **Get one ODE per mode.** Put the sums into the PDE: $v_t=\sum T_n'X_n$ and $v_{xx}=-\sum\mu_n^2T_nX_n$. That gives $\sum\big[T_n'+\alpha^2\mu_n^2T_n-S_n\big]X_n=0$. Since the $X_n$ are linearly independent, each bracket is zero:
$$T_n'+\alpha^2\mu_n^2T_n=S_n(t),\qquad T_n(0)=c_n$$
5. **Solve each mode with the integrating factor.** With $k=\alpha^2\mu_n^2$, multiply by $e^{kt}$ to get $(e^{kt}T_n)'=e^{kt}S_n$, then integrate from $0$ to $t$:
$$T_n(t)=e^{-kt}\Big[c_n+\int_0^te^{ks}S_n(s)\,ds\Big]$$
This handles resonance on its own (when $S_n$ has $e^{-kt}$ in it, you just get a $t$). Common results:

| $S_n(t)$ | $T_n(t)$ |
|---|---|
| $0$ | $c_ne^{-kt}$ |
| $A$ (constant) | $\frac{A}{k}+\big(c_n-\frac{A}{k}\big)e^{-kt}$ |
| $Ae^{-bt}$, with $b\neq k$ | $\frac{A}{k-b}\big(e^{-bt}-e^{-kt}\big)+c_ne^{-kt}$ |
| $Ae^{-kt}$ (resonance) | $(At+c_n)e^{-kt}$ |
| anything, when $k=0$ (the $n=0$ mode) | $c_n+\int_0^tS_n(s)\,ds$ |

6. **See which modes actually matter.** A mode with $S_n=0$ **and** $c_n=0$ stays zero forever. A source that is one eigenfunction only pushes one mode. A constant or $x$ source pushes lots of them.
7. **Put it back together.** $u=w+\sum T_nX_n$. Don't forget the $w$. Replace any Kronecker deltas with the actual terms, and write the $c_n$ out (like $-\frac{4}{n\pi}$ for odd $n$).
8. **Check it.** The ends should give the BCs, $t=0$ should give $f$, and as $t\to\infty$ it should settle to the steady state (if there is one).

Note that the official solutions write step 3 to 5 for a general $n$, with Kronecker deltas like $S_n=e^{-2t}\delta_{n3}$, and only collapse the sum at the very end.

## One finite difference step

$$u(x,t+\Delta t)=u(x,t)+\Delta t\Big[\alpha^2\frac{u(x+\Delta x,t)-2u(x,t)+u(x-\Delta x,t)}{\Delta x^2}+S\Big]$$

- At $t=0$ use the IC at **every** grid point (even the ends), then use the BCs from the next step on.
- Stable only if $s=\frac{\alpha^2\Delta t}{\Delta x^2}\le\frac12$.
- First order in time, second order in space.

See also [[Heat Equation Crash Course]], [[Solving the wave equation]], [[17 Eigenfunction Expansions]].
