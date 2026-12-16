# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Finiteness of the single-new-prime-power exceptions among positive starting integers

## Original statement

    Is the set $\{n\ge 1:V_1(n)=1\}$ finite? Kenta Kitamura proved finiteness over all natural numbers in Lean.

## Source or original work

    Paul Erdős and John L. Selfridge, Some problems on the prime factors of consecutive integers, Illinois Journal of Mathematics 11 (1967), no. 3, pp. 428–430. DOI 10.1215/ijm/1256054564. Printed p. 429, the first clause after the definition of the maximum for full prime-power factors.

## Definitions and assumptions

    Let $n$ be a positive integer and $k$ a nonnegative integer. For each prime $p$ dividing $n+k$, let $p^\alpha$ be its full prime-power factor, so $p^\alpha\mid n+k$ and $p^{\alpha+1}\nmid n+k$. Let $V(n,k)$ count the primes for which $p^\alpha$ divides none of the $n+i$ with $0\le i<k$. Equivalently, this factor satisfies $p^\alpha>k$. Put $V_1(n)=\max_{k\ge 1}V(n,k)$.
