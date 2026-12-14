#math #AbstractAlgebra

# Groups

## Group
A group consists of a set $G$ and a binary operation $*$ (so $G$ is closed under $*$) such that:
1. $*$ is associative: $(a*b)*c=a*(b*c)$ $\forall a,b,c \in G$.
2. $G$ contains an identity $e$: $e*g=g*e=g$ $\forall g \in G$.
3. Every $g \in G$ has an inverse $g^{-1} \in G$: $g*g^{-1}=g^{-1}*g=e$.

We say $G$ is **abelian** if $ab=ba$ $\forall a,b \in G$. A **monoid** only needs 1 and 2, and a **semigroup** only needs 1. Namely, a monoid *need not* have inverses and a semigroup *need not* have an identity, so every group is a monoid and every monoid is a semigroup.

For example, $(\mathbb{Z},+)$, $(\mathbb{Q}-\{ 0 \},\times)$ and $D_{8}$ are groups, but $(\mathbb{Z},\times)$ (no inverses) and $(\mathbb{Q},-)$ (not associative) are not.

## Basic Properties of a Group
In any group $G$:
1. The identity is unique, and every element has a unique inverse.
2. $(g^{-1})^{-1}=g$ and $(ab)^{-1}=b^{-1}a^{-1}$ (socks and shoes).
3. Cancellation: if $ab=ac$ then $b=c$, and if $ba=ca$ then $b=c$. So in a Cayley table every element appears exactly once in each row and column.
4. If $t^2=t$ then $t=e$ (multiply by $t^{-1}$).

## If $g^2=e$ for every $g\in G$, then $G$ is Abelian
For $a,b\in G$ we have $e=(ab)^2=abab$. Multiplying on the left by $a$ and on the right by $b$ gives $ab=ba$.

## Order of a Group
The order of $G$, written $|G|$ or $\#G$, is its cardinality. If $G$ is finite it is the number of elements, otherwise we say the order is infinite.

## Direct Product
For groups $A,B$ the direct product is $A\times B=\{ (a,b):a\in A, b\in B \}$ with the operation done component wise: $(a_{1},b_{1})(a_{2},b_{2})=(a_{1}a_{2},b_{1}b_{2})$. It is a group with identity $(e_{A},e_{B})$ and $(a,b)^{-1}=(a^{-1},b^{-1})$. Also:
- $|A\times B|=|A||B|$
- $A\times B$ is abelian $\iff$ $A$ and $B$ are both abelian.

## Equivalence Relation
A relation $\sim$ on a set $S$ is an equivalence relation if it is reflexive ($a\sim a$), symmetric ($a\sim b \implies b\sim a$) and transitive ($a\sim b$, $b\sim c\implies a\sim c$). The equivalence classes $[x]=\{ y\in S:x\sim y \}$ partition $S$. Cosets and conjugacy classes are both equivalence classes.

## $\mathbb{Z}/n\mathbb{Z}$ and $(\mathbb{Z}/n\mathbb{Z})^{\times}$
$\mathbb{Z}/n\mathbb{Z}=\{ 0,1,\cdots,n-1 \}$ is the set of equivalence classes mod $n$, a group under addition mod $n$. Its unit group is a group under multiplication mod $n$:
$$
(\mathbb{Z}/n\mathbb{Z})^{\times}=\{ a\in \mathbb{Z}/n\mathbb{Z}:\gcd(a,n)=1 \}
$$
and it has $\Phi(n)$ elements, where for $n=p_{1}^{\alpha_{1}}\cdots p_{k}^{\alpha_{k}}$:
$$
\Phi(n)=p_{1}^{\alpha_{1}-1}(p_{1}-1)\cdots p_{k}^{\alpha_{k}-1}(p_{k}-1)
$$
For example, $(\mathbb{Z}/10\mathbb{Z})^{\times}=\{ 1,3,7,9 \}$.

## $GL_{n}(\mathbb{R})$ and $SL_{n}(\mathbb{R})$
$GL_{n}(\mathbb{R})$ is the group of invertible $n\times n$ real matrices (non-zero determinant) under matrix multiplication. $SL_{n}(\mathbb{R})=\{ A\in GL_{n}(\mathbb{R}):\det A=1 \}$ is a subgroup, since $\det(AB)=\det(A)\det(B)$. $GL_{n}(\mathbb{R})$ is non-abelian for $n\geq 2$.

# Order of an Element and Cyclic Groups

## Order of an Element
The order of $g\in G$, written $|g|$ or $\#g$, is the smallest $n\in \mathbb{N}$ s.t. $g^n=e$. If no such $n$ exists then $g$ has infinite order. Equivalently, $|g|=|\langle g \rangle|$. Every element of a finite group has finite order, as $g,g^2,g^3,\cdots$ must repeat.

For example, in $(\mathbb{Z}/10\mathbb{Z})^{\times}$: $|1|=1$, $|3|=|7|=4$, $|9|=2$.

**The identity has order 1** (not 2), and it is the only element of order 1. Every element generates a cyclic subgroup $\langle g \rangle$, including a coset $gN$ in a quotient group, and $\langle g \rangle$ is infinite when $g$ has infinite order.

## $g^m=e\iff |g|$ divides $m$
Let $|g|=n$ and write $m=qn+r$ with $0\leq r<n$. Then $g^m=(g^n)^q g^r=g^r$. So $g^m=e\iff g^r=e\iff r=0$, by the minimality of $n$. In particular $g^a=g^b\iff n \mid (a-b)$.

## $\langle g \rangle$ is a Subgroup
$\langle g \rangle=\{ g^k:k\in \mathbb{Z} \}$ is a subgroup of $G$: it contains $g^0=e$, $g^ag^b=g^{a+b}$ and $(g^a)^{-1}=g^{-a}$.

## Cyclic Group
$G$ is cyclic if $\exists g\in G$ s.t. $\langle g \rangle=G$, and we say $g$ generates $G$. If $G$ is finite and $|g|=|G|$, then $\langle g \rangle=G$.

For example, $\mathbb{Z}=\langle 1 \rangle$, $\mathbb{Z}/n\mathbb{Z}=\langle 1 \rangle$, $(\mathbb{Z}/10\mathbb{Z})^{\times}=\langle 3 \rangle$ and the trivial group $\{ e \}=\langle e \rangle$ are cyclic, but $(\mathbb{R},+)$, $\mathbb{Z}/2\mathbb{Z}\times \mathbb{Z}/2\mathbb{Z}$ and $(\mathbb{Q},+)$ are not.

## Every Cyclic Group is Abelian
If $G=\langle g \rangle$ then $g^ag^b=g^{a+b}=g^bg^a$. Namely, if a group is non-abelian then it is not cyclic.

> [!Danger] Abelian does not imply cyclic
> $V_{4}=\mathbb{Z}/2\mathbb{Z}\times \mathbb{Z}/2\mathbb{Z}$ and $(\mathbb{Q},+)$ are abelian but not cyclic. Likewise, prime order $\implies$ cyclic, but cyclic $\not\implies$ prime order ($\mathbb{Z}/4\mathbb{Z}$, $\mathbb{Z}/6\mathbb{Z}$).

## Every Subgroup of a Cyclic Group is Cyclic
Let $G=\langle g \rangle$ and $H\leq G$. Then $H=\langle g^m \rangle$, where $m$ is the smallest natural with $g^m\in H$ (or $H=\{ e \}$).

> [!theorem]- Proof
> If $H=\{ e \}=\langle e \rangle$ we are done. Otherwise $H$ contains some $g^k$ with $k\neq 0$ and also $g^{-k}$, so it contains a positive power of $g$. Let $m$ be the smallest natural s.t. $g^m\in H$. Clearly $\langle g^m \rangle\subseteq H$. For $g^a\in H$ write $a=qm+r$ with $0\leq r<m$. Then $g^r=g^a(g^m)^{-q}\in H$, so $r=0$ by minimality and $g^a=(g^m)^q\in \langle g^m \rangle$.

