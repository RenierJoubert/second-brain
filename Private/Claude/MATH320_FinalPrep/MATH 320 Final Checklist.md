#math #RealAnalysis

# MATH 320 Final Checklist
Highlighted items are the ones to know word for word. (2025) marks things the 2025 final asked directly. Schroeder–Bernstein and Riemann rearrangement are not examinable.

## Logic and $\mathbb R$
- [ ] ==Negating $\forall$ / $\exists$ statements==, written out before any "not" proof
- [ ] ==Sup and inf==, with the $\varepsilon$ characterization. An inf need not be attained.
- [ ] Archimedean property, density of $\mathbb Q$ in $\mathbb R$
- [ ] Triangle inequality and reverse triangle inequality
- [ ] ==Countable and uncountable== (2025). $\mathbb Q$ and countable unions of countable sets are countable, $[0,1]$ and $\mathcal P(\mathbb N)$ are uncountable.

## Sequences
Loewen 6, [[Definitions and Theorems#Sequences]].
- [ ] ==Convergence in a metric space== ($\varepsilon$–$N$) (2025), and its negation
- [ ] Uniqueness of limits, convergent implies bounded
- [ ] Limit laws, squeeze theorem, $n^{1/n}\to 1$ and $r^{1/n}\to 1$
- [ ] ==Monotone convergence theorem==
- [ ] ==Cauchy sequences==: convergent $\implies$ Cauchy $\implies$ bounded, and in $\mathbb R^d$ Cauchy $\iff$ convergent
- [ ] Every subsequence of a convergent sequence has the same limit
- [ ] ==Bolzano–Weierstrass==
- [ ] ==Lim sup and lim inf definitions== (2025). $\limsup$ is the largest subsequential limit, and the limit exists iff $\limsup x_{n} = \liminf x_{n}$.

## Series
Loewen 7, [[Definitions and Theorems#Series]].
- [ ] ==Partial sums, absolute vs conditional convergence==
- [ ] ==Cauchy criterion==, for all $p\geq 0$ and not just $p=0$
- [ ] Crude divergence test, Theorem P, comparison test
- [ ] Geometric series, $p$-series, harmonic series
- [ ] ==Root and ratio tests==, $\limsup$ versions
- [ ] ==Condensation test==, ==alternating series test==
- [ ] Kummer, Raabe, summation by parts, Dirichlet
- [ ] ==Power series radius== $R = 1/\limsup |c_{n}|^{1/n}$, endpoints checked separately
- [ ] Rearranging an absolutely convergent series gives the same sum

## Topology
Loewen 8.
- [ ] ==Metric axioms==, open balls are open
- [ ] ==HTS axioms 1–4==, open sets in a metric space
- [ ] ==Neighbourhoods, interior, closed, closure, boundary, limit points, isolated points== (2025)
- [ ] ==Closure formulas== $\bar A = A\cup A' = A\cup\partial A$, closed iff $F'\subseteq F$, $A^{\circ}$ is the largest open subset of $A$ and $\bar A$ the smallest closed superset
- [ ] ==Sequential versions== (metric only): $x\in\bar A$ iff some sequence in $A$ converges to $x$, and a set is closed iff it contains the limits of its convergent sequences
- [ ] $\text{diam}(S)$ (2025: $\text{diam}(\bar A)=\text{diam}(A)$)
- [ ] Relative topology, bases
- [ ] $\ell^2$, $\ell^\infty$ and the sup metric

## Compactness and Completeness
Loewen 9, [[Compactness and Completeness]].
- [ ] ==Compact==: every open cover has a finite subcover. Not compact: one cover with no finite subcover.
- [ ] Finite sets are compact, ==compact implies closed== (uses HTS4), ==a closed set intersected with a compact set is compact==
- [ ] An infinite subset of a compact set has a limit point
- [ ] ==Finite intersection property characterization==, nested nonempty closed sets in a compact set have nonempty intersection (2025)
- [ ] ==In a metric space, compact iff sequentially compact==
- [ ] ==Heine–Borel==, only in $\mathbb R^d$. It fails in $\ell^2$, where the closed unit ball is not compact.
- [ ] ==Complete metric space==, ==a closed subset of a complete space is complete== (2025)
- [ ] A Cauchy sequence with a convergent subsequence converges, compact metric implies complete
- [ ] $M(S)$, $\ell^\infty$ and $C[0,1]$ with the sup metric are complete
- [ ] Cantor intersection theorem (nested closed sets with $\text{diam}(F_{n})\to 0$)
- [ ] Cantor set (lower priority)

## Continuity
Loewen 10, [[Continuity]].
- [ ] ==Global continuity==: preimages of open sets are open, equivalently preimages of closed sets are closed
- [ ] ==Continuity at a point== via $\mathcal N(x)$, and ==the metric versions== ($\varepsilon$–$\delta$ and sequential)
- [ ] Continuous everywhere iff continuous at every point
- [ ] Compositions are continuous, $x\mapsto d(x,p)$ is continuous, $\{f_{1}=f_{2}\}$ is closed
- [ ] ==Continuous image of a compact set is compact==, ==extreme value theorem==, and in a metric target $f(X)$ is closed and bounded
- [ ] A continuous bijection from a compact space has a continuous inverse
- [ ] ==Connected and disconnected==, for spaces and for subsets. Disconnected iff there is a nonempty proper clopen set.
- [ ] ==Connected subsets of the reals are exactly the intervals==, ==continuous image of a connected set is connected==, IVT
- [ ] Closure of a connected set is connected, $A$ connected and $B\subseteq A'$ gives $A\cup B$ connected, a connected set with at least two points has no isolated points
- [ ] ==Uniform continuity, and its negation==, ==continuous on compact implies uniformly continuous==, Lipschitz implies uniformly continuous
- [ ] Monotone functions have only jump discontinuities, limits of functions at $x_{0}\in S'$ (lower priority)

## Standard Moves
- To show a set is open, fix $x$ and produce $r$ (metric) or an open $U$ (HTS). "There's a ball" is not enough.
- Compactness proofs start from an arbitrary open cover. Pull it back through $f^{-1}$, or separate points with HTS4.
- In the sup metric, $|f(x)-g(x)|\leq d(f,g)$ at every point, and likewise for each coordinate in $\ell^\infty$.
- Split $\varepsilon$ into $\varepsilon/2+\varepsilon/2$ with the triangle inequality.
- On HTS questions, a metric-space proof gets generous partial credit if you say you're specializing.
