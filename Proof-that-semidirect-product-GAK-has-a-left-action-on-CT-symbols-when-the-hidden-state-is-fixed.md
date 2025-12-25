For a [[group autokey (GAK)|Group Autokey (GAK)]] cipher with state group $G$ and irreducible hidden subgroup $H$ with left multiplication action, when $G$ is factorizable as a semidirect product $H ⋉ V$, where $V$ is a normal subgroup (the "visible" subgroup), if you fix a particular hidden state value by looking at a left coset of $V$, then left multiplication by an element of G induces a permutation action on the set of ciphertext symbols $C$.

In previous proofs we established a correspondence between $C$ and $G \backslash H$ (the set of right cosets of $H$), but here we'll just be using $C$ because the restrictions don't include every element of any particular coset of $H$.

The coset mapping function $c: G \rightarrow C$ as usual labels the right cosets $G \backslash H$ such that $c(a) = c(b)$ if and only if $H a = H b$.

Call $R$ a set of representatives of cosets of $H$. Define the function $r_R: C \rightarrow G$, where $r_R(t)$ = { the unique value of $r \in R$ such that $c(r) = t$ }, so that $r_R$ is essentially the inverse of $c$, but picks the coset representative in $R$. ($R$ for representative, not to be confused with the $r$ for reduction from an earlier proof... I only have so many letters.)

Then define a function

$σ_R: G \rightarrow (C \rightarrow C)$

$σ_R(g)(t) = c(g r_R(t))$

This function takes a CT label, finds the coset representative corresponding to it, left multiplies it by $g$, then returns the CT label based on the resulting right coset of $H$. This map from $C \rightarrow C$ is not always invertible, but I will show one specific case where it is.

Note that this left multiplication action is the normal cipher state update for a PT letter (or more than one), it's distinct from the right multiplication action that makes the permutation related to the chaining graph. That happens for every group, while this only happens for some of them.
What I will prove is that if $G = H ⋉ V$, where $V$ is a normal subgroup, and $R$ is chosen as a left coset of $V$, $hV$, which can be thought of as all the group elements where the hidden state has one particular value, then $σ_R(g)$ becomes a permutation in $\text{Sym}(C)$.

If $G = H ⋉ V$, there is a homomorphism $φ: H \rightarrow \text{Aut}(V)$, given by conjugation: $φ_h(v) = h^{-1} v h$

Every element of $G$ is of the form $(h, v) = h v$ (isomorphism from $H ⋉ V$ to $G$) and multiplication in $G$ can be defined by

$(h_1, v_1) (h_2, v_2) = h_1 v_1 h_2 v_2 = h_1 h_2 (h_2^{-1} v_1 h_2) v_2 = (h_1 h_2, φ_{h_2}(v_1) v_2)$