## Subgroups of a Finite Cyclic Group
If $G=\langle g \rangle$ has order $n$, then for every $d$ dividing $n$, $\langle g^{n/d} \rangle$ is a subgroup of order $d$ (and it is the only subgroup of order $d$).

## Cyclic Groups of the Same Order are Isomorphic
If $|g|=n$ then $\langle g \rangle\simeq \mathbb{Z}/n\mathbb{Z}$ via $g^k\mapsto k$. If $g$ has infinite order then $\langle g \rangle\simeq \mathbb{Z}$. Also, $\mathbb{Z}/m\mathbb{Z}\times \mathbb{Z}/n\mathbb{Z}$ is cyclic $\iff \gcd(m,n)=1$. For example $\mathbb{Z}/2\mathbb{Z}\times \mathbb{Z}/3\mathbb{Z}\simeq \mathbb{Z}/6\mathbb{Z}$, but $\mathbb{Z}/2\mathbb{Z}\times \mathbb{Z}/4\mathbb{Z}$ is not cyclic since every element has order at most 4.

## Finite Groups with no Proper Non-Trivial Subgroups
If $G$ is a finite non-trivial group with no proper non-trivial subgroups, then $G$ is cyclic of prime order.

> [!theorem]- Proof
> Pick $x\neq e$. Then $\langle x \rangle$ is a non-trivial subgroup, so $\langle x \rangle=G$ and $G$ is cyclic. Let $|G|=n$. If $n=ab$ with $1<a<n$, then $h=x^a$ has $h^b=x^n=e$, so $\langle h \rangle$ has at most $b<n$ elements, and it is non-trivial as $a<n$. This is a proper non-trivial subgroup, a contradiction. So $n$ is prime.

## Generating Set
A generating set of $G$ is a set $X\subseteq G$ s.t. $\langle X \rangle$, which denotes all finite products of elements in $X$ and their inverses, is equal to $G$. $G$ is **finitely generated** if it has a finite generating set. All finite groups are finitely generated, and $\mathbb{Z}=\langle 1 \rangle=\langle 2,3 \rangle$. If $G=\langle S \rangle$ and $H=\langle T \rangle$, then $G\times H$ is generated by the $(s,e_{H})$ and $(e_{G},t)$.

## $(\mathbb{Q},+)$ is not Finitely Generated

> [!theorem]- Proof
> Suppose $X=\left\{  \frac{a_{1}}{b_{1}},\cdots,\frac{a_{k}}{b_{k}}  \right\}$ generates $\mathbb{Q}$ and let $b=b_{1}b_{2}\cdots b_{k}$. Every element of $\langle X \rangle$ is an integer combination $\sum c_{i} \frac{a_{i}}{b_{i}}=\frac{d}{b}$ for some $d\in \mathbb{Z}$. But $\frac{1}{2b}=\frac{d}{b}$ would need $d=\frac{1}{2}$, so $\frac{1}{2b}\notin \langle X \rangle$. Contradiction.

> [!tip] Showing a group is not cyclic
> - It is non-abelian ($D_{8}$, $Q_{8}$, $S_{3}$).
> - It is finite and no element has order $|G|$ (e.g. every non-identity element of $\mathbb{Z}/2\mathbb{Z}\times \mathbb{Z}/2\mathbb{Z}$ has order 2).
> - It is infinite: assume $\langle t \rangle=G$ and find an element that is not a power of $t$ (e.g. $\frac{t}{2}$ in $(\mathbb{R},+)$).

# Subgroups

## Subgroup
A subgroup $H$ of a group $G$ is a subset of $G$ that is a group under the same binary operation as $G$, written $H\leq G$. $H=\{ e \}$ is the trivial subgroup and if $H\neq G$ it is a proper subgroup. The identity of $H$ is the identity of $G$.

## Subgroup Criterion Theorem
For a non-empty subset $H$ of a group $G$, $H\leq G$ if and only if:
1. $\forall h_{1},h_{2}\in H$, $h_{1}h_{2}\in H$. (Closure)
2. $\forall h\in H$, $h^{-1}\in H$. (Inverse)

Equivalently, $H\leq G$ iff $H\neq \emptyset$ and $xy^{-1}\in H$ $\forall x,y\in H$.

> [!tip] Proving $H\leq G$
> 1. Show $H$ is non-empty, usually by showing $e\in H$.
> 2. Write a general element in its defining form ($g^a$, $f(k)$, $x^{-1}hx$, ...) and show the product and the inverse have the same form.

## Finite Subgroup Criterion
If $H$ is a non-empty **finite** subset of $G$ closed under the operation, then $H\leq G$. Namely, for $h\in H$ the powers $h,h^2,\cdots$ repeat, so $h^m=e$ for some $m\geq 1$ and then $h^{-1}=h^{m-1}\in H$.

> [!Danger] This fails for infinite sets
> $\mathbb{N}\subseteq \mathbb{Z}$ is closed under addition but is not a subgroup.

## Intersections, Unions and Products of Subgroups
If $H,K\leq G$:
- $H\cap K\leq G$.
- $H\cup K$ need not be a subgroup: in $\mathbb{Z}/2\mathbb{Z}\times \mathbb{Z}/2\mathbb{Z}$, $(0,1)+(1,0)=(1,1)\notin\{ (0,0),(0,1) \}\cup\{ (0,0),(1,0) \}$.
- $HK=\{ hk:h\in H,k\in K \}\leq G$ if $G$ is abelian, but not in general (in $D_{8}$, $\{ e,s \}\{ e,sr \}=\{ e,s,sr,r \}$ is not closed).
- If $A\leq X$ and $B\leq Y$ then $A\times B\leq X\times Y$, but not every subgroup of $X\times Y$ has this form: $\{ (0,0),(1,2) \}\leq \mathbb{Z}/2\mathbb{Z}\times \mathbb{Z}/4\mathbb{Z}$.

## Center of a Group
The center of $G$ is $Z(G)=\{ z\in G:zg=gz\quad\forall g\in G \}$. $Z(G)\leq G$, and $Z(G)=G\iff G$ is abelian.

For example $Z(D_{8})=\{ e,r^2 \}$, $Z(Q_{8})=\{ \pm 1 \}$, $Z(S_{n})=\{ e \}$ for $n\geq 3$, $Z(GL_{2}(\mathbb{R}))=\{ kI:k\neq 0 \}$ and $Z(SL_{2}(\mathbb{R}))=\{ \pm I \}$.

> [!theorem]- Proof that $Z(G)\leq G$
> $e\in Z(G)$ as $eg=g=ge$. If $x,y\in Z(G)$ then $(xy)g=xgy=g(xy)$. If $x\in Z(G)$ then $xg=gx$ gives $g=x^{-1}gx$, so $gx^{-1}=x^{-1}g$ and $x^{-1}\in Z(G)$.

> [!tip] Finding the center of a matrix group
> Take a general $M=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ in the center and impose $MA=AM$ for one or two well chosen $A$ (like $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$, $\begin{pmatrix}0&1\\1&0\end{pmatrix}$, $\begin{pmatrix}1&1\\0&1\end{pmatrix}$). Then check that what is left really is central.

## Elements of Finite Order in an Abelian Group
If $G$ is abelian, the set of elements of finite order is a subgroup: if $a^m=e$ and $b^n=e$ then $(ab)^{mn}=(a^m)^n(b^n)^m=e$ (this uses $ab=ba$).

# Presentations and Dihedral Groups

## Presentation
A presentation describes a group by generators $S$ and relations $R$: $G=\langle S\mid R \rangle$. A relation is a word in the generators and their inverses. The presentation of a group is **not unique**. For example:
- $\mathbb{Z}/n\mathbb{Z}=\langle a\mid a^n=e \rangle$
- $V_{4}=\mathbb{Z}/2\mathbb{Z}\times \mathbb{Z}/2\mathbb{Z}=\langle a,b\mid a^2=b^2=e, ab=ba \rangle$ (the Klein 4-group)

