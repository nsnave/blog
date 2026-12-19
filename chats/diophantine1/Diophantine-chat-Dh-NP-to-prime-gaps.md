# User

So to confirm, recap what D^h = NP tells us


# Assistant

The claimed result \(\boxed{\mathsf D^h=\mathsf{NP}}\) tells us that **every problem in NP can be represented exactly by a fixed Diophantine equation with polynomial-length witnesses.**

Formally, for every \(K\in\mathsf{NP}\), there exists a fixed polynomial

\[
U\in\mathbb Z[X,Z_1,\ldots,Z_m]
\]

and a polynomial \(p\) such that

\[
\boxed{
n\in K
\iff
\exists\mathbf z\in\mathbb Z^m:
U(n,\mathbf z)=0
}
\]

with the following guarantees.

- **Yes instances:** At least one solution satisfies \(\ell(\mathbf z)\leq p(\ell(n))\).
- **No instances:** No integer solution exists, regardless of size.
- **Fixed dimension:** The number of variables \(m\) is independent of \(n\).
- **Fixed degree:** We can additionally reduce \(U\) to a quartic using quadratic decomposition and sums of squares.

Here \(\ell\) denotes binary bit length.

Crucially, this includes every problem in \(\mathsf P\), since \(\mathsf P\subseteq\mathsf{NP}\).

**What it doesn't tell us** is how to find those polynomial-length witnesses in polynomial time.

That distinction is precisely where our discussion connects to \(\mathsf P\) versus \(\mathsf{NP}\).

# User

So can we characterise P as the sets K for which there exists a fixed quartic U and a polynomial time algorithm that actually produces the witness tuple z for every n in K? What would the analog to D^h be for P?


# Assistant (progress update)

The easy direction works by running the witness generator and checking its output. I’ll check the converse carefully, since it needs a way to construct the tuple while still ruling out every integer solution on a no-instance.

# Assistant (progress update)

I found a distinction in Ganz’s preprint that matters here. One theorem rules out every integer root on no-instances. Another gives an efficient way to turn an accepting computation into a witness, but only checks roots inside a specified box. I’m checking whether the construction can give both guarantees at once.

# Assistant (progress update)

I’ve narrowed the integer version to one test case. It’s enough to find a fixed equation for \(x\ge 0\) whose witnesses can be computed in deterministic polynomial time. I also found a simple way to show why any characterization like yours would have to solve that test case.

# Assistant

**Yes, that is exactly the natural analogue of \(D^h\) for \(\mathrm P\).** There is, however, a subtlety concerning unrestricted integer solutions that makes proving the equality interesting.

## 1. Define the class \(D^h_{\mathrm{FP}}\)

Let's introduce the notation \(D^h_{\mathrm{FP}}\) for the class of sets \(K\subseteq\mathbb N\) for which there exist

- A fixed quartic polynomial \(U\in\mathbb Z[n,z_1,\ldots,z_m]\).
- A deterministic polynomial-time function \(f\colon\mathbb N\to\mathbb Z^m\).

Such that, for every \(n\),

\[
\boxed{
n\in K
\iff U(n,f(n))=0
\iff \exists\mathbf z\in\mathbb Z^m:
U(n,\mathbf z)=0.
}
\]

Here, \(\mathrm{FP}\) is the class of functions computable in deterministic polynomial time, measured in the binary length of the input.

The analogy is particularly clean.

| Property | \(D^h\) | \(D^h_{\mathrm{FP}}\) |
|---|---|---|
| Fixed quartic polynomial | Yes | Yes |
| Fixed number of variables | Yes | Yes |
| Polynomial-bit-length witnesses | Yes | Yes |
| Polynomial-time witness verification | Yes | Yes |
| Polynomial-time witness construction | Not required | Yes |
| No integer solutions on negative instances | Yes | Yes |
| Corresponding complexity class | \(\mathrm{NP}\) | Conjecturally \(\mathrm P\) |

## 2. Can we prove \(D^h_{\mathrm{FP}}=\mathrm P\)?

One direction is immediate.

\[
\boxed{D^h_{\mathrm{FP}}\subseteq\mathrm P}
\]

Simply compute \(f(n)\), evaluate \(U(n,f(n))\), and accept precisely when the result is zero.

