#math #RealAnalysis

# Quiz 6 Prep

Covers HW10 and HW11, which are text §5.1–5.6 plus connectedness. Connectedness is only on HW11 and is not in the text.

## What's Likely

| Likelihood | What | Why |
| --- | --- | --- |
| Very likely | State a definition: metric, open/closed set, closure, Cauchy/complete, continuity at a point, uniform convergence, connected | Every quiz so far opened with one |
| Likely | A short HW question word for word: HW10 Q2 (discrete ⇒ clopen), HW10 Q3 ($X-\operatorname{int}A=\operatorname{cl}(X-A)$), HW11 Q3 (connected ⇔ clopen), HW11 Q7 ($x^n$) | Earlier quizzes picked the short ones (HW5 Q1, HW6 Q2) |
| Likely | The uniform limit of continuous functions is continuous (HW11 Q6(b), the $\varepsilon/3$ proof) | HW11 Q7 calls it an "extremely important takeaway" |
| Plausible | Prove something is a metric: Hamming (HW10 Q1), sup metric (HW10 Q4(a)), $p$-adic (HW10 Q6), or a function from text Ex 5.1.1 | Three short checks, and everything else is built on them |
| Plausible | HW11 Q1, Q2, Q4, Q5 and HW10 Q4(b) | Each is one idea in 5–8 lines |
| Plausible | A close variant: open balls are open, limits are unique, the discrete metric is complete, the zero set is closed, $\mathbb R$ is connected, a continuous $f:X\to\{0,1\}$ on connected $X$ is constant | These fit "closely related" (see Related Problems) |
| Less likely in full | HW10 Q5 (Dini), HW10 Q4(c) (Taylor), HW11 Q6(a) | Long and multi-part. Part (a) of Dini (the counterexample) alone is plausible |
| Unlikely | A proof of Weierstrass | The sheet says you aren't responsible for it. The statement is fair game |

## Definitions

> [!info] Definition 5.1.1 · Metric
> A *metric* on $X$ is $\rho:X\times X\to\mathbb R$ such that for all $a,b,c\in X$:
> 1. Positive definite: $\rho(a,b)\geq 0$, and $\rho(a,b)=0$ iff $a=b$.
> 2. Symmetry: $\rho(a,b)=\rho(b,a)$.
> 3. Triangle inequality: $\rho(a,b)\leq\rho(a,c)+\rho(c,b)$.
>
> A *metric space* $(X,\rho)$ is a set with a metric on it.

> [!info] Metrics to Know
> - Usual on $\mathbb R$: $|x-y|$. Usual on $\mathbb Q$ or $\mathbb Z$ is the same formula restricted.
> - Discrete: $\rho(a,b)=0$ if $a=b$, else $1$. Here $B_{1/2}(a)=\{a\}$, so every set is open and closed, and a sequence converges iff it is eventually constant.
> - On $\mathbb R^2$: Euclidean $\sqrt{(x_1-y_1)^2+(x_2-y_2)^2}$, taxicab $|x_1-y_1|+|x_2-y_2|$, Chebyshev $\max\{|x_1-y_1|,|x_2-y_2|\}$.
> - Sup metric on $C[a,b]$: $d(f,g)=\sup_{x\in[a,b]}|f(x)-g(x)|$. It is finite by the EVT.
> - Hamming on words of length $n$: the number of places that differ (HW10 Q1).
> - $p$-adic on $\mathbb Z$: $d(a,b)=|a-b|_p=p^{-v_p(a-b)}$, and $0$ if $a=b$ (HW10 Q6).

> [!info] Definition 5.1.8 · Metric Subspace
> For $Y\subseteq X$, $(Y,\rho)$ uses the same distances, restricted to $Y$. Balls in $Y$ are $B_r(y)\cap Y$, so the open sets of $Y$ are exactly $U\cap Y$ for $U$ open in $X$.
>
> So "open" depends on the space. $[0,1)$ is open in $[0,2]$, and $[-\sqrt2,\sqrt2]\cap\mathbb Q$ is open *and* closed in $\mathbb Q$ (Example 5.2.17).

