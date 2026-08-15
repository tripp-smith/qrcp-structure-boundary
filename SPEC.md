# Proposed repository

**Repository name:** `qrcp-structure-boundary`

**GitHub description:**  
Lean 4 formalization and computational study of QRCP failure, sharpness, and rescue conditions for orthonormal-row matrices, extending Simons Problem 4.3.

The central framing should be:

\[
\boxed{
\text{Standard QRCP fails even for low-coherence orthonormal rows. What precisely rescues it?}
}
\]

That is now the interesting research question.

The original Problem 4.3 asked whether practical Golub-Businger QRCP might satisfy a polynomial rank-revealing bound on matrices with orthonormal rows, despite general worst-case bounds growing exponentially in \(k\). Since the workshop, Chen, Liu, He, and Dong constructed an orthonormal-row family for which QRCP violates the target \(\sqrt{k(n-k+1)}\) scale by an arbitrarily large polynomial factor, even when coherence is bounded by any prescribed constant \(H_*>1\). 

A July 2026 paper by Damle explicitly treats that counterexample as resolving the open question negatively and shows that **Bischof-Stewart pivoting**, a modest modification of the practical pivot rule, does satisfy strong rank-revealing guarantees on orthonormal-row matrices. 

This makes the project unusually well suited to the style of your Nyström work: one sharp negative theorem, one positive replacement algorithm, then exploration of the exact structural boundary between them.

# SPEC.md

## 1. Project objective

Let

\[
Q\in\mathbb R^{n\times k},
\qquad
Q^TQ=I_k,
\]

and apply standard Golub-Businger QRCP to

\[
A=Q^T\in\mathbb R^{k\times n}.
\]

At each step, QRCP selects the remaining column having largest residual Euclidean norm after projection away from previously selected columns.

After \(k\) pivots, let

\[
I_{\mathrm{QRCP}}
=
(i_1,\ldots,i_k)
\]

and define

\[
M(Q)=Q[I_{\mathrm{QRCP}},:].
\]

The central conditioning metric is

\[
\gamma(Q)
=
\|M(Q)^{-1}\|_2
=
\frac1{\sigma_{\min}(M(Q))}.
\]

Problem 4.3 asked whether practical QRCP forces a bound comparable to

\[
\sqrt{k(n-k+1)}.
\]

This is false.

The existing counterexample proves something substantially stronger: for every

\[
H_*>1,\qquad B>0,\qquad e\ge0,\qquad K\ge1,
\]

there are \(k\ge K\), \(n>k\), and \(Q^TQ=I\) such that

\[
\mu(Q)
=
\frac nk
\max_i\|Q(i,:)\|_2^2
<
H_*,
\]

yet

\[
\boxed{
\frac{\gamma(Q)}
{\sqrt{k(n-k+1)}}
>
Bk^e.
}
\]

Thus bounded coherence does not rescue ordinary QRCP. 

The purpose of this repository is to formalize and extend that boundary:

1. establish a clean machine-checked model of practical QRCP;
2. reproduce or independently package the orthonormal low-coherence obstruction;
3. characterize how the obstruction works;
4. formalize Bischof-Stewart pivoting as a positive comparator;
5. determine what additional static structure on \(Q\) is sufficient for ordinary QRCP;
6. establish minimal or sharp finite-dimensional failure results where possible.

## 2. Claim discipline

This repository should **not** initially claim to solve Problem 4.3.

The negative answer is prior work. The Iteris paper states that the open question is answered negatively and reports an accompanying Lean verification. 

Accordingly, any reproduction of the existing obstruction should be described as:

> Independent Lean formalization, repackaging, or extension of the bounded-coherence QRCP obstruction resolving Simons Problem 4.3.

The genuinely new contribution should come from sharpness, minimality, rescue conditions, or comparison with modified pivoting.

## 3. Exact QRCP model

Define QRCP independently of a particular Householder implementation.

Given selected indices

\[
S_j=\{i_1,\ldots,i_j\},
\]

define the residual score of an unselected column \(a_i\) by

\[
r_j(i)
=
\|(I-P_{S_j})a_i\|_2^2,
\]

where \(P_{S_j}\) is the orthogonal projector onto

\[
\operatorname{span}\{a_{i_1},\ldots,a_{i_j}\}.
\]

QRCP chooses

\[
i_{j+1}\in
\arg\max_{i\notin S_j} r_j(i).
\]

A deterministic tie rule must be part of the definition.

