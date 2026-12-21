#math #DifferentialEquationsII

# Series Solutions Crash Course

When the coefficients depend on $x$, guessing $e^{rx}$ stops working. So guess a power series instead. Put it in, line up the powers, and the equation gives you the coefficients one at a time. Both past finals open with this question, for 20 marks.

Interactive version: [Series Solutions Crash Course](https://claude.ai/artifact/G7CjD7gcENCoAHDhwvp2L8). See also [[Heat Equation Crash Course]], [[Wave Equation Crash Course]] and [[Laplace Equation Crash Course]].

## What the method does

$$
P(x)\,y''+Q(x)\,y'+R(x)\,y=0\;\Longrightarrow\;y''+p\,y'+q\,y=0,\quad p=\frac QP,\ \ q=\frac RP
$$

Divide by $P$ first, because every test uses $p$ and $q$. The point you expand about, $x_0$, decides which series you guess.

| Point $x_0$ | How to tell | What to guess |
|---|---|---|
| Ordinary | $p$ and $q$ are fine at $x_0$. With polynomial coefficients, that just means $P(x_0)\ne0$. | $y=\sum a_n(x-x_0)^n$. Both $a_0$ and $a_1$ stay free, which gives two solutions. |
| Regular singular | $P(x_0)=0$, but both limits are finite: $p_0=\lim(x-x_0)\,p$ and $q_0=\lim(x-x_0)^2q$ | $y=\sum a_n(x-x_0)^{n+r}$ with $a_0\ne0$ (Frobenius). $r$ solves $r(r-1)+p_0r+q_0=0$. |
| Irregular singular | $p_0$ or $q_0$ is infinite | Nothing in this course. Just name it. |

> [!tip] What to expect on the exam
> Both past finals open with a 20-mark series question in three parts: classify every point, find two solutions to three nonzero terms each, and give the minimum radius of convergence. December 2018 expands about a regular singular point and April 2023 about an ordinary point, so Example 2 and Example 1 below match them. Your formula sheet gives the indicial equation, the two limits (it calls them $b$ and $c$) and the forms of the second solution.

## How we solve it

The same five steps work for both kinds of series. Only step 2 changes.

### 1. Classify the points

Find where $P(x)=0$, complex roots included. At each one compute $p_0$ and $q_0$. Both finite means regular, and either infinite means irregular. Then write "every other point is ordinary."

### 2. Write the series

At an ordinary point (here $x_0=0$):

$$
y=\sum_{n\ge0}a_nx^n,\quad y'=\sum_{n\ge1}na_nx^{n-1},\quad y''=\sum_{n\ge2}n(n-1)a_nx^{n-2}
$$

At a regular singular point, replace $n$ by $n+r$ in every power and every factor, and start every sum at $n=0$. If $x_0\ne0$, put $t=x-x_0$ first.

### 3. Line up the powers

Multiply each coefficient into its sum. Then shift each sum so its power is $x^m$ (or $x^{m+r}$): if a sum has $x^{n+k}$, put $n=m-k$. Peel off low-$m$ terms until every sum starts at the same $m$.

### 4. Read off the recurrence

The coefficient of each power must be $0$. Solve for the highest-index coefficient, such as $a_{m+2}$ in terms of $a_m$.

In a Frobenius problem, the lowest power gives $a_0F(r)=0$. That is the indicial equation, so check it against $r(r-1)+p_0r+q_0=0$.

### 5. Generate terms, then give the radius

Ordinary point: get $y_1$ from $a_0=1,\ a_1=0$ and $y_2$ from $a_0=0,\ a_1=1$. Frobenius: one series per root, each starting from $a_0=1$. Stop at three nonzero terms each.

The series converges at least out to the nearest other singular point, complex ones included.

> [!important] The shift, once
> Put $n=m+2$. The power drops to $x^m$, and the start moves from $n=2$ to $m=0$:
>
> $$
> \sum_{n=2}^\infty n(n-1)a_nx^{n-2}=\sum_{m=0}^\infty(m+2)(m+1)a_{m+2}x^m
> $$

## The decisions you make, in order

### Where are the singular points?

Solve $P(x)=0$ over the complex numbers. Complex roots aren't points on your interval, but they still limit the radius.

| $P(x)$ | Singular points | Radius about $0$, at least |
|---|---|---|
| $x^2-1$ | $\pm1$ | $1$ |
| $1+x^2$ | $\pm i$, none on the real line | $1$ |
| $x^2+4$ | $\pm2i$ | $2$ |
| $1+x^3$ | $-1$ and $\frac12\pm\frac{\sqrt3}2i$ | $1$, since all three are at distance $1$ |
| $\sinh x$ | $0$, and $\pm i\pi,\ \pm2i\pi,\dots$ | $\pi$, for a Frobenius series about $0$ |

Check coefficients that aren't polynomials too. $\ln x$ and $\sqrt x$ are not analytic at $0$, and $\cot x$ blows up at every $n\pi$.

### Regular or irregular?

Cancel common factors in $p$ and $q$, then take the two limits. Something like $\frac{\sin x}x$ counts as finite at $0$, because its limit is $1$.

### Which second solution? (Frobenius only)

Call the larger root $r_1$. The gap between the roots decides the form of $y_2$.

| $r_1-r_2$ | $y_2$ | What to do |
|---|---|---|
| not an integer | $x^{r_2}\sum a_nx^n$ | Run the same recurrence with $r_2$. Both past finals are this case. |
| $0$ (repeated root) | $y_1\ln x+x^{r_1}\sum_{n\ge1}b_nx^n$ | A log term always appears. Give the form. |
| a positive integer $N$ | $a\,y_1\ln x+x^{r_2}\sum b_nx^n$, where $a$ may be $0$ | Try $r_2$ anyway. At $m=N$ the recurrence reads $0\cdot a_N=(\dots)$. If the right side is $0$, $a_N$ is free and there is no log. |

### What is the radius?

**By inspection:** at least the distance from $x_0$ to the nearest other singular point. "Minimum radius" questions want this. A Frobenius series converges at least on $0\lt x-x_0\lt\rho$.

**By the ratio test:** if the recurrence gives $a_{m+k}/a_m\to L$, the series converges for $|x|^k\lt1/|L|$. In Example 1, $a_{m+2}/a_m\to-1$, so $|x|^2\lt1$ and $\rho=1$.

## What to watch out for

> [!warning] Traps
> - **Divide by $P$ before the limits**: The limits use $p=Q/P$, not $Q$. In $2x^2(1+x)y''-xy'+\dots$, $p=\dfrac{-1}{2x(1+x)}$, so $p_0=-\frac12$, not $-1$.
> - **Complex singular points count**: $1+x^2$ is never $0$ on the real line, but the radius about $0$ is still only $1$. The picture at the top of the interactive version shows why.
> - **Peel off the low terms**: When sums start at different $m$, the leftover terms give extra equations, such as $2a_2=0$ forcing $a_2=0$. In Frobenius, the leftover at $m=0$ is the indicial equation.
> - **Three nonzero terms means skip the zeros**: If $a_3=0$, keep going. If every later coefficient is $0$, the solution is a polynomial: write it exactly and say so.
> - **Coefficients that aren't polynomials**: Expand $\sin x$ or $e^x$ as a Taylor series, multiply out, and match $x^0,\ x^1,\ x^2,\dots$ one at a time. You won't get a neat general recurrence.
> - **Expanding about $x_0\ne0$**: Put $t=x-x_0$ and rewrite every coefficient in $t$ before you start. About $x_0=1$, for example, $x=1+t$ and $1-x^2=-t(2+t)$.

## Example 1: an ordinary point

This matches the April 2023 question. It is the equation in the interactive version's picture.

> [!question] Problem
> $(1+x^2)y''+xy'-4y=0$
>
> (a) Classify the points $-\infty\lt x\lt\infty$. (b) Find two independent solutions about $x=0$, with three nonzero terms each. (c) What is the minimum radius of convergence?

### 1. Classify the points

Here $P=1+x^2$, which is never $0$ for real $x$. So **every real point is ordinary**, and we use a plain power series about $x=0$.

For part (c), solve $1+x^2=0$ anyway. The singular points are $x=\pm i$.

### 2. Write the series

$$
y=\sum_{n\ge0}a_nx^n,\quad y'=\sum_{n\ge1}na_nx^{n-1},\quad y''=\sum_{n\ge2}n(n-1)a_nx^{n-2}
$$

### 3. Line up the powers

Split $(1+x^2)y''$ into $y''+x^2y''$, then multiply each coefficient in:

$$
\begin{aligned}y''&=\sum_{n\ge2}n(n-1)a_nx^{n-2}\\x^2y''&=\sum_{n\ge2}n(n-1)a_nx^{n}\\xy'&=\sum_{n\ge1}na_nx^{n}\\-4y&=\sum_{n\ge0}-4a_nx^n\end{aligned}
$$

Only the first has the wrong power. Put $n=m+2$ in it, and rename $n$ to $m$ in the others:

$$
\sum_{m\ge0}(m+2)(m+1)a_{m+2}x^m+\sum_{m\ge2}m(m-1)a_mx^m+\sum_{m\ge1}ma_mx^m-\sum_{m\ge0}4a_mx^m=0
$$

The second sum would give $0$ at $m=0,1$, and the third would give $0$ at $m=0$. So every sum can start at $m=0$.

### 4. Read off the recurrence

The coefficient of $x^m$ must be $0$:

$$
(m+2)(m+1)a_{m+2}+\big[m(m-1)+m-4\big]a_m=0
$$

The bracket is $m^2-4=(m-2)(m+2)$. Solve for $a_{m+2}$ and cancel the $m+2$:

$$
a_{m+2}=-\frac{(m-2)(m+2)}{(m+2)(m+1)}\,a_m=-\frac{m-2}{m+1}\,a_m
$$

It steps by 2, so the even coefficients come from $a_0$ and the odd ones from $a_1$.

### 5. Generate terms

**$y_1$: take $a_0=1$, $a_1=0$.**

$$
\begin{aligned}m=0:&\quad a_2=-\frac{-2}{1}\,a_0=2\\m=2:&\quad a_4=-\frac{0}{3}\,a_2=0\end{aligned}
$$

Once $a_4=0$, every later even coefficient is $0$ as well. So $y_1=1+2x^2$ exactly. It is a polynomial with only two nonzero terms, so say that instead of hunting for a third.

**$y_2$: take $a_0=0$, $a_1=1$.**

$$
\begin{aligned}m=1:&\quad a_3=-\frac{-1}{2}\,a_1=\frac12\\m=3:&\quad a_5=-\frac{1}{4}\,a_3=-\frac18\\m=5:&\quad a_7=-\frac{3}{6}\,a_5=\frac1{16}\end{aligned}
$$

So $y_2=x+\frac12x^3-\frac18x^5+\dots$, which is $x\sqrt{1+x^2}$.

### 6. Give the radius

The nearest singular points, $\pm i$, are at distance $1$ from $0$. So $\rho\ge1$.

The ratio test agrees: $\Big|\dfrac{a_{m+2}}{a_m}\Big|=\dfrac{|m-2|}{m+1}\to1$, so the series converges for $|x|^2\lt1$.

> [!success] Answer
> $$
> y=a_0\big(1+2x^2\big)+a_1\Big(x+\frac{x^3}2-\frac{x^5}8+\dots\Big),\qquad\rho\ge1
> $$

### Check it

Put $y_1=1+2x^2$ back in. Since $y_1'=4x$ and $y_1''=4$: $\;(1+x^2)(4)+x(4x)-4(1+2x^2)=4+4x^2+4x^2-4-8x^2=0$.

## Example 2: a regular singular point

This matches the December 2018 question. I wrote it so that the past finals stay fresh for you to practise on.

> [!question] Problem
> $2x^2(1+x)y''-xy'+(1+x)y=0$
>
> (a) Classify the points $-\infty\lt x\lt\infty$. (b) Find two independent solutions about $x=0$, with three nonzero terms each. (c) What is the minimum radius of convergence?

### 1. Classify the points

$P=2x^2(1+x)$ is $0$ at $x=0$ and $x=-1$. Divide by $P$ and cancel:

$$
p=\frac{-x}{2x^2(1+x)}=\frac{-1}{2x(1+x)},\qquad q=\frac{1+x}{2x^2(1+x)}=\frac1{2x^2}
$$

**At $x=0$:**

$$
p_0=\lim_{x\to0}x\,p=\lim_{x\to0}\frac{-1}{2(1+x)}=-\frac12,\qquad q_0=\lim_{x\to0}x^2q=\frac12
$$

Both are finite, so $x=0$ is a regular singular point.

**At $x=-1$:**

$$
\lim_{x\to-1}(x+1)\,p=\lim_{x\to-1}\frac{-1}{2x}=\frac12,\qquad\lim_{x\to-1}(x+1)^2q=\lim_{x\to-1}\frac{(x+1)^2}{2x^2}=0
$$

Also finite, so $x=-1$ is regular singular too. Every other point is ordinary.

**Indicial equation**, from $r(r-1)+p_0r+q_0=0$:

$$
r(r-1)-\tfrac12r+\tfrac12=0\;\Rightarrow\;2r^2-3r+1=0\;\Rightarrow\;(2r-1)(r-1)=0
$$

So $r=1$ and $r=\frac12$. They differ by $\frac12$, which is not an integer, so each root gives its own series.

### 2. Write the series

$$
y=\sum_{n\ge0}a_nx^{n+r},\quad y'=\sum_{n\ge0}(n+r)a_nx^{n+r-1},\quad y''=\sum_{n\ge0}(n+r)(n+r-1)a_nx^{n+r-2}
$$

Every sum starts at $n=0$ here.

### 3. Line up the powers

Expand the equation into $2x^2y''+2x^3y''-xy'+y+xy=0$ and multiply each coefficient in. Three terms come out with $x^{n+r}$ and two with $x^{n+r+1}$:

$$
\sum_{n\ge0}\big[2(n+r)(n+r-1)-(n+r)+1\big]a_nx^{n+r}+\sum_{n\ge0}\big[2(n+r)(n+r-1)+1\big]a_nx^{n+r+1}=0
$$

The first bracket is $F(s)=2s^2-3s+1=(2s-1)(s-1)$ with $s=n+r$, the same polynomial as the indicial equation. Put $n=m-1$ in the second sum:

$$
\sum_{m\ge0}F(m+r)\,a_mx^{m+r}+\sum_{m\ge1}\big[2(m+r-1)(m+r-2)+1\big]a_{m-1}x^{m+r}=0
$$

### 4. Read off the recurrence

**$m=0$** appears only in the first sum, so $F(r)\,a_0=0$. Since $a_0\ne0$, $F(r)=0$. That is the indicial equation again, which is a good check.

**$m\ge1$:** both sums contribute. Factor $F(m+r)=(2m+2r-1)(m+r-1)$ and solve for $a_m$:

$$
a_m=-\frac{2(m+r-1)(m+r-2)+1}{(2m+2r-1)(m+r-1)}\,a_{m-1}
$$

### 5. Generate terms

**$r=1$.** The recurrence becomes

$$
a_m=-\frac{2m(m-1)+1}{(2m+1)\,m}\,a_{m-1}
$$

$$
\begin{aligned}m=1:&\quad a_1=-\frac{0+1}{3\cdot1}\,a_0=-\frac13\\m=2:&\quad a_2=-\frac{4+1}{5\cdot2}\,a_1=-\frac12\Big(-\frac13\Big)=\frac16\end{aligned}
$$

**$r=\frac12$.** Now $2(m-\frac12)(m-\frac32)=\frac{(2m-1)(2m-3)}2$, and the denominator is $2m\,(m-\frac12)=m(2m-1)$:

$$
\begin{aligned}m=1:&\quad a_1=-\frac{\frac{(1)(-1)}2+1}{1\cdot1}\,a_0=-\frac12\\m=2:&\quad a_2=-\frac{\frac{(3)(1)}2+1}{2\cdot3}\,a_1=-\frac5{12}\Big(-\frac12\Big)=\frac5{24}\end{aligned}
$$

### 6. Give the radius

The other singular point, $x=-1$, is at distance $1$ from $0$. So both series converge at least on $0\lt x\lt1$.

> [!success] Answer
> $$
> y=c_1\,x\Big(1-\frac x3+\frac{x^2}6-\dots\Big)+c_2\,x^{1/2}\Big(1-\frac x2+\frac{5x^2}{24}-\dots\Big)
> $$
>
> This holds at least on $0\lt x\lt1$.

## Start practising

Start with the set-ups, because classifying the points is free marks. Then do the full problems in order, and write out your solution before you open an answer.

### Set-ups: classify each singular point, and give the exponents at the regular ones

> [!example]- $(x^2+4)y''+xy'+y=0$
> $x^2+4=0$ only at $x=\pm2i$, so every real point is ordinary. A power series about $0$ has $\rho\ge2$.

> [!example]- $(x^2-2x-3)y''+(x-3)y'+(x+1)y=0$
> $P=(x-3)(x+1)$, so after cancelling $p=\frac1{x+1}$ and $q=\frac1{x-3}$. At $x=3$: $p_0=0$ and $q_0=0$, so it is regular, with $r(r-1)=0$ and $r=0,1$. At $x=-1$: $p_0=1$ and $q_0=0$, so it is regular, with $r^2=0$. That is a repeated root, so the second solution has a log term.

> [!example]- $(x^2-4)^2y''+8(x+2)y'+y=0$
> At $x=2$: $(x-2)\,p=\frac8{(x-2)(x+2)}$ blows up, so it is irregular. At $x=-2$: $p_0=\frac12$ and $q_0=\frac1{16}$, so it is regular, with $16r^2-8r+1=(4r-1)^2=0$ and $r=\frac14$ twice.

> [!example]- $x^2y''+2(x+\sin x)y'+y=0$
> At $x=0$: $p_0=\lim\frac{2(x+\sin x)}x=4$ and $q_0=1$, so it is regular. $r^2+3r+1=0$ gives $r=\frac{-3\pm\sqrt5}2$. Every other point is ordinary.

### Full problems

#### Assignment 2, problem 2

*Like Example 1, plus initial conditions.*

$(1+x^2)y''+xy'-y=0$

(a) Find the first three nonzero terms of the general solution about $x=0$. (b) Find the radius of convergence. (c) Find the solution with $y(0)=1$, $y'(0)=0$.

> [!success]- Answer
> The recurrence is $a_{m+2}=-\frac{m-1}{m+2}\,a_m$.
>
> $$
> y_1=1+\frac{x^2}2-\frac{x^4}8+\dots,\qquad y_2=x
> $$
>
> $a_3=0$ stops the odd series, so $y_2=x$ exactly. (b) $\rho=1$: the singular points $\pm i$ are at distance $1$, and $|a_{m+2}/a_m|\to1$. (c) $a_0=y(0)=1$ and $a_1=y'(0)=0$, so $y=y_1$. (It is $\sqrt{1+x^2}$.)

#### Assignment 2, problem 1

*The recurrence steps by 3.*

$(1+x^3)y''-6xy=0$

(a) Find three nonzero terms of two independent solutions about $x=0$. (b) Find the radius of convergence. Could you predict it by inspection?

> [!success]- Answer
> The recurrence is $a_{m+2}=-\frac{m-4}{m+2}\,a_{m-1}$, and the $m=0$ equation gives $a_2=0$.
>
> $$
> y_1=1+x^3,\qquad y_2=x+\frac{x^4}2-\frac{x^7}{14}+\dots
> $$
>
> $a_6=0$ stops $y_1$, so it is exactly $1+x^3$. (b) $\rho=1$: $|a_{m+3}/a_m|\to1$, so $|x|^3\lt1$. By inspection, the roots of $1+x^3$ ($-1$ and $\frac12\pm\frac{\sqrt3}2i$) are all at distance $1$.

#### Assignment 2, problem 3

*A coefficient that is not a polynomial.*

$y''-(\sin x)\,y=0$

Find three nonzero terms of two independent solutions about $x=0$.

> [!success]- Answer
> Write $\sin x=x-\frac{x^3}6+\dots$ and match one power at a time:
>
> $$
> \begin{aligned}x^0:&\quad2a_2=0\\x^1:&\quad6a_3=a_0\\x^2:&\quad12a_4=a_1\\x^3:&\quad20a_5=a_2-\tfrac16a_0\\x^4:&\quad30a_6=a_3-\tfrac16a_1\end{aligned}
> $$
>
> $$
> y_1=1+\frac{x^3}6-\frac{x^5}{120}+\dots,\qquad y_2=x+\frac{x^4}{12}-\frac{x^6}{180}+\dots
> $$
>
> There are no singular points, so $\rho=\infty$.

#### Assignment 3, problem 2

*Like Example 2.*

$3x^2(1+x)y''+4xy'-4(1+x)y=0$

(a) Classify the points $0\le x\lt\infty$. (b) Find the exponents at $x=0$. (c) Find three nonzero terms of two independent solutions.

> [!success]- Answer
> (a) $x=0$ is regular singular, with $p_0=\frac43$ and $q_0=-\frac43$. Every $x\gt0$ is ordinary, and $x=-1$ is outside the interval. (b) $3r^2+r-4=(3r+4)(r-1)=0$, so $r=1$ and $r=-\frac43$. (c)
>
> $$
> y_1=x\Big(1+\frac{2x}5-\frac{2x^2}{65}+\dots\Big)
> $$
>
> $$
> y_2=x^{-4/3}\Big(1+\frac{4x}3-\frac{16x^2}9+\dots\Big)
> $$

#### Assignment 3, problem 3

*The roots differ by an integer, and it still works.*

$x^2y''+xy'+(x^2-\frac14)y=0$, Bessel's equation of order $\frac12$

Find the exponents at $x=0$, two independent solutions, how each behaves near $0$, and the radius of convergence.

> [!success]- Answer
> $p_0=1$ and $q_0=-\frac14$, so $r^2-\frac14=0$ and $r=\pm\frac12$. The recurrence is $\big[(m+r)^2-\frac14\big]a_m=-a_{m-2}$.
>
> With $r=-\frac12$, the $m=1$ equation is $0\cdot a_1=0$, so $a_1$ is free and there is no log. The $a_1$ part only repeats $y_1$, so you can set it to $0$.
>
> $$
> y_1=x^{1/2}\Big(1-\frac{x^2}6+\frac{x^4}{120}-\dots\Big)=\frac{\sin x}{\sqrt x}
> $$
>
> $$
> y_2=x^{-1/2}\Big(1-\frac{x^2}2+\frac{x^4}{24}-\dots\Big)=\frac{\cos x}{\sqrt x}
> $$
>
> Near $0$, $y_1\to0$ and $y_2$ blows up. There is no other singular point, so $\rho=\infty$.

#### December 2018 final, question 1

*Frobenius, 20 marks. The official solution is in your PastFinals folder.*

$2x^2(1-x)y''-3xy'+2y=0$

(a) Classify the points $-\infty\lt x\lt\infty$. (b) What form of expansion would you use about $x_0=1$, and what is its minimum radius of convergence? (c) Find the two values of $r$ for $y=\sum a_nx^{n+r}$. (d) Find three nonzero terms of two independent solutions.

> [!success]- Answer
> (a) $x=0$ and $x=1$ are regular singular points. Every other point is ordinary. (b) $x=1$ is regular singular, so use $\sum a_n(x-1)^{n+r}$. The nearest other singular point is $x=0$, so $\rho\ge1$. (c) $2r^2-5r+2=(2r-1)(r-2)=0$, so $r=\frac12$ and $r=2$. (d)
>
> $$
> y_1=x^{1/2}\Big(1+\frac x2+\frac{3x^2}8+\dots\Big)
> $$
>
> $$
> y_2=x^2\Big(1+\frac{4x}5+\frac{24x^2}{35}+\dots\Big)
> $$

#### April 2023 final, question 1

*20 marks. Your folder has no official solution, so this answer is mine, checked by computer.*

$(x^2-1)y''+xy'-y=0$

(a) Classify the points $-\infty\lt x\lt\infty$. [3 marks] (b) Use the appropriate series about $x=0$ to find two independent solutions, three nonzero terms each. [15 marks] (c) What is the minimum radius of convergence? [2 marks]

> [!success]- Answer
> (a) $x=\pm1$ are regular singular points, with $p_0=\frac12$ and $q_0=0$ at each. Every other point is ordinary. (b) $x=0$ is ordinary, so use $\sum a_nx^n$. The recurrence is $a_{m+2}=\frac{m-1}{m+2}\,a_m$.
>
> $$
> y_1=1-\frac{x^2}2-\frac{x^4}8-\dots,\qquad y_2=x
> $$
>
> $a_3=0$ stops the odd series, so $y_2=x$ exactly. Say so, rather than looking for three terms. (c) $\rho\ge1$, the distance to $\pm1$.

*Not covered here: Cauchy–Euler equations on their own (they come back as the $R(r)$ equation in Laplace's equation), Legendre's equation, and working out a log-term series in full.*

## Related notes
- [[02 Series Solutions at Ordinary Points]]
- [[03 Ordinary and Singular Points]]
- [[06 Frobenius Method]]
- [[07 Bessel Equation]]
- [[04 Cauchy-Euler Singular Points]]
- [[Midterm 1 Review]]