## Dihedral Group
$D_{2n}$ is the group of symmetries of a regular $n$-gon, with $|D_{2n}|=2n$:
$$
D_{2n}=\langle r,s\mid r^n=e,s^2=e,rs=sr^{-1} \rangle
$$
where $r$ is a rotation and $s$ is a reflection. Every element can be written uniquely as $r^k$ or $sr^k$ with $0\leq k\leq n-1$:
$$
D_{2n}=\{ e,r,\cdots,r^{n-1},s,sr,\cdots,sr^{n-1} \}
$$

> [!tip] Moving $s$ past $r$
> $sr^k=r^{-k}s$ and $r^ks=sr^{-k}$ for every $k$. Write everything as $r^k$ or $sr^k$, then simplify with $s^2=e$ and $r^n=e$.

## Facts About $D_{2n}$
For $n\geq 3$:
1. $|r|=n$, and every reflection $sr^k$ has order 2, since $(sr^k)^2=sr^ksr^k=s(sr^{-k})r^k=s^2=e$.
2. $D_{2n}=\langle s,sr \rangle$ is generated by two elements of order 2.
3. If $x$ is not a power of $r$ then $x^{-1}rx=r^{-1}$.
4. $D_{2n}$ is non-abelian. $Z(D_{2n})=\{ e \}$ if $n$ is odd, and $Z(D_{2n})=\{ e,r^{n/2} \}$ if $n$ is even.

## Subgroups of $D_{8}$
$D_{8}$ has 10 subgroups:
- order 1: $\{ e \}$
- order 2: $\{ e,r^2 \}$, $\{ e,s \}$, $\{ e,sr \}$, $\{ e,sr^2 \}$, $\{ e,sr^3 \}$
- order 4: $\langle r \rangle=\{ e,r,r^2,r^3 \}$, $\{ e,s,r^2,sr^2 \}$, $\{ e,sr,r^2,sr^3 \}$
- order 8: $D_{8}$

## The Quaternion Group $Q_{8}$
$Q_{8}=\{ \pm 1,\pm i,\pm j,\pm k \}=\langle i,j,k\mid i^2=j^2=k^2=ijk=-1 \rangle$ where $-1$ commutes with everything and $(-1)^2=1$. Then $ij=k$ but $ji=-k$, so $Q_{8}$ is non-abelian. $\pm i,\pm j,\pm k$ have order 4, $-1$ has order 2, and $Z(Q_{8})=\{ \pm 1 \}$.

## Two Elements of Order 2 Generate a Dihedral Group
A finite non-abelian group $G$ generated by two elements $x,y$ of order 2 is dihedral.

> [!theorem]- Proof
> If $xy=yx$ then $G=\langle x,y \rangle$ would be abelian, so $xy\neq yx$. Let $r=xy$ and $s=x$, and let $n=|r|$, which is finite since $G$ is finite. Then $s^2=e$, $r^n=e$ and
> $$
> srs^{-1}=x(xy)x=yx=y^{-1}x^{-1}=(xy)^{-1}=r^{-1}
> $$
> so $r,s$ satisfy the relations of $D_{2n}$. Also $y=x(xy)=sr$, so $G=\langle r,s \rangle=\{ r^k,sr^k \}$. Finally $s\notin \langle r \rangle$ (otherwise $G=\langle r \rangle$ would be cyclic, hence abelian), so these $2n$ elements are distinct and $G\simeq D_{2n}$.

# Homomorphisms

## Homomorphism
Let $(G,*)$ and $(H,\circ)$ be groups. A function $f:G\to H$ is a homomorphism if $\forall x,y\in G$:
$$
f(x*y)=f(x)\circ f(y)
$$
For example: $\det:GL_{n}(\mathbb{R})\to \mathbb{R}^{\times}$, $\text{sgn}:S_{n}\to \{ \pm 1 \}$, $\exp:(\mathbb{R},+)\to \mathbb{R}^{\times}$, $k\mapsto 2k$ on $\mathbb{Z}$, and the projection $G\to G/N$. A composition of homomorphisms is a homomorphism.

## Properties of Homomorphisms
If $f:G\to H$ is a homomorphism then:
1. $f(e_{G})=e_{H}$
2. $f(g^n)=f(g)^n$ $\forall g\in G$, $n\in \mathbb{Z}$
3. $f(g^{-1})=f(g)^{-1}$
4. If $|g|$ is finite then $|f(g)|$ divides $|g|$, since $f(g)^{|g|}=f(g^{|g|})=e_{H}$.

> [!theorem]- Proof
> 1. $t=f(e_{G})=f(e_{G}e_{G})=t^2$, so $t=e_{H}$.
> 2. $f(g^n)=f(g)f(g^{n-1})$, then induction (and 3 for negative $n$).
> 3. $f(g)f(g^{-1})=f(gg^{-1})=f(e_{G})=e_{H}$.

## Image and Kernel
Let $f:G\to H$ be a homomorphism.
$$
\text{Im}(f)=\{ h\in H:h=f(g) \text{ for some } g\in G \}\qquad \text{Ker}(f)=\{ g\in G:f(g)=e_{H} \}
$$
$\text{Im}(f)\leq H$ and $\text{Ker}(f)\leq G$ (in fact $\text{Ker}(f)\lhd G$). $f$ is surjective $\iff \text{Im}(f)=H$. If $G$ is abelian then so is $\text{Im}(f)$.

> [!example] Kernels and images
> - $f(n)=2n$ on $\mathbb{Z}/6\mathbb{Z}$: $\text{Ker}(f)=\{ 0,3 \}$, $\text{Im}(f)=\{ 0,2,4 \}$.
> - $\det:GL_{2}(\mathbb{R})\to \mathbb{R}^{\times}$: $\text{Ker}=SL_{2}(\mathbb{R})$, $\text{Im}=\mathbb{R}^{\times}$.
> - $\exp:\mathbb{R}\to \mathbb{R}^{\times}$: $\text{Ker}=\{ 0 \}$, $\text{Im}=$ the positive reals.
> - $\text{sgn}:S_{n}\to \{ \pm 1 \}$: $\text{Ker}=A_{n}$, onto for $n\geq 2$.

## $\text{Ker}(f)=\{ e_{G} \}\iff f$ is Injective

> [!theorem]- Proof
> ($\Rightarrow$) If $f(x)=f(y)$ then $f(xy^{-1})=f(x)f(y)^{-1}=e_{H}$, so $xy^{-1}\in \text{Ker}(f)=\{ e_{G} \}$ and $x=y$.
>
> ($\Leftarrow$) $f(e_{G})=e_{H}$ so $e_{G}\in \text{Ker}(f)$, and if $f(g)=e_{H}=f(e_{G})$ then $g=e_{G}$ by injectivity.

## Pre-image
For a homomorphism $f:G\to H$ and $K\leq H$, $f^{-1}(K)=\{ g\in G:f(g)\in K \}\leq G$. Moreover:
- $\text{Ker}(f)=f^{-1}(\{ e_{H} \})$.
- If $K\lhd H$ then $f^{-1}(K)\lhd G$.
- For homomorphisms $\alpha:G\to H$, $\beta:H\to K$: $\text{Ker}(\beta \circ \alpha)=\alpha^{-1}(\text{Ker}(\beta))$.

## Defining a Homomorphism from a Presentation
If $G=\langle S\mid R \rangle$ and we send the generators to elements of $H$ that satisfy the same relations, this extends to a homomorphism $G\to H$. A homomorphism is determined by where it sends the generators. For example, if $h^n=e$ there is a unique homomorphism $\mathbb{Z}/n\mathbb{Z}\to H$ with $1\mapsto h$, namely $k\mapsto h^k$.

# Isomorphisms and Automorphisms

## Isomorphism
A bijective homomorphism $f:G\to H$ is an isomorphism, and we write $G\simeq H$. If $f$ is an isomorphism then so is $f^{-1}$, and a composition of isomorphisms is an isomorphism.

Isomorphic means **the same structure with different labels**. "Up to isomorphism" means relabelings count as the same group (in general, "up to X" means ignoring the differences caused by X).

> [!theorem]- Proof that $f^{-1}$ is a homomorphism
> For $x,y\in H$ let $a=f^{-1}(x)$, $b=f^{-1}(y)$. Then $f(ab)=f(a)f(b)=xy$, so $f^{-1}(xy)=ab=f^{-1}(x)f^{-1}(y)$.

