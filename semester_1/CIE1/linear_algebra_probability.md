# Linear Algebra and Probability Theory - CIE 1 Study Book

M.Tech CSE · Semester 1 · Course MMA211TB (4 credits)
**CIE 1 scope:** Unit I (Vector spaces and linear transformations) and Unit IV, first part (Random variables: pmf, pdf, CDF).

## Sources

| Tag | Source | Type |
|---|---|---|
| [FN-VS], [FN-SS], [FN-LD], [FN-LT] | Facilitator notes *Linear Algebra II*: `LinAlg2-vs.pdf` (vector spaces), `LinAlg2-ss.pdf` (subspaces), `LinAlg2-ld,b,d.pdf` (dependence, basis, dimension), `LinAlg2-lt.pdf` (linear transformations). p. = PDF page. | Facilitator |
| [FN-4S p. N] | Facilitator handwritten notes `Four Fundamental Subspace.pdf`, PDF page N | Facilitator |
| [QL p. N] | Facilitator notes `Random variables quicklrn notes.pdf`, PDF page N | Facilitator |
| [RV ...] | Facilitator notes `RandomVariable.pdf`; DRV-k / CRV-k = discrete / continuous problem k | Facilitator |
| [Hef ...] | J. Hefferon, *Linear Algebra*, 4th ed. (2020), GNU FDL / CC BY-SA, printed page. Free replacement for Lay and Strang (not free). | Textbook |

All files are in `semester_1/resources/linear_algebra_probability/`. All numbers in the worked problems were checked with exact fraction arithmetic. Where a facilitator note has a slip, the book says so and gives the checked value.

## Contents

