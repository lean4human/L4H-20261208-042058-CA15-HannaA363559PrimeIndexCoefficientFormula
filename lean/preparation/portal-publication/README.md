# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Hanna's A363559 prime-index coefficient formula

## Original statement

    For $c=3$, define $a(m)=[x^m]A(x)$ for $m\in\mathbb N=\{0,1,2,\ldots\}$, where
    $$
    A(x)=\sum_{j\in\mathbb Z}x^j(c+x^j)^{2j}
    $$
    is interpreted coefficientwise over $\mathbb C[[x]]$. For $j\geq 0$ use the polynomial summand as written. For $j=-k$, $k\geq 1$, use
    $$
    x^{2k^2-k}\big((1+cx^k)^{2k}\big)^{-1}.
    $$
    The denominator has constant coefficient $1$, so its inverse is a formal power series. At degree $m$ sum the coefficients of the terms $0\leq j\leq m$ and $1\leq k\leq m$, since each other summand has order greater than $m$.
    
    Prove that for every prime $p>3$,
    $$
    a(p)=p\,3^{p-1}+9^p.
    $$

## Source or original work

    Paul D. Hanna posed the prime-index conjecture in OEIS A363559 on August 1, 2023. Use the NAME generating function and the last FORMULA line in revision 17 of the internal entry. The OEIS history documents Hanna’s addition of the conjecture in revision 2. TrureTuring issue #18662 gives a written proof, and its registered Lean theorem D5.S1.Recurrence.HannaBilateral.OeisA363559Prime.result proves the same claim.

## Definitions and assumptions

    The index $p$ is a natural prime greater than $3$. Coefficients and both sides of the equality are complex, with the natural number $p$ embedded in $\mathbb C$.