For finite index type `Fin n`, use the least maximizing index unless the source construction requires another explicit convention.

The abstract QRCP selector should be proved equivalent to the diagonal-pivot rule in the classical pivoted QR factorization.

## 4. Orthonormal-row identities

When

\[
Q^TQ=I,
\qquad
A=Q^T,
\]

the columns of \(A\) are the rows of \(Q\).

Their squared norms are leverage scores:

\[
\ell_i=\|Q(i,:)\|_2^2.
\]

They satisfy

\[
\sum_{i=1}^n\ell_i=k.
\]

Define coherence

\[
\boxed{
\mu(Q)
=
\frac nk\max_i\ell_i.
}
\]

Then

\[
1\le\mu(Q)\le\frac nk.
\]

Formalize these identities early.

They are essential for stating clearly why the obstruction is stronger than merely constructing a pathological high-leverage row.

## 5. Baseline desired bound

Define

\[
b(n,k)
=
\sqrt{k(n-k+1)}.
\]

This is the reference scale against which practical QRCP is judged.

Define the normalized failure ratio

\[
\boxed{
R(Q)
=
\frac{\|M(Q)^{-1}\|_2}
{\sqrt{k(n-k+1)}}.
}
\]

The original optimistic conjecture was essentially that \(R(Q)\) might remain bounded by a modest polynomial or perhaps even a constant-scale factor on orthonormal-row matrices.

The existing obstruction proves much more than \(R(Q)>1\):

\[
\forall e\ge0,\ \forall B>0,
\qquad
R(Q)>Bk^e
\]

for some bounded-coherence orthonormal-row instance. 

## 6. Obstruction theorem baseline

The first major theorem to expose should mirror the existing result.

> **Theorem O1, bounded-coherence QRCP obstruction.**  
> For every \(H_*>1\), \(B>0\), \(e\ge0\), and \(K\ge1\), there exist \(k\ge K\), \(n>k\), and
>
> \[
> Q\in\mathbb R^{n\times k}
> \]
>
> such that
>
> \[
> Q^TQ=I,
> \qquad
> \mu(Q)<H_*,
> \]
>
> QRCP selects a nonsingular \(k\times k\) row block \(M(Q)\), and
>
> \[
> \frac{\|M(Q)^{-1}\|_2}
> {\sqrt{k(n-k+1)}}
> >
> Bk^e.
> \]

This theorem should be explicitly attributed to Chen-Liu-He-Dong rather than presented as a new theorem of this repository. 

## 7. Anatomy of the obstruction

The repository should formalize the counterexample modularly rather than as one enormous theorem.

The construction described in the paper has the form

\[
A=
\begin{pmatrix}
R_+ & X & F & G
\end{pmatrix},
\qquad
Q=A^T.
\]

The key selected block is

\[
R_+
=
\begin{pmatrix}
R_\beta & z\\
0 & \eta_p
\end{pmatrix}.
\]

The upper-triangular block \(R_\beta\) is engineered so that:

1. QRCP is forced to select its columns;
2. local residual norms look favorable;
3. back-substitution through \(R_\beta^{-1}z\) produces enormous amplification.

The remaining columns complete

\[
AA^T=I
\]

without becoming attractive enough for QRCP to pivot on them. 

The formal proof should therefore be split into:

### O1. Pivot-forcing lemma

Prove QRCP chooses exactly the prescribed ordered columns.

### O2. Orthogonal-completion lemma

Prove

\[
AA^T=I.
\]

### O3. Conditioning-growth lemma

Produce an explicit lower bound on

\[
\|R_+^{-1}\|_2.
\]

### O4. Coherence lemma

Prove

\[
\mu(Q)<H_*.
\]

### O5. Scaling lemma

Show that the conditioning growth dominates

\[
Bk^e\sqrt{k(n-k+1)}
\]

for sufficiently large \(k\).

Then assemble them into O1.

## 8. The mathematical mechanism to isolate

The most interesting abstraction is not the concrete matrix.

It is this failure mechanism:

\[
\boxed{
\text{large residual pivot}
\not\Rightarrow
\text{controlled growth of the inverse selected block}.
}
\]

Standard Golub-Businger QRCP optimizes only

\[
\|Me_j\|_2^2
\]

at each stage.

It ignores the already accumulated interpolation vector

\[
R_{11}^{-1}R_{12}e_j.
\]

That missing quantity is precisely what Bischof-Stewart pivoting incorporates. Damle writes the modified selection criterion as minimizing

