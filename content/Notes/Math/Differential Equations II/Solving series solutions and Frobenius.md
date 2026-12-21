#math #DifferentialEquationsII

These are for ODEs whose coefficients depend on $x$, so guessing $e^{rx}$ doesn't work. Instead we guess a power series, plug it in, and the equation tells us the coefficients one at a time. On both past finals this is Q1, worth 20 marks: classify the points, find two solutions (three nonzero terms each), and give the radius of convergence.

Always start by putting the equation in standard form:
$$P(x)y''+Q(x)y'+R(x)y=0\;\Longrightarrow\;y''+p\,y'+q\,y=0,\qquad p=\frac QP,\quad q=\frac RP$$

### Step 1: classify the points

1. Find where $P(x)=0$, **including complex roots**. Also look for places where $p$ or $q$ isn't analytic ($\ln x$ or $\sqrt x$ at $0$, $\cot x$ at $n\pi$).
2. At each of those points $x_0$, cancel common factors in $p$ and $q$, then take
$$p_0=\lim_{x\to x_0}(x-x_0)\,p,\qquad q_0=\lim_{x\to x_0}(x-x_0)^2\,q$$
3. Both finite means **regular singular**. Either one infinite means **irregular singular**.
4. Write "every other point is ordinary". You get marks for saying it.

### Step 2: pick the series

| The point $x_0$ is | Guess | Free constants |
|---|---|---|
| Ordinary ($P(x_0)\neq0$) | $y=\sum a_n(x-x_0)^n$ | $a_0$ and $a_1$, which give two solutions |
| Regular singular | $y=\sum a_n(x-x_0)^{n+r}$, with $a_0\neq0$ (Frobenius) | $a_0$, and $r$ comes from the indicial equation |
| Irregular singular | not covered in this course | just classify it |

If $x_0\neq0$, substitute $t=x-x_0$ first and rewrite every coefficient in $t$ (e.g. about $x_0=1$, $x=1+t$ and $1-x^2=-t(2+t)$).

# The process at an ordinary point

1. Write the sums. The derivatives start later because the first terms differentiate to $0$:
$$y=\sum_{n\ge0}a_nx^n,\quad y'=\sum_{n\ge1}na_nx^{n-1},\quad y''=\sum_{n\ge2}n(n-1)a_nx^{n-2}$$
2. Multiply each coefficient into its sum, so each sum has one power like $x^{n+k}$.
3. **Shift** so every sum has $x^m$: if a sum has $x^{n+k}$, put $n=m-k$. So $\sum_{n\ge2}n(n-1)a_nx^{n-2}$ becomes $\sum_{m\ge0}(m+2)(m+1)a_{m+2}x^m$.
4. **Peel off** the low $m$ terms until all the sums start at the same $m$. These leftover equations matter (e.g. $2a_2=0$ forces $a_2=0$).
5. Set the coefficient of each $x^m$ to $0$ and solve for the highest one, e.g. $a_{m+2}$ in terms of $a_m$. That's the **recurrence**.
6. Get $y_1$ from $a_0=1,\ a_1=0$ and $y_2$ from $a_0=0,\ a_1=1$. Keep going until each has three nonzero terms.
7. If there are initial conditions, $a_0=y(0)$ and $a_1=y'(0)$.

What the recurrence step tells me:
- $a_{m+2}$ from $a_m$: the evens come from $a_0$ and the odds from $a_1$.
- $a_{m+3}$ from $a_m$ (when there's an $x^3y''$ or $xy$ term): usually $a_2=0$, so I get $a_0,a_3,a_6,\dots$ and $a_1,a_4,a_7,\dots$
- A coefficient like $\sin x$ or $e^x$: expand it as a Taylor series and match $x^0,x^1,x^2,\dots$ one at a time. There won't be a neat recurrence.

# The process at a regular singular point (Frobenius)

1. Show the point is regular singular ($p_0$ and $q_0$ finite).
2. Get the **indicial equation** $r(r-1)+p_0r+q_0=0$. Call the roots $r_1\ge r_2$.
3. Write the sums. Here **every sum starts at $n=0$**:
$$y=\sum a_nx^{n+r},\quad y'=\sum(n+r)a_nx^{n+r-1},\quad y''=\sum(n+r)(n+r-1)a_nx^{n+r-2}$$
4. Multiply in, then shift so everything is $x^{m+r}$.
5. The lowest power ($m=0$) gives $a_0F(r)=0$. Since $a_0\neq0$, $F(r)=0$. This should be the indicial equation again, which is a good check.
6. For $m\ge1$, write the recurrence for $a_m$ with $r$ still as a letter. Factor $F(m+r)$, things often cancel.
7. Plug in $r_1$ and get three nonzero terms for $y_1$. Then the second solution depends on how far apart the roots are:

| $r_1-r_2$ | Form of $y_2$ | What to do |
|---|---|---|
| not an integer | $x^{r_2}\sum a_nx^n$ | plug $r_2$ into the same recurrence (both past finals) |
| $0$ (repeated root) | $y_1\ln x+x^{r_1}\sum_{n\ge1}b_nx^n$ | a log term always shows up, give the form |
| a positive integer $N$ | $a\,y_1\ln x+x^{r_2}\sum b_nx^n$, $a$ may be $0$ | try $r_2$ anyway. At $m=N$ you get $0\cdot a_N=(\text{stuff})$. If stuff $=0$, $a_N$ is free and there's no log (Bessel $\nu=\frac12$) |

The answer looks like $y=c_1x^{r_1}(1+\dots)+c_2x^{r_2}(1+\dots)$.

# Radius of convergence

- **By inspection** ("minimum radius"): the distance from $x_0$ to the nearest **other** singular point, complex ones included. A Frobenius series converges at least on $0<x-x_0<\rho$.
- **By the ratio test**: if the recurrence gives $\frac{a_{m+k}}{a_m}\to L$, the series converges for $|x|^k<\frac1{|L|}$.

| $P(x)$ | Singular points | Radius about $0$ |
|---|---|---|
| $x^2-1$ | $\pm1$ | $1$ |
| $1+x^2$ | $\pm i$ (none on the real line) | $1$ |
| $x^2+4$ | $\pm2i$ | $2$ |
| $1+x^3$ | $-1$, $\frac12\pm\frac{\sqrt3}2i$ | $1$ |

# Things that trip me up

- **Divide by $P$ before the limits.** The limits use $p=Q/P$, not $Q$.
- **Complex singular points count** for the radius, even though nothing goes wrong on the real line.
- **Three nonzero terms means skip zeros.** If every later coefficient is $0$, the solution is a polynomial (like $y_2=x$). Write it exactly and say so.
- **Start indices.** At an ordinary point $y'$ starts at $n=1$ and $y''$ at $n=2$. In Frobenius everything starts at $n=0$.
- **Don't mix up the roots.** $y_1$ goes with the larger root $r_1$.

See also [[Series Solutions Crash Course]], [[03 Ordinary and Singular Points]], [[06 Frobenius Method]].