> [!info] Definitions 5.2.1, 5.2.2, 5.2.5 · Open Ball, Open Set, Closed Set
>$$
> B_r(a)=\{x\in X:\rho(x,a)<r\}
>$$
> $A$ is *open* if for every $a\in A$ there is $\varepsilon>0$ with $B_\varepsilon(a)\subseteq A$. $A$ is *closed* if $X-A$ is open.
>
> **Trap:** closed is not "not open". $(0,1]$ is neither, and $\emptyset$ and $X$ are both.

> [!info] Definition 5.2.10 · Interior, Closure, Boundary
>$$
> \operatorname{int}(A)=\bigcup\{B : B\text{ open},\ B\subseteq A\}\qquad \operatorname{cl}(A)=\bigcap\{C : C\text{ closed},\ C\supseteq A\}
>$$
> So the interior is the largest open set inside $A$, and the closure is the smallest closed set containing $A$. The boundary is $\delta(A)=\operatorname{cl}(A)-\operatorname{int}(A)$.
>
> For $A=[0,1)$ in $\mathbb R$: $\operatorname{int}A=(0,1)$, $\operatorname{cl}A=[0,1]$, $\delta A=\{0,1\}$.

> [!info] Definition 5.2.18 · Accumulation and Isolated Points
> $x\in X$ is an *accumulation point* (limit point) of $A$ if every $B_\varepsilon(x)$ contains a point of $A$ other than $x$. $a\in A$ is *isolated* if some $B_\varepsilon(a)\cap A=\{a\}$.
>
> An accumulation point need not be in $A$: $0$ for $(0,1]$. The point must be in the space, though, so $\sqrt2$ is not a limit point of anything in $\mathbb Q$.

> [!info] Definitions 5.3.1, 5.4.1 · Convergence, Cauchy, Complete
> $a_n\to L$ if for every $\varepsilon>0$ there is $N$ with $\rho(a_n,L)<\varepsilon$ for all $n>N$.
>
> $(a_n)$ is *Cauchy* if for every $\varepsilon>0$ there is $N$ with $\rho(a_k,a_\ell)<\varepsilon$ for all $k,\ell>N$.
>
> $X$ is *complete* if every Cauchy sequence in $X$ converges to a limit *in $X$*. $\mathbb R$, $[a,b]$, discrete spaces and $C[a,b]$ are complete. $\mathbb Q$ and $(0,1]$ are not (take $1/n$ in $(0,1]$).

> [!info] Definitions 5.5.2, 5.5.6, 5.5.8 · Continuity
> $f:(X,\rho)\to(Y,\tau)$ is *continuous at $a$* if for every $\varepsilon>0$ there is $\delta>0$ such that:
>$$
> \rho(x,a)<\delta\implies\tau(f(x),f(a))<\varepsilon
>$$
> *Uniformly continuous:* one $\delta$ works for every $a$. *Lipschitz:* there is $K$ with $\tau(f(x),f(y))\leq K\rho(x,y)$ for all $x,y$. Then $\delta=\varepsilon/K$ works everywhere.

> [!info] Pointwise vs Uniform Convergence
> $f_n\to f$ *pointwise* on $K$: for each $x$ and each $\varepsilon>0$ there is $N$ (which may depend on $x$) with $|f_n(x)-f(x)|<\varepsilon$ for $n\geq N$.
>
> $f_n\to f$ *uniformly*: for each $\varepsilon>0$ there is one $N$ that works for every $x$ at once. Equivalently:
>$$
> \sup_{x\in K}|f_n(x)-f(x)|\to 0
>$$
> So uniform convergence is convergence in the sup metric. Uniform implies pointwise, but not conversely ($x^n$ on $[0,1)$).

> [!info] HW11 · Connected, Totally Disconnected
> $X$ is *disconnected* if $X=A\cup B$ with $A,B$ disjoint, nonempty and open. Otherwise $X$ is *connected*. $Y\subseteq X$ is connected if the subspace $(Y,\rho)$ is.
>
> $X$ is *totally disconnected* if any two distinct points can be put in two such pieces, one in each. $\mathbb Q$ is (HW11 Q5).