\[
\boxed{
\frac{
1+\|R_{11}^{-1}R_{12}e_j\|_2^2
}{
\|Me_j\|_2^2
}.
}
\]

Moreover, adjoining that pivot changes the inverse Frobenius norm by exactly this quantity:

\[
\|\widehat R_{11}^{-1}\|_F^2
=
\|R_{11}^{-1}\|_F^2
+
\frac{
1+\|R_{11}^{-1}R_{12}e_j\|_2^2
}{
\|Me_j\|_2^2
}.
\] 


This identity should be one of the central Lean lemmas in the repository.

## 9. Positive comparator: Bischof-Stewart pivoting

Implement the modified pivot rule.

At stage \(j\), choose the candidate minimizing

\[
s_j(i)
=
\frac{
1+\|R_{11}^{-1}R_{12}e_i\|_2^2
}{
\|Me_i\|_2^2
}.
\]

At the first step, this reduces to choosing the largest column norm.

Damle proves that on matrices with orthonormal rows this strategy produces a strong rank-revealing factorization, and develops a randomized variant with the same theoretical guarantees. 

This gives the project a valuable paired result:

\[
\boxed{
\text{Golub-Businger QRCP fails}
}
\]

versus

\[
\boxed{
\text{Bischof-Stewart pivoting succeeds}.
}
\]

## 10. Headline comparative theorem

A strong project-level theorem should ultimately state something conceptually like:

> There exist bounded-coherence orthonormal-row matrices on which Golub-Businger QRCP produces arbitrarily poor rank revelation, yet the Bischof-Stewart rule applied to the same structural class retains polynomial strong rank-revealing guarantees.

The exact quantitative Bischof-Stewart statement should follow Damle's theorem rather than inventing a simplified bound.

The important intellectual point is that the failure is not intrinsic to:

- greedy selection;
- QR factorization;
- orthonormal-row structure;
- or low coherence.

It is specifically tied to the **local pivot score used by standard QRCP**.

## 11. Minimal-dimension program

The asymptotic obstruction establishes arbitrarily severe failure, but a natural formal research question remains:

\[
\boxed{
\text{What is the smallest }(k,n)\text{ where standard QRCP violates the benchmark?}
}
\]

Run exact searches for

\[
k=1,2,3,4,\ldots
\]

on structured rational/algebraic families.

Questions:

1. Is the benchmark always satisfied for \(k\le2\)?
2. What is the smallest \(k\) admitting any orthonormal-row counterexample?
3. What is the smallest \(n\) for that \(k\)?
4. What if coherence is constrained by
   \[
   \mu(Q)\le2?
   \]
5. What if all leverage scores are equal?

A small exact counterexample would complement the asymptotic family in the same way the \(3\times3\) SDD witness complements the Nyström theorem.

## 12. Equal-leverage boundary

Bounded coherence is insufficient.

A much stronger natural condition is

\[
\boxed{
\|Q(i,:)\|_2^2=\frac kn
\quad\forall i.
}
\]

This means every row has exactly equal leverage.

Call such a matrix an equal-norm Parseval frame.

This should be one of the first new conjectural boundaries tested.

### Conjecture E1

Does standard QRCP satisfy a polynomial rank-revealing bound on equal-norm Parseval frames?

Possible outcomes:

1. prove a polynomial bound;
2. construct an equal-leverage obstruction;
3. determine an intermediate sufficient condition.

This is materially stronger than bounded coherence and is not ruled out merely by the known obstruction.

## 13. Incoherence beyond leverage

Another candidate structural condition is pairwise row coherence:

\[
|\langle q_i,q_j\rangle|
\le
\rho
\|q_i\|\,\|q_j\|.
\]

Study combinations such as:

\[
\|q_i\|^2=\frac kn,
\qquad
|\langle q_i,q_j\rangle|
\le
\frac{C}{\sqrt{k}}.
\]

Potential structural classes include:

- unit-norm tight frames;
- equiangular tight frames;
- random Haar/Stiefel frames;
- subsampled Fourier frames;
- Hadamard frames;
- bounded-RIP frames.

The question is not whether QRCP can fail somewhere in each class numerically, but whether the structural assumptions control the missing inverse-growth term.

## 14. Dynamic sufficient condition

The exact Bischof-Stewart identity suggests an immediate dynamic characterization.

Define

\[
c_j(i)
=
\|R_{11}^{-1}R_{12}e_i\|_2.
\]