## Properties Preserved by Isomorphisms
If $f:G\to H$ is an isomorphism then:
1. $|G|=|H|$
2. $G$ is abelian $\iff H$ is abelian, and $G$ is cyclic $\iff H$ is cyclic.
3. $|g|=|f(g)|$ $\forall g\in G$, so $G$ and $H$ have the same number of elements of each order.
4. If $K\leq G$ then $f(K)\leq H$ and $K\simeq f(K)$.
5. $f(Z(G))=Z(H)$.

> [!tip] Proving or disproving $G\simeq H$
> To prove it: define $f:G\to H$, show $f(xy)=f(x)f(y)$, and show $f$ is bijective (write down the inverse).
>
> To disprove it: find a property preserved by isomorphisms that differs. Compare the orders, abelian or not, cyclic or not, the number of elements of each order, and the centers.

## $D_{8}\not\simeq Q_{8}$
In $Q_{8}$, $i,j,k$ are three distinct elements of order 4. In $D_{8}$ only $r$ and $r^3$ have order 4 ($r^2$ and all reflections have order 2). An isomorphism preserves orders and is injective, so it cannot exist.

## Examples of Isomorphisms
- $\mathbb{Z}/4\mathbb{Z}\simeq(\mathbb{Z}/10\mathbb{Z})^{\times}$ via $n\mapsto 3^n$.
- $(\mathbb{R},+)\simeq(\mathbb{R}_{>0},\times)$ via $\exp$.
- $V_{4}\simeq \{ (1),(1\,2),(3\,4),(1\,2)(3\,4) \}\leq S_{4}$.
- $GL_{2}(\mathbb{Z}/2\mathbb{Z})\simeq S_{3}$, with two proof styles. **Use a classification**: it has order 6 and is non-abelian, and the only groups of order 6 are $\mathbb{Z}/6\mathbb{Z}$ and $S_{3}$. Or **build a map**: each matrix permutes the 3 non-zero vectors of $(\mathbb{Z}/2\mathbb{Z})^2$, which gives an injective homomorphism into $S_{3}$, and both groups have order 6.

## Endomorphism and Automorphism
A homomorphism from $G$ to itself is an endomorphism and an isomorphism from $G$ to itself is an automorphism. The sets are $\text{Hom}(G,H)$, $\text{Iso}(G,H)$, $\text{End}(G)$ and $\text{Aut}(G)$.

## $\text{Aut}(G)$ is a Group
$\text{Aut}(G)$ is a group under function composition: composition is associative, the identity map is the identity, inverses of automorphisms are automorphisms, and compositions of automorphisms are automorphisms.

For example $\text{End}(\mathbb{Z}/6\mathbb{Z})=\{ f_{k}(n)=kn \}$ and $\text{Aut}(\mathbb{Z}/6\mathbb{Z})=\{ f_{1},f_{5} \}$. In general, the automorphisms of $\mathbb{Z}/n\mathbb{Z}$ are $x\mapsto kx$ with $\gcd(k,n)=1$, so there are $\Phi(n)$ of them.

> [!Danger] $\text{Hom}(G,H)$, $\text{Iso}(G,H)$ and $\text{End}(G)$ are not groups under composition
> For $G\neq H$ an inverse would land in $\text{Hom}(H,G)$, and $\text{End}(G)$ can contain maps that are not invertible.

## Inner Automorphisms
For $g\in G$ define conjugation by $g$, $\varphi_{g}(x)=gxg^{-1}$. Each $\varphi_{g}$ is an automorphism, called an inner automorphism, and $\text{Inn}(G)=\{ \varphi_{g}:g\in G \}$. Moreover:
- $\varphi_{g}\circ \varphi_{h}=\varphi_{gh}$ and $\varphi_{g}^{-1}=\varphi_{g^{-1}}$, so $\text{Inn}(G)\leq \text{Aut}(G)$.
- $\sigma \varphi_{g}\sigma^{-1}=\varphi_{\sigma(g)}$ for $\sigma\in \text{Aut}(G)$, so $\text{Inn}(G)\lhd \text{Aut}(G)$.
- $G/Z(G)\simeq \text{Inn}(G)$ (see the First Isomorphism Theorem).

> [!theorem]- Proof that $\varphi_{g}$ is an automorphism
> $\varphi_{g}(x)\varphi_{g}(y)=gxg^{-1}gyg^{-1}=gxyg^{-1}=\varphi_{g}(xy)$, so it is a homomorphism. $\varphi_{g^{-1}}(\varphi_{g}(x))=g^{-1}gxg^{-1}g=x$ and similarly the other way, so $\varphi_{g^{-1}}$ is a two sided inverse and $\varphi_{g}$ is bijective.

# Permutation Groups

## Permutation
A permutation of a set $X$ is a bijective function $\sigma:X\to X$. In two line notation, $\begin{pmatrix}1&2&3\\2&3&1\end{pmatrix}$ means $\sigma(1)=2$, $\sigma(2)=3$, $\sigma(3)=1$.

## Cycle
Given $X=\{ 1,\cdots,n \}$, a cycle $(a_{1}\ a_{2}\ \cdots\ a_{k})$ of distinct elements sends $a_{j}\mapsto a_{j+1}$ and $a_{k}\mapsto a_{1}$. It has length $k$ and is called a $k$-cycle. A 2-cycle is a **transposition**. Two cycles are **disjoint** if they share no numbers. A $k$-cycle can be written in $k$ ways, $(a_{1}\ a_{2}\ \cdots\ a_{k})=(a_{2}\ \cdots\ a_{k}\ a_{1})$, and its inverse is $(a_{k}\ \cdots\ a_{2}\ a_{1})$.

## Cycle Decomposition
Every permutation is a product of disjoint cycles, unique up to the order of the cycles. To find it, start at the smallest $x$ and write $(x\ \sigma(x)\ \sigma^2(x)\ \cdots)$ until you get back to $x$, then repeat with a number not yet used. We drop 1-cycles, except for the identity which we write $(1)$. **Disjoint cycles commute.**

For example $\begin{pmatrix}1&2&3&4&5&6&7\\2&6&1&5&4&3&7\end{pmatrix}=(1\ 2\ 6\ 3)(4\ 5)$.

## The Symmetric Group $S_{n}$
$S_{n}$ is the set of all permutations of $\{ 1,\cdots,n \}$, a group under composition with identity $(1)$, and $|S_{n}|=n!$. It is non-abelian for $n\geq 3$: $(1\ 3)(1\ 2)=(1\ 2\ 3)$ but $(1\ 2)(1\ 3)=(1\ 3\ 2)$. **Disjoint cycles commute, but overlapping cycles usually don't**: $(1\ 2)(2\ 3)=(1\ 2\ 3)$ but $(2\ 3)(1\ 2)=(1\ 3\ 2)$. ("Abelian" describes a group, not a single permutation.)

> [!Danger] Permutations compose right to left
> $(\sigma\tau)(i)=\sigma(\tau(i))$, so apply $\tau$ first. For example $(1\ 3)(1\ 2)=(1\ 2\ 3)$.

## Order of a Permutation
The order of a cycle is its length, and the order of $\sigma$ is the lcm of the lengths of the cycles in its **disjoint** cycle decomposition. For example $|(1\ 2)(3\ 4\ 5)|=6$ and the possible orders of elements of $S_{7}$ are $1,2,3,4,5,6,7,10,12$. The elements of order 2 in $S_{4}$ are the 6 transpositions and the 3 double transpositions $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$: 9 in total.

## Every Permutation is a Product of Transpositions
$$
(a_{1}\ a_{2}\ \cdots\ a_{k})=(a_{1}\ a_{k})(a_{1}\ a_{k-1})\cdots(a_{1}\ a_{2})=(a_{1}\ a_{2})(a_{2}\ a_{3})\cdots(a_{k-1}\ a_{k})
$$
So a $k$-cycle is a product of $k-1$ transpositions, and since every permutation is a product of cycles, every permutation is a product of transpositions. This decomposition is **not unique**, but its parity is.