## Theorems

> [!theorem] Result 5.2.7, Theorem 5.2.9 · Unions and Intersections
> $\emptyset$ and $X$ are always open and closed. Any union of open sets is open, and a *finite* intersection of open sets is open. Any intersection of closed sets is closed, and a *finite* union of closed sets is closed.
>
> **Trap:** infinite versions fail. $\bigcap(-1,\tfrac1n)=(-1,0]$ and $\bigcup[0,2-\tfrac1n]=[0,2)$.

> [!theorem] Lemma 5.2.4 · Open Balls Are Open
> For $b\in B_r(a)$, let $s=r-\rho(a,b)>0$. If $\rho(c,b)<s$ then $\rho(a,c)\leq\rho(a,b)+\rho(b,c)<\rho(a,b)+s=r$. So $B_s(b)\subseteq B_r(a)$.

> [!theorem] Theorems 5.2.12, 5.2.13, Lemma 5.2.14 · Ball Tests
>$$
> a\in\operatorname{int}(A)\iff\text{some }B_\varepsilon(a)\subseteq A
>$$
>$$
> a\in\operatorname{cl}(A)\iff\text{every }B_\varepsilon(a)\cap A\neq\emptyset
>$$
> $A$ is open iff $A=\operatorname{int}A$, and closed iff $A=\operatorname{cl}A$. Complements swap them:
>$$
> X-\operatorname{int}(A)=\operatorname{cl}(X-A)\qquad X-\operatorname{cl}(A)=\operatorname{int}(X-A)
>$$
> Why the closure test holds: if some ball around $x$ misses $A$, then $X-B_\varepsilon(x)$ is a closed set containing $A$ but not $x$, so $x\notin\operatorname{cl}A$. If $x\notin\operatorname{cl}A$, the open set $X-\operatorname{cl}A$ contains a ball around $x$, and that ball misses $A$.

> [!theorem] Theorem 5.2.19, Corollary 5.2.20 · Closure and Accumulation Points
> $\operatorname{cl}(A)=A\cup\{\text{accumulation points of }A\}$. So $A$ is closed iff it contains all its accumulation points.

> [!theorem] Lemma 5.3.5, Theorem 5.3.6 · Closed Sets and Sequences
> $L\in\operatorname{cl}(A)$ iff some sequence in $A$ converges to $L$. So ==$A$ is closed iff every convergent sequence in $A$ has its limit in $A$==.
>
> This is the fastest way to show a set is *not* closed: find a sequence in $A$ converging outside $A$.

> [!theorem] Lemma 5.4.2, Theorem 5.4.4 · Completeness
> Convergent implies Cauchy. If $X$ is complete and $Y\subseteq X$, then $(Y,\rho)$ is complete iff $Y$ is closed. So $[a,b]$ is complete (Corollary 5.4.5) and $(0,1]$ is not.

> [!theorem] Theorems 5.5.3, 5.5.4, 5.5.5 · Characterising Continuity
> The following are equivalent for $f:X\to Y$:
> 1. $f$ is continuous on $X$.
> 2. $a_n\to a$ implies $f(a_n)\to f(a)$, for every $a$.
> 3. $f^{-1}(D)$ is open for every open $D\subseteq Y$.
> 4. $f^{-1}(C)$ is closed for every closed $C\subseteq Y$.
>
> Compositions of continuous maps are continuous.
>
> **Trap:** *images* of open sets need not be open: $x^2$ maps $(-1,1)$ to $[0,1)$.

> [!theorem] Lemma 5.5.10 · Lipschitz ⇒ Uniform ⇒ Continuous
> Neither converse holds. $\sqrt x$ on $[0,1]$ is uniformly continuous ($\delta=\varepsilon^2$) but not Lipschitz, since $\sqrt a\leq Ka$ fails for $a<1/K^2$. $1/x$ on $(0,1)$ is continuous but not uniformly continuous.