If standard QRCP happens to satisfy

\[
c_j(i_{\mathrm{QRCP}})
\le C
\]

at every pivot, then the inverse Frobenius growth is controlled.

Formalize a theorem of the form:

> If a Golub-Businger QRCP trajectory satisfies
>
> \[
> \|R_{11}^{-1}R_{12}e_{i_j}\|_2\le C
> \]
>
> at every selected pivot, then \(\|R_{11}^{-1}\|\) admits an explicit polynomial bound.

This theorem is almost certainly easier than finding a static matrix condition and provides the bridge:

\[
\text{static matrix structure}
\Rightarrow
\text{dynamic interpolation control}
\Rightarrow
\text{rank-revealing QRCP}.
\]

The real research problem becomes the first implication.

## 15. Average-case question

The word **typically** in Problem 4.3 deserves separate treatment.

Worst-case failure does not imply practical QRCP is usually poor.

Define a random-frame model:

\[
Q\sim\operatorname{Haar}(\mathrm{St}(n,k)).
\]

Measure

\[
R(Q)
=
\frac{\|M(Q)^{-1}\|_2}
{\sqrt{k(n-k+1)}}.
\]

Study its empirical and theoretical distribution.

Questions:

\[
\mathbb E R(Q)?
\]

\[
\Pr(R(Q)>C)?
\]

\[
\Pr(R(Q)>k^\alpha)?
\]

This could produce a meaningful interpretation of “typically used in practice” that the original worst-case formulation does not capture.

Any theorem here should be explicitly labeled an **average-case** result rather than a repair of the worst-case conjecture.

## 16. Smoothed analysis

A second practical notion of typical behavior is perturbation stability.

Given a pathological example \(Q_0\), perturb and reorthogonalize:

\[
\widetilde Q
=
\operatorname{qf}(Q_0+\sigma G).
\]

Study whether the failure survives random perturbations.

Define the smoothed failure probability

\[
p_\sigma
=
\Pr\left[
R(\widetilde Q)>T
\right].
\]

Potential outcomes:

- the obstruction is robust;
- it disappears under very small perturbations;
- there is a phase transition in \(\sigma\).

A rigorous smoothed-analysis theorem would be a strong practical answer to the original word “typically.”

## 17. Tie sensitivity

QRCP is a deterministic algorithm only after specifying tie breaking.

Formalize:

\[
\operatorname{QRCP}(A,\tau),
\]

where \(\tau\) is a deterministic tie rule.

Study:

- whether the known obstruction has strict pivot inequalities;
- whether failure requires ties;
- whether all admissible tie rules fail;
- stability of the pivot path under perturbations.

A strong counterexample should ideally use strict inequalities throughout.

The existing construction is explicitly designed to force the intended pivot sequence rather than depend on accidental ties. 

## 18. Finite-precision QRCP

Practical QRCP does not use exact residual norms indefinitely.

Implement both:

1. exact recomputation;
2. LAPACK-style downdated column norm estimates.

Study whether norm downdating can:

- worsen pathological behavior;
- unexpectedly rescue a pivot path;
- create new failure modes.

This is an application-layer question and should remain separate from the exact mathematical theorem.

## 19. Computational census

Build generators for:

```text
haar_stiefel
equal_leverage_frame
hadamard_frame
fourier_frame
equiangular_frame
iteris_obstruction
perturbed_obstruction
random_tight_frame
```

For every instance run:

```text
Golub-Businger QRCP
Bischof-Stewart
strong RRQR
volume sampling
optimal exhaustive subset   # small dimensions only
```

Record:

\[
\sigma_{\min}(M),
\]

\[
\|M^{-1}\|_2,
\]

\[
\|M^{-1}\|_F,
\]

\[
|\det M|,
\]

\[
\mu(Q),
\]

and

\[
R(Q).
\]

Record the full pivot trajectory, including at every stage:

\[
\|Me_j\|_2^2
\]

and

\[
\|R_{11}^{-1}R_{12}e_j\|_2^2.
\]

This lets experiments reveal exactly when ordinary QRCP diverges from Bischof-Stewart.

## 20. Exact witness pipeline

Follow the same methodology as the Nyström project:

```text
floating-point search
→
high-precision confirmation
→
symbolic/rational reconstruction
→
independent exact checker
→
Lean theorem
```

A numerical example is never a counterexample until the QRCP pivot path and final inequality are certified exactly.

## 21. Lean architecture

