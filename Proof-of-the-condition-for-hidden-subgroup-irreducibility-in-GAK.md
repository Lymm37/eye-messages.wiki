For a [[group autokey (GAK)|Group Autokey (GAK)]] cipher, a reduction of the state group $G$ (and also the hidden subgroup $H$) in terms of its induced permutation action on the set of ciphertext symbols happens exactly when $|\text{Core}(G, H)| > 1$. $G$ reduces to $G / \text{Core}(G, H)$ and $H$ reduces to $H / \text{Core}(G, H)$.

Assume the state group update in $G$ happens by left multiplication. This convention can be flipped and everything reverses sides but still works without loss of generality.

The CT mapping function $c$ partitions $G$ into right cosets of $H$ (the set of right cosets is denoted $G \backslash H$) for a left multiplication action. 

The chaining graph is built by looking at all inner contexts for a fixed outer context. Using a left multiplication action to update the state group, we have:

$c(\text{inner}) \rightarrow c(\text{inner} * \text{outer})$

If we say the fixed outer context is $g$ and the varying inner context is $x$, then since $c$ partitions $G$ into right cosets of $H$, this edge in the graph (for a single color corresponding to the outer context $g$), is a map $H x \rightarrow H x g$.
The outer context $g$ gets left multiplied by the inner context $x$. However, if you think of this as an action of $g$ instead, it's clearly a right multiplication action by $g$.
It is a bit confusing that you get a right action on cosets from a left multiplication action on the state. Another explanation of this result can be found on the page for the [[Proof that GAK is Transitive]]. 

Denote the set of right cosets $G \backslash H$. For any $g \in G$, the set of arrows in the chaining graph of a fixed color define a function which maps cosets to cosets by right multiplication by $g$:

$s_g: G \backslash H \rightarrow G \backslash H$

where $s_g(H x) = H x g$ 

Each map for fixed $g$ is a permutation of the cosets, which follows from the invertibility of right multiplication by $g$, so $s_g$ is an element of the group of all permutations of these cosets (ciphertext symbols), $\text{Sym}(G \backslash H)$. The maps for all $g \in G$ define a function

$s: G^{op} \rightarrow \text{Sym}(G \backslash H)$

where $s(g) = s_g$, so $s(g)(H x) = H x g$ for all $H x \in G \backslash H$.

(I will say the domain is the opposite group $G^{op}$ because the normal action of elements of $g$ is by left multiplication but here we are right multiplying)

Now, the function $s$ is a group anti-homomorphism, if we have the usual convention of left multiplication of elements of the symmetric group via function composition:

$s(g h) = H x \rightarrow H x g h = (H x \rightarrow H x h) \circ (H x \rightarrow H x g) = s(h) \circ s(g)$

$H x$ goes to $H x g$, then $H x g$ goes to $H x g h$.

What this means is that first we right multiply by $g$, then we right multiply by $h$, and this is the same as right multiplication by $g h$. The group operation being preserved in this mapping from the original group to this permutation group is what it means to be a homomorphism.

The "anti-" part is because the order of multiplication got flipped in the process, but this is actually fine because the action of $G$ has also been flipped (using right multiplication instead of left multiplication). An anti-homomorphism $G^{op} \rightarrow \text{Sym}(G \backslash H)$ is equivalent to a homomorphism $G \rightarrow \text{Sym}(G \backslash H)$, so the reversed orders from the two cancel out, effectively.

This is a technical nuance that doesn't matter much, the point is that by being a homomorphism, this function $s$ preserves the structure of $G$ to some extent. The image of $G$, $\text{Im}(s) = s(G)$, is a subgroup of $\text{Sym}(G \backslash H)$, and in particular, the kernel (set of elements of $G$ which induce the identity permutation) of this homomorphism must be a normal subgroup of $G$.

The core (or center?) of the proof is that we'll show that this kernel is exactly the core. (This sounds almost tautological...)

The requirement is that if $g \in \text{ker}(s)$, then $s(g)(H x) = H x g = H x$ for all $x \in G$.

Suppose $g \in \text{Core}(G, H)$. This core of $H$ in $G$ is defined as the intersection of all conjugates of $H$, so the intersection of $c H c^{-1}$ for all $c \in G$. So by definition, for every $c \in G$, we have $g \in c H c^{-1}$, so $g = c h c^{-1}$ for some $h \in H$.

