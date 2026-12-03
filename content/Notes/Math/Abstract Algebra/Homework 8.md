#math #AbstractAlgebra


> [!question]- 1a.) Let $G$ be a finite group and let $H \leq G$. Prove that any two left cosets of $H$ in $G$ are either equal or disjoint.
> Let $g_{1}, g_{2} \in G$ and suppose that $g_{1}H$ and $g_{2}H$ are not disjoint. I will show that they are equal. Take some $x \in g_{1}H \cap g_{2}H$, then $x = g_{1}h_{1}=g_{2}h_{2}$ for some $h_{1}, h_{2} \in H$. Multiplying on the right by $h_{1}^{-1}$ yields $g_{1}=g_{2}h_{2}h_{1}^{-1}$.
> 
> ($\subseteq$) Let $g_{1}h \in g_{1}H$, then:
>$$
> g_{1}h=g_{2}(h_{2}h_{1}^{-1}h)
>$$
> $H$ is closed under its operation and inverses so $h_{2}h_{1}^{-1}h \in H$. Thus $g_{1}h \in g_{2}H$ and $g_{1}H \subseteq g_{2}H$.
> 
> ($\supseteq$) Similarly $g_{2}=g_{1}h_{1}h_{2}^{-1}$, so for any $g_{2}h \in g_{2}H$ we have $g_{2}h=g_{1}(h_{1}h_{2}^{-1}h) \in g_{1}H$ and $g_{2}H \subseteq g_{1}H$.
> 
> Hence $g_{1}H=g_{2}H$, so any two left cosets are either equal or disjoint.


> [!question]- 1b.) Use part (a) to prove that the set of left cosets of $H$ in $G$ forms a partition for $G$.
> We must show that the left cosets are non-empty, that their union is $G$, and that distinct left cosets are disjoint.
> 
> $H$ is a group so $e \in H$, thus for any $g \in G$ we have $g = ge \in gH$. This means that every left coset is non-empty, and that every element of $G$ is in some left coset. Also, $G$ is closed so $gH \subseteq G$ for all $g \in G$. Therefore:
>$$
> \bigcup_{g \in G} gH = G
>$$
> Finally, by part (a) two left cosets which are not equal must be disjoint. Hence the set of left cosets of $H$ is a partition of $G$.


> [!question]- 2.) Prove that if a group has prime order, then it must be cyclic.
> Let $|G|=p$ where $p$ is prime. $p \geq 2$ so there is some $g \in G$ with $g \ne e$. Now, $\langle g \rangle \leq G$ so $|\langle g \rangle|$ must divide $p$, and because $p$ is prime either $|\langle g \rangle|=1$ or $|\langle g \rangle|=p$. However, $e$ and $g$ are two distinct elements of $\langle g \rangle$, so $|\langle g \rangle| \geq 2$ and we must have that $|\langle g \rangle|=p$. Then $\langle g \rangle \subseteq G$ and they both have $p$ elements, so $\langle g \rangle = G$. Thus $G$ is cyclic.


> [!question]- 3.) Given a group $G$ and an index 2 subgroup $H$ of $G$, show that $H$ is a normal subgroup of $G$.
> Recall that $H$ is normal if $gH=Hg$ for all $g \in G$. $[G:H]=2$ so there are exactly two left cosets and exactly two right cosets of $H$ in $G$. The left cosets partition $G$ by question 1 (the proof did not use that $G$ is finite), and by the same argument so do the right cosets. Let $g \in G$, there are two cases:
> 
> If $g \in H$, then $gH = H = Hg$ because $H$ is closed and contains $g^{-1}$.
> 
> If $g \notin H$, then $g = ge \in gH$ so $gH \ne H$. This means that the two left cosets are $H$ and $gH$, and they partition $G$ so $gH = G - H$. Likewise, $g = eg \in Hg$ so $Hg \ne H$, the two right cosets are $H$ and $Hg$, and $Hg = G - H$. Thus $gH=G-H=Hg$.
> 
> In both cases $gH=Hg$, so $H$ is a normal subgroup of $G$.


> [!question]- 4a.) Let $G$ be a group. Given $x, y \in G$, we say that they are conjugate if there exists $k \in G$ such that $kxk^{-1}=y$, and we write $x \sim y$. Prove that this is an equivalence relation.
> Let $x, y, z \in G$.
> 
> Reflexive: $e \in G$ and $exe^{-1}=x$, so $x \sim x$.
> 
> Symmetric: Suppose $x \sim y$, then $kxk^{-1}=y$ for some $k \in G$. Multiplying on the left by $k^{-1}$ and on the right by $k$ yields:
>$$
> x = k^{-1}yk = k^{-1}y(k^{-1})^{-1}
>$$
> $k^{-1} \in G$ so $y \sim x$.
> 
> Transitive: Suppose $x \sim y$ and $y \sim z$, then $kxk^{-1}=y$ and $jyj^{-1}=z$ for some $k, j \in G$. Then:
>$$
> \begin{align}
> z & = jyj^{-1} \\
>  & = j(kxk^{-1})j^{-1} \\
>  & = (jk)x(jk)^{-1}
> \end{align}
>$$
> $jk \in G$ so $x \sim z$. Hence $\sim$ is an equivalence relation.


> [!question]- 4b.) Prove that if $x, y \in G$ are conjugate, then $|x|=|y|$.
> Let $x \sim y$ so that $y = kxk^{-1}$ for some $k \in G$. Then for any $n \geq 1$, every inner $k^{-1}k$ cancels:
>$$
> \begin{align}
> y^n & = (kxk^{-1})(kxk^{-1})\cdots(kxk^{-1}) \\
>  & = kx(k^{-1}k)x(k^{-1}k) \cdots xk^{-1} \\
>  & = kx^nk^{-1}
> \end{align}
>$$
> Now if $x^n = e$ then $y^n = kek^{-1}=e$. Conversely, if $y^n=e$ then $kx^nk^{-1}=e$ so $x^n=k^{-1}ek=e$. So $x^n = e \iff y^n = e$ for all $n \geq 1$. Hence the least such $n$ is the same for $x$ and $y$, and if no such $n$ exists then both have infinite order. Thus $|x|=|y|$.