Suggested layout:

```text
QRCPStructureBoundary/
  Definitions.lean
  OrthonormalRows.lean
  Leverage.lean
  ProjectionResidual.lean

  QRCP/
    Definitions.lean
    Factorization.lean
    PivotRule.lean
    TieBreaking.lean
    SelectedBlock.lean
    Conditioning.lean

  BischofStewart/
    Definitions.lean
    InverseGrowth.lean
    OrthonormalRows.lean
    RankReveal.lean

  Obstruction/
    TriangularChain.lean
    PivotForcing.lean
    Completion.lean
    Coherence.lean
    Growth.lean
    Main.lean

  Minimality/
    RankOne.lean
    RankTwo.lean
    SmallInstances.lean

  Structure/
    EqualLeverage.lean
    PairwiseCoherence.lean
    DynamicControl.lean

  AverageCase/
    Definitions.lean

  Computable.lean
  SmallInstanceChecks.lean
  Theorems.lean
  MathlibReady.lean
```

The existing obstruction proof should not contaminate the generic QRCP API with construction-specific definitions.

## 22. Core Lean theorem targets

Foundational:

```lean
leverage_sum_of_orthonormalCols
one_le_coherence
qrcp_pivot_max_residual
selectedBlock_eq_qrcpRows
```

QRCP/Bischof-Stewart algebra:

```lean
inverseFrobenius_sq_pivot_update
bischofStewart_score_eq_inverse_growth
```

Prior obstruction:

```lean
exists_qrcp_bad_of_orthonormalRows
exists_qrcp_bad_of_boundedCoherence
```

Comparative result:

```lean
qrcp_not_uniformly_polynomial_rankRevealing
```

Potential new structural results:

```lean
qrcp_inverse_bound_of_dynamicControl
qrcp_good_of_equalLeverage   -- only if proved
```

Never use theorem names claiming the equal-leverage result before it exists.

## 23. Python package

Package name:

```text
qrcpstudy
```

API:

```python
from qrcpstudy import (
    qrcp,
    bischof_stewart,
    strong_rrqr,
    volume_sample,
    optimal_subset,
    rrqr_certificate,
    coherence,
)
```

Example:

```python
result = qrcp(Q.T)

result.indices
result.pivots
result.selected_block
result.inverse_norm
result.normalized_ratio
```

Diagnostic mode:

```python
result.trace
```

where every trace element contains:

```text
candidate residual norms
selected residual norm
interpolation growth
Bischof-Stewart score
smallest selected singular value
```

## 24. Exact computational implementation

For small rational matrices, implement exact QRCP without square roots where possible.

Compare squared residual norms using Gram determinant or Schur-complement identities.

This permits exact certification of the pivot ordering using rational arithmetic.

Only take square roots when presenting final numerical conditioning quantities.

Where spectral norm is hard to certify exactly, use:

- explicit inverse-vector lower bounds;
- Frobenius bounds;
- determinant/singular-value inequalities;
- algebraic-number computation if essential.

## 25. Minimality success criteria

The repository should aim to answer at least one finite sharpness question.

Possible target:

> Standard QRCP satisfies the reference conditioning inequality for every orthonormal-row instance with \(k\le2\), but fails at \(k=3\).

Do not assume this is true.

It is a computational conjecture until proved.

A result of this form would add meaningful information not contained in the asymptotic obstruction.

## 26. Structural rescue success criteria

The principal new-math milestone should be one of:

### A. Equal-leverage positive theorem

Prove ordinary QRCP has polynomial rank-revealing guarantees on equal-norm Parseval frames.

### B. Equal-leverage obstruction

Extend the known counterexample all the way to

\[
\mu(Q)=1.
\]

That would show even perfectly uniform leverage is insufficient.

### C. Stronger structural boundary

Identify a meaningful static condition \(\mathcal P(Q)\) such that

\[
\mathcal P(Q)
\Rightarrow
\text{QRCP has polynomial rank revelation},
\]

and show the known obstruction violates \(\mathcal P\).

Any of these would constitute a strong continuation of Problem 4.3.

## 27. Bischof-Stewart formalization milestone

Formally prove the exact inverse-growth identity

\[
\|\widehat R_{11}^{-1}\|_F^2
=
\|R_{11}^{-1}\|_F^2
+
\frac{
1+\|R_{11}^{-1}R_{12}e_j\|_2^2
}{
\|Me_j\|_2^2
}.
\]