## Even and Odd Permutations
$\sigma$ is even (odd) if it can be written as a product of an even (odd) number of transpositions. **No permutation is both even and odd.** A $k$-cycle is even iff $k$ is odd, so $\sigma$ is even iff its cycle decomposition has an even number of cycles of even length.

> [!Danger] The parity of a cycle is the opposite of its length
> A $k$-cycle is a product of $k-1$ transpositions, so:
> - a 2-cycle (transposition), e.g. $(1\ 2)$, is **odd**
> - a 3-cycle is **even**
> - a 4-cycle is **odd**

## Sign of a Permutation
$\text{sgn}(\sigma)=1$ if $\sigma$ is even and $-1$ if $\sigma$ is odd. $\text{sgn}:S_{n}\to \{ \pm 1 \}$ is a homomorphism, so for example $\text{sgn}(\sigma^2)=\text{sgn}(\sigma)^2=1$, and every square is even.

## Alternating Group
For $n\geq 2$, $A_{n}$ is the set of even permutations in $S_{n}$. Then:
1. $|A_{n}|=\frac{n!}{2}$
2. $A_{n}=\text{Ker}(\text{sgn})$, so $A_{n}\leq S_{n}$, and in fact $A_{n}\lhd S_{n}$ (index 2).

The two cosets of $A_{n}$ are $A_{n}$ (the even permutations) and $(1\ 2)A_{n}$, which is the set of **odd** permutations, even though $A_{n}$ appears in its name.

For example $A_{3}=\{ (1),(1\ 2\ 3),(1\ 3\ 2) \}$ and $A_{4}$ has 12 elements: $(1)$, the eight 3-cycles, and $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$.

> [!theorem]- Proof that $S_{n}$ has as many even as odd permutations
> Let $E,O$ be the even and odd permutations. $\phi:E\to O$, $\phi(\sigma)=\sigma(1\ 2)$, has inverse $\psi:O\to E$, $\psi(\tau)=\tau(1\ 2)$, since $(1\ 2)(1\ 2)=(1)$. So $|E|=|O|=\frac{n!}{2}$.

## Generating Sets of $S_{n}$
For $n\geq 2$:
1. $S_{n}$ is generated by the transpositions.
2. $S_{n}=\langle (1\ 2),(1\ 3),\cdots,(1\ n) \rangle$, since $(1\ a)(1\ b)(1\ a)=(a\ b)$.
3. $S_{n}=\langle (1\ 2),(2\ 3),\cdots,(n-1\ n) \rangle$, since $(k\ k+1)(1\ k)(k\ k+1)=(1\ k+1)$ gives every $(1\ k)$ by induction, then use 2.

Also $S_{3}=\langle (1\ 2),(1\ 2\ 3) \rangle$.

> [!tip] Conjugating a cycle relabels it
> For $\pi\in S_{n}$: $\pi(a_{1}\ a_{2}\ \cdots\ a_{k})\pi^{-1}=(\pi(a_{1})\ \pi(a_{2})\ \cdots\ \pi(a_{k}))$. This is a quick way to do computations like the ones in 3.

# Cosets and Lagrange's Theorem

## Left and Right Cosets
For $H\leq G$ and $g\in G$, $gH=\{ gh:h\in H \}$ is a left coset and $Hg=\{ hg:h\in H \}$ is a right coset of $H$ in $G$. In additive notation we write $g+H$. For example the cosets of $3\mathbb{Z}$ in $\mathbb{Z}$ are $3\mathbb{Z}$, $1+3\mathbb{Z}$, $2+3\mathbb{Z}$.

> [!important] A coset is a set
> $2+5\mathbb{Z}$ is **one object**: the set $\{ \cdots,-3,2,7,12,\cdots \}$. It isn't a number plus a separate "mod 5" part. Only the coset $eH=H$ is a subgroup, since every other coset doesn't contain $e$.

## The Coset Test: When are Two Cosets Equal
$$
g_{1}H=g_{2}H\iff g_{1}^{-1}g_{2}\in H\iff g_{2}\in g_{1}H
$$
In additive notation, $a+H=b+H\iff b-a\in H$. For right cosets, $Hg_{1}=Hg_{2}\iff g_{1}g_{2}^{-1}\in H$. In particular $gH=H\iff g\in H$.

**A coset has many names**: any element of a coset can be used as its representative. For example $7+5\mathbb{Z}=2+5\mathbb{Z}$ and $(1\ 2\ 3)A_{n}=(1)A_{n}=A_{n}$.

> [!Danger] Equal cosets don't mean the elements match up with the same $h$
> $7+5\mathbb{Z}=2+5\mathbb{Z}$, but $7+0\neq 2+0$. Instead, $7+0=2+5$. So from $xZ=g^mZ$ you **can't** conclude $x=g^m$. Instead use $x=xe\in xZ=g^mZ$, so $x=g^mz_{1}$ for some $z_{1}\in Z$.

## Cosets are Equal or Disjoint
For any $g_{1},g_{2}\in G$, the left cosets $g_{1}H$ and $g_{2}H$ are either equal or disjoint, so the left cosets of $H$ form a **partition** of $G$ (and so do the right cosets). Also $|gH|=|H|$, since $h\mapsto gh$ is a bijection $H\to gH$.

To prove that some sets form a **partition**, show three things: the pieces are non-empty, they cover the whole set, and distinct pieces are disjoint.

> [!theorem]- Proof
> Suppose $x\in g_{1}H\cap g_{2}H$, say $x=g_{1}h_{1}=g_{2}h_{2}$. Then $g_{1}=g_{2}h_{2}h_{1}^{-1}$, so $g_{1}h=g_{2}(h_{2}h_{1}^{-1}h)\in g_{2}H$ for all $h\in H$. So $g_{1}H\subseteq g_{2}H$, and by symmetry $g_{1}H=g_{2}H$. Every $g$ lies in the coset $gH$ as $e\in H$, so the cosets cover $G$.

> [!Danger] "Equal or disjoint" only compares left with left, or right with right
> A left coset and a right coset can overlap without being equal. With $T=\{ (1),(1\ 2) \}\leq S_{3}$: $T(1\ 3)=\{ (1\ 3),(1\ 3\ 2) \}$ but $(1\ 3)T=\{ (1\ 3),(1\ 2\ 3) \}$. Similarly, for $B=\{ \sigma\in S_{4}:\sigma(4)=4 \}$, $(1\ 4)B$ and $B(1\ 4)$ both contain $(1\ 4)$ but are not equal.
>
> So the left cosets and the right cosets of $T$ are two **different** partitions of $S_{3}$: two partitions of the same set need not be the same partition. Left cosets equal right cosets exactly when the subgroup is normal.

## Index of a Subgroup
The index $[G:H]$ is the number of left cosets of $H$ in $G$. It equals the number of right cosets, via the bijection $xH\mapsto Hx^{-1}$. For example $[\mathbb{Z}:n\mathbb{Z}]=n$ and $[S_{n}:A_{n}]=2$.

## Lagrange's Theorem
Let $G$ be a finite group and $H\leq G$. Then
$$
|G|=[G:H]|H|
$$

> [!theorem]- Proof of Lagrange's Theorem
> The left cosets of $H$ partition $G$, there are $[G:H]$ of them, and each has $|H|$ elements. So $|G|=[G:H]|H|$.

> [!Danger] The converse is false
> A divisor of $|G|$ need not be the order of a subgroup: $|A_{4}|=12$ but $A_{4}$ has no subgroup of order 6.