Given $g \in \text{Core}(G, H)$, we can rewrite $H x g$ as $H x c h c^{-1}$ for any choice of element $c$. Let's conveniently pick $c = x^{-1}$. Then $H x g = H x x^{-1} h x = H h x = H x$.

So if $g \in \text{Core}(G, H)$, then $g \in \text{ker}(s)$.

To prove the other direction, suppose $g \in \text{ker}(s)$. Then $H x g = H x$ for all $x \in G$. If for all $x \in G$, $g = x^{-1} h x$ for some $h \in H$, then $H x x^{-1} h x = H x$, so this is satisfied. But this is the exact definition of $\text{Core}(G, H)$, so $g$ must be in $\text{Core}(G, H)$.

Therefore, $g \in \text{ker}(s)$ if and only if $g \in \text{Core}(G, H)$. So we can precisely say that $\text{ker}(s) = \text{Core}(G, H)$.

Let's say $\text{Core}(G, H) = K$ to avoid writing it out over and over.

By the first isomorphism theorem, which says that the image of a homomorphism is isomorphic to a quotient by its kernel, we have:

$\text{Im}(s) = G/K$

This quotient defines a reduction map $r: G \rightarrow G/K$ which maps a group element $g$ to its coset (this time the direction of the coset doesn't matter due to normality) of $K$, $r(g) = g K$.

This reduction map also naturally applies to $H$, since $H$ is a subgroup of $G$ and $K$ is a normal subgroup of $H$. The image of $H$ under the map $r$ is $H/K$.

If $|K| = 1$, then $G/K = G$, so $G$ embeds directly into $\text{Sym}(G \backslash H)$, and we say that the hidden state subgroup does not reduce the full state group. To keep this terminology succinct I'll say the cipher has an irreducible hidden state.

If $|K| > 1$, then $G/K$ embeds as a subgroup of $\text{Sym}(G \backslash H)$, and the cipher simplifies to the reduced state group $G/K$ and reduced hidden state subgroup $H/K$. If $K = H$ then the hidden state reduces completely and the cipher effectively no longer has a hidden state.

To demonstrate that this reduction actually simplifies the cipher: 

For a pair of elements in the same coset of $K$, the induced permutations of ciphertext symbols are identical. This follows directly from $\text{Im}(s)$ being isomorphic to $G/K$. In particular, the induced permutation on elements of $K$ is the identity, so no ciphertext symbols are permuted by elements of $K$.

The same thing happens for the effect on the hidden state for elements of the same coset as $K$, because $K$ is a normal subgroup of $H$.

For the PT mapping elements, every plaintext letter maps to a group element in a distinct coset of $K$, because they already had to map to distinct cosets of $H$ for the cipher to be reversible and $K$ is a subgroup of $H$.

For two ciphers, assuming reversibility, one using state group $G$ with hidden subgroup $H$ containing a nontrivial core $K$, and another using state group $G/K$ with hidden subgroup $H/K$, with the same CT labels, the cipher outputs are exactly identical for the same plaintext. The PT mapping elements are mapped into $G/K$ by the same reduction map $r$ above.

Short proof:

For the first cipher, current state $q$ at some step, and next PT mapping element $p$, the next state is $p * q$ and the CT output is $c(p * q)$.

Apply the reduction map $r$ to get the behavior in the reduced cipher.

Current state is $r(q)$, next PT mapping element is $r(p)$. Next state is $r(p) * r(q)$. Since $r$ is a homomorphism, this is equal to $r(p * q)$. 

Since $c$ is equal on cosets of $H$, and $K$ is a subgroup of $H$, $c(x) = c(r(x))$ for all $x \in G$.

So the ciphertext output from the two ciphers will be exactly identical.

This allows us to focus specifically on the cases where the hidden state is irreducible, because the reducing ones can be expressed using smaller groups. This actually greatly decreased the number of possible distinguishable hidden state subgroups that can exist, and allows us to completely skip over a lot of groups which can't have any irreducible hidden subgroups.


Corollary: If $G$ is a simple group (meaning it has no normal subgroups), then for every proper nontrivial subgroup $H$ of $G$, the state group does not reduce. This follows directly from the fact that $G$ has no normal subgroups, so the largest subgroup of $H$ normal in $G$ is the trivial subgroup.