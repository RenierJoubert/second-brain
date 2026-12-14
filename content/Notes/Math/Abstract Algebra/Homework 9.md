#math #AbstractAlgebra


> [!question]- 1.) Let $G$ be a group such that $|G|$ is the product of two primes. Show that every proper subgroup of $G$ is cyclic.
> $|G|=pq$ where $p,q$ are prime. If $H\leq G$ then $|G|=[G:H]|H|$ so the order of $H$ must divide $|G|$. $H$ is proper so $|H| \ne pq$, this means $|H|=1$, $|H|=p$ or $|H|=q$. If $|H|=1$ then $H=\{ e \}=\langle e \rangle$ is cyclic. Otherwise $H$ has prime order, and any group of prime order is cyclic. Hence $H$ is cyclic.


> [!question]- 2.) Prove or disprove: For all groups $A,B,G$ such that $A \lhd B \lhd G$, we have $A \lhd G$.
> Disproof: Let $G=D_{8}$, $B=\{ e, r^2, s, r^2s \}$, $A = \{ e, s \}$. We have that $[G:B]=2$ and $[B:A]=2$ so $A \lhd B \lhd G$. I want to show that $gAg^{-1} \ne A$, I will do so by taking $r\in G$ and $s \in A$. This yields $r s r^{-1} = r^2s \not\in A$.


> [!question]- 3.) Prove or disprove: For all integers $n \geq 1$, we have $SL_{n}(\mathbb{R}) \lhd GL_{n}(\mathbb{R})$.
> I want to show that for every matrix $A \in SL_{n}(\mathbb{R})$, and every matrix $D \in GL_{n}(\mathbb{R})$, we have that $DAD^{-1} \in SL_{n}(\mathbb{R})$. Using the two identities $\det(AB)=\det(A)\det(B)$ and $\det(A^{-1})= \frac{1}{\det(A)}$ we get that:
>$$
> \det(DAD^{-1})=\det(D)\det(A)\det(D^{-1})=\det(D)\cdot \frac{1}{\det(D)}=1
>$$
> So $DAD^{-1}\in SL_{n}(\mathbb{R})$ and $DSL_{n}(\mathbb{R})D^{-1}=SL_{n}(\mathbb{R})$ so $SL_{n}(\mathbb{R}) \lhd GL_{n}(\mathbb{R})$.


> [!question]- 4.) Let $G$ be finite and let $H$ a subgroup of $G$ of order $n$. Prove that if $H$ is the only order $n$ subgroup of $G$, then $H \lhd G$.
> If we fix $g \in G$ then the function $f: G \to G$ defined $f(h)=ghg^{-1}$ is always an automorphism. The image of a subgroup under an automorphism is another subgroup so $f(H)\leq G$. An automorphism is injective so $|f(H)|=|H|=n$ but $H$ is the only subgroup of order $n$, so by uniqueness, $f(H)=H$ and $gHg^{-1}=H$ hence $H \lhd G$.


> [!question]- 5a.) Let $\det : GL_{2}(\mathbb{R}) \to \mathbb{R}^\times$ be the determinant map (recall $\mathbb{R}^\times = \mathbb{R} - \{0\}$). Explain why $\det$ is a group homomorphism.
> Let $A,B \in GL_{2}(\mathbb{R})$, we have $\det(AB)=\det(A)\det(B)$ so $\det$ is a homomorphism.


> [!question]- 5b.) Describe $\ker(\det)$ in matrix terms and verify that $\det$ is surjective.
> $\ker(\det)$ is the set of matrices sent to the identity $1$ of $\mathbb{R}^{\times}$, namely:
>$$
> \ker(\det) = \{ A \in GL_{2}(\mathbb{R}) : \det(A)=1 \} = SL_{2}(\mathbb{R})
>$$
> We can see that $\det$ is surjective, because for any $r \in \mathbb{R}^{\times}$, there exists a matrix:
>$$
> A = \begin{pmatrix}
> r & 0 \\
> 0 & 1
> \end{pmatrix}
>$$
> so $A \in GL_{2}(\mathbb{R})$ and $\det(A)=r$.


> [!question]- 5c.) State the conclusion of the First Isomorphism Theorem for this map.
> By the first isomorphism theorem, because $\det$ is a homomorphism, we have that $\ker(\det) \lhd GL_{2}(\mathbb{R})$, and $GL_{2}(\mathbb{R}) / \ker(\det) \cong \det(GL_{2}(\mathbb{R}))$. By part (b) this is:
>$$
> GL_{2}(\mathbb{R}) / SL_{2}(\mathbb{R}) \cong \mathbb{R}^{\times}
>$$


> [!question]- 6a.) Let $N \lhd G$, and let $f: G \to G/N$ be the canonical projection map. Given a subgroup $H$ of $G/N$, prove that the preimage $P = f^{-1}(H)$ is a subgroup of $G$.
> $f(e)=eN=N$, $N$ is the identity of $G / N$ and $H \leq G/N$ so $N \in H$, thus $e \in P$ and $P \ne \emptyset$. Let $p_{1}, p_{2} \in P$, so $f(p_{1}),f(p_{2})\in H$. $H$ is closed and $f(p_{1})f(p_{2})=f(p_{1}p_{2})$, so $f(p_{1}p_{2}) \in H$ and $p_{1}p_{2} \in P$, hence $P$ is closed.
> 
> Let $p \in P$, so $f(p) \in H$. $f(p)^{-1}\in H$ and $f(p)^{-1}=f(p^{-1})$ so $p^{-1}\in P$ and $P$ is closed under inverses so $P \leq G$.


> [!question]- 6b.) Prove that $P$ contains $N$.
> $N$ is the identity of $G / N$ and $H \leq G/N$, so $N \in H$. For any $n \in N$ we have $f(n)=nN=N \in H$, so $n \in P$. Hence $N \subseteq P$.