The interesting direction is

\[
\mathrm P\stackrel{?}{\subseteq}D^h_{\mathrm{FP}}.
\]

The recent [Ganz preprint, Theorem 3.6](https://hexagonmath.org/pdf/2612.01309v1#page=14), gives a polynomial-time computable correspondence between accepting computations and Diophantine witnesses **inside a prescribed nonnegative witness box**.

Applying this to deterministic polynomial-time machines gives the bounded version of your characterization.

The unrestricted integer version requires an additional argument. The preprint's honest representation theorem and its efficient witness construction theorem provide different guarantees.

## 3. An interesting reduction I found

Taking the preprint's constructions as given, I believe we can reduce your entire question to a single, elementary-looking problem.

**Does there exist a fixed polynomial \(H\) such that**

\[
x\geq 0
\iff
\exists\mathbf y\in\mathbb Z^r:
H(x,\mathbf y)=0,
\]

**where a suitable \(\mathbf y\) can be constructed in deterministic polynomial time whenever \(x\geq0\)?**

### Why this is sufficient

We could use such a polynomial to enforce nonnegativity and inequalities within the Diophantine simulation of a polynomial-time computation.

Ganz's [Section 3.1](https://hexagonmath.org/pdf/2612.01309v1#page=15) supplies the additional machinery for enforcing the witness bounds internally. Its Pell recurrences and elliptic-curve construction can be computed in polynomial time for the required parameters.

Finally, quadratic decomposition and summing squares preserve efficient witness construction.

### Why this is necessary

Consider the particularly simple language

\[
K_0=\{(4m+1)^2:m\in\mathbb N\}.
\]

Clearly \(K_0\in\mathrm P\), using integer square roots.

But for every signed integer \(x\),

\[
x\geq0
\iff
(4x+1)^2\in K_0.
\]

Consequently, if your proposed characterization holds, the polynomial representing \(K_0\) immediately gives us a polynomial-time constructive Diophantine definition of nonnegativity, by substitution.

## 4. Why is nonnegativity difficult?

Lagrange's four-square theorem already gives us

\[
x\geq0
\iff
\exists a,b,c,d\in\mathbb Z:
x=a^2+b^2+c^2+d^2.
\]

The difficulty is efficiently **finding** those four integers.

Randomized expected polynomial-time algorithms exist. A general deterministic polynomial-time algorithm is a longstanding unresolved issue in the literature. See [Pollack and Treviño, Section 5](https://www.pollack-math.net/finding4squares.pdf#page=14).

Fortunately, we could use *any* suitable polynomial representation of nonnegativity.

---

## 5. The resulting conjecture

I would formulate your proposal as

\[
\boxed{
\begin{aligned}
\mathrm{NP}&=D^h,\\[4pt]
\mathrm P&\stackrel{?}{=}D^h_{\mathrm{FP}}.
\end{aligned}
}
\]

The first equality is claimed by the recent Yu and Ganz preprints. I have not found a proof of the second equality in its unrestricted integer form.

If both hold, then we obtain a purely Diophantine reformulation of the P versus NP problem.

\[
\boxed{
\mathrm P=\mathrm{NP}
\iff
D^h_{\mathrm{FP}}=D^h.
}
\]

In words, **does every set admitting a fixed Diophantine representation with polynomially short witnesses also admit a possibly different fixed Diophantine representation with polynomial-time constructible witnesses?**

That is a particularly appealing way of expressing P versus NP in arithmetic.

# User

See if you can prove it


# Assistant (progress update)

I’ll try to prove the unrestricted integer version, starting with the nonnegativity problem. I’ll also check whether the reduction itself leaves any gaps.

# Assistant (progress update)

The usual four-square equation proves that a witness exists. The sticking point is finding one quickly for every input. I’m testing other equations that could certify the sign without requiring that particular decomposition.

# Assistant (progress update)

I checked two shortcuts that seemed promising. Allowing rational squares still leaves a hard search problem, and a divisibility test I tried leads to a Pell equation with no polynomial bound on the witness I need. I’ll keep working on the deterministic case and pin down what can be proved with randomness or advice.

# Assistant (progress update)

I can prove an exact version for zero-error randomized algorithms, assuming the preprint’s construction. I can also cut the deterministic version down to a single explicit language in P. I’ll write up both proofs in Markdown and flag where the remaining assumption enters.

# Assistant (progress update)

I found a way to keep the witness generator deterministic if the tuple can grow by \(O(\log L)\) coordinates, where \(L\) is the input bit length. There’s also a conditional proof with a fixed tuple using a conjectured bound on prime gaps. I’ll include both so the cost of each relaxation is clear.

# Assistant (progress update)

There’s a stronger result for the P versus NP reformulation. I can prove that equivalence directly using a classical NP-complete quadratic equation and a search over witness bits. It doesn’t depend on the recent preprint or on resolving the deterministic sign problem.

# Assistant

I made some substantial progress. **I can prove the P versus NP reformulation unconditionally**, although the proposed characterization of P still has one unresolved step.

[Download the full mathematical write-up (.md)](constructive-honest-quartics.html)

## 1. An unconditional theorem

Using our notation, I can prove that

\[
\boxed{
\mathrm P=\mathrm{NP}
\iff
D^h_{\mathrm{FP}}=D^h
}
\]

This doesn't even require the recent \(D^h=\mathrm{NP}\) result.

**Proof \((\Rightarrow)\).** Suppose \(\mathrm P=\mathrm{NP}\). Given a polynomially bounded Diophantine witness, consider the problem of deciding whether a particular binary prefix can be extended to a valid witness.

This problem belongs to NP. Consequently, it belongs to P under our assumption.

We can therefore construct the witness one bit at a time, using polynomially many polynomial-time queries.

**Proof \((\Leftarrow)\).** In 1978, [Manders and Adleman](https://www.sciencedirect.com/science/article/pii/0022000078900442) established that deciding whether

\[
ax^2+by=c
\]

has nonnegative integer solutions is NP-complete.

I converted this into a **single fixed quartic polynomial with 27 unknowns**, using Cantor pairing, four-square representations and quadratic decomposition.

Its associated language belongs to \(D^h\).

Consequently, if \(D^h=D^h_{\mathrm{FP}}\), this NP-complete language has a polynomial-time witness generator, implying \(\mathrm P=\mathrm{NP}\). \(\square\)

## 2. Progress on your original conjecture

For the stronger characterization

\[
\boxed{\mathrm P\stackrel{?}{=}D^h_{\mathrm{FP}}}
\]

I obtained the following results, taking the relevant constructions in [Ganz's preprint](https://hexagonmath.org/2612.01309v1) as given.

| Additional assumption or relaxation | Result |
|---|---|
| Integer factoring belongs to FP | Equality holds |
| Polynomial-logarithmic bound on prime gaps | Equality holds |
| Allow \(O(\log L)\) variables, where \(L\) is input bit length | Exact characterization of P |
| Allow zero-error randomized witness generation in expected polynomial time | Exact characterization of ZPP |
| Allow randomized witness generation with success probability at least \(1/2\) | Exact characterization of RP |

The prime-gap connection is particularly interesting.

Suppose every sufficiently large integer \(n\) has a prime \(p\le n\) satisfying

\[
n-p=O((\log n)^c)
\]

for some fixed constant \(c\).

Then we can deterministically find such a prime in polynomial time, represent \(p\) as four squares using [Bumby's algorithm](https://sites.math.rutgers.edu/~bumby/squares1.pdf), and represent the small remainder \(n-p\) as four squares by brute force.

Consequently, we obtain a deterministic polynomial-time construction of

\[
n=x_1^2+\cdots+x_8^2.
\]

That would resolve the nonnegativity problem and complete our proposed proof.

## 3. The remaining obstacle

Everything comes down to finding **one fixed polynomial** \(H\) satisfying

\[
x\geq0
\iff
\exists\mathbf y\in\mathbb Z^k:
H(x,\mathbf y)=0
\]

with deterministically polynomial-time constructible witnesses.

I've established why this condition is necessary and, subject to the recent preprint's constructions, sufficient.

We have considerable freedom here. \(H\) can have arbitrarily many fixed variables, arbitrarily high fixed degree, and need not involve squares at all.

**Finding such a polynomial is where I would concentrate further research.** It isolates a surprisingly elementary number-theoretic problem underlying the proposed characterization of P.
