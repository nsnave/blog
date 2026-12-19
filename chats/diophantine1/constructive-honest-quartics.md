# Can polynomial time be characterized by finding roots of one quartic?

*Research note, 16 December 2026*

**Status.** Section 7 proves the P versus NP reformulation unconditionally, using one explicit quartic with 27 unknowns. The separate question of whether every language in P admits an efficient selector remains unresolved here. Sections 2–6 reduce that question to one explicit language, give two sufficient hypotheses, and establish related results with randomness or a slowly growing number of variables.

The results using the compilation of computations below take [Ganz's December 2026 preprint](https://hexagonmath.org/2612.01309v1) as an input. In particular I use Theorem 3.6 and Lemmas 3.8–3.9. The preprint is marked primarily AI-generated. Its stated formal verification covers the bounded natural-number decision result and does not cover all the ingredients used here. The arguments below are deductions from the specified claims.

## 1. Definition and the easy direction

Let $\mathbb N=\{0,1,\ldots\}$ and let $L=\ell(n)$ be binary input length, with $\ell(0)=1$. Write $\mathcal C$ (or $D^h_{\mathrm{FP}}$) for the proposed class. Its notation is local to this discussion. For $K\subseteq\mathbb N$, require a fixed integer polynomial $U$ of total degree at most four, a constant $m$, and a total deterministic polynomial-time function $f\colon\mathbb N\to\mathbb Z^m$ such that

$$
n\in K \iff U(n,f(n))=0
       \iff \exists z\in\mathbb Z^m\quad U(n,z)=0.
$$

The last condition excludes every integer root on a no-instance, even an extremely long one. On a no-instance $f$ may return any tuple. On a yes-instance it must return one root. We get to choose the representation for $K$.

**Unconditionally, $\mathcal C\subseteq\mathrm P$.** Evaluate $U$ on the output of $f$. The tuple has polynomial bit length because $f$ writes it in polynomial time. The polynomial uses only a constant number of additions and multiplications.

We can use any fixed finite system of polynomial equations in intermediate constructions. Introduce a variable for each arithmetic gate, record its defining equation of degree at most two, and sum the squares of these equations and the output constraints. Over the integers the sum vanishes precisely when every constraint holds. Evaluating a fixed circuit constructs all new coordinates in polynomial time. A dummy fourth power of a fresh variable forces degree exactly four if desired.

## 2. Reduction to a single test case

Consider the following statement $S$ about signed inputs $x\in\mathbb Z$.

> There is a fixed polynomial $H(x,y)$ over the integers such that $H(x,\cdot)$ has an integer zero exactly when $x\ge0$. For $x\ge0$ a deterministic algorithm finds one in time polynomial in $\ell(x)$.

Let $K_0=\{(4j+1)^2:j\in\mathbb N\}$. It is in P by integer square root followed by a residue test.

**Claim.** With the compilation lemma in §3,

$$
\mathcal C=\mathrm P
\quad\Longleftrightarrow\quad K_0\in\mathcal C
\quad\Longleftrightarrow\quad S.
$$

The forward implication to $K_0$ is immediate. For every signed $x$,

$$
(4x+1)^2\in K_0\quad\Longleftrightarrow\quad x\ge0.
$$

Indeed the nonnegative square root $|4x+1|$ is $1\bmod 4$ on the right-hand side and $3\bmod 4$ for negative $x$. Thus a representation of $K_0$ gives $H(x,y)=U((4x+1)^2,y)$ with selector $f((4x+1)^2)$. The input length at most doubles up to a constant. This direction is unconditional.

Conversely, suppose $S$ holds. For any $K\in\mathrm P$, apply §3 to a deterministic decider. Simulating it supplies its accepting computation on every yes-input. This gives a fixed system of equations with efficiently constructed natural-number witnesses and no natural-number witness on any no-input. Allow integer variables and append one copy of $H(v,y_v)=0$ for each variable $v$ required to be nonnegative. The resulting integer system has exactly the same projections onto the input. We can generate all added witnesses efficiently using $S$. Apply §1 to obtain the quartic.

## 3. Why the nonnegative compilation works

**Lemma, conditional on the preprint.** A fixed polynomial-time nondeterministic machine admits a fixed system of equations over $\mathbb N$ with a solution exactly on accepted inputs. From any accepting run one can construct a solution in deterministic polynomial time. There is no external size limit in the solution predicate.

[Theorem 3.6](https://hexagonmath.org/pdf/2612.01309v1#page=14) supplies a polynomial $F(n,w)$ and a polynomial bit budget $p(L)$ with a polynomial-time map from accepting runs to roots in

$$
0\le w_i< 2^{p(L)}.
$$

Every root in this box corresponds to an accepting run. Larger roots must still be excluded. Use the explicit integer polynomial budget of the construction. Impose, for $n>0$,

$$
2^{L-1}\le n< 2^L,\qquad B=2^{p(L)},\qquad w_i+1\le B.
$$

Handle $n=0$ with $L=1$ by a separate branch. A finite disjunction can use a Boolean variable to activate one system. Linear slacks express inequalities over $\mathbb N$. Signed Bézout coefficients and exact congruence quotients can use differences of naturals.

The remaining issue is to enforce the powers for **every** solution while efficiently constructing a correct solution. Use [Lemma 3.8 and the height window in Lemma 3.9](https://hexagonmath.org/pdf/2612.01309v1#page=15), guard (ii). The following spells out the complexity of the forward construction.

* For $y=2^e$, use the recurrence $u_0=0$, $u_1=1$, $u_{i+2}=Cu_{i+1}-u_i$ at $C=e+7$ and then $C=A=t_0+4+y+e+V+10$, where $t_0$ is the first recurrence's $u_{e+1}$. In each case use the pair $(u_e,u_{e+1})$. There are $O(e+1)$ steps. The exponents for correct inputs are polynomial in $L$.
* To see an explicit size margin, let $E\ge1$ bound all intended exponents, $k=2048(E+1)^2$, and choose $V=2^k$. Then $t_0\le(e+7)^e$ and $A<2^{k+1}$. The second recurrence's $t=u_{e+1}$ has at most $1+E(k+1)$ bits. The window gives $\ell(W)\ge\ell(V)^2/32>1+E(k+1)$, so every intended $t$ satisfies $t\le W$.
* The [proof of the window lemma, step 4](https://hexagonmath.org/pdf/2612.01309v1#page=19), constructs $W=s_N$ by finding the first $N$ with $s_{N+1}\ge V s_N$. Here $s_i$ is the reduced denominator of the first coordinate of $iG$ on the paper's Jacobi quartic. Its estimates $s_{i+1}/s_i\ge3^{i+1}$ and $\ell(s_i)=O((i+1)^2)$ give $O(k+1)$ additions on numbers of $O((k+1)^2)$ bits. Rational arithmetic, reduction by gcd, Bézout coefficients and natural slacks all take deterministic polynomial time.
* For soundness the equations only need $V\ge256$, the window conditions, and $t\le W$. They do not need to enforce our chosen $k$ or $E$. For **any** solution, the second pair's index $j$ satisfies $j<\ell(t)\le\ell(W)\le(\ell(V)+2)^2<V-2<A-2$. Lemma 3.8 forces $y=2^e$. This is [the preprint's use of the window](https://hexagonmath.org/pdf/2612.01309v1#page=20).

Thus the internal box is exact. Nothing in this step yet converts nonnegative unknowns to unrestricted integers.

## 4. Two sufficient hypotheses for a fixed tuple

A deterministic polynomial-time decomposition of every nonnegative integer into **any constant number** of squares implies $S$. Use $H(x,y)=x-\sum_i y_i^2$. This is a sufficient condition. No reduction from general $S$ to computing four squares is being claimed.

**Factoring in FP would suffice.** With the prime factorization, compute four squares for each prime by Bumby's method, then use the multiplicativity of the quaternion norm to combine them. The total number of prime factors with multiplicity is at most the bit length for inputs at least two. Zero and one are immediate. See [Pollack and Treviño, §5](https://www.pollack-math.net/finding4squares.pdf#page=14).

**A polylogarithmic bound on prime gaps would also suffice.** Suppose there are constants $C,d$ such that each sufficiently large $x$ has a prime $p$ in $[x-C\ell(x)^d,x]$. This follows, for example, from the [conjectured Cramér bound](https://www.math.k-state.edu/~cochrane/research/gaps.pdf#page=2). Then we obtain eight squares in deterministic polynomial time.

1. Search downwards from $x$ for a prime, using [deterministic polynomial-time primality testing](https://annals.math.princeton.edu/2004/160-2/p12). The hypothesis bounds the number of tests by a polynomial in $\ell(x)$.
2. Represent $p$ as four squares by [Bumby's method](https://sites.math.rutgers.edu/~bumby/squares1.pdf). We know that $p$ is prime.
3. Set $r=x-p$. Check all quadruples of nonnegative integers up to $\lfloor\sqrt r\rfloor$ in each coordinate. There are at most $(\lfloor\sqrt r\rfloor+1)^4=O((r+1)^2)$, polynomial in $\ell(x)$ under the hypothesis. Lagrange's theorem guarantees success.
4. Concatenate the two quadruples. Handle $x=0,1$ directly. Finitely many exceptions to the gap bound do not affect the runtime class.

This argument uses gaps between ordinary consecutive primes. It requires no estimate for primes in a specified residue class.

## 5. Deterministic generation with a logarithmic number of variables

Assuming §3, P is exactly the class obtained by allowing a polynomial-time uniform family of honest integer quartics $U_L$ with $O(\log(L+2))$ unknowns, indexed by bit length. The generator remains deterministic and runs in polynomial time. Here honesty of $U_L$ is required on all inputs of length $L$.

For the forward direction, §3 uses a constant number of natural variables. Every intended value $v$ has at most $b(L)$ bits for some fixed polynomial $b$. To certify $v\ge0$, start with $r_0=v$ and repeatedly take

$$
a_i=\lfloor\sqrt{r_i}\rfloor,\qquad r_{i+1}=r_i-a_i^2.
$$

For $r_i>0$ we have $r_{i+1}<2\sqrt{r_i}$, and a zero remainder stays zero. Consequently $r_j<2^{2+b(L)/2^j}$ for $j\ge1$. Choose $j=\lceil\log_2(b(L)+1)\rceil$. The remainder is less than eight and can be written using at most seven ones squared, padded with zeros. Impose $v=\sum_{i<j}a_i^2+\sum_{i=1}^7 c_i^2$.

There are only $O(\log(L+2))$ new variables. Each added constraint is quadratic, so it can be squared directly when forming the quartic. All operations are deterministic polynomial time. A negative $v$ cannot pass the constraint, irrespective of the sizes of the proposed coordinates. Conversely, construct $U_L$, run the generator, and evaluate the polynomial to decide membership in P. The only growing part of the forward construction is the number of square terms used in each of a fixed number of places.

## 6. Exact randomized variants with one fixed quartic

For these variants retain the absence of integer roots of any size on no-inputs. Replace each nonnegative variable $v$ in §3 by a constraint $v=a^2+b^2+c^2+d^2$. [Pollack and Treviño](https://www.pollack-math.net/finding4squares.pdf) give randomized algorithms with polynomial expected running time for constructing the quadruple. We can verify every answer. This yields the following consequences of §3.

**Zero error.** The languages having a fixed honest integer quartic and a total Las Vegas selector of expected polynomial running time form exactly $\mathrm{ZPP}$. The selector must return a root with probability one on yes-inputs and terminate almost surely on all inputs.

* Given the selector, evaluate its output. This is a zero-error expected polynomial-time decider.
* Given a ZPP decider of expected time at most $q(L)$, first run it to decide the input. On rejection output a dummy tuple. On acceptance, sample fresh runs cut off at $2q(L)$ until one accepts. By Markov's inequality a run on a yes-input succeeds with probability at least $1/2$. The truncated machine has a bounded accepting run on every yes-input and none on no-inputs. Apply §3 to that machine, then construct the constantly many four-square decompositions. Total expected time is polynomial.

**One-sided error.** With worst-case polynomial runtime and success probability at least $1/2$ on yes-inputs, the corresponding class is $\mathrm{RP}$. In one direction, evaluate the candidate. In the other, use an RP machine's accepting run, repeating enough to make the probability of obtaining one at least $3/4$ on yes-inputs. Cut off the combined square searches at four times an upper bound for their conditional expected time. Conditional success is at least $3/4$, so total success is at least $9/16$. Failure returns a dummy tuple. A no-input cannot have a root.

**Advice.** In particular each $K\in\mathrm P$ has one fixed honest integer quartic with a deterministic polynomial-time selector using polynomial advice. Repeat the RP selector independently $L+1$ times and keep a verified root if one is found. For any fixed yes-input the failure probability is at most $2^{-L-1}$. The union bound over at most $2^L$ inputs of length $L$ gives failure probability at most $1/2$ that some yes-input is missed. Hence one polynomial-length list of random tapes works for the entire length. This is an existence argument for advice. It supplies no uniform polynomial-time construction of those tapes.

## 7. An unconditional P versus NP equivalence

The following statement is independent of the 2026 preprint and of $S$.

$$
\boxed{\quad \mathrm{P}=\mathrm{NP}
 \quad\Longleftrightarrow\quad \mathcal C=D^h.\quad}
$$

Here $D^h$ requires a fixed polynomial with a polynomial-bit witness on every yes-input and no integer witness of any size on a no-input. If the definition requires nonnegative yes-witnesses, one can replace each signed coordinate by a difference of two nonnegative coordinates. This preserves honesty even if those new variables are later allowed to be signed, since every such difference is still an integer. In particular $\mathcal C\subseteq D^h$.

**Forward implication.** Fix an honest polynomial and its polynomial witness bound. Encode candidate roots as fixed-width padded binary strings of polynomial length. The language of pairs $(n,s)$ for which the bit string $s$ is a prefix of some valid bounded root encoding is in NP. Guess the rest of the bits and check the equation. Under $\mathrm P=\mathrm{NP}$ this prefix question has a deterministic polynomial-time decider. Start at the empty prefix, returning a dummy tuple if no extension exists. Otherwise append a zero whenever feasible and a one otherwise. Polynomially many queries recover a root. The quartic construction in §1 preserves efficient generation. This even finds a witness for the original representation before conversion.

**Reverse implication.** It suffices to exhibit one NP-complete language in $D^h$. [Manders and Adleman](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1976/Archive/ERL-m-615.pdf#page=7) proved NP-completeness of deciding whether $ax^2+by=c$ has a solution in $\mathbb N$ from binary $a,b,c\in\mathbb N$. Encode the triple in one integer using the Cantor pairing function

$$
\pi(u,v)=(u+v)(u+v+1)/2+v,\qquad
n=\pi(\pi(a,b),c).
$$

This encoding is injective, polynomial-time computable and has polynomial bit length. The corresponding language is NP-hard. Here is an explicit honest quartic for it. For each $v$ among $a,b,c,x,y$, use four fresh variables $s_{v,i}$ and write $R_v=v-\sum_{i=1}^4s_{v,i}^2$. Put $J(u,v,w)=2w-(u+v)(u+v+1)-2v$. Define

$$
\begin{aligned}
U_*(n,z)={}&\sum_{v\in\{a,b,c,x,y\}} R_v^2
  + J(a,b,d)^2 + J(d,c,n)^2 \\
 &+(t-x^2)^2+(at+by-c)^2.
\end{aligned}
$$

There are 27 unknowns, namely $a,b,c,x,y,d,t$ and 20 square coordinates. Each root forces nonnegativity, the unique decoding of $n$, and the quadratic equation. Conversely, each natural solution extends to an integer root by Lagrange's theorem. The decoded $a,b,c,d$ are at most $n$. We can take $x,y\le c$ by setting a variable with zero coefficient to zero. Thus $t\le c^2$, and the square coordinates have polynomial bit length as well. This proves membership in $D^h$, using only existence of short witnesses.

If $\mathcal C=D^h$, this language is in P by §1, so $\mathrm P=\mathrm{NP}$. In fact an efficient selector for this particular $U_*$ alone would imply $\mathrm P=\mathrm{NP}$, and the prefix argument gives the converse.

## 8. What remains

To establish the original equality via §3, it suffices to construct one fixed integer equation for $x\ge0$ with a deterministic polynomial-time algorithm for its witnesses. The necessity proof in §2 shows that every proof of the equality would also solve this test case. The randomized, advice, and growing-variable results each relax a different part of the question.
