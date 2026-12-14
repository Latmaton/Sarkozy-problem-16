# On Problem 16 and Conjecture 46 of Sárközy’s list

**Yuchen Ding and Honghu Liu** · [Read the paper (PDF)](Ding-Liu-Sarkozy16.pdf) · [ResearchGate](https://www.researchgate.net/publication/419269356_On_Problem_16_of_Sarkozy's_list)

## Problem 16

For $A\subseteq\mathbb N$, let $s(A,n)$ count the ordered pairs $(a,b)\in A^2$ with $ab=n$. In [his 2001 problem list](https://doi.org/10.1023/A:1015236305093), Sárközy asked whether each of the following conditions forces $|s(A,n+1)-s(A,n)|$ to be unbounded.

- **(A) Positive lower asymptotic density.** Yes. Even positive upper asymptotic density suffices.
- **(B) An asymptotic multiplicative basis of order two.** Yes. In both (A) and (B), $s(A,n)$ can be arbitrarily large while the numbers of divisors of $n-1$ and $n+1$ remain bounded.
- **(C) Unbounded $s(A,n)$.** No. We construct a set with unbounded $s(A,n)$ for which every absolute difference is at most $2$. This bound is best possible.

## Conjecture 46

Let $0<\varepsilon<1$ and let $A,B\subseteq\{1,\ldots,N\}$ satisfy $|A|,|B|\ge\varepsilon N$. Sárközy conjectured that some $ab+1$ with $(a,b)\in A\times B$ has a bounded number of distinct prime factors, with the bound depending only on $\varepsilon$.

**Corollary 1.2** proves the conjecture. For fixed $\varepsilon$ and all sufficiently large $N$, at least $c_\varepsilon N^2/\log N$ ordered pairs satisfy $\tau(ab+1)\le C_\varepsilon$, where $\tau$ counts positive divisors.

**Theorem 1.4** determines the optimal orders of the three bounds below as $\varepsilon\to0$. Put $R=4+\log(1/\varepsilon)$. For every $N\ge2$, at least a constant times $|A||B|\min\{1,R^2/\log N\}$ ordered pairs simultaneously satisfy

$$
\omega(ab+1)\ll\frac{R}{\log R},\qquad
\Omega(ab+1)\ll R,\qquad
\log\tau(ab+1)\ll\frac{R}{\log R}.
$$

Here $\omega$ counts distinct prime factors and $\Omega$ counts prime factors with multiplicity. All implied constants in Theorem 1.4 are absolute.