Then prove that Bischof-Stewart selects the candidate minimizing the incremental inverse-growth term.

This is conceptually very important.

It explains, in one formula, why the two greedy algorithms differ:

\[
\text{QRCP:
maximize immediate residual}
\]

versus

\[
\text{Bischof-Stewart:
minimize future conditioning damage}.
\]

Damle's 2026 result shows that this difference is enough to recover strong rank-revealing behavior on orthonormal rows. 

## 28. Relation to Problem 4.1

Keep this repository narrower than the proposed Problem 4.1 project.

Problem 4.1 asks:

\[
\text{What algorithms work under what structure?}
\]

This project asks:

\[
\text{Why does ordinary QRCP fail, and what minimal change rescues it?}
\]

The repositories may share mathematical concepts, but should not become tightly coupled.

Potential reusable common abstractions can later be upstreamed or extracted.

## 29. Verification

CI should run:

```bash
lake build
lake lint
lake test
rg '\bsorry\b' --glob '*.lean'
python -m pytest
```

plus blueprint declaration checks if the project uses the workflow we discussed.

Headline theorem axioms should be audited explicitly.

Tests should include:

- exact QRCP pivot order on certified examples;
- QRCP vs Householder implementation;
- leverage sum;
- coherence;
- orthonormal completion;
- obstruction growth;
- bounded-coherence condition;
- Bischof-Stewart inverse-growth identity;
- QRCP and Bischof-Stewart agreement on benign instances;
- divergence on pathological instances;
- dense floating point vs exact small-instance selector.

## 30. Documentation

Use:

```text
README.md
SPEC.md
FINDINGS.md
RESEARCH.md
APPLICATION.md
MATHLIB.md
blueprint/
```

`FINDINGS.md` should make the core lesson accessible:

> QRCP chooses the column that looks best locally. The counterexample arranges for those locally attractive choices to build an increasingly ill-conditioned basis. Bischof-Stewart explicitly penalizes that accumulated conditioning damage.

That is the conceptual story of the project.

## 31. Minimum publishable outcome

Since the original question already has a negative answer, merely reproducing the obstruction would not be enough for a strong new project.

The minimum worthwhile outcome should contain:

1. a clean independent Lean API for QRCP;
2. a formally verified reproduction or integration of the bounded-coherence obstruction;
3. the Bischof-Stewart inverse-growth identity;
4. a formal positive theorem for modified pivoting, or a substantial portion of Damle's orthonormal-row argument;
5. an exact small-instance/minimality census;
6. a systematic investigation of equal leverage or another stronger structural condition.

## 32. Strongest possible outcome

The ideal final result would be a **phase boundary for greedy QR pivoting**:

\[
\boxed{
\begin{array}{c}
Q^TQ=I + \text{bounded coherence}
\\[2mm]
\Downarrow
\\
\text{ordinary QRCP may fail arbitrarily badly}
\end{array}
}
\]

but

\[
\boxed{
\begin{array}{c}
Q^TQ=I + \mathcal P
\\[2mm]
\Downarrow
\\
\text{ordinary QRCP is polynomially rank revealing}
\end{array}
}
\]

and, without \(\mathcal P\),

\[
\boxed{
\text{Bischof-Stewart remains strongly rank revealing}.
}
\]

That would turn Problem 4.3 from a binary yes/no question into a substantially more informative characterization of **which information a practical greedy pivot rule must use to guarantee rank revelation**.

## Recommended first attack

I would start with **Bischof-Stewart vs Golub-Businger at the level of one pivot**.

Formalize

\[
\|\widehat R_{11}^{-1}\|_F^2
-
\|R_{11}^{-1}\|_F^2
=
\frac{
1+\|R_{11}^{-1}R_{12}e_j\|_2^2
}{
\|Me_j\|_2^2
}.
\]

Then build a tiny exact example where:

- Golub-Businger chooses candidate \(a\), since it has the largest residual;
- Bischof-Stewart chooses candidate \(b\);
- \(a\) causes much larger inverse growth.

That gives you the entire project in miniature.

From there, attack the equal-leverage question computationally. The existing negative theorem already kills **orthonormal rows + bounded coherence** by an arbitrarily large polynomial factor.  So the next obvious line in the sand is

\[
\boxed{\mu(Q)=1.}
\]

If ordinary QRCP still fails there, that would be a particularly clean extension of the known result. If it does not, you may have found exactly the stronger structural assumption Problem 4.1/4.3 were looking for.