## Corollaries of Lagrange's Theorem
Let $G$ be finite.
1. The order of a subgroup divides $|G|$, and the number of cosets is $[G:H]=\frac{|G|}{|H|}$.
2. The order of every $g\in G$ divides $|G|$ (as $\langle g \rangle\leq G$). So if $|G|=n$ then $g^n=e$ for every $g$ (additively, $ng=0$).
3. If $|G|=p$ is prime then $G$ is cyclic, and **any** $g\neq e$ generates it. (Cyclic does not imply prime order.)
4. If $|G|=pq$ for primes $p,q$, every proper subgroup has order 1, $p$ or $q$, so it is cyclic.
5. If $H,K\leq G$ have coprime orders then $H\cap K=\{ e \}$.
6. Euler's Theorem: if $\gcd(a,n)=1$ then $a^{\Phi(n)}\equiv 1\pmod{n}$ (apply 2 in $(\mathbb{Z}/n\mathbb{Z})^{\times}$). Fermat: $a^{p-1}\equiv 1\pmod{p}$ if $p\nmid a$.
7. **In a quotient**: if $|G/H|=n$ then $(gH)^n=H$, i.e. $g^n\in H$ for every $g\in G$. This is the key step in showing $\mathbb{Q}$ has no proper subgroups of finite index.

# Cayley's Theorem

## Cayley's Theorem
Every finite group of order $n$ is isomorphic to a subgroup of $S_{n}$. More generally, every group $G$ is isomorphic to a subgroup of $S_{G}$, the group of all bijections $G\to G$.

> [!Danger] A subgroup of $S_{n}$, not $S_{n}$ itself
> $|S_{n}|=n!$, which is much bigger than $n$. $G$ is isomorphic to the subgroup $\text{Im}(\phi)\leq S_{G}\simeq S_{n}$, which has $n$ elements.

## Left Regular Representation
For $g\in G$, left multiplication $L_{g}:G\to G$, $L_{g}(x)=gx$, is a permutation of $G$ with inverse $L_{g^{-1}}$. The map $\phi:G\to S_{G}$, $\phi(g)=L_{g}$, is an injective homomorphism, called the left regular representation.

> [!theorem]- Proof of Cayley's Theorem
> 1. $L_{g}$ is a bijection: $L_{g^{-1}}(L_{g}(x))=g^{-1}gx=x$ and $L_{g}(L_{g^{-1}}(x))=x$.
> 2. $\phi$ is a homomorphism: $L_{gh}(x)=ghx=L_{g}(L_{h}(x))$, so $\phi(gh)=\phi(g)\circ \phi(h)$.
> 3. $\phi$ is injective: if $L_{g}=\text{id}$ then $g=L_{g}(e)=e$, so $\text{Ker}(\phi)=\{ e \}$.
>
> So $G\simeq \phi(G)=\text{Im}(\phi)\leq S_{G}$, and labelling the elements of $G$ as $1,\cdots,n$ gives $S_{G}\simeq S_{n}$.

For example, label $e,r,r^2,r^3,s,sr,sr^2,sr^3\in D_{8}$ as $1,\cdots,8$. Then $L_{r}=(1\ 2\ 3\ 4)(5\ 8\ 7\ 6)$ and $L_{s}=(1\ 5)(2\ 6)(3\ 7)(4\ 8)$. In general, if $|x|=k$ then $L_{x}$ is a product of $\frac{|G|}{k}$ disjoint $k$-cycles.

# Conjugation and Normal Subgroups

## Conjugation
The conjugate of $x$ by $k$ is $kxk^{-1}$. We say $x\sim y$ ($x$ and $y$ are conjugate) if $kxk^{-1}=y$ for some $k\in G$. Then:
1. $\sim$ is an equivalence relation, and its classes are the **conjugacy classes**.
2. Conjugate elements have the same order, since $(kxk^{-1})^m=kx^mk^{-1}$.
3. $|ab|=|ba|$ for all $a,b$, since $ba=a^{-1}(ab)a$.

In an abelian group every conjugacy class has one element.

## Conjugate Subgroups
If $H\leq G$ then $gHg^{-1}=\{ ghg^{-1}:h\in H \}\leq G$ and $gHg^{-1}\simeq H$ (via $\varphi_{g}$).

## Normal Subgroup
$N\leq G$ is a normal subgroup, written $N\lhd G$, if
$$
gNg^{-1}=N\qquad \forall g\in G
$$
For $N\leq G$, the following are equivalent:
1. $N\lhd G$
2. $gNg^{-1}\subseteq N$ $\forall g\in G$ (apply this to $g^{-1}$ for the other inclusion)
3. $gN=Ng$ $\forall g\in G$: **left cosets equal right cosets**
4. $N_{G}(N)=G$
5. $N$ is the kernel of some homomorphism out of $G$

> [!important] Normal for free
> - every subgroup of an **abelian** group (e.g. any $H\leq \mathbb{Q}$)
> - every subgroup of **index 2** (e.g. $A_{n}\lhd S_{n}$)
> - every **kernel** of a homomorphism
> - the center $Z(G)$, and a subgroup that is the only one of its order
>
> Otherwise, show $gng^{-1}\in N$ for all $g\in G$ and $n\in N$.

> [!Danger] Don't reverse the implications
> Abelian $\implies$ every subgroup is normal (left cosets = right cosets), but not conversely: $A_{n}\lhd S_{n}$ even though $S_{n}$ is non-abelian. A non-abelian group can still have normal subgroups, e.g. $V_{4}\lhd S_{4}$.

## Examples of Normal Subgroups
- $\{ e \}\lhd G$ and $G\lhd G$.
- Every subgroup of an abelian group is normal.
- $SL_{n}(\mathbb{R})\lhd GL_{n}(\mathbb{R})$, as $\det(BAB^{-1})=\det(A)$.
- $\langle r \rangle\lhd D_{2n}$ and $A_{n}\lhd S_{n}$ (index 2).
- $V_{4}=\{ (1),(1\ 2)(3\ 4),(1\ 3)(2\ 4),(1\ 4)(2\ 3) \}\lhd A_{4}$, and in fact $V_{4}\lhd S_{4}$.

## $\text{Ker}(f)\lhd G$

> [!theorem]- Proof
> For $x\in \text{Ker}(f)$ and $g\in G$: $f(gxg^{-1})=f(g)f(x)f(g)^{-1}=f(g)e_{H}f(g)^{-1}=e_{H}$. So $g\text{Ker}(f)g^{-1}\subseteq \text{Ker}(f)$ for **all** $g$. Since it holds for all $g$, we can substitute $g^{-1}$: $g^{-1}\text{Ker}(f)g\subseteq \text{Ker}(f)$, which gives $\text{Ker}(f)\subseteq g\text{Ker}(f)g^{-1}$.

## $f(N)\lhd f(G)$
If $f:G\to H$ is a homomorphism and $N\lhd G$, then $f(N)\lhd f(G)$: for $h=f(g)$, $hf(N)h^{-1}=f(gNg^{-1})=f(N)$.

> [!Danger] $f(N)$ and $\text{Im}(f)$ need not be normal in $H$
> $f:\mathbb{Z}/2\mathbb{Z}\to S_{3}$, $1\mapsto(1\ 3)$ has image $\{ (1),(1\ 3) \}$, but $(1\ 2)(1\ 3)(1\ 2)^{-1}=(2\ 3)$ is not in it.

## $Z(G)\lhd G$
For $z\in Z(G)$, $gzg^{-1}=zgg^{-1}=z$. So $gZ(G)g^{-1}=Z(G)$.

## Subgroups of Index 2 are Normal

> [!theorem]- Proof
> If $g\in H$ then $gH=H=Hg$. This case is trivial, but "for all $g$" includes it, so it must be checked. If $g\notin H$, then $\{ H,gH \}$ and $\{ H,Hg \}$ are both partitions of $G$ into two sets, so $gH=G-H=Hg$: both are the complement of $H$. Hence $gHg^{-1}=H$ for every $g$.

## The Only Subgroup of a Given Order is Normal
If $H$ is the only subgroup of $G$ of order $n$, then $H\lhd G$: $gHg^{-1}$ is a subgroup of order $n$ (as $\varphi_{g}$ is injective), so $gHg^{-1}=H$.

> [!Danger] Normality is not transitive
> In $D_{8}$: $\{ e,s \}\lhd \{ e,s,r^2,sr^2 \}\lhd D_{8}$ (each has index 2 in the next), but $r s r^{-1}=sr^2\notin \{ e,s \}$, so $\{ e,s \}$ is not normal in $D_{8}$.

