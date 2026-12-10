#math #RealAnalysis 

# Compact
Let $(X, \mathscr{T})$ be a Hausdorff Topological Space (HTS), $K \subseteq X$ is **compact** if for **every** collection of open sets $\mathscr{G}$ such that:
$$
K \subseteq \bigcup \mathscr{G} = \bigcup_{G \in \mathscr{G}}G
$$
Then $\exists N \in \mathbb{N}$ and sets $G_{1}, G_{2}, \cdots, G_{N} \in \mathscr{G}$ such that
$$
K \subseteq G_{1} \cup G_{2} \cup \cdots \cup G_{N}
$$
That is to say that for every open cover of $K$, (a collection of open sets such that $K$ is contained in its union), there is a finite subcover of $K$.

### Lemma: In any HTS every finite set is compact.

If $K = \{ x_{1}, x_{2}, \cdots, x_{N} \}$ and $K \subseteq \bigcup \mathscr{G}$ then $\mathscr{G}$ is an open cover for $K$. So every $x_{i}\in K$ must be contained in some $G \in \mathscr{G}$. If $x_{i}\in G_{i}$ then $K \subseteq \bigcup_{n=1}^N G_{n}$ is a finite subcover so $K$ is compact.

## Not Compact
A set $X$ is not compact when there exists an open cover of $X$ with no finite subcover. For example, $(\mathbb{R}, |\cdot|)$ is not compact. Neither is $\mathbb{Z}$.

Moreover, in $(R, |\cdot|)$ the set $S = \left\{  \frac{1}{n}:n \in \mathbb{N}  \right\}$ is not compact, but, $\bar{S}=S \cup \{ 0 \}$ is compact! Namely, if we define $G_{n}=\left( \frac{1}{n+1}, \frac{1}{n-1} \right)$ this will capture each $\frac{1}{n}\in S$, now if $\bar{S} \subseteq \mathscr{G}$ then there must be some $G_{0}\in \mathscr{G}$ that captures $0$, this set is open so $B[0; \varepsilon) \subseteq G_{0}$, hence for $N > \frac{1}{\varepsilon}$, every $n>N$ has $\frac{1}{n}<\varepsilon$ so all elements of $\bar{S}$ past $N$ are contained in $G_{0}$. We can then use $G_{n}$ to capture all points up to $N$, hence every open cover of $\bar{S}$ has a finite subcover and $\bar{S}$ is compact.

## For any convergent sequence in (X, d), the closure of its range is compact

## Every compact set in a HTS is closed
This uses HTS axiom 4 such that if $x \ne y$ then there exists open sets $U,V$ so $U \in \mathcal{N}(x)$, $V \in\mathcal{N}(y)$ and $U \cap V= \emptyset$.

## In $(X \mathscr{T})$ if $K$ is compact and $F$ is closed then $K \cap F$ is compact
Find the finite subcover of $K$ to construct a finite subcover of $K \cap F$.

## If $K$ is compact in a HTS and $A \subseteq K$, if $A$ is infinite then $A' \ne \emptyset$
This is done by contrapositive and using $\bar{A}=A \cup A'$.

## For any closed set $K$ in a HTS, TFAE:

1. $K$ is compact
2. Every collection of closed subsets of $K$ with the finite intersection property has non-empty intersection

We prove this by showing $\sim 1 \iff \sim 2$

### A Nested Corollary
If $K$ is a compact set in a HTS $(X, \mathscr{T})$, then any nested family of non-empty closed subsets of $K$ must have non-empty intersection. (Nested automatically gives the finite intersection property).

# Sequential Compactness

## In a metric space $(X, d)$ with $K \subseteq X$, TFAE

1. $K$ is compact
2. Every sequence $(x_{n})$ in $K$ has a convergent subsequence whose limit lies in $K$.

To prove $2 \implies 1$ we can construct sequence where for each point is picked from $K$ set minus the open ball of the previous point and so on unioning the open balls of all  previous points. At some point we will run out of points, and at this point we have discovered the finite subcover of $K$.

### Corollary: Heine-Borel Theorem
For any $C \subseteq \mathbb{R}^d$ with the usual topology, TFAE:

1. $C$ is compact
2. $C$ is closed and bounded

# Completeness
In a metric space $(X, d)$:

1. A sequence $(x_{n})$ is Cauchy if $\forall \varepsilon>0, \exists N \in \mathbb{N}$ such that $\forall n,m\geq N$, $d(x_{n},x_{m})<\varepsilon$.
2. $(X, d)$ is complete if every Cauchy sequence in $X$ converges to a point in $X$.

## Generally Speaking:

1. Every convergent sequence is Cauchy
2. Every Cauchy sequence is bounded
3. Every closed subset of a complete metric space is a complete metric space
4. If a Cauchy sequence has a subsequence that converges to $\hat{x}$ then the full original Cauchy sequence converges to $\hat{x}$
5. Every compact metric space is complete (converse is false)

## $(M(S), d)$ is a complete metric space
$M(S)$ is the set of all bounded real valued functions on $S$ and $d(f, g)=||f-g||_{\text{sup}}=\text{sup}_{x \in S}|f(x)-g(x)|$.

## Convergent Sequences are bounded!

## Cantor's Intersection Theorem, TFAE:

1. $(X, d)$ is complete
2. For every nested sequence of non-empty closed sets $\cdots F_{3} \subseteq F_{2} \subseteq F_{1}$ in $X$, each satisfying $\text{diam}(F_{n})\to 0$. The infinite intersection $\bigcap_{n\in \mathbb{N}}F_{n}=F$ contains exactly one point.

Note that $\text{diam}(A)=\text{sup}\{ d(x, y): x, y \in A \}$.

To prove $1 \implies 2$ we construct a sequence by taking a point from each $F_{n}$, this converges. The $F_{n}$'s are nested so every point in the sequence past a given $n$ is still in $F_{n}$, so the point it converges to is in $F_{n}$, and hence the infinite intersection so $\{ \hat{x} \}\subseteq \bigcap F_{n}$. To show $\bigcap F_{n} \subseteq \{ \hat{x} \}$ we show $\{ \hat{x} \}^c \subseteq F^c$, then use that for any point not equal to $\hat{x}$, the distance between it and $\hat{x}$ will be greater than $\text{diam}(F_{n})$ for $n$ sufficiently large. So that point cannot be in $F$.

For $2 \implies 1$ we can construct a set of the tail of a Cauchy sequence and take its closure to get a nested family of closed sets. It then suffices to show that $d(x_{n}, \hat{x})\leq\text{diam}(F_{n})\leq\varepsilon$

## Corollary: Every Compact Metric Space is Complete