> [!theorem] Theorems 5.6.4, 5.6.5 · $B(X)$, $C_b(X)$ and $C[a,b]$ Are Complete
> A Cauchy sequence in the sup metric converges pointwise (each $(f_n(x))$ is Cauchy in $\mathbb R$), the convergence is uniform (the $\varepsilon/2$ step), and the limit is continuous (the $\varepsilon/3$ step). This is HW11 Q6.
>
> ==The uniform limit of continuous functions is continuous.== Without "uniform" it's false (HW11 Q7).

> [!theorem] Theorem 2.5.1 · Closed and Bounded Sets in $\mathbb R$
> If $K\subseteq\mathbb R$ is closed and bounded, every sequence in $K$ has a subsequence converging to a point of $K$. This is used in Dini (HW10 Q5(c)).

> [!theorem] Weierstrass Approximation Theorem
> If $f:[a,b]\to\mathbb R$ is continuous, then for every $\varepsilon>0$ there is a polynomial $p$ with $|f(x)-p(x)|<\varepsilon$ for all $x\in[a,b]$. That is, $\operatorname{cl}(\mathcal P)=C[a,b]$: the polynomials are dense.

> [!theorem] Dini's Theorem · HW10 Q5
> If $K\subseteq\mathbb R$ is closed and bounded, the $f_n$ are continuous, $f_n\geq f_{n+1}$, and $f_n\to f$ pointwise with $f$ continuous, then $f_n\to f$ uniformly.

## Proof Moves

| To show | Move |
| --- | --- |
| $d$ is a metric | Check the three axioms. A sum of metrics works term by term (Hamming). For a sup, bound each term by the right side, then "upper bound, so sup ≤" (HW10 Q4(a)) |
| $A$ is open | Fix $a\in A$, name $\varepsilon$, show $B_\varepsilon(a)\subseteq A$. Or write $A$ as a union of open sets, or as $f^{-1}$(open) |
| $A$ is closed | Show $X-A$ is open, or limits of sequences in $A$ stay in $A$ (Thm 5.3.6), or $A=f^{-1}$(closed) |
| $A$ is not open | Find $a\in A$ with every ball around $a$ leaving $A$ |
| $A$ is not closed | Find a sequence in $A$ converging to a point outside $A$ |
| $f$ is continuous | $\varepsilon$–$\delta$ with balls, or a Lipschitz bound ($\delta=\varepsilon/K$), or sequences, or preimages |
| A bound on an inf | "this is a lower bound, so it is ≤ inf" (HW11 Q1) |
| A bound after a limit | ≤ survives a limit but < doesn't, so aim for $\varepsilon/2$ first (HW11 Q6(a)) |
| The limit is continuous | $\varepsilon/3$ through one fixed $f_N$ (HW11 Q6(b)) |
| Something is (dis)connected | Contrapositive: build or pull back the split $U\cup V$ (HW11 Q3, Q4) |

## HW10

> [!question]- 1. The Hamming distance is a metric.
> With $\rho$ the discrete metric on $A=\{0,1,2\}$:
>$$
> d(x,y)=\sum_{i=1}^{n}\rho(x_i,y_i)
>$$
> Every axiom follows term by term. Each term is $\geq 0$, and the sum is $0$ iff every $x_i=y_i$. Each term is symmetric. Each term satisfies $\rho(x_i,y_i)\leq\rho(x_i,z_i)+\rho(z_i,y_i)$, so the sums do too.
>
> **Trap:** the discrete triangle inequality is the real content. If $x_i\neq y_i$, then $z_i$ differs from at least one of them, so the right side is $\geq 1$.

> [!question]- 2. Under the discrete metric, every $A\subseteq X$ is open and closed.
> For $a\in A$, $B_{1/2}(a)=\{a\}\subseteq A$, so $A$ is open. $X-A$ is also a subset, so it is open by the same argument, and $A$ is closed.

> [!question]- 3. $X-\operatorname{int}(A)=\operatorname{cl}(X-A)$ (text Ex 5.2.4.11).
>$$
>\begin{aligned}
> x\notin\operatorname{int}(A)&\iff\text{no }B_\varepsilon(x)\subseteq A &&\text{(Thm 5.2.12)}\\
> &\iff\text{every }B_\varepsilon(x)\text{ has a point not in }A\\
> &\iff B_\varepsilon(x)\cap(X-A)\neq\emptyset\text{ for all }\varepsilon>0\\
> &\iff x\in\operatorname{cl}(X-A) &&\text{(Thm 5.2.13)}
>\end{aligned}
>$$