(Note this is slightly different from the usual convention where the semidirect product has the normal subgroup on the left, but it's important here... Every $V ⋊ H$ factorization can be easily converted to an $H ⋉ V$ factorization by having the conjugation happen by the inverse of the element used in the other way)

$h V$ forms a set of representatives of right cosets of $H$. This is pretty obvious from the visual diagram below showing how the cosets partition the group, but one way to prove it is that the intersection of a right coset of $H$, $H v$, and a left coset of $V$, $h V$, contains only one element, $h v$. So distinct elements of $h V$ are in distinct right cosets of $H$.

If we use $h V$ as the set of coset representatives for the function $σ$, and look at a fixed $g$, we can prove that $σ_{h V}(g) = c(g r_{h V}(t))$ is a permutation of ciphertext symbols. We can pick $t = c(h v)$ as one of the coset representatives, and work in terms of $v \in V$ instead, having the $r_{h V}$ and $c$ functions cancel, giving $σ_{h V}(g)(c(h v)) = c(g h v)$. Since $h V$ is a complete set of right coset representatives of $H$, the domain covers all of $C$. 

We need to show $σ_{h V}(g)$ is injective and surjective.

First, I'll show it's surjective. If $t$ is a ciphertext symbol, we need to show that $c(g h v) = t$ for some $v \in V$.

Suppose $t$ is the image of the coset $H v_t$, so $c(H v_t) = t$, or $c(h v_t) = t$ for all $h \in H$. Then we need to show $g h v = h_t v_t$ for some $h_t \in H$. Since $G$ factors as a semidirect product, we can rewrite $g$ as $h' v'$, and get $g h v = h' h h^{-1} v' h v$. We can say $h' h = h_t$, then we have to pick $v$ such that $h^{-1} v' h v = v_t$. This is simple enough, pick $v = h^{-1} v'^{-1} h v_t$ so that the other factors cancel. So an arbitrary ciphertext symbol has an element of $V$ that maps to it, making the function surjective.

To show that $σ_{h V}(g)$ is injective, we need to show it has no collisions, so if $v_1 \ne v_2$, $σ_{h V}(g)(c(h v_1)) \ne σ_{h V}(g)(c(h v_2))$. So show that $c(g h v_1) \ne c(g h v_2)$. We know that the $c$ function partitions the group into right cosets of $H$, so $c(g h v_1) = c(g h v_2)$ if and only if $H g h v_1 = H g h v_2$. Again, write $g$ as $h' v'$ using the factorization of $G$ by semidirect product, and rearrange so the $h$ terms are on the left. So $H h' h (h^{-1} v' h) v_1 = H φ_h(v') v_1$ and $H h' h (h^{-1} v' h) v_2 = H φ_h(v') v_2$

Since $φ_h(v') \in V$, and $H ∩ V$ = {e}, this is either the identity or the same element of $V$ not contained in $H$. In either case, $H φ_h(v') v_1 = H φ_h(v') v_2$ if and only if $v_1 = v_2$. Another simpler way to show this is that if $v_1 \ne v_2$, $v_1$ and $v_2$ lie in different right cosets of $H$ based on the diagram. Anyway, this shows the function is injective.

Since this makes it a bijection, it's equivalent to a permutation of the set of ciphertext symbols $C$, or an element of $\text{Sym}(C)$, when you look at how it transforms $c(h v)$ to $c(g h v)$ for all $v \in V$, for fixed $g$ and $h$. 

So for any $h \in H$, we have a map $σ_{h V}: G \rightarrow \text{Sym}(C)$, but this is not a homomorphism like we had for the chaining graphs.

The permutations end up being equal on cosets of $H$. To show this, say $g_1$ and $g_2$ are in the same right coset of $H$, so $g_1 = h_1 u$ and $g_2 = h_2 u$ for some shared $u \in V$. Then $σ_{h V}(g_1)(c(h v)) = c(h_1 u h v) = c(h_1 h (h^{-1} u h) v)$, which is in $H (h^{-1} u h) v$ and $σ_{h V}(g_1)(c(h v)) = c(h_2 u h v) = c(h_2 h (h^{-1} u h) v)$, which is in $H (h^{-1} u h) v$, so they are the same after mapping through $c$.

But then the kernel of $σ_{h V}$ ends up being $H$, but homomorphisms have to have a normal kernel, and $H$ isn't normal, so it can't be a homomorphism.

However, if you restrict the domain of $σ_{h V}$ to $V$, then it will be a homomorphism. The proof is easy when it actually works out this way:

$(σ_{h V}(v_1) \circ σ_{h V}(v_2))(c(h v))$

$= σ_{h V}(v_1)(c(v_2 h v))$

$= σ_{h V}(v_1)(c(h (h^{-1} v_2 h) v))$

$= c(v_1 h (h^{-1} v_2 h) v)$

$= c(h (h^{-1} v_1 h) (h^{-1} v_2 h) v)$

$= c(v_1 v_2 h v)$

$= σ_{h V}(v_1 v_2)(c(h v))$

In this case the kernel of the homomorphism is $H ∩ V$ = {e}, so by the first isomorphism theorem, the image of $σ_{h V}$ in $\text{Sym}(C)$ is isomorphic to $V$.


On the other hand, if the state group cannot be factorized into a semidirect product with the hidden subgroup (e.g. $C_2$ hidden in $A_4$, or $S_{82}$ hidden in $S_{83}$), then the choice of "constant hidden state value" for coset representatives no longer really makes sense, and in general $σ_R$ will not form a permutation, but for some specific values choices for $R$ and specific elements of $G$ it might, but it is unknown what the exact conditions are.

Diagram to go with the proof, just showing how factorization of the group into a semidirect product like this works with the left cosets of $V$ and right cosets of $H$:

(Insert diagram..)

What is the purpose of this proof? It's not currently known. The idea is that *maybe* it will give a path toward a solution to GAK in the case where the group factorizes as a semidirect product, which could apply to groups like [[dihedral|Dihedral Group]] and [[AGL|Affine General Linear Group (AGL)]].