## Simple Group
$G$ is simple if its only normal subgroups are $\{ e \}$ and $G$. For example $\mathbb{Z}/p\mathbb{Z}$ for $p$ prime, and $A_{n}$ for $n\geq 5$. $A_{5}$ (order 60) is the smallest non-abelian simple group. $A_{4}$ is not simple since $V_{4}\lhd A_{4}$.

## Normalizer
For $S\subseteq G$ the normalizer of $S$ in $G$ is
$$
N_{G}(S)=\{ g\in G:gSg^{-1}=S \}
$$
$N_{G}(S)\leq G$. For $H\leq G$:
1. $H\lhd N_{G}(H)$, and $N_{G}(H)$ is the largest subgroup of $G$ in which $H$ is normal.
2. $H\lhd G\iff N_{G}(H)=G$.
3. $N_{G}(gHg^{-1})=gN_{G}(H)g^{-1}$.

For example, in $D_{8}$, $N_{D_{8}}(\{ e,s \})=\{ e,r^2,s,sr^2 \}$, since $r^ksr^{-k}=sr^{-2k}$ equals $s$ iff $k=0,2$.

> [!theorem]- Proof that $N_{G}(S)\leq G$
> $eSe^{-1}=S$, so $e\in N_{G}(S)$. If $g,h\in N_{G}(S)$ then $(gh)S(gh)^{-1}=g(hSh^{-1})g^{-1}=gSg^{-1}=S$. If $gSg^{-1}=S$ then multiplying by $g^{-1}$ on the left and $g$ on the right gives $S=g^{-1}Sg$, so $g^{-1}\in N_{G}(S)$.

> [!theorem]- Proof that $N_{G}(gHg^{-1})=gN_{G}(H)g^{-1}$
> $$
> \begin{align}
> x\in gN_{G}(H)g^{-1} & \iff g^{-1}xg\in N_{G}(H) \\
> & \iff (g^{-1}xg)H(g^{-1}xg)^{-1}=H \\
> & \iff xgHg^{-1}x^{-1}=gHg^{-1} \\
> & \iff x\in N_{G}(gHg^{-1})
> \end{align}
> $$

# Quotient Groups

## Quotient Group
For $H\leq G$, $G/H=\{ gH:g\in G \}$ is the set of left cosets. If $H\lhd G$ then $G/H$ is a group, the quotient group, under
$$
(gH)(kH)=gkH
$$
with identity $eH=H$ and $(gH)^{-1}=g^{-1}H$. Also $|G/H|=[G:H]=\frac{|G|}{|H|}$. In additive notation, $(a+H)+(b+H)=(a+b)+H$.

> [!important] A coset is both a set and a single element
> $G/N$ is the **set of pieces**, and the **union** of the pieces is $G$. These are different things: $\mathbb{Z}/5\mathbb{Z}$ has 5 elements, but the union of those 5 cosets is all of $\mathbb{Z}$. Each coset is a subset of $G$ and also one element of $G/N$, like a team is a set of players and also one element of the league.

> [!Danger] $(aN)(bN)=abN$ only works when $N$ is normal
> Otherwise the answer depends on which names you pick. In $S_{3}$ with $H=\{ (1),(1\ 2) \}$: $(1\ 3)H=(1\ 2\ 3)H$, but $(1\ 3)(1\ 3)=(1)$ gives $H$, while $(1\ 2\ 3)(1\ 3)=(2\ 3)$ gives $(2\ 3)H\neq H$.

> [!theorem]- Proof that $G/H$ is a group when $H\lhd G$
> **Well defined**: if $g_{1}H=g_{2}H$ and $k_{1}H=k_{2}H$ then $g_{1}^{-1}g_{2},k_{1}^{-1}k_{2}\in H$, and
> $$
> (g_{1}k_{1})^{-1}(g_{2}k_{2})=\left[k_{1}^{-1}(g_{1}^{-1}g_{2})k_{1}\right]\left[k_{1}^{-1}k_{2}\right]\in H
> $$
> since $H$ is normal. So $g_{1}k_{1}H=g_{2}k_{2}H$.
>
> **Associative** because $G$ is. **Identity**: $eH\,gH=gH=gH\,eH$. **Inverse**: $gH\,g^{-1}H=eH=g^{-1}H\,gH$.

## Well Defined Maps on Cosets
A map defined on cosets by a formula in a chosen representative is well defined if equal cosets give equal outputs: $g_{1}N=g_{2}N\implies \phi(g_{1}N)=\phi(g_{2}N)$. To check it, rewrite $g_{1}N=g_{2}N$ as $g_{1}^{-1}g_{2}\in N$.

For example, $\psi:\mathbb{Z}/5\mathbb{Z}\to \mathbb{Z}$, $t+5\mathbb{Z}\mapsto t$ is **not** well defined since $1+5\mathbb{Z}=6+5\mathbb{Z}$ but $1\neq 6$.

## Order of an Element of $G/N$
$(gN)^k=g^kN$, so the order of $gN$ is the smallest $k\in \mathbb{N}$ with $g^k\in N$, and it divides $|g|$. It can be smaller than $|g|$: in $D_{8}/\{ e,r^2 \}$, $|r|=4$ but $r\{ e,r^2 \}$ has order 2.

## Canonical Projection
For $N\lhd G$, the projection (quotient map) $\pi:G\to G/N$, $\pi(g)=gN$, is a surjective homomorphism with $\text{Ker}(\pi)=N$.

> [!theorem]- Proof
> Surjective since $gN=\pi(g)$. Homomorphism: $\pi(g_{1})\pi(g_{2})=g_{1}Ng_{2}N=g_{1}g_{2}N=\pi(g_{1}g_{2})$. Kernel: $\pi(g)=N\iff gN=N\iff g\in N$.

## Normal Subgroups are Exactly the Kernels
Every kernel is normal, and every $N\lhd G$ is the kernel of the projection $G\to G/N$.

## Examples of Quotient Groups
- $\mathbb{Z}/n\mathbb{Z}$ is the quotient of $\mathbb{Z}$ by $n\mathbb{Z}$: the projection is just taking numbers mod $n$.
- $S_{n}/A_{n}=\{ A_{n},(1\ 2)A_{n} \}$ has order 2: even permutations go to $A_{n}$ and odd ones to $(1\ 2)A_{n}$.
- $\mathbb{R}/\mathbb{Z}$: $r$ and $r+k$ are in the same coset for $k\in \mathbb{Z}$.
- $D_{8}/Z(D_{8})$ has order 4 and every element squares to the identity, so $D_{8}/Z(D_{8})\simeq V_{4}$.

## $G/Z(G)$ is Cyclic $\iff G$ is Abelian
In particular $G/Z(G)$ can never have prime order, so if $|G|=pq$ then either $G$ is abelian or $Z(G)=\{ e \}$.

Note that $Z(G)\lhd G$ makes $G/Z(G)$ a group, but it doesn't tell you **which** group. To identify it you need a homomorphism with kernel $Z(G)$ (e.g. $G/Z(G)\simeq \text{Inn}(G)$).

> [!theorem]- Proof
> ($\Rightarrow$) Let $G/Z(G)=\langle gZ(G) \rangle$. For $x,y\in G$, $xZ(G)=g^mZ(G)$ and $yZ(G)=g^nZ(G)$. Since $x=xe\in xZ(G)=g^mZ(G)$, we get $x=g^mz_{1}$ for some $z_{1}\in Z(G)$, and similarly $y=g^nz_{2}$. Since the $z_{i}$ are central:
> $$
> xy=g^mz_{1}g^nz_{2}=g^{m+n}z_{1}z_{2}=g^{n+m}z_{2}z_{1}=g^nz_{2}g^mz_{1}=yx
> $$
> ($\Leftarrow$) If $G$ is abelian then $Z(G)=G$ and $G/Z(G)$ is trivial, which is cyclic.

## $\mathbb{Q}$ has no Proper Subgroups of Finite Index