> [!question]- 4. Sup metric on $C[a,b]$; $\mathcal P$ is neither open nor closed (text Ex 5.6.9).
> (a) $d(f,g)$ is finite by the EVT. Positive definite and symmetric are immediate. For the triangle inequality, for each $x$:
>$$
> |f(x)-g(x)|\leq|f(x)-h(x)|+|h(x)-g(x)|\leq d(f,h)+d(h,g)
>$$
> So the right side is an upper bound, and $d(f,g)\leq d(f,h)+d(h,g)$.
>
> (b) Not open: for $p\in\mathcal P$, $g=p+\frac\varepsilon2\sin$ has $d(p,g)\leq\frac\varepsilon2<\varepsilon$, but $g\notin\mathcal P$ (else $\sin$ would be a polynomial). So no ball around $p$ fits in $\mathcal P$.
>
> (c) Not closed: the Taylor polynomials $T_n$ of $\sin$ about $a$ satisfy:
>$$
> d(T_n,\sin)\leq\frac{(b-a)^{n+1}}{(n+1)!}\to 0
>$$
> So $T_n\to\sin\notin\mathcal P$, and Thm 5.3.6 says $\mathcal P$ isn't closed.
>
> $\sin$ isn't a polynomial: a degree-$m$ polynomial has $r^{(4k)}=0$ for $4k>m$, but $\sin^{(4k)}=\sin\not\equiv 0$ on $(a,b)$.
>
> (d) Weierstrass says *every* continuous function is a uniform limit of polynomials, while (c) shows only one is. Together with (b): $\mathcal P$ contains no ball, yet every ball contains a polynomial.

> [!question]- 5. Dini's theorem.
> (a) On $K=[0,1)$, $f_n=x^n$ decreases to $0$ pointwise but not uniformly: $f_n(2^{-1/n})=\frac12$. On $[0,\infty)$, $f_n=x/n$ works the same way.
>
> (b) $K_n=\{x\in K:g_n(x)\geq\varepsilon\}$ is closed: if $x_k\in K_n$ and $x_k\to x$, then $x\in K$ ($K$ closed) and $g_n(x)=\lim g_n(x_k)\geq\varepsilon$.
>
> (c) $g_n\geq 0$ and $g_{n+1}\leq g_n$, so $K_1\supseteq K_2\supseteq\cdots$. Pointwise convergence gives $\bigcap K_n=\emptyset$. If every $K_n$ were nonempty, picking $x_n\in K_n$ and a convergent subsequence (Thm 2.5.1) gives a point in every $K_m$, since each is closed. So some $K_N=\emptyset$, i.e. $0\leq f_n-f<\varepsilon$ on all of $K$ for $n\geq N$.

> [!question]- 6. The $p$-adic absolute value and metric.
> Multiplicative: with $a=p^mx$, $b=p^ny$ and $p\nmid x,y$, we get $ab=p^{m+n}xy$ and $p\nmid xy$ since $p$ is prime. So $|ab|_p=p^{-m}p^{-n}$.
>
> Triangle: with $m\leq n$, $a+b=p^m(x+p^{n-m}y)$, so $v_p(a+b)\geq m$ and $|a+b|_p\leq p^{-m}=|a|_p\leq|a|_p+|b|_p$. This actually gives the stronger bound $\max(|a|_p,|b|_p)$.
>
> Metric: $d(a,b)=0$ iff $a=b$. Symmetry from $|-1|_p=1$. Triangle from $a-b=(a-c)+(c-b)$.

## HW11

