#math #RealAnalysis 

# Continuous
Let $f: X \to Y$ where $(X, \mathscr{T}_{X})$ and $(Y, \mathscr{T}Y)$ are HTS's. To say $f$ is cts on $X$ is to say that for all $G \in \mathscr{T}_{Y}$, $f^{-1}(G)\in \mathscr{T}_{X}$. So, for all open sets in the codomain, the preimage of that open set is open. The same goes for closed sets.

### Lemma: In $(X, d)$, $f: X \to \mathbb{R}$ defined $f(x)=d(x, p)$ for $p \in X$ is cts

## Compositions of cts functions are cts

## If $f_{1}, f_{2}$ are cts then the set of $x \in X$ where they are equal is closed

### Cor: if two cts functions are equal for every dyadic rational, then they are equal on every point in $\mathbb{R}$

## The Image of a Compact Set Under a cts Function is Compact

## If $f: X \to Y$ is cts and $(X, \mathscr{T})$ is a HTS and $(Y, d)$ is a metric space, then if $X$ is compact, $f(X)$ is closed and bounded

## If $f: X \to \mathbb{R}$ is cts and $X$ is compact then $f$ achieves its maximum and minimum

### Cor: Continuous functions attain a global minimum
If $f: \mathbb{R}^n \to \mathbb{R}$ is cts and there exists a function $g:[0, + \infty) \to \mathbb{R}$ such that $\lim_{ t \to \infty }g(t)=\infty$ and $f(x)\geq g(|x|)$ for all $x \in \mathbb{R}^n$ then $f$ attains its global minimum over $\mathbb{R}^n$.

## Inverse Mapping
If $f: X \to Y$ is 1-1, onto, and cts. Then, if $X$ is compact, $f^{-1}:Y\to X$ is well defined and cts.

# Connectedness
In every HTS $(X, \mathscr{T})$, $X$ and $\emptyset$ are both open and closed. Spaces where no other set is both open and closed are called connected. 

## Disconnected
A HTS is disconnected if there exists non-empty open sets $U, V \in \mathscr{T}$ such that $X = U \cup V$ and $U \cap V =\emptyset$. Then $(U, V)$ is called a disconnection.

## If $(X, \mathscr{T})$ is disconnected iff contains a non-empty proper subset that is both open and closed

## Disconnected Subsets
Let $(X, \mathscr{T})$ be a HTS and $S \subseteq X$. S is disconnected if there exist open sets $G_{1},G_{2} \in \mathscr{T}$ such that:
$$
S \subseteq G_{1} \cup G_{2}, \quad G_{1} \cap S \ne \emptyset, \quad G_{2} \cap S \ne \emptyset, \quad G_{1} \cap G_{2} \cap S = \emptyset
$$

## Connected closed sets with at least two points has no isolated points
That is, $S' =S$ because the set has no isolated points so $S \subseteq S'$. And a closed set contains its limits so $S' \subseteq S$.

## If $A$ is connected and $B \subseteq A'$, then $A \cup B$ is also connected

## The closure of a connected set is connected

## For any open subset $S \subseteq\mathbb{R}$, if $x \in S$, then $S$ contains $(\alpha, \beta)$ with $\alpha, \beta \not\in S$ and $x \in (\alpha, \beta)$

## A subset of $\mathbb{R}$ is connected iff it is an interval

## If $f: X\to Y$ is cts and $X$ is connected, then $f(X)$ is connected

### Cor: Intermediate Value Theorem
If $(X, \mathscr{T}_{X})$ is a connected HTS and $f:X \to \mathbb{R}$ is cts then $f(X)$ is an interval of $\mathbb{R}$.

## Pointwise Continuous
For $(X, \mathscr{T}_{X})$, $(Y, \mathscr{T}_{Y})$ and mapping $f: X\to Y$, to say $f$ is cts at a point $x$ means that for each $U\in \mathcal{N}_{Y}(f(x))$, then $V=f^{-1}(U)\in \mathcal{N}_{X}(x)$

### For $f: X \to Y$, TFAE:

1. $f$ is cts on $X$
2. for each $x \in X$, $f$ is cts at $x$

### Cor: Compositions of pointwise cts functions are cts at that point

## Continuity between metric spaces
Let $(X, d_{X})$ and $(Y, d_{Y})$ be metric spaces with $x \in X$ and $f: X \to Y$. TFAE:

1. $f$ is cts at $x$
2. $\forall\varepsilon>0, \exists \delta>0:\forall x'\in B_{X}[x; \delta), d_{Y}(f(x'),f(x))<\varepsilon$
3. For every $(x_{n})\to x$, $f(x_{n})\to f(x)$

## Uniform Continuity
Take the metric spaces defined above, then a function $f:X\to Y$ is uniformly cts on $X$ if and only if:

$$
\forall \varepsilon>0, \exists \delta>0: \forall x \in X, \forall t\in B_{X}[x;\delta), d_{Y}(f(t),f(x))<\varepsilon
$$
Uniform continuity differs from regular pointwise continuity in the regard that in uniform continuity we must pick a delta that works for **every $x$**, but in regular pointwise continuity we are allowed to pick a delta for each individual $x$ that works.

There are functions that are pointwise cts but not uniformly cts. For example $\frac{1}{x}$ on $(0, \infty)$ is pointwise cts, but it is not uniformly cts. This can be proved, but the idea is that as $x \to 0$ the function becomes increasingly larger, so we need to take smaller steps between points so that two points are within some threshold epsilon. That is, the delta we require keeps getting smaller. 

## If $f: X\to Y$ is cts on $X$ and if $X$ is compact, then $f$ is uniformly cts on $X$