- Part I - Unit I: Vector Spaces and Linear Transformations
  - [1. Vector spaces](#1-vector-spaces) · [2. Subspaces](#2-subspaces) · [3. Linear combination and span](#3-linear-combination-and-span) · [4. Linear dependence and independence](#4-linear-dependence-and-independence) · [5. Basis and dimension](#5-basis-and-dimension) · [6. The four fundamental subspaces](#6-the-four-fundamental-subspaces) · [7. Linear transformations](#7-linear-transformations) · [8. Range, null space and the rank-nullity theorem](#8-range-null-space-and-the-rank-nullity-theorem) · [9. Matrix of a linear transformation](#9-matrix-of-a-linear-transformation)
- Part II - Unit IV: Random Variables
  - [10. Random variables](#10-random-variables) · [11. Discrete RV: pmf and CDF](#11-discrete-random-variable-pmf-and-cdf) · [12. Continuous RV: pdf and CDF](#12-continuous-random-variable-pdf-and-cdf) · [13. Mean and variance](#13-mean-and-variance-brief)
- [CIE practice paper](#cie-practice-paper) · [Revision appendix](#revision-appendix)

## Coverage map

Depth: **Core** = full theory, method and problems. **Brief** = definitions and key facts only.

| Syllabus topic | Sec. | Depth | Main source |
|---|---|---|---|
| Vector spaces | 1 | Core | FN-VS, Hef Sec. Two.I.1 |
| Subspaces | 2 | Core | FN-SS, Hef Sec. Two.I.2 |
| Span (spanning sets) | 3 | Core | FN-LD, Hef Sec. Two.I.2 |
| Linear independence | 4 | Core | FN-LD, Hef Sec. Two.II |
| Basis and dimension | 5 | Core | FN-LD, Hef Sec. Two.III |
| Four fundamental subspaces | 6 | Core | FN-4S, Hef Sec. Two.III.3 |
| Linear transformations | 7 | Core | FN-LT, Hef Sec. Three.II.1 |
| Rank-nullity theorem | 8 | Core | FN-LT, Hef Sec. Three.II.2 |
| Matrix representation | 9 | Core | FN-LT, Hef Sec. Three.III.1 |
| Random variables, discrete and continuous | 10 | Core | QL, RV |
| pmf and CDF (discrete) | 11 | Core | QL, RV |
| pdf and CDF (continuous) | 12 | Core | QL, RV |
| Mean and variance | 13 | Brief | QL, RV |
| Binomial, Poisson, Uniform, Normal | - | Not in CIE 1 | Facilitator told the class (2026-12-07) that CIE 1 has no distributions |

---

# Part I - Unit I: Vector Spaces and Linear Transformations

## 1. Vector Spaces

> **Key idea:** a vector space is a set where you can add two members and scale a member by a number, and the result always stays in the set.

### 1.1 Concept

In school, a vector is an arrow. In linear algebra, a **vector** is any object that we can **add** and **multiply by a scalar**. Polynomials, matrices and functions are vectors too. Hefferon says that a vector space is "a collection in which any linear combination is sensible". [Hef Sec. Two.I.1, p. 88]

The scalars come from a **field F**. In this course F is almost always **ℝ** (real numbers). Sometimes it is **ℚ** (rationals) or **ℂ** (complex numbers). We write **V(F)** for "V is a vector space over F".

### 1.2 Definition

Let V be a nonempty set and F a field. For every α, β ∈ V a **sum α + β** is defined, and for every c ∈ F a **scalar product c·α** is defined. V is a **vector space over F** if these axioms hold for all α, β, γ ∈ V and all c, c′ ∈ F: [FN-VS p. 1; Hef Def. Two.I.1.1, p. 84]

```
Addition
  Closure         α + β ∈ V
  Associative     (α + β) + γ = α + (β + γ)
  Identity        α + 0 = 0 + α = α
  Inverse         α + (−α) = 0
  Commutative     α + β = β + α

Scalar multiplication
  Closure         c·α ∈ V
  Distributive    c·(α + β) = c·α + c·β
  Distributive    (c + c′)·α = c·α + c′·α
  Associative     (c·c′)·α = c·(c′·α)
  Unit            1·α = α            (1 = unit element of F)
```

| Symbol | Name | Meaning |
|---|---|---|
| V | vector space | the set of vectors |
| F | field of scalars | ℝ, ℚ or ℂ |
| α, β, γ | vectors | members of V |
| c, c′ | scalars | members of F |
| 0 | zero vector | additive identity of V |
| −α | additive inverse | the vector with α + (−α) = 0 |

The five addition axioms say that **(V, +) is an abelian group**. The scalar axioms connect the scalars with the vectors.

**Facts that hold in every vector space:** 0·α = 0, (−1)·α = −α, and c·0 = 0. [Hef Lemma Two.I.1.16, p. 92]

### 1.3 Standard examples

| Space | Members | Operations | Dimension (Sec. 5) |
|---|---|---|---|
| Vₙ(F) = Fⁿ, for example ℝ², ℝ³ | n-tuples (x₁, ..., xₙ) | componentwise | n |
| Pₙ | polynomials a₀ + a₁x + ... + aₙxⁿ of degree ≤ n, with the zero polynomial | add coefficients | n + 1 |
| M₂ₓ₂ | 2 × 2 matrices | entrywise | 4 |
| functions on an interval | f(x) | (f + g)(x) = f(x) + g(x) | infinite |

[FN-VS p. 1-3; Hef Sec. Two.I.1, p. 88-90]

### 1.4 Method: "Show that V is a vector space"

1. Take general members α, β, γ and scalars c, c′. Write them with components.
2. Check **closure** first. If closure fails, stop: V is not a vector space.
3. Find the **zero vector** and the **inverse** explicitly. With unusual operations, they are not the usual 0 and −α.
4. Check the other axioms one by one. For the usual operations, one line each is enough ("addition of real numbers is commutative").

### 1.5 Worked problems

```
PROBLEM 1.1                                            [FN-VS p. 3]
V = {a + b√2 | a, b ∈ ℚ}, usual addition and multiplication.
Show that V is a vector space over ℚ.

Given   α = a₁ + b₁√2,  β = a₂ + b₂√2,  c ∈ ℚ
Show    the 9 axioms

→ Closure:    α + β = (a₁ + a₂) + (b₁ + b₂)√2, rational parts  →  α + β ∈ V
              c·α = (c a₁) + (c b₁)√2, rational parts         →  c·α ∈ V
→ Identity:   0 = 0 + 0·√2 ∈ V
→ Inverse:    −α = −a₁ − b₁√2 ∈ V
→ Others:     associative, commutative, distributive laws and 1·α = α
              hold because they hold for real numbers

Answer  V is a vector space over ℚ.
Note    Over ℝ it is NOT a vector space: √2·(1) = √2 is fine, but
        π·1 = π is not of the form a + b√2 with a, b rational.
```

```
PROBLEM 1.2   (unusual operations)                     [FN-VS p. 4]
V = ℝ⁺ (positive real numbers). Define
        α ⊕ β = αβ          (the "sum" is the product)
        c ⊙ α = α^c         (the "scalar product" is a power), c ∈ ℝ.
Show that V is a vector space over ℝ.

→ Closure:        αβ > 0 and α^c > 0, so both results stay in ℝ⁺
→ Associative:    (α ⊕ β) ⊕ γ = (αβ)γ = α(βγ) = α ⊕ (β ⊕ γ)
→ Identity:       α ⊕ e = αe = α  →  e = 1      (the "zero vector" is the number 1)
→ Inverse:        α ⊕ α′ = αα′ = 1  →  α′ = 1/α
→ Commutative:    α ⊕ β = αβ = βα = β ⊕ α
→ Distributive:   c ⊙ (α ⊕ β) = (αβ)^c = α^c β^c = (c ⊙ α) ⊕ (c ⊙ β)
→ Distributive:   (c + c′) ⊙ α = α^(c + c′) = α^c α^c′ = (c ⊙ α) ⊕ (c′ ⊙ α)
→ Associative:    (cc′) ⊙ α = α^(cc′) = (α^c′)^c = c ⊙ (c′ ⊙ α)
→ Unit:           1 ⊙ α = α¹ = α

Answer  ℝ⁺ is a vector space over ℝ. Zero vector = 1, inverse of α = 1/α.
```

> **Trap:** with unusual operations, the zero vector is **not** 0. Find it from α ⊕ e = α. Here e = 1.

> **Trap:** the set of polynomials of degree **exactly** n is **not** a vector space. The sum of two degree-3 polynomials can have degree 2 (Problem 2.4). Use "degree **at most** n, with the zero polynomial".

---

## 2. Subspaces

> **Key idea:** a subspace is a smaller vector space inside a bigger one, with the same operations. We test it with two closures, not nine axioms.

### 2.1 Concept

A nonempty subset W of a vector space V(F) is a **subspace** of V if W is itself a vector space over F **under the same operations** as V. [FN-SS p. 1; Hef Def. Two.I.2.1, p. 96]

Every V has two **trivial (improper) subspaces**: **{0}** and **V** itself. Any other subspace is a **proper subspace**. [FN-SS p. 1]

Most axioms (associative, commutative, distributive) are inherited from V automatically. Only **closure** can fail. This gives the subspace test.

### 2.2 The subspace test

```
Theorem (two-step test)
W ≠ ∅, W ⊆ V(F) is a subspace of V   ⟺   α, β ∈ W         ⇒  α + β ∈ W
                                     and  c ∈ F, α ∈ W    ⇒  c·α ∈ W

Theorem (one-step test)
W ≠ ∅ is a subspace   ⟺   c₁α + c₂β ∈ W  for all α, β ∈ W and c₁, c₂ ∈ F
```

[FN-SS p. 1; Hef Lemma Two.I.2.9, p. 98]

**Fast reject (zero check):** every subspace contains the zero vector, because 0·α = 0 must be in W. If **0 ∉ W**, W is **not** a subspace. If 0 ∈ W, you still must check closure.

### 2.3 Figure: all subspaces of ℝ³

![Fig 2.1 - Subspaces of R3](img/lap_hef_subspaces_r3.png)
*Fig. 2.1 - The subspaces of ℝ³, in levels. Source: Hefferon, Linear Algebra 4e, Ex. Two.I.2.19, p. 102.*

**How to read it:** the top is ℝ³ (spanned by three vectors). The next level holds **planes through the origin** (spanned by two vectors). The level below holds **lines through the origin** (one vector). The bottom is the **trivial subspace {0}**. A line joins two subspaces when one is inside the other. The "···" means there are infinitely many planes and lines. So a subspace of ℝ³ has dimension 0, 1, 2 or 3, and it **always passes through the origin**.

### 2.4 Method: "Is W a subspace of V?"

1. **Zero check.** Is 0 in W? If no → not a subspace. Stop.
2. Take two **general** members α, β of W. Write the condition each one satisfies.
3. Take general scalars c₁, c₂. Show that c₁α + c₂β satisfies the same condition.
4. To **disprove**, give **one numeric counterexample** (two members whose sum leaves W, or a scalar multiple that leaves W).
5. Alternative: **parametrize** W as all linear combinations of fixed vectors. Then W is a span, and a span is always a subspace (Sec. 3).

### 2.5 Worked problems

```
PROBLEM 2.1                                            [FN-SS p. 1]
Show that W = {(x₁, x₂, x₃) | x₁ + x₂ + x₃ = 0} is a subspace of V₃(ℝ).

Given   α = (x₁, x₂, x₃) ∈ W  →  x₁ + x₂ + x₃ = 0
        β = (y₁, y₂, y₃) ∈ W  →  y₁ + y₂ + y₃ = 0
Use     one-step test: show c₁α + c₂β ∈ W

Step 1  c₁α + c₂β = (c₁x₁ + c₂y₁, c₁x₂ + c₂y₂, c₁x₃ + c₂y₃)
Step 2  Sum of its components
        = c₁(x₁ + x₂ + x₃) + c₂(y₁ + y₂ + y₃)
        = c₁·0 + c₂·0 = 0
Step 3  So c₁α + c₂β satisfies the condition of W.

Answer  W is a subspace of V₃(ℝ). (It is a plane through the origin.)
```

```
PROBLEM 2.2   (subspace of functions)                  [FN-SS p. 1]
V = all real functions on [0, 1]. W = {f | 2f(0) = f(1)}. Is W a subspace?

Given   f₁, f₂ ∈ W  →  2f₁(0) = f₁(1),  2f₂(0) = f₂(1);   c ∈ ℝ

Step 1  Addition:
        2(f₁ + f₂)(0) = 2f₁(0) + 2f₂(0) = f₁(1) + f₂(1) = (f₁ + f₂)(1)
        So f₁ + f₂ ∈ W.
Step 2  Scalar multiplication:
        2(c f₁)(0) = c·2f₁(0) = c·f₁(1) = (c f₁)(1)
        So c f₁ ∈ W.

Answer  W is a subspace of V.
```

```
PROBLEM 2.3   (not a subspace: counterexample)         [FN-SS p. 1]
Is W = {(x₁, x₂, x₃) | x₁² + x₂² + x₃² ≤ 1} (the unit ball) a subspace of V₃(ℝ)?

Step 1  α = (1, 0, 0):  1² + 0² + 0² = 1 ≤ 1,  so α ∈ W
        β = (0, 1, 0):  0² + 1² + 0² = 1 ≤ 1,  so β ∈ W
Step 2  α + β = (1, 1, 0):  1² + 1² + 0² = 2 > 1,  so α + β ∉ W

Answer  W is not closed under addition. W is NOT a subspace.
Note    0 ∈ W here, so the zero check alone does not decide. You need the
        counterexample.
```

```
PROBLEM 2.4   (not a subspace: degree drops)           [FN-SS p. 2]
Is W = {polynomials of degree exactly 3} a subspace of all polynomials?

Step 1  f₁(x) =  3x³ − 4x² + 2x + 1  ∈ W
        f₂(x) = −3x³ + 3x² + 2x + 5  ∈ W
Step 2  f₁ + f₂ = −x² + 4x + 6, which has degree 2, so f₁ + f₂ ∉ W

Answer  W is NOT a subspace. (Also: the zero polynomial is not in W.)
```

```
PROBLEM 2.5   (parametrize method)                     [Hef Ex. Two.I.2.11, p. 99]
Show that S = {(x, y, z) | x − 2y + z = 0} is a subspace of ℝ³.

Step 1  Solve for the leading variable:  x = 2y − z,  with y, z free
Step 2  (x, y, z) = (2y − z, y, z) = y·(2, 1, 0) + z·(−1, 0, 1)
Step 3  S = { y·(2, 1, 0) + z·(−1, 0, 1) | y, z ∈ ℝ } = span{(2, 1, 0), (−1, 0, 1)}

Answer  S is a span, so S is a subspace.
Bonus   {(2, 1, 0), (−1, 0, 1)} is a basis of S, and dim S = 2 (Sec. 5).
```

**Common non-subspaces of ℝ² and ℝ³ (one reason each):**

| Set | Why not a subspace |
|---|---|
| plane or line **not through the origin** (x + y + z = 1) | 0 ∉ W |
| first quadrant {(x, y) \| x ≥ 0, y ≥ 0} | (−1)·(1, 1) = (−1, −1) leaves it |
| union of the x-axis and the y-axis | (1, 0) + (0, 1) = (1, 1) leaves it |
| {(x, y) \| y = x²} | (1, 1) + (1, 1) = (2, 2), but 2 ≠ 2² |

> **Trap:** the operations must be the **inherited** ones. S = {1} with 1 + 1 = 1 and r·1 = 1 is a vector space, but **not** a subspace of ℝ, because in ℝ, 1 + 1 = 2. [Hef Ex. Two.I.2.7, p. 97]

---

## 3. Linear Combination and Span

> **Key idea:** the span of a set is everything you can build from it by scaling and adding. A span is always a subspace.

### 3.1 Definitions

A **linear combination** of α₁, ..., αₙ ∈ V is any vector

```
c₁α₁ + c₂α₂ + ... + cₙαₙ ,     c₁, ..., cₙ ∈ F
```

The **linear span** L[S] (Hefferon writes [S]) of a nonempty S ⊆ V is the **set of all linear combinations of finitely many members of S**. The span of the empty set is {0}. [FN-LD p. 1; Hef Def. Two.I.2.13, p. 100]

```
L[S] = { c₁α₁ + ... + cₙαₙ | cᵢ ∈ F, αᵢ ∈ S, n any positive integer }
```

| Symbol | Name | Meaning |
|---|---|---|
| S | spanning set | the given vectors |
| L[S] or [S] or span S | linear span | all combinations of S |
| cᵢ | coefficients | scalars that build the target vector |

```
Theorem   For a nonempty S ⊆ V(F):
          L[S] is a subspace of V
          S ⊆ L[S]
          L[S] is the SMALLEST subspace of V that contains S
```

[FN-LD p. 1; Hef Lemma Two.I.2.15, p. 100]

We say **S spans V** (or S generates V) if L[S] = V.

### 3.2 Method: "Is v in span S?" or "Describe span S"

1. Write v = c₁s₁ + ... + cₖsₖ with unknown c's.
2. Match components (or polynomial coefficients, or matrix entries). This gives a linear system.
3. Reduce the system. **v ∈ span S ⟺ the system is consistent.**
4. To describe the span, keep v general. The **consistency condition** (for example 0 = a₀) is the description.

### 3.3 Worked problems

```
PROBLEM 3.1   (describe a span)                        [Hef Ex. Two.I.2.18, p. 101-102]
In P₂, describe the span of S = {3x − x², 2x}.

Step 1  a₀ + a₁x + a₂x² = c₁(3x − x²) + c₂(2x)
Step 2  Match coefficients:
          x²:        −c₁ = a₂
          x :  3c₁ + 2c₂ = a₁
          1 :          0 = a₀        ← consistency condition
Step 3  c₁ = −a₂,  c₂ = (3/2)a₂ + (1/2)a₁ : a solution exists exactly when a₀ = 0

Answer  span S = {a₁x + a₂x² | a₁, a₂ ∈ ℝ} = polynomials with no constant term.
Check   −4x + 3x²: c₁ = −3, c₂ = (3/2)(3) + (1/2)(−4) = 5/2.
        −3(3x − x²) + (5/2)(2x) = −9x + 3x² + 5x = −4x + 3x²  ✓
Note    1 + x is NOT in span S, because its constant term is 1 ≠ 0.
```

```
PROBLEM 3.2   (two sets with the same span)            [FN-LD p. 6]
α = (1, 2, 1), β = (3, 1, 5), γ = (−1, 3, −3) in V₃(ℝ).
Show that span{α, β} = span{α, β, γ}.

Step 1  Test {α, β, γ} for dependence with the determinant:
            | 1  2  1 |
            | 3  1  5 |  = 1(−3 − 15) − 2(−9 + 5) + 1(9 + 1)
            |−1  3 −3 |  = −18 + 8 + 10 = 0     → dependent
Step 2  Write γ = c₁α + c₂β:
          c₁ + 3c₂ = −1,   2c₁ + c₂ = 3,   c₁ + 5c₂ = −3
          → c₁ = 2, c₂ = −1
Step 3  γ = 2α − β, so γ ∈ span{α, β}. Adding γ adds nothing new.

Answer  span{α, β} = span{α, β, γ}.
Check   2(1, 2, 1) − (3, 1, 5) = (−1, 3, −3) = γ  ✓
```

> **Insight:** one space has many spanning sets. {3x − x², 2x} and {x, x²} span the same subspace of P₂.

---

## 4. Linear Dependence and Independence

> **Key idea:** a set is independent when no vector in it is redundant. If some vector is built from the others, the set is dependent.

### 4.1 Definitions

A set {α₁, ..., αₙ} ⊆ V(F) is **linearly dependent (LD)** if there are scalars c₁, ..., cₙ, **not all zero**, with

```
c₁α₁ + c₂α₂ + ... + cₙαₙ = 0          (a non-trivial relation)
```

It is **linearly independent (LI)** if

```
c₁α₁ + c₂α₂ + ... + cₙαₙ = 0   ⇒   c₁ = c₂ = ... = cₙ = 0     (only the trivial solution)
```

[FN-LD p. 1; Hef Lemma Two.II.1.5, p. 110]

Hefferon's equal definition: a set is independent if **no member is a linear combination of the others**. [Hef Def. Two.II.1.4, p. 109] The "c's" test is better in exams, because one computation answers the question for all vectors at once. [Hef Ex. Two.II.1.10, p. 111]

### 4.2 Quick rules

| Rule | Source |
|---|---|
| A set that contains the **zero vector** is **LD** (1·0 = 0 is a non-trivial relation) | FN-LD p. 1; Hef Ex. Two.II.1.12 |
| A single vector {α} is LI ⟺ α ≠ 0 | FN-LD p. 1 |
| Two vectors are LD ⟺ one is a scalar multiple of the other | FN-LD p. 1 |
| Three vectors in ℝ³ are LD ⟺ the determinant of the 3 × 3 matrix of their components is 0 | FN-LD p. 1 |
| A subset of an LI set is LI. A superset of an LD set is LD | Hef Lemma Two.II.1.20, p. 116 |
| If S is LI and v ∉ S, then S ∪ {v} is LI ⟺ v ∉ span S | Hef Lemma Two.II.1.15, p. 113 |
| In an n-dimensional space, **any n + 1 vectors are LD** | FN-LD p. 3 |
| The nonzero rows of an echelon form are LI | FN-LD p. 3; Hef Lemma Two.III.3.4 |

### 4.3 Method: "Are these vectors LI or LD?"

1. Write c₁v₁ + ... + cₙvₙ = 0. Match components → a homogeneous system.
2. Reduce to echelon form. Or, for **n vectors in ℝⁿ**, compute the determinant.
3. **No free variable** (det ≠ 0) → only the trivial solution → **LI**.
4. **A free variable** (det = 0) → a non-trivial solution → **LD**. Give the relation.
5. For **more vectors than components**, the set is LD at once. For a rank question, put the vectors as **rows** and reduce: rank = number of nonzero rows.

### 4.4 Worked problems

```
PROBLEM 4.1   (standard basis is LI)                   [FN-LD p. 1]
Show that e₁ = (1, 0, ..., 0), ..., eₙ = (0, ..., 0, 1) are LI in Vₙ(ℝ).

Step 1  c₁e₁ + c₂e₂ + ... + cₙeₙ = 0
Step 2  (c₁, c₂, ..., cₙ) = (0, 0, ..., 0)
Step 3  c₁ = c₂ = ... = cₙ = 0

Answer  Only the trivial solution, so {e₁, ..., eₙ} is LI.
```

```
PROBLEM 4.2   (LD with the relation)                   [FN-LD p. 1]
Show that S = {(1, 0, 1), (1, 1, 0), (−1, 0, −1)} is LD in V₃(ℝ).

Step 1  c₁(1, 0, 1) + c₂(1, 1, 0) + c₃(−1, 0, −1) = (0, 0, 0)
Step 2  Components:
          c₁ + c₂ − c₃ = 0
               c₂      = 0
          c₁      − c₃ = 0
Step 3  c₂ = 0 and c₁ = c₃.  c₃ is free. Take c₃ = 1 → c₁ = 1.

Answer  1·(1, 0, 1) + 0·(1, 1, 0) + 1·(−1, 0, −1) = (0, 0, 0)
        A non-trivial relation exists, so S is LD.
Note    Faster: (−1, 0, −1) = −1·(1, 0, 1). Two vectors are multiples.
```

```
PROBLEM 4.3   (polynomials)                            [Hef Ex. Two.II.1.7, p. 110]
Is {1 + x, 1 − x} LI in P₂?

Step 1  c₁(1 + x) + c₂(1 − x) = 0 + 0x + 0x²
Step 2  constant: c₁ + c₂ = 0
        x       : c₁ − c₂ = 0
Step 3  Add the equations: 2c₁ = 0 → c₁ = 0 → c₂ = 0

Answer  Only the trivial solution. The set is LI.
```

```
PROBLEM 4.4   (4 vectors in ℝ⁴: rank, LI subset, basis of span)   [FN-LD p. 4]
v₁ = (1, 1, 2, 4), v₂ = (2, −1, −5, 2), v₃ = (1, −1, −4, 0), v₄ = (2, 1, 1, 6).
Show that they are LD. Extract an LI subset. Find dim and a basis of their span.

Step 1  Vectors as rows:
          [ 1   1   2   4 ]
          [ 2  −1  −5   2 ]
          [ 1  −1  −4   0 ]
          [ 2   1   1   6 ]
Step 2  R₂ → R₂ − 2R₁,  R₃ → R₃ − R₁,  R₄ → R₄ − 2R₁
          [ 1   1   2   4 ]
          [ 0  −3  −9  −6 ]
          [ 0  −2  −6  −4 ]
          [ 0  −1  −3  −2 ]
Step 3  R₂ → R₂/(−3), then R₃ → R₃ + 2R₂,  R₄ → R₄ + R₂
          [ 1   1   2   4 ]
          [ 0   1   3   2 ]
          [ 0   0   0   0 ]
          [ 0   0   0   0 ]
Step 4  Rank = 2 < 4 vectors → LD.

Answer  LD. LI subset: {v₁, v₂} (not multiples of each other).
        dim span = 2, basis {(1, 1, 2, 4), (2, −1, −5, 2)}.
Relations (checked):  v₃ = (2v₂ − v₁)/3,   v₄ = (4v₁ + v₂)/3
```

---

## 5. Basis and Dimension

> **Key idea:** a basis has enough vectors to build everything (span) and no spare vector (independent). The number of basis vectors is the dimension.

### 5.1 Definitions

A subset B of V(F) is a **basis** of V if **B is LI** and **L[B] = V**. [FN-LD p. 2; Hef Def. Two.III.1.1, p. 121]

The zero vector is never in a basis, because a set with 0 is LD. [FN-LD p. 2]

**Unique representation:** B is a basis ⟺ every v ∈ V is a linear combination of B in **exactly one way**. [Hef Thm. Two.III.1.12, p. 123] The coefficients are the **coordinates** of v with respect to B (Sec. 9.1).

**Dimension** d[V] (or dim V) = the number of vectors in any basis of V. All bases of a finite-dimensional space have the **same number** of vectors. [FN-LD p. 2; FN-4S p. 8; Hef Thm. Two.III.2.4, p. 131]

| Space | Standard basis | Dimension |
|---|---|---|
| Vₙ(ℝ) = ℝⁿ | e₁, ..., eₙ | n |
| Pₙ | 1, x, ..., xⁿ | n + 1 |
| M₂ₓ₂ | E₁₁, E₁₂, E₂₁, E₂₂ (one entry 1, others 0) | 4 |
| 2 × 2 symmetric matrices | see Problem 5.5 | 3 |
| ℂ over ℝ | 1, i | 2 |
| {0} | empty set | 0 |

### 5.2 Key theorems (use them to save time)

For an **n-dimensional** space V: [FN-LD p. 3; Hef Cor. Two.III.2.10-2.14, p. 132]

```
Any n + 1 vectors are LD.
No n − 1 vectors can span V.
Any n LI vectors form a basis.
Any n vectors that span V form a basis.
Any LI set can be EXTENDED to a basis; any spanning set can be SHRUNK to a basis.
```

The 3rd and 4th rules together: **to prove that n vectors are a basis of an n-dimensional space, check only one condition** (LI, usually by determinant).

### 5.3 Method: "Find a basis and the dimension of W"

1. Write the condition(s) of W as a linear system.
2. Solve: write the leading variables in terms of the **free** variables.
3. Write the general member as (free variable 1)·v₁ + (free variable 2)·v₂ + ...
4. {v₁, v₂, ...} is a basis. **dim W = number of free variables.**

**Method: "Extend an LI set to a basis of ℝⁿ"**: add standard vectors eᵢ that are **not** in the span of the set. Check with a determinant (≠ 0).

### 5.4 Worked problems

```
PROBLEM 5.1   (basis of ℝ³ by both conditions)         [FN-LD p. 2]
Show that B = {(1, 1, 0), (1, 0, 1), (0, 1, 1)} is a basis of V₃(ℝ).

LI      c₁(1, 1, 0) + c₂(1, 0, 1) + c₃(0, 1, 1) = (0, 0, 0)
        c₁ + c₂ = 0,  c₁ + c₃ = 0,  c₂ + c₃ = 0  →  c₁ = c₂ = c₃ = 0     LI ✓
Span    (x₁, x₂, x₃) = c₁(1, 1, 0) + c₂(1, 0, 1) + c₃(0, 1, 1)
        x₁ = c₁ + c₂,  x₂ = c₁ + c₃,  x₃ = c₂ + c₃
        c₁ = (x₁ + x₂ − x₃)/2,  c₂ = (x₁ − x₂ + x₃)/2,  c₃ = (−x₁ + x₂ + x₃)/2
        A solution exists for every (x₁, x₂, x₃), so L[B] = V₃(ℝ)         span ✓

Answer  B is a basis of V₃(ℝ).
Faster  det [1 1 0; 1 0 1; 0 1 1] = −2 ≠ 0, and 3 LI vectors in a
        3-dimensional space form a basis (Sec. 5.2).
```

```
PROBLEM 5.2   (determinant test, two cases)            [FN-LD p. 3]
S₁ = {(1, 0, 1), (0, 2, 2), (3, 7, 1)}     S₂ = {(1, 2, 3), (3, 1, 0), (−2, 1, 3)}
Which set is a basis of ℝ³?

→ S₁:   | 1  0  1 |
        | 0  2  2 |  = 1(2 − 14) − 0(0 − 6) + 1(0 − 6) = −12 − 6 = −18 ≠ 0
        | 3  7  1 |
        → LI → 3 LI vectors in ℝ³ → basis
→ S₂:   | 1  2  3 |
        | 3  1  0 |  = 1(3 − 0) − 2(9 − 0) + 3(3 + 2) = 3 − 18 + 15 = 0
        |−2  1  3 |
        → LD → not a basis

Answer  S₁ is a basis. S₂ is not.
Check   in S₂: −v₁ + v₂ + v₃ = (−1 + 3 − 2, −2 + 1 + 1, −3 + 0 + 3) = 0  ✓
```

```
PROBLEM 5.3   (basis of a subspace)                    [FN-LD p. 4]
S = {(a, b, c) | a + b + c = 0} ⊆ ℝ³. Find a basis and dim S.

Step 1  a = −b − c, with b, c free
Step 2  (a, b, c) = b(−1, 1, 0) + c(−1, 0, 1)
Step 3  {(−1, 1, 0), (−1, 0, 1)} spans S and is LI (look at the 2nd and 3rd entries)

Answer  dim S = 2.  Basis {(−1, 1, 0), (−1, 0, 1)}.
Note    The notes give the basis {(1, 0, −1), (1, −1, 0)}. Both are correct:
        a subspace has many bases, but one dimension.
```

```
PROBLEM 5.4   (extend to a basis)                      [FN-LD p. 3]
A = {(1, −2, 5), (2, 3, 1)} is LI. Extend A to a basis of V₃(ℝ).

Step 1  dim V₃(ℝ) = 3, so we need one more vector.
Step 2  Try e₁ = (1, 0, 0). Test the three vectors:
            | 1  −2  5 |
            | 2   3  1 |  = 1·(−2·1 − 5·3) = 1·(−17) = −17 ≠ 0
            | 1   0  0 |   (expand along row 3)
Step 3  The three vectors are LI.

Answer  {(1, −2, 5), (2, 3, 1), (1, 0, 0)} is a basis of V₃(ℝ).
```

```
PROBLEM 5.5   (dimension of a matrix space)            [FN-LD p. 5]
V = 2 × 2 real symmetric matrices. Show that d[V] = 3.

Step 1  General member  [ a  b ]  = a[1 0] + b[0 1] + c[0 0]
                        [ b  c ]     [0 0]    [1 0]    [0 1]
                                     = aE₁ + bE₂ + cE₃
        So {E₁, E₂, E₃} spans V.
Step 2  c₁E₁ + c₂E₂ + c₃E₃ = [c₁ c₂; c₂ c₃] = 0  →  c₁ = c₂ = c₃ = 0     LI
Step 3  {E₁, E₂, E₃} is a basis.

Answer  d[V] = 3.
```

```
PROBLEM 5.6   (ℂ over ℝ)                               [FN-LD p. 4-5]
Show that ℂ is a vector space over ℝ and find its dimension.

Step 1  (ℂ, +) is an abelian group; real scalars satisfy the scalar axioms.
Step 2  α = a + ib = a·1 + b·i  → {1, i} spans ℂ
Step 3  c₁·1 + c₂·i = 0 with c₁, c₂ real → c₁ = c₂ = 0 → {1, i} is LI

Answer  {1, i} is a basis. d[ℂ over ℝ] = 2. (Over ℂ itself, d = 1.)
```

> **Trap:** "dimension of the span" is the **rank** of the matrix of the vectors, not the number of vectors given.

```
SCENARIO 5.1   (redundant measurements)                         [Sec. 4-5]
A lab records 4 quantities for each sample, but the fourth is always the sum of
the first two. Are the 4 measurements independent? How many really carry
information?

→ write each sample as a vector in ℝ⁴; every vector satisfies x₄ = x₁ + x₂
→ the set of all possible vectors is a SUBSPACE (contains 0, closed under + and
  scaling) defined by one linear equation
→ basis: solve x₄ = x₁ + x₂ with x₁, x₂, x₃ free → 3 basis vectors → dimension 3
Answer   the four columns are linearly DEPENDENT; only 3 independent
         quantities exist, so the fourth can be dropped without losing anything.
```

---

## 6. The Four Fundamental Subspaces

> **Key idea:** every m × n matrix A creates four subspaces. Two live in ℝⁿ (the input side), two live in ℝᵐ (the output side). Their dimensions are fixed by the rank r.

### 6.1 Definitions

Let A be an m × n matrix of rank r.

| Subspace | Definition | Lives in | Dimension |
|---|---|---|---|
| **Column space C(A)** | all linear combinations of the columns = {Ax \| x ∈ ℝⁿ} | ℝᵐ | **r** |
| **Row space C(Aᵀ)** | all linear combinations of the rows = column space of Aᵀ | ℝⁿ | **r** |
| **Null space N(A)** | {x ∈ ℝⁿ \| Ax = 0} | ℝⁿ | **n − r** |
| **Left null space N(Aᵀ)** | {y ∈ ℝᵐ \| Aᵀy = 0} | ℝᵐ | **m − r** |

[FN-4S p. 1, 4, 5; Hef Def. Two.III.3.1 and 3.6, p. 136-137]

C(A) is sometimes called the **range** of A. Its dimension is the **rank** of A. [FN-4S p. 1] Row rank = column rank for every matrix. [Hef Thm. Two.III.3.11, p. 140]

Each set is a subspace. For example, N(A): if Ax = 0 and Ay = 0, then A(x + y) = 0 + 0 = 0 and A(cx) = c·0 = 0. Also A0 = 0. [FN-4S p. 4]

### 6.2 Formulas

```
dim C(A)  = dim C(Aᵀ) = r                    (row rank = column rank)
dim C(Aᵀ) + dim N(A)  = n                    (rank + nullity = number of columns)
dim C(A)  + dim N(Aᵀ) = m                    (rank + left nullity = number of rows)
C(Aᵀ) ⊥ N(A)     and     C(A) ⊥ N(Aᵀ)        (orthogonal pairs)
Ax = b has a solution  ⟺  b ∈ C(A)  ⟺  rank A = rank [A | b]
```

| Symbol | Name | Meaning |
|---|---|---|
| m | number of rows | number of equations |
| n | number of columns | number of unknowns |
| r | rank | number of pivots in the echelon form |
| n − r | nullity | number of free variables in Ax = 0 |
| [A \| b] | augmented matrix | A with b added as a last column |
| ⊥ | orthogonal | every vector of one set has dot product 0 with every vector of the other |

[FN-4S p. 3, 7, 10; Hef Thm. Two.III.3.13, p. 140]

### 6.3 Figure: the four subspaces and their dimensions

![Fig 6.1 - The four fundamental subspaces](img/lap_fac_four_subspaces.png)
*Fig. 6.1 - The four fundamental subspaces. Source: facilitator notes `Four Fundamental Subspace.pdf`, p. 7.*

**How to read it:** the top row holds the two spaces of dimension r: C(A) and C(Aᵀ) ("same dim"). The bottom row holds N(Aᵀ) with dimension m − r and N(A) with dimension n − r. The vertical lines mark the **perpendicular** pairs: C(A) ⊥ N(Aᵀ) on the left, C(Aᵀ) ⊥ N(A) on the right. The diagonal arrows "Rank" and "Nullity" show the rank-nullity split: dim C(Aᵀ) + dim N(A) = n.

### 6.4 Method: "Find the four fundamental subspaces of A"

1. **Reduce A** to echelon form U. Mark the **pivot columns**. Count the pivots: **r**.
2. **C(A):** take the pivot columns **of the original A** (not of U).
3. **C(Aᵀ):** take the **nonzero rows of U**. Row operations do not change the row space. [Hef Lemma Two.III.3.3, p. 136]
4. **N(A):** solve Ux = 0. Write pivot variables in terms of free variables. One basis vector per free variable.
5. **N(Aᵀ):** reduce **Aᵀ** and solve Aᵀy = 0 the same way.
6. **Check** the dimensions: r + (n − r) = n and r + (m − r) = m. Check one dot product: a null-space vector times a row of A must give 0.

> **Trap:** the column space of A is **not** the column space of U. Row operations change the columns. Take the pivot **positions** from U and the column **vectors** from A.

### 6.5 Worked problems

```
PROBLEM 6.1                                            [FN-4S p. 5-7]
Find the four fundamental subspaces of
        [ 1  2  3   5 ]
    A = [ 2  4  8  12 ]        m = 3, n = 4
        [ 3  6  7  13 ]

Step 1  Reduce A:
        R₂ → R₂ − 2R₁,  R₃ → R₃ − 3R₁,  then R₃ → R₃ + R₂
            [ 1  2  3  5 ]
        U = [ 0  0  2  2 ]     pivots in columns 1 and 3  →  r = 2
            [ 0  0  0  0 ]
Step 2  C(A) = span{(1, 2, 3), (3, 8, 7)}                     dim 2, in ℝ³
Step 3  C(Aᵀ) = span{(1, 2, 3, 5), (0, 0, 2, 2)}               dim 2, in ℝ⁴
Step 4  N(A): Ux = 0
          x₁ + 2x₂ + 3x₃ + 5x₄ = 0
                     2x₃ + 2x₄ = 0   →  x₃ = −x₄
          x₁ = −2x₂ − 3x₃ − 5x₄ = −2x₂ − 2x₄       (free: x₂, x₄)
          x₂ = 1, x₄ = 0  →  (−2, 1, 0, 0)
          x₂ = 0, x₄ = 1  →  (−2, 0, −1, 1)
        N(A) = span{(−2, 1, 0, 0), (−2, 0, −1, 1)}             dim 2 = n − r
Step 5  N(Aᵀ): reduce Aᵀ
             [ 1   2   3 ]      R₂ − 2R₁             [ 1  2   3 ]
        Aᵀ = [ 2   4   6 ]      R₃ − 3R₁         →   [ 0  2  −2 ]
             [ 3   8   7 ]      R₄ − 5R₁             [ 0  0   0 ]
             [ 5  12  13 ]      R₄ − R₃, R₂ ↔ R₃     [ 0  0   0 ]
          2y₂ − 2y₃ = 0 → y₂ = y₃;   y₁ = −2y₂ − 3y₃ = −5y₃
        N(Aᵀ) = span{(−5, 1, 1)}                               dim 1 = m − r
Step 6  Check: 2 + 2 = 4 = n ✓   2 + 1 = 3 = m ✓
        (−5, 1, 1)·(1, 2, 3) = −5 + 2 + 3 = 0 ✓ (N(Aᵀ) ⊥ column 1)
```

```
PROBLEM 6.2                                            [FN-4S p. 13-14]
Find the four fundamental subspaces of
        [ 1  0  1 ]
    A = [ 2  1  2 ]        m = n = 3
        [ 3  1  3 ]

Step 1  R₂ → R₂ − 2R₁,  R₃ → R₃ − 3R₁,  R₃ → R₃ − R₂
            [ 1  0  1 ]
        U = [ 0  1  0 ]     pivots in columns 1, 2  →  r = 2
            [ 0  0  0 ]
Step 2  C(A)  = span{(1, 2, 3), (0, 1, 1)}                      dim 2
Step 3  C(Aᵀ) = span{(1, 0, 1), (0, 1, 0)}                      dim 2
Step 4  N(A): x₁ + x₃ = 0, x₂ = 0  →  N(A) = span{(−1, 0, 1)}  dim 1
Step 5  N(Aᵀ): Aᵀ = [1 2 3; 0 1 1; 1 2 3] → R₃ − R₁ → [1 2 3; 0 1 1; 0 0 0]
          y₂ = −y₃,  y₁ = −2y₂ − 3y₃ = −y₃
        N(Aᵀ) = span{(−1, −1, 1)}                               dim 1
Step 6  Check: 2 + 1 = 3 ✓ (both sides).
        Note: |A| = 0 here, so N(A) ≠ {0}. If |A| ≠ 0, then N(A) = {0}
        and C(A) = ℝⁿ.                                          [FN-4S p. 3, 10]
```

```
PROBLEM 6.3   (b in the column space)                  [FN-4S p. 10]
For what value of b is (1, 2, 3, b) in the column space of
        [ 2   3   3 ]
    A = [ 0  −4  −5 ]  ?
        [ 6   3   0 ]
        [ 1   1   3 ]

Use     b ∈ C(A)  ⟺  rank A = rank [A | b]

Step 1  Put row 4 first:
          [ 1   1   3 |  b ]
          [ 0  −4  −5 |  2 ]
          [ 2   3   3 |  1 ]
          [ 6   3   0 |  3 ]
Step 2  R₃ → R₃ − 2R₁,  R₄ → R₄ − 6R₁
          [ 1   1    3 |  b      ]
          [ 0  −4   −5 |  2      ]
          [ 0   1   −3 |  1 − 2b ]
          [ 0  −3  −18 |  3 − 6b ]
Step 3  R₃ → 4R₃ + R₂,  R₄ → 4R₄ − 3R₂
          [ 0   0  −17 |  6 − 8b  ]
          [ 0   0  −57 |  6 − 24b ]
Step 4  R₄ → 17R₄ − 57R₃
          last row: [ 0  0  0 | 17(6 − 24b) − 57(6 − 8b) ] = [ 0  0  0 | 48b − 240 ]
Step 5  rank A = 3. We need rank [A | b] = 3, so 48b − 240 = 0.

Answer  b = 5. (The facilitator notes leave this answer blank; it is checked here.)
```

```
PROBLEM 6.4   (dimensions only)                        [FN-4S p. 16]
A is 7 × 9 with rank 5. Find the dimensions of the four subspaces.

Given   m = 7, n = 9, r = 5
Answer  dim C(A) = 5,  dim C(Aᵀ) = 5,
        dim N(A) = n − r = 9 − 5 = 4,
        dim N(Aᵀ) = m − r = 7 − 5 = 2
```

```
PROBLEM 6.5   (true or false)                          [FN-4S p. 16]
A and B are n × n with AB = 0. Then rank A + rank B ≤ n.

Step 1  AB = 0 means A·(each column of B) = 0.
Step 2  So every column of B is in N(A), and C(B) ⊆ N(A).
Step 3  rank B = dim C(B) ≤ dim N(A) = n − rank A

Answer  True: rank A + rank B ≤ n.
```

---

## 7. Linear Transformations

> **Key idea:** a linear transformation is a function between vector spaces that keeps addition and scalar multiplication. It sends lines through 0 to lines through 0 (or to 0).

### 7.1 Definition

Let U and V be vector spaces over the same field F. A map T : U → V is a **linear transformation** (linear map, homomorphism) if for all α, β ∈ U and c ∈ F: [FN-LT p. 1; Hef Def. Three.II.1.1, p. 191]

```
T(α + β) = T(α) + T(β)          preserves addition
T(c·α)   = c·T(α)               preserves scalar multiplication

One-step test:   T(c₁α + c₂β) = c₁T(α) + c₂T(β)     for all c₁, c₂, α, β
```

Hefferon uses "linear transformation" only for a map from a space **to itself**, and "linear map" in general. The facilitator notes use "linear transformation" for both. [Hef Def. Three.II.1.12, p. 195]

### 7.2 Properties

For a linear T : U → V: [FN-LT p. 1; Hef Lemma Three.II.1.6, p. 193]

```
T(0) = 0′                         (zero goes to zero)
T(−α) = −T(α)
T(c₁α₁ + ... + cₙαₙ) = c₁T(α₁) + ... + cₙT(αₙ)
```

**Theorem (a linear map is fixed by a basis):** if {β₁, ..., βₘ} is a basis of V and α₁, ..., αₘ are any vectors of W, there is **one and only one** linear T : V → W with T(βᵢ) = αᵢ. [FN-LT p. 1; Hef Thm. Three.II.1.9, p. 193]

### 7.3 Method: "Is T linear?"

1. **Zero check:** compute T(0). If T(0) ≠ 0 → not linear. Stop.
2. Compute T(α + β) and T(α) + T(β) separately. Compare.
3. Compute T(cα) and cT(α). Compare.
4. **Warning signs** of a non-linear map: squares, products of variables, |x|, sin x, an added constant. Disprove with **one numeric counterexample**.

### 7.4 Method: "Find T from its values on a basis"

1. Write a general (x, y, ...) as c₁β₁ + c₂β₂ + ... . Solve for the c's in terms of x, y, ... .
2. Apply T: T(x, y, ...) = c₁T(β₁) + c₂T(β₂) + ... .
3. Simplify. **Check** with one given value.

### 7.5 Worked problems

```
PROBLEM 7.1   (show linear)                            [FN-LT p. 1]
T : V₃(ℝ) → V₃(ℝ),  T(x₁, x₂, x₃) = (0, x₂, x₃). Show that T is linear.

Given   α = (x₁, x₂, x₃),  β = (y₁, y₂, y₃),  c ∈ ℝ
Step 1  T(α + β) = T(x₁ + y₁, x₂ + y₂, x₃ + y₃) = (0, x₂ + y₂, x₃ + y₃)
                 = (0, x₂, x₃) + (0, y₂, y₃) = T(α) + T(β)
Step 2  T(cα) = T(cx₁, cx₂, cx₃) = (0, cx₂, cx₃) = c(0, x₂, x₃) = cT(α)

Answer  T is linear. (It projects ℝ³ onto the yz-plane.)
```

```
PROBLEM 7.2   (show NOT linear)                        [FN-LT p. 2]
T : V₁(ℝ) → V₃(ℝ),  T(x) = (x, x², x³). Is T linear?

Step 1  T(x + y) = (x + y, (x + y)², (x + y)³)
        T(x) + T(y) = (x + y, x² + y², x³ + y³)
Step 2  Counterexample x = y = 1:
        T(2) = (2, 4, 8),   T(1) + T(1) = (2, 2, 2)
        (2, 4, 8) ≠ (2, 2, 2)

Answer  T is NOT linear.
```

```
PROBLEM 7.3   (find T from values on a basis)          [FN-LT p. 1-2]
Find the linear T : ℝ² → ℝ³ with T(1, 1) = (0, 1, 2) and T(−1, 1) = (2, 1, 0).

Step 1  {(1, 1), (−1, 1)} is a basis of ℝ² (two non-parallel vectors).
Step 2  (x, y) = c₁(1, 1) + c₂(−1, 1) = (c₁ − c₂, c₁ + c₂)
        x = c₁ − c₂,  y = c₁ + c₂   →   c₁ = (x + y)/2,  c₂ = (y − x)/2
Step 3  T(x, y) = ((x + y)/2)(0, 1, 2) + ((y − x)/2)(2, 1, 0)
                = ( y − x ,  (x + y)/2 + (y − x)/2 ,  x + y )
                = ( y − x ,  y ,  x + y )

Answer  T(x, y) = (y − x, y, x + y)
Check   T(1, 1) = (0, 1, 2) ✓    T(−1, 1) = (2, 1, 0) ✓
```

```
PROBLEM 7.4   (a linear map that cannot exist)         [FN-LT p. 2]
Is there a linear T : ℝ² → ℝ² with T(2, 2) = (4, −6) and T(5, 5) = (2, −3)?

Step 1  (5, 5) = (5/2)·(2, 2). The two inputs are dependent.
Step 2  If T is linear: T(5, 5) = (5/2)·T(2, 2) = (5/2)(4, −6) = (10, −15)
Step 3  But the data says T(5, 5) = (2, −3) ≠ (10, −15).

Answer  No such linear map exists.
```

```
PROBLEM 7.5   (matrix space)                           [FN-LT p. 2]
B is a fixed 2 × 2 matrix. T(A) = AB − BA on M₂ₓ₂(ℝ). Show that T is linear.

Step 1  T(A + C) = (A + C)B − B(A + C) = AB + CB − BA − BC
                 = (AB − BA) + (CB − BC) = T(A) + T(C)
Step 2  T(cA) = (cA)B − B(cA) = c(AB − BA) = cT(A)

Answer  T is linear.
```

**Standard linear maps** (know them by name): projection (x, y, z) ↦ (x, y); zero map; identity map; **derivative d/dx on Pₙ**; **transpose** of a matrix; **rotation** of the plane by θ (Problem 9.5). [Hef Ex. Three.II.1.2-1.16, p. 191-195]

---

## 8. Range, Null Space and the Rank-Nullity Theorem

> **Key idea:** a linear map squashes some directions of the domain to zero (the null space). The other directions survive as the range. Together they use up the whole dimension of the domain.

### 8.1 Definitions

For a linear T : V → W: [FN-LT p. 6; Hef Def. Three.II.2.2 and 2.11, p. 200, 204]

```
Range space    R(T) = { T(α) | α ∈ V }                 a subspace of W
Null space     N(T) = { α ∈ V | T(α) = 0 }             a subspace of V   (also: kernel)
Rank           r(T) = dim R(T)
Nullity        n(T) = dim N(T)
```

**Theorems** [FN-LT p. 6; Hef Thm. Three.II.2.20, p. 207]:
- R(T) is a subspace of W. N(T) is a subspace of V.
- **T is one-to-one ⟺ N(T) = {0}**.
- If α₁, ..., αₙ span V, then T(α₁), ..., T(αₙ) span R(T). So: **apply T to a basis of V, and the images span the range.**

| Special map | Range | Null space |
|---|---|---|
| identity I : V → V | V | {0} |
| zero map T(α) = 0 | {0} | V |

[FN-LT p. 6]

### 8.2 The rank-nullity theorem

```
For a linear T : V → W with V finite-dimensional:

        r(T) + n(T) = dim V
   dim R(T) + dim N(T) = dim (DOMAIN)
```

[FN-LT p. 6; Hef Thm. Three.II.2.14, p. 205]

| Symbol | Name | Meaning |
|---|---|---|
| r(T) | rank | dimension of the range (the outputs that occur) |
| n(T) | nullity | dimension of the null space (the inputs sent to 0) |
| dim V | dimension of the domain | NOT the dimension of the codomain W |

**Proof idea** (Hefferon p. 205): take a basis ⟨β₁, ..., βₖ⟩ of N(T) and extend it to a basis ⟨β₁, ..., βₖ, βₖ₊₁, ..., βₙ⟩ of V. The images T(βₖ₊₁), ..., T(βₙ) form a basis of R(T). So rank = n − k and nullity = k.

**Consequences** [Hef Cor. Three.II.2.17, p. 206]: r(T) ≤ dim V. No linear map from ℝ² is **onto** ℝ³ (rank ≤ 2 < 3).

### 8.3 Figures: what the null space looks like

![Fig 8.1 - Null space maps to zero](img/lap_hef_null_space.png)
*Fig. 8.1 - The null space N(h) is the set of domain vectors that h sends to 0_W. Source: Hefferon, Linear Algebra 4e, Sec. Three.II.2, p. 204.*

**How to read it:** the left shape is the domain V, the right shape is the codomain W. The dotted segment around 0_V is the null space. The arrow shows that **the whole** null space lands on the **one point** 0_W.

![Fig 8.2 - Projection R3 to R2](img/lap_hef_projection.png)
*Fig. 8.2 - Projection π : ℝ³ → ℝ², (x, y, z) ↦ (x, y). All vectors on one vertical line go to the same w. Source: Hefferon, Linear Algebra 4e, Ex. Three.II.2.5, p. 201.*

![Fig 8.3 - Map R2 to R1](img/lap_hef_inverse_image.png)
*Fig. 8.3 - h : ℝ² → ℝ¹, (x, y) ↦ x + y. All vectors on one dotted line x + y = w go to the same w. Source: Hefferon, Linear Algebra 4e, Ex. Three.II.2.6, p. 201.*

**How to read Fig. 8.2 and 8.3 (rank-nullity in a picture):**
- Fig. 8.2: the vertical line above w = 0 is the **z-axis = N(π)**, so nullity 1. The range is all of ℝ², so rank 2. **2 + 1 = 3 = dim ℝ³.**
- Fig. 8.3: the dotted line for w = 0 is **x + y = 0 = N(h)**, so nullity 1. The range is all of ℝ¹, so rank 1. **1 + 1 = 2 = dim ℝ².**
- Each squashed line is a copy of the null space, moved away from 0. The map is many-to-one exactly because N ≠ {0}.

### 8.4 Method: "Find range, null space, rank, nullity; verify the theorem"

1. **Range:** apply T to the standard basis e₁, ..., eₙ of V. The images span R(T). Put them as **rows**, reduce; nonzero rows = basis of R(T). **rank = number of nonzero rows.**
2. **Null space:** set T(x) = 0. Solve. Write the solution with free parameters. **nullity = number of free parameters.** Give a basis.
3. **Verify:** rank + nullity = dim V (domain). If it fails, a step is wrong.

### 8.5 Worked problems

```
PROBLEM 8.1                                            [FN-LT p. 6-7]
T : V₃(ℝ) → V₃(ℝ),  T(x, y, z) = (x + y, x − y, 2x + z).
Find R(T), N(T), rank, nullity. Verify the rank-nullity theorem.

Step 1  Images of the standard basis:
          T(1, 0, 0) = (1, 1, 2)
          T(0, 1, 0) = (1, −1, 0)
          T(0, 0, 1) = (0, 0, 1)
Step 2  | 1   1  2 |
        | 1  −1  0 |  = −2 ≠ 0   → the images are LI → basis of R(T)
        | 0   0  1 |
        R(T) = ℝ³,  rank = 3
Step 3  T(x, y, z) = (0, 0, 0):
          x + y = 0,  x − y = 0,  2x + z = 0  →  x = y = z = 0
        N(T) = {(0, 0, 0)},  nullity = 0
Step 4  rank + nullity = 3 + 0 = 3 = dim V₃(ℝ)  ✓

Answer  rank 3, nullity 0. T is one-to-one (N(T) = {0}).
```

```
PROBLEM 8.2                                            [FN-LT p. 7]
T : V₃(ℝ) → V₂(ℝ),  T(x, y, z) = (y − x, y − z).
Find R(T), N(T), rank, nullity. Verify the theorem.

Step 1  T(1, 0, 0) = (−1, 0),  T(0, 1, 0) = (1, 1),  T(0, 0, 1) = (0, −1)
Step 2  Rows and reduce:
          [ −1   0 ]   R₁ → −R₁     [ 1   0 ]   R₂ → R₂ − R₁   [ 1  0 ]
          [  1   1 ]      →         [ 1   1 ]   R₃ → R₃ + R₂ → [ 0  1 ]
          [  0  −1 ]                [ 0  −1 ]                  [ 0  0 ]
        Basis of R(T) = {(−1, 0), (1, 1)},  rank = 2,  R(T) = ℝ²
Step 3  T(x, y, z) = (0, 0):  y − x = 0,  y − z = 0  →  x = y = z
        N(T) = {(a, a, a) | a ∈ ℝ} = span{(1, 1, 1)},  nullity = 1
Step 4  rank + nullity = 2 + 1 = 3 = dim V₃(ℝ)  ✓
```

```
PROBLEM 8.3   (rank is NOT the codomain dimension)     [Hef Ex. Three.II.2.4, 2.13, p. 200, 205]
h : M₂ₓ₂ → P₃,   [a b; c d] ↦ (a + b + 2d) + c·x² + c·x³.

Step 1  Range: constant term a + b + 2d can be any r; the x coefficient is
        always 0; the x² and x³ coefficients are equal (both c = s).
        R(h) = {r + s x² + s x³ | r, s ∈ ℝ},  rank = 2
Step 2  Null space: c = 0 and a + b + 2d = 0  →  d = −(a + b)/2, a, b free
        N(h) = { [a  b; 0  −(a + b)/2] | a, b ∈ ℝ },  nullity = 2
Step 3  2 + 2 = 4 = dim M₂ₓ₂  ✓

Note    dim P₃ = 4, but rank = 2. Rank is the dimension of the RANGE.
```

```
PROBLEM 8.4   (derivative)                             [Hef Ex. Three.II.2.3, 2.12, p. 200, 205]
d/dx : P₃ → P₃,  a₀ + a₁x + a₂x² + a₃x³ ↦ a₁ + 2a₂x + 3a₃x².

Step 1  Range = all quadratics r + sx + tx²  (a₁ = r, a₂ = s/2, a₃ = t/3)  → rank 3
Step 2  Null space = constants {a₀}  → nullity 1
Step 3  3 + 1 = 4 = dim P₃  ✓
```

```
PROBLEM 8.5   (build T with a given null space)        [FN-LT p. 7-8]
Find a linear T : V₃(ℝ) → V₃(ℝ) whose null space is spanned by
(1, 1, −1) and (1, 2, 2).

Step 1  The two vectors are LI (not multiples). Extend to a basis of ℝ³
        with (1, 0, 0):  det[1 1 −1; 1 2 2; 1 0 0] = 4 ≠ 0  → basis
Step 2  Define  T(1, 1, −1) = 0,  T(1, 2, 2) = 0,  T(1, 0, 0) = (0, 0, 1)
Step 3  Write (x₁, x₂, x₃) = c₁(1, 1, −1) + c₂(1, 2, 2) + c₃(1, 0, 0):
          c₁ = (x₂ − x₃)/2,  c₂ = (x₂ + x₃)/4,  c₃ = (4x₁ − 3x₂ + x₃)/4
Step 4  T(x₁, x₂, x₃) = c₃·(0, 0, 1)

Answer  T(x₁, x₂, x₃) = (0, 0, (4x₁ − 3x₂ + x₃)/4)
Check   (1, 1, −1): 4 − 3 − 1 = 0 ✓     (1, 2, 2): 4 − 6 + 2 = 0 ✓
        rank 1 + nullity 2 = 3 ✓
```

```
PROBLEM 8.6   (build T with a given range)             [FN-LT p. 7]
Find a linear f : ℝ³ → ℝ³ whose range is spanned by (1, 0, −1) and (1, 2, 2).

Step 1  Define on the standard basis:
          f(1, 0, 0) = (1, 0, −1),  f(0, 1, 0) = (1, 2, 2),  f(0, 0, 1) = (0, 0, 0)
Step 2  f(x, y, z) = x(1, 0, −1) + y(1, 2, 2) + z(0, 0, 0)

Answer  f(x, y, z) = (x + y, 2y, −x + 2y)
```

```
SCENARIO 8.1   (what a linear map loses)                        [Sec. 8]
A camera projects 3-D points (x, y, z) onto a 2-D image (x, y).

→ the map T(x, y, z) = (x, y) is linear
→ range = all of ℝ² → rank 2;  null space = the z-axis {(0, 0, z)} → nullity 1
→ rank + nullity = 2 + 1 = 3 = dim of the domain ✓
Meaning  every image point comes from a whole line of 3-D points (depth is lost);
         the null space is exactly the information the camera cannot see.
```

---

## 9. Matrix of a Linear Transformation

> **Key idea:** fix a basis in the domain and a basis in the codomain. Then every linear map becomes a matrix, and "apply T" becomes "multiply by the matrix".

### 9.1 Coordinates

Let B = {α₁, ..., αₙ} be an **ordered basis** of V (the order matters). Every α ∈ V is **uniquely** α = c₁α₁ + ... + cₙαₙ. The tuple **(c₁, ..., cₙ)** is the **coordinate vector** of α relative to B, written [α]_B or Rep_B(α). [FN-LT p. 3; Hef Def. Two.III.1.13, p. 124]

```
PROBLEM 9.1   (coordinate vector)                      [FN-LT p. 3-4]
Find the coordinates of (3, −2, 1) relative to
the standard basis, and B = {(1, 1, 1), (1, 0, 0), (1, 1, 0)}.

→ Standard:   (3, −2, 1) = 3e₁ − 2e₂ + 1e₃     →  (3, −2, 1)
→ Basis B:    (3, −2, 1) = c₁(1, 1, 1) + c₂(1, 0, 0) + c₃(1, 1, 0)
                         = (c₁ + c₂ + c₃, c₁ + c₃, c₁)
              third:  c₁ = 1
              second: c₁ + c₃ = −2  →  c₃ = −3
              first:  c₁ + c₂ + c₃ = 3  →  c₂ = 5

Answer  [(3, −2, 1)]_B = (1, 5, −3)
Check   1(1, 1, 1) + 5(1, 0, 0) − 3(1, 1, 0) = (3, −2, 1)  ✓
```

### 9.2 The matrix of T

T : V → W, B₁ = {α₁, ..., αₘ} ordered basis of V (dim m), B₂ = {β₁, ..., βₙ} ordered basis of W (dim n). Write each image in B₂: [FN-LT p. 4; Hef Def. Three.III.1.2, p. 214]

```
T(α₁) = a₁₁β₁ + a₂₁β₂ + ... + aₙ₁βₙ
T(α₂) = a₁₂β₁ + a₂₂β₂ + ... + aₙ₂βₙ
  ...
T(αₘ) = a₁ₘβ₁ + a₂ₘβ₂ + ... + aₙₘβₙ

            [ a₁₁  a₁₂  ...  a₁ₘ ]
    A_T  =  [ a₂₁  a₂₂  ...  a₂ₘ ]        column j = coordinates of T(αⱼ) in B₂
            [ ...                ]        size n × m = (dim W) × (dim V)
            [ aₙ₁  aₙ₂  ...  aₙₘ ]

Use it:   [T(α)]_B₂ = A_T · [α]_B₁
```

| Symbol | Name | Meaning |
|---|---|---|
| A_T or Rep_B₁,B₂(T) | matrix of T | the matrix relative to B₁ and B₂ |
| aᵢⱼ | entry | the i-th coordinate of T(αⱼ) in B₂ |
| n × m | size | rows = dim of codomain, columns = dim of domain |

The facilitator notes write the coefficients in rows and then take the **transpose**. The result is the same: **images become columns**. The rank of A_T equals the rank of T. [FN-LT p. 4; Hef Thm. Three.III.2.4, p. 225]

### 9.3 Method: "Find the matrix of T relative to B₁, B₂"

1. Apply T to each vector of the **domain** basis B₁.
2. Write each image as a combination of the **codomain** basis B₂. Solve a small system for the coefficients.
3. Put the coefficient lists as **columns**, in the order of B₁.
4. Check the size: (dim W) × (dim V).

### 9.4 Worked problems

```
PROBLEM 9.2   (standard bases)                         [FN-LT p. 4]
T : V₂(ℝ) → V₃(ℝ),  T(x, y) = (x + y, x, 3x − y). Find A_T w.r.t. standard bases.

Step 1  T(e₁) = T(1, 0) = (1, 1, 3)  = 1f₁ + 1f₂ + 3f₃
        T(e₂) = T(0, 1) = (1, 0, −1) = 1f₁ + 0f₂ − 1f₃
Step 2  Images as columns:
                [ 1   1 ]
          A_T = [ 1   0 ]        size 3 × 2
                [ 3  −1 ]
Note    The notes print "3x + y" in the statement, but the solution uses
        T(0, 1) = (1, 0, −1), so the intended map is 3x − y.
```

```
PROBLEM 9.3   (non-standard bases)                     [FN-LT p. 4-5]
T(x, y) = (x + y, x, 3x − y),  B₁ = {(1, 1), (3, 1)},
B₂ = {(1, 1, 1), (1, 1, 0), (1, 0, 0)}. Find A_T.

Coordinates in B₂:  c₁(1, 1, 1) + c₂(1, 1, 0) + c₃(1, 0, 0) = (c₁ + c₂ + c₃, c₁ + c₂, c₁)
So for a target (p, q, s):  c₁ = s,  c₂ = q − s,  c₃ = p − q

Step 1  T(1, 1) = (2, 1, 2)   →  c₁ = 2,  c₂ = 1 − 2 = −1,  c₃ = 2 − 1 = 1
Step 2  T(3, 1) = (4, 3, 8)   →  c₁ = 8,  c₂ = 3 − 8 = −5,  c₃ = 4 − 3 = 1
Step 3        [  2   8 ]
        A_T = [ −1  −5 ]
              [  1   1 ]
Check   2(1, 1, 1) − 1(1, 1, 0) + 1(1, 0, 0) = (2, 1, 2) ✓
```

```
PROBLEM 9.4   (derivative on polynomials)              [FN-LT p. 5]
T(p) = p′ on P₃ with basis {1, x, x², x³}. Find the matrix of T.

Step 1  T(1)  = 0    = 0·1 + 0·x + 0·x² + 0·x³
        T(x)  = 1    = 1·1 + 0·x + 0·x² + 0·x³
        T(x²) = 2x   = 0·1 + 2·x + 0·x² + 0·x³
        T(x³) = 3x²  = 0·1 + 0·x + 3·x² + 0·x³
Step 2      [ 0  1  0  0 ]
        A = [ 0  0  2  0 ]
            [ 0  0  0  3 ]
            [ 0  0  0  0 ]
Note    rank A = 3, nullity 1: matches Problem 8.4.
```

```
PROBLEM 9.5   (matrix → map)                           [FN-LT p. 5]
A = [1 −1 2; 3 1 0]. Find T : V₃(ℝ) → V₂(ℝ) relative to
the standard bases, and B₁ = {(1, 1, 1), (1, 2, 3), (1, 0, 0)}, B₂ = {(1, 1), (1, −1)}.

→ Standard bases:
      Columns give the images:
        T(1, 0, 0) = (1, 3),  T(0, 1, 0) = (−1, 1),  T(0, 0, 1) = (2, 0)
        T(x, y, z) = x(1, 3) + y(−1, 1) + z(2, 0) = (x − y + 2z, 3x + y)
→ Bases B₁, B₂:
      Step 1  Images (column j read in B₂):
        T(1, 1, 1) = 1(1, 1) + 3(1, −1)  = (4, −2)
        T(1, 2, 3) = −1(1, 1) + 1(1, −1) = (0, −2)
        T(1, 0, 0) = 2(1, 1) + 0(1, −1)  = (2, 2)
      Step 2  (x, y, z) = c₁(1, 1, 1) + c₂(1, 2, 3) + c₃(1, 0, 0)
        c₁ = 3y − 2z,  c₂ = z − y,  c₃ = x − 2y + z
      Step 3  T(x, y, z) = (3y − 2z)(4, −2) + (z − y)(0, −2) + (x − 2y + z)(2, 2)

Answer  Standard bases:  T(x, y, z) = (x − y + 2z, 3x + y)
        Bases B₁, B₂:    T(x, y, z) = (2x + 8y − 6z, 2x − 8y + 4z)
Note    The notes print T(1, 2, 3) = (0, −1) in step 1 but use (0, −2) in
        step 3. (0, −2) is correct: −(1, 1) + (1, −1) = (0, −2).
```

```
PROBLEM 9.6   (rotation)                               [Hef Ex. Three.III.1.10, p. 217-218]
t_θ rotates ℝ² counterclockwise by θ. Find its matrix (standard bases).
Rotate (3, −2) by θ = π/6.

Step 1  t_θ(e₁) = (cos θ, sin θ),   t_θ(e₂) = (−sin θ, cos θ)
Step 2  Rep(t_θ) = [ cos θ   −sin θ ]
                   [ sin θ    cos θ ]
Step 3  θ = π/6:  cos θ = √3/2 ≈ 0.8660,  sin θ = 1/2
        x′ = 3(0.8660) − (−2)(0.5) = 2.598 + 1 = 3.598
        y′ = 3(0.5) + (−2)(0.8660) = 1.5 − 1.732 = −0.232

Answer  t_π/6(3, −2) ≈ (3.598, −0.232)
```

![Fig 9.1 - Rotation by pi/6](img/lap_hef_rotation.png)
*Fig. 9.1 - Rotation t_π/6 turns the vector u by 30° counterclockwise. Source: Hefferon, Linear Algebra 4e, Ex. Three.III.1.10, p. 217.*

**How to read it:** the left plot is the input u; the right plot is the output t_π/6(u). The length stays the same; only the angle changes. The FN-LT notes prove that this map is linear [FN-LT p. 3].

> **Trap:** columns come from the **domain** basis; coordinates are taken in the **codomain** basis. The size is **(dim codomain) × (dim domain)**.

> **Trap:** before you multiply A_T by a vector, convert the vector into **B₁-coordinates**. After you multiply, convert the result **back** from B₂-coordinates.

---

# Part II - Unit IV: Random Variables

CIE 1 covers random variables with pmf, pdf and CDF. Mean and variance appear inside the same problems (Sec. 13). The named distributions (Binomial, Poisson, Uniform, Normal) are **not** in CIE 1.

## 10. Random Variables

> **Key idea:** a random variable turns each outcome of an experiment into a number, so we can do arithmetic with chance.

### 10.1 Concept

A **random experiment** (trial) can give several outcomes, and we cannot predict which one. The set of all outcomes is the **sample space S**. [QL p. 1-2]

A **random variable** (RV) X is a **function X : S → ℝ** that gives a real number to every outcome. [QL p. 5; RV p. 1]

**Example** (toss a coin 3 times, X = number of heads): [QL p. 4; RV p. 1]

```
Outcome    HHH  HHT  HTH  THH  TTH  THT  HTT  TTT
X            3    2    2    2    1    1    1    0
```

X takes the values {0, 1, 2, 3}. This set is the **spectrum** (range) of X. [QL p. 5]

### 10.2 Discrete and continuous

| | Discrete RV (DRV) | Continuous RV (CRV) |
|---|---|---|
| Values | **countable**: 0, 1, 2, ... (usually counts) | **all values in an interval** (measurements) |
| Examples | face of a die; marks in an exam; number of children; defective bulbs in a box of ten | rainfall; height, weight, age; sugar in an orange; time to run a mile |
| Described by | **pmf** p(x) = P(X = x) | **pdf** f(x); probability = **area under f** |
| P(X = c) | can be > 0 | **always 0** |
| CDF shape | step function | continuous curve |

[QL p. 5-6; RV p. 1-2]

```
SCENARIO 10.1   (model a real quantity)                         [Sec. 10-12]
(a) The number of defective chips in a box of 20.
(b) The time until a web server first fails.
(c) "What is the probability that a customer waits at most 5 minutes?"

(a) counts 0, 1, ..., 20 → DISCRETE random variable → described by a pmf p(x);
    P(X = 3) can be positive
(b) any value in [0, ∞) → CONTINUOUS random variable → described by a pdf f(x);
    P(X = exactly 100 h) = 0; only intervals have probability
(c) "at most" = P(X ≤ 5) = F(5): read it straight from the CDF
```

---

## 11. Discrete Random Variable: pmf and CDF

> **Key idea:** a pmf lists how probability is shared out among the values. The CDF adds it up from the left.

### 11.1 Probability mass function (pmf)

X is discrete with values x₁, x₂, ... . The **pmf** is p(xᵢ) = P(X = xᵢ). It must satisfy: [QL p. 5; RV p. 1]

```
p(xᵢ) ≥ 0          for every i
Σ p(xᵢ) = 1        (sum over all values)

P(X ∈ E) = Σ p(x)  over the values x in E
```

The set of pairs {xᵢ, p(xᵢ)} is the **probability distribution** of X.

### 11.2 Cumulative distribution function (CDF), discrete

```
F(x) = P(X ≤ x) = Σ p(xᵢ)     over all xᵢ ≤ x

Properties
  0 ≤ F(x) ≤ 1,   F never decreases
  F(x) → 0 as x → −∞,   F(x) → 1 as x → +∞
  F jumps by p(xᵢ) at each value xᵢ, and is flat between values
  P(a < X ≤ b) = F(b) − F(a)
  P(X = xᵢ)    = F(xᵢ) − F(xᵢ₋₁)      (jump size = pmf)
```

| Symbol | Name | Meaning |
|---|---|---|
| p(x) | pmf | probability that X equals x exactly |
| F(x) | CDF | probability that X is at most x |
| xᵢ₋₁ | previous value | the value just below xᵢ |

[QL p. 6; RV p. 2]

> **Trap:** for a DRV, **< and ≤ are different**. P(X < 2) leaves out p(2); P(X ≤ 2) includes it. Read every inequality twice.

### 11.3 Figure: a discrete CDF

![Fig 11.1 - Step CDF](img/lap_cdf_step.png)
*Fig. 11.1 - CDF of x = −2, 0, 1, 2 with p = 0.2, 0.4, 0.3, 0.1 [RV DRV-1]. Plotted from the formula with gnuplot.*

**How to read it:** F is 0 left of −2. At each value it jumps up by p(x): to 0.2 at −2, 0.6 at 0, 0.9 at 1, 1 at 2. At each jump, F takes the **upper** value, because F(x) = P(X **≤** x) includes the point x itself.

### 11.4 Method: pmf and CDF problems

1. **Find k:** set Σ p(x) = 1 and solve. If you get a quadratic, **reject** a root that makes any p(x) negative or bigger than 1.
2. Rewrite the table with numbers.
3. **CDF:** add the pmf from the left. Write F as a table or as a piecewise function.
4. **Probabilities:** list exactly which values satisfy the inequality, then add. Or use F(b) − F(a).
5. If the RV comes from a story ("draw 2 from a box"), **build the table first** with combinations.

### 11.5 Worked problems

```
PROBLEM 11.1                                           [QL p. 7]
x       :  0    1    2    3    4    5     6
P(X = x):  k   3k   5k   7k   9k   11k   13k
Find k, F(4), P(X ≥ 5), P(2 ≤ X < 5) and the CDF.

→ k:              Σp = k(1 + 3 + 5 + 7 + 9 + 11 + 13) = 49k = 1   →   k = 1/49
→ F(4):           P(X ≤ 4) = (1 + 3 + 5 + 7 + 9)/49 = 25/49
→ P(X ≥ 5):       (11 + 13)/49 = 24/49
→ P(2 ≤ X < 5):   P(2) + P(3) + P(4) = (5 + 7 + 9)/49 = 21/49 = 3/7
→ CDF:            x    :   0      1      2      3      4      5      6
                  F(x) :  1/49   4/49   9/49  16/49  25/49  36/49  49/49

Answer  k = 1/49, F(4) = 25/49, P(X ≥ 5) = 24/49, P(2 ≤ X < 5) = 3/7
Insight F(n) = (n + 1)²/49, because 1 + 3 + ... + (2n + 1) = (n + 1)².
```

```
PROBLEM 11.2                                           [QL p. 8]
x    :  −2    −1    0     1     2     3
p(x) :  0.1    k   0.2    2k   0.3    k
Find k, F(2), P(−2 < X < 2) and P(−1 < X ≤ 2).

→ k:               0.1 + k + 0.2 + 2k + 0.3 + k = 1  →  0.6 + 4k = 1  →  k = 0.1
                   Table: p = 0.1, 0.1, 0.2, 0.2, 0.3, 0.1
→ F(2):            P(X ≤ 2) = 0.1 + 0.1 + 0.2 + 0.2 + 0.3 = 0.9
                   (or 1 − P(X = 3) = 1 − 0.1 = 0.9)
→ P(−2 < X < 2):   P(−1) + P(0) + P(1) = 0.1 + 0.2 + 0.2 = 0.5
→ P(−1 < X ≤ 2):   P(0) + P(1) + P(2) = 0.2 + 0.2 + 0.3 = 0.7

Answer  k = 0.1, F(2) = 0.9, 0.5, 0.7
Note    The notes also show "F(2) = 1 − P(X < 1) = 0.6". That line is a slip:
        F(2) = 0.9.
```

```
PROBLEM 11.3   (build the pmf from a story)            [QL p. 8]
A shipment of 20 laptops has 3 defective. A school buys 2 at random.
Find the pmf of X = number of defectives.

Given   20 laptops: 3 defective, 17 good; choose 2;  total = C(20, 2) = 190
Step 1  X can be 0, 1, 2
Step 2  P(X = 0) = C(3,0)·C(17,2)/190 = 136/190 = 68/95
        P(X = 1) = C(3,1)·C(17,1)/190 = 51/190
        P(X = 2) = C(3,2)·C(17,0)/190 = 3/190
Step 3  Check: (136 + 51 + 3)/190 = 190/190 = 1 ✓

Answer  x    :   0       1        2
        p(x) :  68/95   51/190   3/190
```

```
PROBLEM 11.4   (k from a quadratic)                    [RV DRV-8]
x    :  0   1   2    3    4    5     6      7
p(x) :  0   k   2k   2k   3k   k²   2k²   7k² + k
Find k, P(X < 6), P(X ≥ 6), P(0 < X < 5).

Step 1  Σp = 10k² + 9k = 1   →   10k² + 9k − 1 = 0   →   (10k − 1)(k + 1) = 0
Step 2  k = 0.1 or k = −1. Reject k = −1 (p(1) = k would be negative).
        k = 0.1
Step 3  P(X < 6)     = 0 + k + 2k + 2k + 3k + k² = 8k + k² = 0.81
        P(X ≥ 6)     = 2k² + 7k² + k = 9k² + k = 0.19      (0.81 + 0.19 = 1 ✓)
        P(0 < X < 5) = k + 2k + 2k + 3k = 8k = 0.8

Answer  k = 0.1;  0.81;  0.19;  0.8
```

```
PROBLEM 11.5   (infinite pmf)                          [RV DRV-9]
p(x) = 2⁻ˣ,  x = 1, 2, 3, ... . Show that p is a pmf. Find P(X even),
P(X divisible by 3), P(X ≥ 5).

Use     geometric series:  a + ar + ar² + ... = a/(1 − r),  |r| < 1
Step 1  p(x) > 0, and Σ 2⁻ˣ = 1/2 + 1/4 + ... = (1/2)/(1 − 1/2) = 1  ✓ pmf
Step 2  P(even) = 1/4 + 1/16 + ...     = (1/4)/(1 − 1/4) = 1/3
Step 3  P(3 | X) = 1/8 + 1/64 + ...    = (1/8)/(1 − 1/8) = 1/7
Step 4  P(X ≥ 5) = 1/32 + 1/64 + ...   = (1/32)/(1 − 1/2) = 1/16
        Check: 1 − F(4) = 1 − (1/2 + 1/4 + 1/8 + 1/16) = 1/16 ✓

Answer  pmf ✓;  1/3;  1/7;  1/16
```

```
PROBLEM 11.6   (CDF questions, "largest x" and "smallest x")   [QL p. 11, Exercise 3]
p(0) = 3c³,  p(1) = 4c − 10c²,  p(2) = 5c − 1,  c > 0; p = 0 elsewhere.
Find c, P(X < 2), P(1 < X ≤ 2), the largest x with F(x) < 1/2
and the smallest x with F(x) ≥ 1/3.

→ c:          3c³ + 4c − 10c² + 5c − 1 = 1   →   3c³ − 10c² + 9c − 2 = 0
              c = 1/3:  3/27 − 10/9 + 3 − 2 = 1/9 − 10/9 + 1 = 0  ✓
              p(0) = 1/9,  p(1) = 4/3 − 10/9 = 2/9,  p(2) = 5/3 − 1 = 2/3   (all ≥ 0 ✓)
→ Probs:      P(X < 2) = 1/9 + 2/9 = 1/3;     P(1 < X ≤ 2) = p(2) = 2/3
→ CDF:        F(0) = 1/9,  F(1) = 1/3,  F(2) = 1
→ Largest:    F(x) < 1/2 at x = 0 and 1 (1/9 and 1/3); F(2) = 1   →  x = 1
→ Smallest:   F(0) = 1/9 < 1/3,  F(1) = 1/3 ≥ 1/3                 →  x = 1

Answer  c = 1/3;  1/3, 2/3;  x = 1;  x = 1      (matches the answers in the notes)
Note    The other roots of the cubic: 3c³ − 10c² + 9c − 2 = (3c − 1)(c² − 3c + 2)
        = (3c − 1)(c − 1)(c − 2). c = 1 gives p(1) = −6 < 0, c = 2 gives
        p(1) = −32 < 0. Reject both.
```

---

## 12. Continuous Random Variable: pdf and CDF

> **Key idea:** for a continuous RV, probability is the **area** under a curve. A single point has zero area, so P(X = c) = 0.

### 12.1 Probability density function (pdf)

X is continuous with **pdf f(x)** if: [QL p. 6; RV p. 2]

```
f(x) ≥ 0                       for all x
∫ f(x) dx = 1                  over (−∞, ∞)

P(a < X < b) = ∫ₐᵇ f(x) dx           (area between a and b)
P(X = c) = 0,   so  P(a < X < b) = P(a ≤ X ≤ b) = P(a ≤ X < b)
```

| Symbol | Name | Meaning |
|---|---|---|
| f(x) | pdf (density) | height of the curve; NOT a probability |
| ∫ₐᵇ f(x) dx | area | the probability that X falls in [a, b] |
| support | | the interval where f(x) > 0 |

> **Trap:** f(x) is **not** a probability. It can be greater than 1. For example f(x) = 6x(1 − x) reaches 1.5 at x = 1/2. Only **areas** under f are probabilities.

### 12.2 Cumulative distribution function (CDF), continuous

```
F(x) = P(X ≤ x) = ∫ from −∞ to x of f(t) dt

Properties
  F is continuous, never decreases, F(−∞) = 0, F(+∞) = 1
  P(a < X < b) = F(b) − F(a)
  f(x) = F′(x)              (differentiate the CDF to get the pdf)
  median m:  F(m) = 1/2      percentile c:  F(c) = given value
```

[QL p. 6; RV p. 2]

**Always write F piecewise**, in three parts: 0 left of the support, the integral on the support, 1 right of the support.

### 12.3 Figure: a pdf and its area

![Fig 12.1 - pdf 6x(1-x)](img/lap_pdf_6x1x.png)
*Fig. 12.1 - pdf f(x) = 6x(1 − x) on [0, 1] (Problem 12.1). Plotted from the formula with gnuplot.*

**How to read it:** the curve is the density; the total area under it is 1. The shaded part from 2/3 to 1 has area 7/27; that area is P(2/3 < X < 1). The curve is symmetric about x = 1/2, so half the area lies on each side: the median is 1/2. The peak height 1.5 > 1 shows that a density is not a probability.

### 12.4 Method: pdf and CDF problems

1. Write the **support** (where f > 0). Every integral uses only these limits.
2. "Check the pdf" → show f ≥ 0 **and** total area = 1. Both conditions.
3. "Find k (or A)" → set total area = 1.
4. Find the **CDF** once, piecewise. Then P(a < X < b) = F(b) − F(a).
5. "Find the median / b / c" → set F(·) = the given value and solve.
6. **Reject roots outside the support**, with one line of reason.

### 12.5 Worked problems

```
PROBLEM 12.1                                           [QL p. 9; RV CRV-1]
X = diameter of a cable, f(x) = 6x(1 − x) for 0 ≤ x ≤ 1, 0 otherwise.
Check that f is a pdf. Find the CDF, P(2/3 < X < 1), and b with P(X < b) = P(X > b).

→ pdf:    f ≥ 0 on [0, 1].   ∫₀¹ (6x − 6x²) dx = [3x² − 2x³]₀¹ = 3 − 2 = 1  ✓
→ CDF:    F(x) = 0                for x < 0
               = 3x² − 2x³        for 0 ≤ x ≤ 1
               = 1                for x > 1
→ Prob:   P(2/3 < X < 1) = F(1) − F(2/3) = 1 − (3·4/9 − 2·8/27)
                         = 1 − (36/27 − 16/27) = 1 − 20/27 = 7/27
→ b:      P(X < b) = P(X > b)  →  F(b) = 1/2  →  3b² − 2b³ = 1/2
          →  4b³ − 6b² + 1 = 0  →  (2b − 1)(2b² − 2b − 1) = 0
          →  b = 1/2  or  b = (1 ± √3)/2 ≈ 1.366, −0.366
          Only b = 1/2 lies in [0, 1].

Answer  pdf ✓;  7/27;  b = 1/2 (the median)
Shortcut f(1 − x) = f(x): symmetric about 1/2, so the median is 1/2.
```

```
PROBLEM 12.2                                           [QL p. 10]
Error in a reaction temperature: f(x) = x²/3 for −1 < x < 2, 0 elsewhere.
Verify the pdf. Find the CDF and P(0 < X ≤ 1).

→ pdf:    f ≥ 0.  ∫ from −1 to 2 of x²/3 dx = [x³/9] from −1 to 2 = 8/9 − (−1/9) = 1  ✓
→ CDF:    F(x) = 0                 for x ≤ −1
               = (x³ + 1)/9        for −1 < x < 2
               = 1                 for x ≥ 2
→ Prob:   P(0 < X ≤ 1) = F(1) − F(0) = 2/9 − 1/9 = 1/9

Answer  pdf ✓;  P(0 < X ≤ 1) = 1/9
Check   F(2) = (8 + 1)/9 = 1 ✓
```

```
PROBLEM 12.3   (find A, then probabilities)            [QL p. 10; RV CRV-3]
Time (minutes) on the phone: f(x) = A·e^(−x/5) for x ≥ 0, 0 otherwise.
Find A, then P(X > 10), P(X < 5), P(5 < X < 10).

Step 1  ∫₀^∞ A e^(−x/5) dx = A·[−5e^(−x/5)]₀^∞ = A·(0 + 5) = 5A = 1  →  A = 1/5
Step 2  CDF: F(x) = ∫₀ˣ (1/5)e^(−t/5) dt = 1 − e^(−x/5)  for x ≥ 0;  0 for x < 0
Step 3  P(X > 10)      = 1 − F(10) = e^(−2)              = 0.1353
        P(X < 5)       = F(5)      = 1 − e^(−1)          = 0.6321
        P(5 < X < 10)  = F(10) − F(5) = e^(−1) − e^(−2)  = 0.2325

Answer  A = 1/5;  0.1353;  0.6321;  0.2325     (sum 1.0000 ✓)
```

```
PROBLEM 12.4   (percentile from the CDF)               [RV CRV-6]
f(x) = 0.25e^(−0.25x), x > 0. Find c with P(X < c) = 0.05.

Step 1  F(x) = 1 − e^(−0.25x)
Step 2  F(c) = 0.05  →  e^(−0.25c) = 0.95  →  −0.25c = ln 0.95 = −0.05129
Step 3  c = 0.05129 / 0.25

Answer  c ≈ 0.2052
```

```
PROBLEM 12.5   (piecewise pdf)                         [RV CRV-5]
f(x) = kx on [0, 2);  2k on [2, 4);  −kx + 6k on [4, 6);  0 otherwise.
Find k and E(X).

Step 1  Areas: ∫₀² kx dx = 2k;   ∫₂⁴ 2k dx = 4k;   ∫₄⁶ (6k − kx) dx = 2k
        Total 8k = 1  →  k = 1/8
Step 2  The graph rises on [0, 2], is flat on [2, 4], falls on [4, 6]:
        symmetric about x = 3.

Answer  k = 1/8,  E(X) = 3  (checked by integration)
```

```
PROBLEM 12.6   (not a pdf)                             [RV CRV-7]
f(x) = 2x on (0, 1],  4 − 2x on (1, 2),  0 otherwise. Is f a pdf?

Step 1  f ≥ 0 on (0, 2)  ✓
Step 2  Area = ∫₀¹ 2x dx + ∫₁² (4 − 2x) dx = 1 + 1 = 2 ≠ 1

Answer  NOT a pdf. (Both conditions must hold. f/2 would be a pdf.)
```

---

## 13. Mean and Variance [Brief]

> **Key idea:** the mean is the balance point of the distribution; the variance measures the spread around it.

```
                 Discrete                      Continuous
Mean      μ = E(X) = Σ x·p(x)              μ = E(X) = ∫ x·f(x) dx
          E(X²)    = Σ x²·p(x)             E(X²)    = ∫ x²·f(x) dx
Variance  σ² = V(X) = E[(X − μ)²] = E(X²) − [E(X)]²       (use the second form)
SD        σ = √V(X)

Rules     E(aX + b) = aE(X) + b          V(aX + b) = a²V(X)
          E(a) = a,  V(a) = 0             E(X + Y) = E(X) + E(Y)
```

[QL p. 6; RV p. 2-3]

| Symbol | Name | Meaning |
|---|---|---|
| μ, E(X) | mean, expected value | long-run average of X |
| σ², V(X) | variance | average squared distance from μ |
| σ | standard deviation | spread in the units of X |
| a, b | constants | fixed numbers |

> **Trap:** V(2X) = 4V(X), not 2V(X). V(X + 4) = V(X): a shift does not change the spread.

```
PROBLEM 13.1   (discrete)                              [RV DRV-1]
x: −2, 0, 1, 2;  p: 0.2, 0.4, 0.3, 0.1. Find E(X), V(X), SD, E(2X + 4), V(2X).

E(X)  = −0.4 + 0 + 0.3 + 0.2 = 0.1
E(X²) = 4(0.2) + 0 + 1(0.3) + 4(0.1) = 1.5
V(X)  = 1.5 − 0.1² = 1.49,   SD = √1.49 = 1.2207
E(2X + 4) = 2(0.1) + 4 = 4.2,   V(2X) = 4(1.49) = 5.96
```

```
PROBLEM 13.2   (from Problem 11.1)                     [QL p. 7]
E(X)  = Σ x·(2x + 1)/49 = 203/49 = 29/7 ≈ 4.143
E(X²) = Σ x²·(2x + 1)/49 = 973/49 = 139/7
V(X)  = 139/7 − (29/7)² = 973/49 − 841/49 = 132/49 ≈ 2.694
```

```
PROBLEM 13.3   (continuous)                            [QL p. 11; RV CRV-4]
f(x) = 3x², 0 < x < 1. Find the mean and variance.

E(X)  = ∫₀¹ x·3x² dx = 3/4
E(X²) = ∫₀¹ x²·3x² dx = 3/5
V(X)  = 3/5 − (3/4)² = 3/5 − 9/16 = 3/80 = 0.0375
```

```
PROBLEM 13.4   (build the table, then the mean)        [RV DRV-4]
5 red, 3 blue marbles; draw 2. Rs 5 per red, Rs 8 per blue. Expected amount?

Step 1  Amounts: 2 red → 10;  1 red + 1 blue → 13;  2 blue → 16
Step 2  C(8, 2) = 28:  P(10) = C(5,2)/28 = 10/28,  P(13) = 5·3/28 = 15/28,
        P(16) = C(3,2)/28 = 3/28                   (sum 28/28 ✓)
Step 3  E(X) = (10·10 + 13·15 + 16·3)/28 = 343/28 = 12.25

Answer  Rs 12.25
```

---

# CIE Practice Paper

**Time 2 hours · Max marks 50 · Answer all questions.** Sources: facilitator notes. Answers are in the key below; full methods are in the sections named.

| Q | Question | Marks |
|---|---|---|
| 1a | Define a subspace. Verify whether W = {f \| 2f(0) = f(1)} is a subspace of the space of all real functions on [0, 1]. | 5 |
| 1b | Does {(1, 2, 3), (3, 1, 0), (−2, 1, 3)} form a basis of ℝ³? Justify. | 5 |
| 2a | Find bases and dimensions of the four fundamental subspaces of A = [1 3 5; 3 2 6; 5 15 25; −3 −2 −6]. Verify the dimension relations. [FN-4S p. 20] | 6 |
| 2b | Find the basis and dimension of the subspace of M₂ₓ₂ spanned by [1 −5; −4 2], [1 1; −1 5], [2 −4; −5 7], [1 −7; −5 1]. [FN-LD p. 5] | 4 |
| 3a | T(x, y, z) = (y − x, y − z). Find range, null space, rank and nullity, and verify the rank-nullity theorem. | 6 |
| 3b | Find the linear f : ℝ² → ℝ² with f(1, 1) = (0, 1) and f(−1, 1) = (3, 2). [FN-LT p. 2] | 4 |
| 4a | p(0) = 3c³, p(1) = 4c − 10c², p(2) = 5c − 1. Find c, P(X < 2), P(1 < X ≤ 2) and the CDF. | 6 |
| 4b | Two cards are drawn from a deck of 52. X = number of aces. Find the pmf and the variance of X. [QL p. 11] | 4 |
| 5a | f(x) = kx² on (−3, 3), 0 otherwise. Find k, P(X < 3), P(X > 1) and the CDF. [QL p. 11] | 6 |
| 5b | f(x) = ax on [0, 1], a on [1, 2], −ax + 3a on [2, 3], 0 otherwise. Find a and P(X ≤ 1.5). [QL p. 12] | 4 |

**Answer key** (all checked):

```
1a  Subspace (Problem 2.2).
1b  det = 0 → LD → not a basis (Problem 5.2, set S₂).
2a  r = 2.  RREF rows (1, 0, 8/7), (0, 1, 9/7).
    C(A)  = span{(1, 3, 5, −3), (3, 2, 15, −2)}         dim 2, in ℝ⁴
    C(Aᵀ) = span{(1, 3, 5), (0, −7, −9)}                dim 2, in ℝ³
    N(A)  = span{(−8, −9, 7)}                           dim 1 = 3 − 2
    N(Aᵀ) = span{(−5, 0, 1, 0), (0, 1, 0, 1)}           dim 2 = 4 − 2
    (The handwritten notes have x₁ = k in N(A); the checked value is x₁ = −8k/7.)
2b  Coordinate rows reduce to two nonzero rows → dim 2.
    Basis: [1 −5; −4 2], [0 6; 3 3].
3a  Problem 8.2: rank 2, nullity 1, 2 + 1 = 3.
3b  f(x, y) = (3(y − x)/2, (3y − x)/2).
4a  Problem 11.6: c = 1/3; 1/3; 2/3; F = 1/9, 1/3, 1 at x = 0, 1, 2.
4b  p(0) = 188/221, p(1) = 32/221, p(2) = 1/221;  V(X) ≈ 0.1392.
5a  k = 1/18;  P(X < 3) = 1;  P(X > 1) = 13/27;  F(x) = (x³ + 27)/54 on (−3, 3).
5b  a = 1/2;  P(X ≤ 1.5) = 1/4 + 1/4 = 1/2.
```

---

# Revision Appendix

## A. Formula sheet

```
VECTOR SPACES
  Subspace test        W ≠ ∅,  c₁α + c₂β ∈ W  for all α, β ∈ W, c₁, c₂ ∈ F
  Span                 L[S] = { c₁α₁ + ... + cₙαₙ }   (smallest subspace containing S)
  LI                   c₁α₁ + ... + cₙαₙ = 0  ⇒  all cᵢ = 0
  n vectors in ℝⁿ      LI  ⟺  det ≠ 0
  Basis                LI + spans;   dim = number of basis vectors
  dim ℝⁿ = n,  dim Pₙ = n + 1,  dim M₂ₓ₂ = 4,  dim (2 × 2 symmetric) = 3

FOUR FUNDAMENTAL SUBSPACES (A is m × n, rank r)
  C(A) ⊆ ℝᵐ : r          C(Aᵀ) ⊆ ℝⁿ : r
  N(A) ⊆ ℝⁿ : n − r      N(Aᵀ) ⊆ ℝᵐ : m − r
  C(Aᵀ) ⊥ N(A),   C(A) ⊥ N(Aᵀ)
  Ax = b solvable  ⟺  b ∈ C(A)  ⟺  rank A = rank [A | b]

LINEAR TRANSFORMATIONS
  Linear               T(c₁α + c₂β) = c₁T(α) + c₂T(β);   T(0) = 0
  Rank-nullity         dim R(T) + dim N(T) = dim (domain)
  One-to-one           ⟺  N(T) = {0}
  Matrix of T          column j = [T(αⱼ)]_B₂;   size (dim W) × (dim V)
  Rotation by θ        [ cos θ  −sin θ ;  sin θ  cos θ ]

RANDOM VARIABLES
  pmf                  p(x) ≥ 0,  Σ p(x) = 1
  pdf                  f(x) ≥ 0,  ∫ f(x) dx = 1,  P(a < X < b) = ∫ₐᵇ f(x) dx
  CDF                  F(x) = P(X ≤ x);   P(a < X ≤ b) = F(b) − F(a);   f = F′
  Mean                 E(X) = Σ x p(x)   or   ∫ x f(x) dx
  Variance             V(X) = E(X²) − [E(X)]²;   V(aX + b) = a² V(X)
  Geometric series     a + ar + ar² + ... = a/(1 − r),  |r| < 1
```

## B. Key terms

| Term | One-line meaning |
|---|---|
| Field F | the set of scalars (ℝ, ℚ, ℂ) |
| Vector space V(F) | set closed under addition and scalar multiplication, with the 9 axioms |
| Subspace | subset that is a vector space under the same operations |
| Linear combination | c₁α₁ + ... + cₙαₙ |
| Span L[S] | all linear combinations of S |
| Linearly independent | only the trivial combination gives 0 |
| Basis | LI set that spans V |
| Dimension | number of vectors in a basis |
| Rank (matrix) | number of pivots = dim C(A) = dim C(Aᵀ) |
| Null space N(A) | solutions of Ax = 0 |
| Left null space N(Aᵀ) | solutions of Aᵀy = 0 |
| Linear transformation | map that keeps addition and scalar multiplication |
| Range R(T) | all outputs of T |
| Kernel N(T) | all inputs that T sends to 0 |
| Rank, nullity (map) | dim R(T), dim N(T) |
| Coordinate vector | coefficients of α in an ordered basis |
| Random variable | function from the sample space to ℝ |
| pmf | P(X = x) for a discrete RV |
| pdf | density f(x) for a continuous RV; area = probability |
| CDF | F(x) = P(X ≤ x) |
| Support | interval where f(x) > 0 |

## C. Figure index

| Fig. | File | Topic | Source |
|---|---|---|---|
| 2.1 | `img/lap_hef_subspaces_r3.png` | Subspaces of ℝ³ | Hefferon p. 102 |
| 6.1 | `img/lap_fac_four_subspaces.png` | Four fundamental subspaces | FN-4S p. 7 |
| 8.1 | `img/lap_hef_null_space.png` | Null space maps to 0 | Hefferon p. 204 |
| 8.2 | `img/lap_hef_projection.png` | Projection ℝ³ → ℝ² | Hefferon p. 201 |
| 8.3 | `img/lap_hef_inverse_image.png` | Map ℝ² → ℝ¹, x + y | Hefferon p. 201 |
| 9.1 | `img/lap_hef_rotation.png` | Rotation by π/6 | Hefferon p. 217 |
| 11.1 | `img/lap_cdf_step.png` | Discrete CDF (step) | plotted from RV DRV-1 |
| 12.1 | `img/lap_pdf_6x1x.png` | pdf 6x(1 − x) | plotted from QL p. 9 |