> [!question]- 1. $d(x)=\inf_{a\in A}\rho(x,a)$ is continuous.
> (Assume $A\neq\emptyset$.) For every $a\in A$:
>$$
> d(x)\leq\rho(x,a)\leq\rho(x,y)+\rho(y,a)
>$$
> So $d(x)-\rho(x,y)$ is a lower bound for $\{\rho(y,a)\}$, hence $\leq d(y)$. Swapping $x,y$ gives $|d(x)-d(y)|\leq\rho(x,y)$, and $\delta=\varepsilon$ works.
>
> **Trap:** you can't pick "the closest point of $A$". The inf need not be attained, so work with the lower bound.

> [!question]- 2. If $a\rho\leq\tau\leq b\rho$, then $\rho$ and $\tau$ have the same open sets.
> The balls nest:
>$$
> B^\tau_{ar}(x)\subseteq B^\rho_r(x)\qquad B^\rho_{r/b}(x)\subseteq B^\tau_r(x)
>$$
> If $\tau(x,y)<ar$ then $a\rho(x,y)\leq\tau(x,y)<ar$, so $\rho(x,y)<r$. Similarly for the other.
>
> If $C$ is $\rho$-open, a ball $B^\rho_r(x)\subseteq C$ contains $B^\tau_{ar}(x)$, so $C$ is $\tau$-open. The converse uses $B^\rho_{r/b}(x)$.

> [!question]- 3. $X$ is connected iff its only clopen sets are $\emptyset$ and $X$.
> Both directions by contrapositive. Key fact: $A$ is closed iff $X-A$ is open.
>
> (i)⇒(ii): if $A\neq\emptyset,X$ is clopen, then $A$ and $X-A$ are disjoint, nonempty, open, and cover $X$.
>
> (ii)⇒(i): if $X=A\cup B$ is a split, then $A=X-B$ is closed and open, and $A\neq\emptyset,X$.

> [!question]- 4. A continuous image of a connected set is connected.
> Contrapositive. Suppose $f(A)=U\cup V$ is a split. $f:A\to f(A)$ is still continuous, so $f^{-1}(U)$ and $f^{-1}(V)$ are open in $A$ (Thm 5.5.4). They are disjoint (a common $x$ gives $f(x)\in U\cap V$), they cover $A$ (each $f(x)\in U\cup V$), and they are nonempty ($U,V\subseteq f(A)$). So $A$ is disconnected.
>
> **Trap:** $U,V$ are open in $f(A)$, not necessarily in $B$. That's fine, because you apply Thm 5.5.4 to $f:A\to f(A)$.

> [!question]- 5. $\mathbb Q$ is totally disconnected.
> For $x<y$ rational, cut at the irrational $r=x+\frac{y-x}{\sqrt2}\in(x,y)$. Let $A=\{q\in\mathbb Q:q<r\}$ and $B=\{q\in\mathbb Q:q>r\}$. They cover $\mathbb Q$ because $r\notin\mathbb Q$. $A$ is open since $B_{r-q}(q)\cap\mathbb Q\subseteq A$, and the same goes for $B$.
>
> **Trap:** the same cut in $\mathbb R$ fails, because $r$ itself would be in neither piece.

> [!question]- 6. $C[a,b]$ with the sup metric is complete.
> (a) $|f_n(x)-f_m(x)|\leq d(f_n,f_m)$, so each $(f_n(x))$ is Cauchy in $\mathbb R$ and converges (Thm 2.3.23). Call the limit $f(x)$. Pick $N$ with $d(f_n,f_m)<\varepsilon/2$ for $n,m\geq N$. Then $|f_n(x)-f_m(x)|<\varepsilon/2$ for every $x$, and letting $m\to\infty$ gives $|f_n(x)-f(x)|\leq\varepsilon/2<\varepsilon$ with $N$ independent of $x$.
>
> (b) Pick $N$ with $|f_N-f|<\varepsilon/3$ everywhere, and $\delta$ from the continuity of $f_N$ at $c$. Then:
>$$
> |f(x)-f(c)|\leq|f(x)-f_N(x)|+|f_N(x)-f_N(c)|+|f_N(c)-f(c)|<\varepsilon
>$$
>
> **Trap:** in (a), letting $m\to\infty$ turns $<$ into $\leq$, which is why you start with $\varepsilon/2$.

