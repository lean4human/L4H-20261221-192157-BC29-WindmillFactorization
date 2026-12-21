# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Adjacency-matrix factorization of windmill graphs

## Original statement

    For integers $d\ge 1$ and $t\ge 3$, form the windmill graph $W_{d,t}$ from $d$ copies of the complete graph $K_t$ by identifying one vertex of each copy into a single hub. The copies share only the hub. Determine all pairs for which the windmill is factorable in the sense below. Prove the following classification.
    
    $$
    W_{d,t}\text{ is factorable}\quad\Longleftrightarrow\quad d=1\ \text{ and }\ t\equiv 1\pmod{4}.
    $$

## Source or original work

    Saieed Akbari, Mohamad Parsa Elahimanesh, and Bobby Miraftab, On Prime Matrix Product Factorizations, arXiv:2512.24864v1 (posted 31 December 2025, manuscript dated 1 January 2026). Section five, Further research, item one, printed and PDF page twelve. Last question asking which windmill parameters admit a factorization.

## Definitions and assumptions

    A graph $G$ is factorable if there are two simple undirected graphs $H$ and $K$ on the same vertex set as $G$ such that $A(H)A(K)=A(G)$, where each $A$ is the $0$–$1$ adjacency matrix in a common vertex order. The product is ordinary matrix multiplication over the integers.