> [!theorem]- Proof
> Let $H\leq \mathbb{Q}$ with $[\mathbb{Q}:H]=n$. $H$ is normal as $\mathbb{Q}$ is abelian, and $\mathbb{Q}/H$ has order $n$, so by Lagrange $n(q+H)=H$, i.e. $nq\in H$ for every $q\in \mathbb{Q}$. But any $t\in \mathbb{Q}$ is $n\cdot \frac{t}{n}$, so $t\in H$ and $H=\mathbb{Q}$.

# The First Isomorphism Theorem

## Universal Property of the Quotient
Let $N\lhd G$, let $\pi:G\to G/N$ be the projection, and let $f:G\to H$ be a homomorphism with $N\subseteq \text{Ker}(f)$. Then $\phi(gN)=f(g)$ is a well defined homomorphism $\phi:G/N\to H$ with $f=\phi \circ \pi$.

> [!theorem]- Proof
> 1. Well defined: $g_{1}N=g_{2}N\implies g_{1}^{-1}g_{2}\in N\subseteq \text{Ker}(f)\implies f(g_{1})^{-1}f(g_{2})=e_{H}\implies f(g_{1})=f(g_{2})$.
> 2. Homomorphism: $\phi(g_{1}N)\phi(g_{2}N)=f(g_{1})f(g_{2})=f(g_{1}g_{2})=\phi(g_{1}g_{2}N)$.
> 3. $(\phi \circ \pi)(g)=\phi(gN)=f(g)$.

## First Isomorphism Theorem
Let $f:G\to H$ be a homomorphism. Then
$$
G/\text{Ker}(f)\simeq \text{Im}(f)
$$
via the isomorphism $\bar{f}(g\text{Ker}(f))=f(g)$. In particular, if $f$ is surjective then $G/\text{Ker}(f)\simeq H$, and if $G$ is finite then $|G|=|\text{Ker}(f)||\text{Im}(f)|$.

> [!important] You need both the kernel and the image
> A quotient collapses everything the map doesn't see. In $GL_{2}(\mathbb{R})/SL_{2}(\mathbb{R})\simeq \mathbb{R}^{\times}$, each coset is "all matrices with determinant $d$", and it is labelled by $d$.

> [!theorem]- Proof of the First Isomorphism Theorem
> View $f$ as a surjective homomorphism $G\to \text{Im}(f)$ and apply the universal property with $N=\text{Ker}(f)$. So $\bar{f}(g\text{Ker}(f))=f(g)$ is a well defined homomorphism.
> - Surjective: for $h\in \text{Im}(f)$, $h=f(g)=\bar{f}(g\text{Ker}(f))$ for some $g$.
> - Injective: if $f(g_{1})=f(g_{2})$ then $f(g_{1}^{-1}g_{2})=e_{H}$, so $g_{1}^{-1}g_{2}\in \text{Ker}(f)$ and $g_{1}\text{Ker}(f)=g_{2}\text{Ker}(f)$.

> [!tip] Using the First Isomorphism Theorem to show $G/N\simeq K$
> Find a homomorphism $f:G\to K$ that is surjective with $\text{Ker}(f)=N$. Then $G/N=G/\text{Ker}(f)\simeq \text{Im}(f)=K$. This also proves $N\lhd G$ for free.

## Applications of the First Isomorphism Theorem
- $GL_{n}(\mathbb{R})/SL_{n}(\mathbb{R})\simeq \mathbb{R}^{\times}$, using $\det$ (surjective since $\det\begin{pmatrix}a&0\\0&1\end{pmatrix}=a$).
- $S_{n}/A_{n}\simeq \{ \pm 1 \}\simeq \mathbb{Z}/2\mathbb{Z}$, using $\text{sgn}$.
- $\mathbb{R}/\mathbb{Z}\simeq S^1=\{ z\in \mathbb{C}:|z|=1 \}$, using $r\mapsto e^{2\pi ir}$.
- $(A\times B)/(A\times\{ e \})\simeq B$, using $(a,b)\mapsto b$.
- $G/Z(G)\simeq \text{Inn}(G)$, using $g\mapsto \varphi_{g}$.

## $G/Z(G)\simeq \text{Inn}(G)$

> [!theorem]- Proof
> Let $f:G\to \text{Inn}(G)$, $f(g)=\varphi_{g}$. It is a homomorphism since $(\varphi_{g}\circ \varphi_{h})(x)=g(hxh^{-1})g^{-1}=(gh)x(gh)^{-1}=\varphi_{gh}(x)$, and it is surjective by the definition of $\text{Inn}(G)$. Its kernel:
> $$
> g\in \text{Ker}(f)\iff gxg^{-1}=x\ \forall x\iff gx=xg\ \forall x\iff g\in Z(G)
> $$
> So by the First Isomorphism Theorem, $G/Z(G)\simeq \text{Inn}(G)$.

## Correspondence Theorem
Let $\phi:G\to H$ be a surjective homomorphism with $N=\text{Ker}(\phi)$. Then $S\mapsto \phi(S)$ is a bijection
$$
\{ S\leq G:N\subseteq S \}\longleftrightarrow \{ T\leq H \}
$$
with inverse $T\mapsto \phi^{-1}(T)$, and it preserves normality: $S\lhd G\iff \phi(S)\lhd H$. Applied to the projection $G\to G/N$: the subgroups of $G/N$ are exactly the $S/N$ with $N\subseteq S\leq G$.

> [!theorem]- Proof sketch
> - $\phi^{-1}(T)$ is a subgroup containing $N=\phi^{-1}(\{ e \})$, and $\phi(\phi^{-1}(T))=T$ since $\phi$ is onto.
> - If $N\subseteq S$ then $\phi^{-1}(\phi(S))=S$: if $\phi(x)=\phi(s)$ with $s\in S$ then $s^{-1}x\in N\subseteq S$, so $x\in S$. So the two maps are inverse to each other.
> - Normality: $\phi(gSg^{-1})=\phi(g)\phi(S)\phi(g)^{-1}$ and every element of $H$ is some $\phi(g)$. So $S\lhd G\implies \phi(S)\lhd H$, and conversely $\phi(gSg^{-1})=\phi(S)$ with $gSg^{-1}\supseteq N$ gives $gSg^{-1}=S$ by injectivity of $S\mapsto \phi(S)$.

# Traps and Proof Writing Habits

## Which Way Does the Implication Go
- Prime order $\implies$ cyclic, but cyclic $\not\implies$ prime order ($\mathbb{Z}/4\mathbb{Z}$, $\mathbb{Z}/6\mathbb{Z}$).
- Cyclic $\implies$ abelian, but abelian $\not\implies$ cyclic ($V_{4}$, $\mathbb{Q}$).
- Abelian $\implies$ every subgroup is normal, but not conversely ($A_{n}\lhd S_{n}$). Non-abelian groups can still have normal subgroups ($V_{4}\lhd S_{4}$).
- $Z(G)\lhd G$ makes $G/Z(G)$ a group, but doesn't say **which** group. That needs a homomorphism and its kernel.
- Two partitions of the same set aren't necessarily the same partition (left vs right cosets).

## "For All $g$" Includes Every $g$
- Check the trivial cases too, e.g. $g\in H$ in the index 2 proof.
- If something holds for all $g$, you can substitute $g^{-1}$ (as in the proof that $\text{Ker}(f)\lhd G$).
- Keep a **chosen** element (e.g. the representative of the other coset) separate from an **arbitrary** one ($x\in G$) by using different letters.

## Proof Writing Habits
- Give the actual reason for each step: "$gH=Hg$ because both equal $G-H$", not "because the $g$ must be the same".
- Check the problem's definitions before arguing. If $T_{n}$ is defined as $\{ (1\ k) \}$, it is not every transposition.
- Solutions can contain typos ($g$ vs $x$), so check them the way you would check your own work.
- "Operating across $\in$" only works when you apply the same operation to the element and to every element of the set: $x\in S\iff axb\in aSb$.
- For a partition, show three things: the pieces are non-empty, they cover the set, and distinct pieces are disjoint.
- In a finite group of order $n$, $g^n=e$ for every $g$. The identity has order 1, not 2.