> [!question]- 7. Pointwise limits of continuous functions need not be continuous.
> $f_n(x)=x^n$ on $[0,1]$ converges to $f=0$ on $[0,1)$ with $f(1)=1$. Then $1-\frac1k\to 1$ but $f(1-\frac1k)=0\not\to 1$. By Q6 the convergence can't be uniform.

## Related Problems

> [!question]- R1. Which are metrics? (text Ex 5.1.1)
> | $d(x,y)$ | Metric? | Reason |
> | --- | --- | --- |
> | $\lvert x-y\rvert^3$ on $\mathbb R$ | No | $d(0,2)=8>d(0,1)+d(1,2)=2$ |
> | $\sqrt{\lvert x-y\rvert}$ on $\mathbb R$ | Yes | $\sqrt{s+t}\leq\sqrt s+\sqrt t$ |
> | $\lvert x^2-y^2\rvert$ on $\mathbb R$ | No | $d(1,-1)=0$ |
> | $\frac{\lvert x-y\rvert}{1+\lvert x-y\rvert}$ on $\mathbb R$ | Yes | $t\mapsto\frac{t}{1+t}$ is increasing and $\frac{s+t}{1+s+t}\leq\frac{s}{1+s}+\frac{t}{1+t}$ |
> | $\max\{x,y\}$ on $\mathbb R_{\geq 0}$ | No | $d(1,1)=1$ |
> | $\min\{1,\lvert x-y\rvert\}$ on $\mathbb R$ | Yes | If a term on the right is $1$, the right side is $\geq 1$. Otherwise use the usual triangle inequality |
> | $\lvert x-2y\rvert$ on $\mathbb R$ | No | $d(1,1)=1$, and not symmetric |
> | $\sin\lvert x-y\rvert$ on $\mathbb R$ | No | $d(0,\pi)=0$, and it can be negative |

> [!question]- R2. Limits are unique (Ex 5.3.5), and $d(x_n,y_n)\to d(x,y)$ (Ex 5.3.6).
> If $x_n\to x$ and $x_n\to y$, then $\rho(x,y)\leq\rho(x,x_n)+\rho(x_n,y)<\varepsilon$ for large $n$. This holds for every $\varepsilon$, so $\rho(x,y)=0$.
>
> The triangle inequality twice gives:
>$$
> |d(x_n,y_n)-d(x,y)|\leq d(x_n,x)+d(y_n,y)
>$$

> [!question]- R3. The discrete metric is complete (Ex 5.4.1).
> A Cauchy sequence with $\varepsilon=\frac12$ has $\rho(a_k,a_\ell)<\frac12$, so $a_k=a_\ell$ for $k,\ell>N$. It is eventually constant, so it converges.

> [!question]- R4. The zero set of a continuous $f:X\to\mathbb R$ is closed (Ex 5.5.5).
> $Z(f)=f^{-1}(\{0\})$ and $\{0\}$ is closed, so Thm 5.5.4 applies. The same argument shows $\{x:f(x)\geq\varepsilon\}=f^{-1}([\varepsilon,\infty))$ is closed, which is Dini (b) in one line.

> [!question]- R5. Identity maps between the discrete and usual metric on $\mathbb R$ (Ex 5.5.6).
> $(\mathbb R,\text{discrete})\to(\mathbb R,\lvert\cdot\rvert)$ is continuous: $\delta=\frac12$ makes $B_\delta(a)=\{a\}$. The reverse is not: $\{0\}$ is open in the discrete metric but its preimage $\{0\}$ is not open in $\mathbb R$.
>
> So the two metrics can't satisfy $a\rho\leq\tau\leq b\rho$, since by HW11 Q2 that would force the same open sets.

> [!question]- R6. $\mathbb R$ is connected, and so are its continuous images.
> The midterm Q6 showed the only clopen subsets of $\mathbb R$ are $\emptyset$ and $\mathbb R$. By HW11 Q3, $\mathbb R$ is connected. By HW11 Q4, $f(\mathbb R)$ is connected for continuous $f$.
>
> In contrast, $\mathbb Q$ (HW11 Q5) and any discrete space with at least 2 points (HW10 Q2) are disconnected.

> [!question]- R7. If $X$ is connected and $f:X\to\mathbb R$ is continuous with values in $\{0,1\}$, then $f$ is constant.
> $A=f^{-1}(\{0\})=f^{-1}((-\infty,\tfrac12))$ is closed (preimage of a closed set) and open (preimage of an open set). By HW11 Q3, $A=\emptyset$ or $A=X$, so $f\equiv 1$ or $f\equiv 0$.

> [!question]- R8. Comparable metrics on $\mathbb R^2$ and $C[0,1]$.
> On $\mathbb R^2$, Chebyshev $\leq$ Euclidean $\leq$ taxicab $\leq 2\cdot$Chebyshev. So by HW11 Q2 all three have the same open sets.
>
> On $C[0,1]$, the integral metric satisfies $d_2(f,g)=\int_0^1|f-g|\leq d_1(f,g)$, the sup metric, but there is no reverse bound: $d_2(x^n,0)=\frac1{n+1}\to 0$ while $d_1(x^n,0)=1$ (Ex 5.6.8).

> [!question]- R9. Pointwise but not uniform: $f_n(x)=\frac{x^2}{x^2+(1-nx)^2}$ on $[0,1]$ (Ex 5.6.2).
> $f_n(0)=0$, and for $x>0$ the denominator $\to\infty$, so $f_n\to 0$ pointwise. But $f_n(\frac1n)=1$, so $\sup|f_n|\geq 1$ and the convergence isn't uniform.

> [!question]- R10. If $f_n\to f$ uniformly and $x_n\to x$, then $f_n(x_n)\to f(x)$ (Ex 5.6.5, $f$ continuous).
> Add and subtract $f(x_n)$:
>$$
> |f_n(x_n)-f(x)|\leq|f_n(x_n)-f(x_n)|+|f(x_n)-f(x)|\leq d(f_n,f)+|f(x_n)-f(x)|\to 0
>$$

> [!question]- R11. $x^n$ is not Cauchy in the sup metric, but $x^n(1-x)^n$ is (Example 5.6.6).
> $x^n$ can't be Cauchy: $C[0,1]$ is complete, so it would converge uniformly to a continuous limit, and the pointwise limit isn't continuous. By contrast, $x^n(1-x)^n$ has its max $4^{-n}$ at $x=\frac12$, so it tends to $0$ uniformly.

> [!question]- R12. Interiors and closures don't commute (Ex 5.2.4.10).
> $E$ and $\operatorname{cl}E$ can have different interiors: $\operatorname{int}\mathbb Q=\emptyset$ but $\operatorname{int}(\operatorname{cl}\mathbb Q)=\operatorname{int}\mathbb R=\mathbb R$. $E$ and $\operatorname{int}E$ can have different closures: $\operatorname{cl}\mathbb Q=\mathbb R$ but $\operatorname{cl}(\operatorname{int}\mathbb Q)=\emptyset$.

## Practice Quiz

Twenty minutes, about 10 marks.

1. (2) Define: a complete metric space; $f:(X,\rho)\to(Y,\tau)$ is continuous at $a$.
2. (3) Prove $d(x,y)=\min\{1,|x-y|\}$ is a metric on $\mathbb R$.
3. (3) Prove that if $f_n\in C[a,b]$ and $f_n\to f$ uniformly, then $f$ is continuous.
4. (2) Let $X$ be connected and $f:X\to\mathbb R$ continuous with $f(X)\subseteq\{0,1\}$. Prove $f$ is constant.

> [!check]- Answers
> 1. Definitions 5.4.1 and 5.5.2 above.
> 2. R1: positive definite and symmetric are immediate. For the triangle inequality, if $d(x,z)=1$ or $d(z,y)=1$, the right side is $\geq 1\geq d(x,y)$. Otherwise the right side is $|x-z|+|z-y|\geq|x-y|\geq d(x,y)$.
> 3. HW11 Q6(b), the $\varepsilon/3$ argument.
> 4. R7: $f^{-1}(\{0\})$ is clopen, then apply HW11 Q3.
