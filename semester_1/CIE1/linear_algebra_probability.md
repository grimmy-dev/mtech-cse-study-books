# Linear Algebra and Probability Theory - CIE 1 Study Book

**Scope:** Unit I (Vector spaces and linear transformations) and Unit IV (Random variables and probability distributions).
**Course:** MMA211TB, 4 credits. Three tests of 50 marks (two regular, one improvement), reduced to 40. [Syllabus]
**Sources:**
- [Hef Sec. x, p. N] = J. Hefferon, *Linear Algebra*, 4th ed. (2020), free under GNU FDL / CC BY-SA, printed page N. It replaces Lay and Strang, which are not free. It has many fully worked examples and a free book of answers. Both are in `resources/linear_algebra_probability/`.
- [OS Sec. x, p. N] = OpenStax, *Introductory Statistics 2e*, CC BY-NC-SA 4.0, printed page N. In the same folder.
- [RV DRV-k] / [RV CRV-k] = facilitator notes `RandomVariable.pdf`, discrete or continuous problem number k.
- Graphs are plotted from the exact formulas (gnuplot). They are not hand drawings.

**How to use this book.** Each topic has: the idea in plain words, the definitions and formulas, a fixed **method** for each question type, worked problems from the sources, and **traps**. If a problem is too hard, read its "Method" box first and then the solution.

| Syllabus topic | Chapter | Source |
|---|---|---|
| Vector spaces, subspaces, span | 1 | Hef Sec. Two.I |
| Linear independence | 2 | Hef Sec. Two.II |
| Basis and dimension | 3 | Hef Sec. Two.III.1-2 |
| Row space, column space, rank; four fundamental subspaces | 4 | Hef Sec. Two.III.3 |
| Linear transformations | 5 | Hef Sec. Three.II.1 |
| Range, null space, rank-nullity theorem | 6 | Hef Sec. Three.II.2 |
| Matrix representation | 7 | Hef Sec. Three.III |
| Random variables, pmf, pdf, CDF, mean, variance | 8 | RV notes |
| Binomial and Poisson | 9-10 | OS Sec. 4.3, 4.6 |
| Uniform and Normal | 11-12 | OS Sec. 5.2, 6.1-6.2 |

---

# Part I - Unit I: Vector Spaces and Linear Transformations

## 1. Vector Spaces, Subspaces and Span

### 1.1 Idea

A **vector space** is any collection of objects in which **adding two objects** and **multiplying an object by a number** are allowed and always stay inside the collection. The objects need not be arrows or columns: polynomials and matrices also work. In Hefferon's words, "vector space" means "a collection in which any linear combination is sensible". [Hef Sec. Two.I.1, p. 88]

### 1.2 Definition

A vector space (over ℝ) is a set V with two operations, '+' and '·', such that for all vectors v, w, u in V and all scalars r, s: [Hef Def. Two.I.1.1, p. 84]

| # | Condition | Meaning |
|---|---|---|
| 1 | v + w ∈ V | **Closed under addition** |
| 2 | v + w = w + v | Commutative |
| 3 | (v + w) + u = v + (w + u) | Associative |
| 4 | a zero vector 0 exists with v + 0 = v | Zero |
| 5 | each v has an additive inverse w with w + v = 0 | Inverse |
| 6 | r·v ∈ V | **Closed under scalar multiplication** |
| 7 | (r + s)·v = r·v + s·v | Distributive (scalars) |
| 8 | r·(v + w) = r·v + r·w | Distributive (vectors) |
| 9 | (rs)·v = r·(s·v) | Associative (scalars) |
| 10 | 1·v = v | Identity |

Standard examples: ℝⁿ; **Pₙ** = polynomials of degree at most n (for example P₃ = {a₀ + a₁x + a₂x² + a₃x³}); **M₂ₓ₂** = 2 x 2 matrices; spaces of functions. [Hef Sec. Two.I.1, p. 88-90]

Useful facts in any vector space: 0·v = 0, (−1)·v + v = 0, and r·0 = 0. [Hef Lemma Two.I.1.16, p. 92]

### 1.3 Subspaces

A **subspace** is a subset that is itself a vector space **under the inherited operations**. [Hef Def. Two.I.2.1, p. 96] We never check all ten conditions. The key lemma:

> **Subspace test.** A **nonempty** subset S is a subspace if and only if it is **closed under linear combinations of pairs**: for any s₁, s₂ ∈ S and scalars r₁, r₂, the vector r₁s₁ + r₂s₂ ∈ S. [Hef Lemma Two.I.2.9, p. 98]

**Method: "Is W a subspace?"**
1. **Zero check (fast reject).** Is the zero vector in W? If not → **not a subspace**. (Reason: if W were closed under scalar multiplication, 0·w = 0 would be in W, by Lemma 1.16.)
2. Take two general members of W and two scalars r₁, r₂.
3. Show that r₁s₁ + r₂s₂ satisfies W's defining condition. Alternative: **parametrize** W as all linear combinations of some fixed vectors; then W is a span, and a span is always a subspace (Sec. 1.4).
4. To **disprove**, give one **concrete counterexample** with numbers.

**Worked problem 1 (Hef Ex. Two.I.2.2, p. 96-97).** Show that the plane P = {(x, y, z) | x + y + z = 0} is a subspace of ℝ³.
- Zero: 0 + 0 + 0 = 0 ✓.
- **Addition:** if x₁ + y₁ + z₁ = 0 and x₂ + y₂ + z₂ = 0, then (x₁ + x₂) + (y₁ + y₂) + (z₁ + z₂) = (x₁ + y₁ + z₁) + (x₂ + y₂ + z₂) = 0 + 0 = 0 ✓.
- **Scalar multiplication:** if x + y + z = 0, then rx + ry + rz = r(x + y + z) = r·0 = 0 ✓.
- So P is a subspace.

**Worked problem 2 (Hef Ex. Two.I.2.11, p. 99): the parametrize method.** S = {(x, y, z) | x − 2y + z = 0}.
- Solve the equation for the leading variable: x = 2y − z, with y and z free.
- S = { y·(2, 1, 0) + z·(−1, 0, 1) | y, z ∈ ℝ }.
- So S is the set of all linear combinations of two fixed vectors. A linear combination of such combinations is again one of them (Linear Combination Lemma). So S is closed under linear combinations → subspace.
- **Bonus:** this also gives a **basis** {(2, 1, 0), (−1, 0, 1)} and the **dimension 2** (Sec. 3).

**Trap (Hef Ex. Two.I.2.7, p. 97):** S = {1} with the strange operations 1 + 1 = 1 and r·1 = 1 is a vector space, but it is **not a subspace** of ℝ¹, because the operations are not the inherited ones (in ℝ, 1 + 1 = 2). Always use the operations of the big space.

**Common non-subspaces (reason with the zero check or one counterexample):** a plane **not through the origin** (no zero vector); the first quadrant {(x, y) | x ≥ 0, y ≥ 0} (closed under addition, but (−1)·(1, 1) leaves it); the union of two lines (adding a vector from each line leaves the union).

### 1.4 Span

The **span** [S] of a nonempty set S is the **set of all linear combinations** c₁s₁ + ... + cₙsₙ of vectors from S. The span of the empty set is the trivial subspace {0}. [Hef Def. Two.I.2.13, p. 100] **The span of any subset is a subspace.** [Hef Lemma Two.I.2.15, p. 100]

**Method: "Describe the span" or "Is v in the span?"**
1. Write a general target vector (or polynomial) = c₁s₁ + ... + cₖsₖ.
2. Match components (or polynomial coefficients) → a linear system in the c's.
3. Reduce by Gauss's method. A **consistency condition** (such as 0 = a₀) describes the span. v is in the span **if and only if** the system has a solution.

**Worked problem 3 (Hef Ex. Two.I.2.18, p. 101-102).** In P₂, describe the span of S = {3x − x², 2x}.
1. a₂x² + a₁x + a₀ = c₁(3x − x²) + c₂(2x).
2. Match coefficients: x²: −c₁ = a₂; x: 3c₁ + 2c₂ = a₁; constant: **0 = a₀**.
3. Solve: c₁ = −a₂, c₂ = (3/2)a₂ + (1/2)a₁. A solution exists exactly when **a₀ = 0**.
4. So [S] = {a₁x + a₂x² | a₁, a₂ ∈ ℝ}: all polynomials with **no constant term**.
- Check with 0 − 4x + 3x²: c₁ = −3, c₂ = (3/2)(3) + (1/2)(−4) = 5/2 ✓.
- Insight: {x, x²} spans the same subspace. **A space has many spanning sets.**

**Subspaces of ℝ³** (all of them): {0} (dimension 0), **lines through the origin** (1), **planes through the origin** (2), and ℝ³ itself (3). [Hef Ex. Two.I.2.19, p. 102; Ex. Two.III.2.11, p. 132]

## 2. Linear Independence

### 2.1 Idea

A set is **independent** if **no vector is redundant**: none can be built from the others. Remove any vector, and the span shrinks. [Hef Cor. Two.II.1.14, p. 113]

### 2.2 Definition and the computational test

- **Definition:** a set is linearly independent if **none of its elements is a linear combination of the others**; otherwise it is dependent. [Hef Def. Two.II.1.4, p. 109]
- **Test (use this in exams):** S is independent **if and only if** the only solution of c₁s₁ + ... + cₙsₙ = 0 is **c₁ = ... = cₙ = 0** (the trivial one). [Hef Lemma Two.II.1.5, p. 110]

**Why the test is better (Hef Ex. Two.II.1.10, p. 111):** v₁ = (3, 4, 5), v₂ = (2, 9, 2), v₃ = (4, 18, 4). Using the definition, you would check v₁ = c₂v₂ + c₃v₃ (no solution), then still have to check v₂ and v₃. The test gives the answer in **one** computation: 0·v₁ + 2·v₂ − 1·v₃ = 0 (since v₃ = 2v₂), a nontrivial relation → **dependent**.

**Method: "Are these vectors independent?"**
1. Write c₁v₁ + ... + cₙvₙ = 0. Match components → a homogeneous system.
2. Reduce to echelon form.
3. **Every variable is a pivot (no free variable)** → only the trivial solution → **independent**. **Any free variable** → a nontrivial solution → **dependent**; give the relation.
4. For polynomials or matrices, match coefficients or entries the same way.

**Worked problem 4 (Hef Ex. Two.II.1.7, p. 110).** Is {1 + x, 1 − x} independent in P₂?
1. 0 + 0x + 0x² = c₁(1 + x) + c₂(1 − x) = (c₁ + c₂) + (c₁ − c₂)x.
2. Constant: c₁ + c₂ = 0. x: c₁ − c₂ = 0.
3. −ρ₁ + ρ₂ gives −2c₂ = 0 → c₂ = 0 → c₁ = 0. Only the trivial solution → **independent**.

**Quick rules:**
- **Any set containing the zero vector is dependent** (1·0 = 0 is a nontrivial relation). [Hef Ex. Two.II.1.12, p. 112]
- The **empty set** is independent. [Hef Ex. Two.II.1.11, p. 112]
- **A subset of an independent set is independent; a superset of a dependent set is dependent.** [Hef Lemma Two.II.1.20, p. 116]
- If S is independent and v ∉ S, then S ∪ {v} is independent **if and only if v ∉ [S]**. [Hef Lemma Two.II.1.15, p. 113] Example: {(1,0,0), (0,1,0)} spans the xy-plane. Adding (3, −2, 0) (in the plane) → dependent; adding (0, 0, 1) (outside) → independent. [Hef Ex. Two.II.1.16, p. 113-114]
- A set is dependent if and only if **some vector is a combination of the ones listed before it**. [Hef Cor. Two.II.1.19, p. 116]
- In ℝⁿ, **more than n vectors are always dependent** (Sec. 3.3).

## 3. Basis and Dimension

### 3.1 Basis

A **basis** is a sequence of vectors that is **linearly independent** and **spans** the space. [Hef Def. Two.III.1.1, p. 121] In plain words: **enough vectors to build everything (span), and no spare ones (independent).**

> **Unique representation.** A set is a basis **if and only if** every vector can be written as a linear combination of its elements **in exactly one way**. [Hef Thm. Two.III.1.12, p. 123]

The coefficients form the **representation** (coordinates) of v with respect to B, Rep_B(v), written as a column. [Hef Def. Two.III.1.13, p. 124]

Standard bases: ℝⁿ → e₁, ..., eₙ; P₃ → ⟨1, x, x², x³⟩. [Hef Ex. Two.III.1.7, p. 122]

**Worked problem 5 (Hef Ex. Two.III.1.16, p. 125).** Find the coordinates of v = (3, 2) with respect to B = ⟨(1, 1), (0, 2)⟩.
1. c₁(1, 1) + c₂(0, 2) = (3, 2).
2. First component: c₁ = 3. Second: c₁ + 2c₂ = 2 → 2c₂ = −1 → c₂ = −1/2.
3. **Rep_B(v) = (3, −1/2).** Check: 3(1, 1) − ½(0, 2) = (3, 3 − 1) = (3, 2) ✓.

### 3.2 Dimension

- **All bases of a finite-dimensional space have the same number of elements.** [Hef Thm. Two.III.2.4, p. 131] This number is the **dimension**. [Hef Def. Two.III.2.5, p. 131]
- dim ℝⁿ = n; **dim Pₙ = n + 1** (basis 1, x, ..., xⁿ); the trivial space has dimension 0. [Hef Ex. Two.III.2.6-2.9, p. 131]

### 3.3 Shortcuts (very useful in exams)

[Hef Cor. Two.III.2.10-2.14, p. 132]
- **No independent set can have more vectors than the dimension.**
- Any independent set can be **expanded** to a basis; any spanning set can be **shrunk** to a basis.
- **In an n-dimensional space, a set of exactly n vectors is independent if and only if it spans.** So to prove "these n vectors are a basis of ℝⁿ", check **only one** of the two conditions.

**Method: "Find a basis and the dimension of W."**
1. Write the condition(s) of W as a linear system.
2. Solve: express the leading variables in terms of the **free** variables.
3. Write the general member as (free variable 1)·v₁ + (free variable 2)·v₂ + ...
4. {v₁, v₂, ...} is a basis (it spans by construction; it is independent because each vᵢ has a 1 where the others have 0). **dim W = number of free variables.**
- Example: Worked problem 2 gives the basis {(2, 1, 0), (−1, 0, 1)} and dim = 2.

## 4. Row Space, Column Space, Rank and the Four Fundamental Subspaces

### 4.1 Row space and column space

- **Row space** = span of the rows; **row rank** = its dimension. [Hef Def. Two.III.3.1, p. 136]
- **Column space** = span of the columns; **column rank** = its dimension. [Hef Def. Two.III.3.6, p. 137]
- **Row operations do not change the row space.** [Hef Lemma Two.III.3.3, p. 136] The **nonzero rows of an echelon form are independent**. [Hef Lemma Two.III.3.4, p. 137] So: **reduce, then take the nonzero rows** = a basis of the row space.
- **Row operations do not change the column rank** (they keep the linear relations among the columns). [Hef Lemma Two.III.3.10, p. 139]
- **Row rank = column rank** for every matrix. This common value is the **rank**. [Hef Thm. Two.III.3.11-3.12, p. 140]
- A system Ax = d has a solution **if and only if d is in the column space** of A. [Hef p. 137-138]

**Worked problem 6 (Hef Ex. Two.III.3.5, p. 137): row-space basis.**

```
[1 3 1]  -ρ1+ρ2   [1 3 1]  6ρ2+ρ3  [1 3 1]
[1 4 1]  -2ρ1+ρ3  [0 1 0]   →      [0 1 0]
[2 0 5]    →      [0 -6 3]         [0 0 3]
```

Basis of the row space: ⟨(1 3 1), (0 1 0), (0 0 3)⟩. Rank 3.

**Worked problem 7 (Hef Ex. Two.III.3.7, p. 138): column-space basis by "transpose, reduce, transpose back".**

```
A = [1 3 7]       Aᵀ = [1 2 0 4]   -3ρ1+ρ2  [1  2 0   4]  -2ρ2+ρ3  [1  2 0   4]
    [2 3 8]            [3 3 1 0]   -7ρ1+ρ3  [0 -3 1 -12]    →      [0 -3 1 -12]
    [0 1 2]            [7 8 2 4]     →      [0 -6 2 -24]           [0  0 0   0]
    [4 0 4]
```

Turn the nonzero rows back into columns: column-space basis = ⟨(1, 2, 0, 4), (0, −3, 1, −12)⟩. **Rank 2.**

**Same idea for polynomials (Hef Ex. Two.III.3.9, p. 138):** to find a basis of [x² + x⁴, 2x² + 3x⁴, −x² − 3x⁴] in P₄, write each as a coefficient row (0 0 1 0 1), (0 0 2 0 3), (0 0 −1 0 −3), reduce, and translate back: basis ⟨x² + x⁴, x⁴⟩.

### 4.2 The rank theorems

- For a homogeneous system with **n unknowns** and coefficient matrix of **rank r**, the **solution space has dimension n − r**. [Hef Thm. Two.III.3.13, p. 140]
- For an **n x n** matrix A, these are equivalent: rank A = n; A is nonsingular; the rows are independent; the columns are independent; every system Ax = d has exactly one solution. [Hef Cor. Two.III.3.14, p. 141]

### 4.3 The four fundamental subspaces

For an **m x n** matrix A of rank r (the name "four fundamental subspaces" is Strang's; each piece is in Hefferon):

| Subspace | Lives in | Dimension | How to find a basis |
|---|---|---|---|
| **Column space C(A)** | ℝᵐ | r | Pivot columns **of the original A**, or transpose-reduce-transpose (Hef Ex. 3.7) |
| **Row space C(Aᵀ)** | ℝⁿ | r | Nonzero rows of the echelon form (Hef Ex. 3.5) |
| **Null space N(A)** = {x : Ax = 0} | ℝⁿ | **n − r** | Solve Ax = 0; one vector per free variable (Hef Thm. 3.13) |
| **Left null space N(Aᵀ)** = {y : Aᵀy = 0} | ℝᵐ | **m − r** | Solve Aᵀy = 0 (same theorem applied to Aᵀ, which also has rank r) |

Check: dim C(Aᵀ) + dim N(A) = r + (n − r) = **n**; dim C(A) + dim N(Aᵀ) = r + (m − r) = **m**.

**Worked problem 8 (extension of Hef Ex. Two.III.3.7): all four subspaces of A.** A is 4 x 3 (m = 4, n = 3), rank r = 2.

1. **RREF of A** (row-reduce A itself):

```
[1 3 7]        [1 0 1]
[2 3 8]   →    [0 1 2]      pivot columns 1 and 2; free variable x3
[0 1 2]        [0 0 0]
[4 0 4]        [0 0 0]
```

2. **Column space** (in ℝ⁴, dim 2): the **original** columns 1 and 2: ⟨(1, 2, 0, 4), (3, 3, 1, 0)⟩. (Hefferon's basis ⟨(1, 2, 0, 4), (0, −3, 1, −12)⟩ spans the same plane.)
3. **Row space** (in ℝ³, dim 2): the nonzero RREF rows ⟨(1, 0, 1), (0, 1, 2)⟩.
4. **Null space** (in ℝ³, dim 3 − 2 = 1): from the RREF, x₁ = −x₃ and x₂ = −2x₃. With x₃ = 1: **⟨(−1, −2, 1)⟩**. Check row 1 of A: 1(−1) + 3(−2) + 7(1) = 0 ✓.
5. **Left null space** (in ℝ⁴, dim 4 − 2 = 2): solve Aᵀy = 0 → **⟨(−2, 1, 3, 0), (4, −4, 0, 1)⟩**. Check (−2, 1, 3, 0) against column 3 of A: −2(7) + 1(8) + 3(2) + 0(4) = 0 ✓.
6. **Dimension check:** 2 + 1 = 3 = n ✓; 2 + 2 = 4 = m ✓.

**Traps:**
- The column space of A is **not** the column space of its echelon form. Row operations change the columns. Use the **pivot positions** from the echelon form, but take the columns from the **original** A.
- The row space **can** be read from the echelon form (row operations keep it).

## 5. Linear Transformations (Linear Maps)

### 5.1 Definition and the quick tests

A function h : V → W is a **linear map** (homomorphism) if it **preserves addition**, h(v₁ + v₂) = h(v₁) + h(v₂), and **preserves scalar multiplication**, h(r·v) = r·h(v). [Hef Def. Three.II.1.1, p. 191] A linear map from a space **to itself** is a **linear transformation**. Note that some books use "linear transformation" for any linear map. [Hef Def. Three.II.1.12, Remark 1.13, p. 195]

- **One-line test:** h is linear **if and only if** h(c₁v₁ + c₂v₂) = c₁h(v₁) + c₂h(v₂) for all c₁, c₂, v₁, v₂. [Hef Lemma Three.II.1.7, p. 193]
- **Fast reject:** a linear map sends **0 to 0**. [Hef Lemma Three.II.1.6, p. 193] So h(x, y) = (x + 1, y) is **not** linear, because h(0, 0) = (1, 0).

**Method: "Is h linear?"**
1. Check h(0) = 0. If not → not linear.
2. Compute h(c₁v₁ + c₂v₂) and c₁h(v₁) + c₂h(v₂) separately and compare.
3. **Warning signs** of non-linearity: squares, products of variables, absolute values, added constants. Disprove with **one numeric counterexample** (for example, h(2v) ≠ 2h(v)).

**Worked problem 9 (Hef Ex. Three.II.1.8, p. 193).** f : ℝ² → ℝ⁴, f(x, y) = (x/2, 0, x + y, 3y). Show that f is linear.
- f(r₁(x₁, y₁) + r₂(x₂, y₂)) = ( (r₁x₁ + r₂x₂)/2, 0, (r₁x₁ + r₂x₂) + (r₁y₁ + r₂y₂), 3(r₁y₁ + r₂y₂) ).
- Regroup each component: = r₁(x₁/2, 0, x₁ + y₁, 3y₁) + r₂(x₂/2, 0, x₂ + y₂, 3y₂) = r₁f(x₁, y₁) + r₂f(x₂, y₂) ✓. **Linear.**

### 5.2 A linear map is fixed by its values on a basis

If you know h(β₁), ..., h(βₙ) for a basis, h is fixed everywhere: h(c₁β₁ + ... + cₙβₙ) = c₁h(β₁) + ... + cₙh(βₙ). [Hef Thm. Three.II.1.9, p. 193]

**Worked problem 10 (Hef Ex. Three.II.1.11, p. 194).** h : ℝ² → ℝ² with h(e₁) = (−1, 1) and h(e₂) = (−4, 4). Find h(3, −2).
1. Write (3, −2) = 3e₁ − 2e₂.
2. h(3, −2) = 3h(e₁) − 2h(e₂) = 3(−1, 1) − 2(−4, 4) = (−3 + 8, 3 − 8) = **(5, −5)**.

**Standard linear maps (Hefferon examples):** projection ℝ³ → ℝ² (drop z); the zero map; **the derivative d/dx on Pₙ**; **matrix transpose**; **rotation of the plane** by θ. [Hef Ex. Three.II.1.2-1.16, p. 191-195; Ex. Three.III.1.10, p. 217]

## 6. Range Space, Null Space and the Rank-Nullity Theorem

### 6.1 Definitions

- **Range space** R(h) = {h(v) | v ∈ V}, a subspace of W. Its dimension is the **rank** of h. [Hef Lemma Three.II.2.1, Def. 2.2, p. 200]
- **Null space (kernel)** N(h) = {v ∈ V | h(v) = 0}, a subspace of V. Its dimension is the **nullity** of h. [Hef Def. Three.II.2.11, p. 204]

> **Rank-nullity theorem.** For a linear map h : V → W,
> **rank(h) + nullity(h) = dim V** (the dimension of the **domain**). [Hef Thm. Three.II.2.14, p. 205]

**Plain meaning:** the domain's dimensions split into two parts. Some dimensions are **"squashed to zero"** (the null space). The rest **survive** as the range. Nothing is lost or created.

Consequences: rank(h) ≤ dim V, with equality **if and only if** nullity = 0. [Hef Cor. Three.II.2.17, p. 206] For an n-dimensional V, h is **one-to-one ⟺ N(h) = {0} ⟺ rank(h) = n**. [Hef Thm. Three.II.2.20, p. 207] So there is **no** linear map from ℝ² **onto** ℝ³. [Hef p. 206]

**Method: "Find the range, null space, rank and nullity, and verify the theorem."**
1. **Null space:** set h(v) = 0, solve, and write the solution with free parameters. Nullity = number of parameters.
2. **Range:** write h(v) for a general v and describe all outputs (which components are free and which are tied). Rank = number of free parameters in the output.
3. **Verify:** rank + nullity = dim(domain). If it fails, one of the two steps is wrong.

**Worked problem 11 (Hef Ex. Three.II.2.3 and 2.12, p. 200, 205).** d/dx : P₃ → P₃, a₀ + a₁x + a₂x² + a₃x³ ↦ a₁ + 2a₂x + 3a₃x².
- Range: every quadratic r + sx + tx² (take a₁ = r, a₂ = s/2, a₃ = t/3) → **rank 3**.
- Null space: derivative = 0 ⟺ a₁ = a₂ = a₃ = 0 → the constants {a₀} → **nullity 1**.
- Check: 3 + 1 = 4 = dim P₃ ✓.

**Worked problem 12 (Hef Ex. Three.II.2.4 and 2.13, p. 200, 205): a tricky one.** h : M₂ₓ₂ → P₃,

```
[a b]  ↦  (a + b + 2d) + c·x² + c·x³
[c d]
```

1. **Range:** the constant term a + b + 2d can be any number r; the x coefficient is always **0**; the x² and x³ coefficients are **equal** (both c = s). So R(h) = {r + s x² + s x³ | r, s ∈ ℝ} → **rank 2**.
2. **Null space:** output = 0 ⟺ c = 0 and a + b + 2d = 0 ⟺ d = −(a + b)/2, with a, b free. So N(h) = { [a b; 0 −(a+b)/2] } → **nullity 2**.
3. **Check:** 2 + 2 = 4 = dim M₂ₓ₂ ✓.
- **Why tricky:** the codomain P₃ has dimension 4, but the **range** has dimension 2. Rank is the dimension of the **range**, not of the codomain.

**Worked problem 13 (Hef Ex. Three.II.2.15, p. 206).** h : ℝ³ → ℝ⁴, (x, y, z) ↦ (x, y, 0, 0). Range = {(a, b, 0, 0)} → rank 2; null space = {(0, 0, z)} → nullity 1; 2 + 1 = 3 ✓.

## 7. Matrix Representation of a Linear Map

### 7.1 Idea

Once we fix a basis B for the domain and a basis D for the codomain, every linear map becomes a **matrix**, and applying the map becomes **matrix-vector multiplication**.

### 7.2 Recipe

h : V → W, B = ⟨β₁, ..., βₙ⟩ a basis of V (dim n), D a basis of W (dim m). [Hef Def. Three.III.1.2, p. 214]

**Method: "Find Rep_B,D(h)."**
1. Apply h to each **domain basis vector** β₁, ..., βₙ.
2. Write each image h(βⱼ) **in the codomain basis D**: find its coordinate column Rep_D(h(βⱼ)) (solve a small system).
3. Put these columns side by side: **column j = Rep_D(h(βⱼ))**. The result is m x n.
4. **Use it:** Rep_D(h(v)) = Rep_B,D(h) · Rep_B(v). [Hef Thm. Three.III.1.5, p. 215]

The rank of the matrix = the rank of the map it represents. [Hef Thm. Three.III.2.4, p. 225]

**Worked problem 14 (Hef Ex. Three.III.1.4, p. 214-215).** h : ℝ³ → P₁, h(a₁, a₂, a₃) = (2a₁ + a₂) + (−a₃)x, with
B = ⟨(0, 0, 1), (0, 2, 0), (2, 0, 0)⟩ and D = ⟨1 + x, −1 + x⟩.

1. **Images:** h(0, 0, 1) = −x; h(0, 2, 0) = 2; h(2, 0, 0) = 4.
2. **Coordinates in D:** solve c₁(1 + x) + c₂(−1 + x) = target, that is, constant: c₁ − c₂; x: c₁ + c₂.
   - −x: c₁ − c₂ = 0, c₁ + c₂ = −1 → c₁ = c₂ = −1/2 → (−1/2, −1/2).
   - 2: c₁ − c₂ = 2, c₁ + c₂ = 0 → (1, −1).
   - 4: → (2, −2).
3. **Matrix:**

```
Rep_B,D(h) = [ -1/2   1   2 ]
             [ -1/2  -1  -2 ]
```

**Worked problem 15 (Hef Ex. Three.III.1.9, p. 216-217): with a check.** π : ℝ³ → ℝ² projection (x, y, z) ↦ (x, y), with B = ⟨(1, 0, 0), (1, 1, 0), (−1, 0, 1)⟩ and D = ⟨(2, 1), (1, 1)⟩.
1. Images: (1, 0), (1, 1), (−1, 0).
2. Coordinates in D, from c₁(2, 1) + c₂(1, 1): (1, 0) → (1, −1); (1, 1) → (0, 1); (−1, 0) → (−1, 1).
3. Rep_B,D(π) = [ 1 0 −1 ; −1 1 1 ].
4. **Check with v = (2, 2, 1):** Rep_B(v): a(1,0,0) + b(1,1,0) + c(−1,0,1) = (2,2,1) → c = 1, b = 2, a = 1 → (1, 2, 1).
   Matrix × (1, 2, 1) = (1 + 0 − 1, −1 + 2 + 1) = (0, 2). Translate back: 0·(2, 1) + 2·(1, 1) = (2, 2) = π(2, 2, 1) ✓.

**Worked problem 16 (Hef Ex. Three.III.1.10, p. 217-218): rotation.** Rotate the plane counterclockwise by θ, standard bases. e₁ ↦ (cos θ, sin θ); e₂ ↦ (−sin θ, cos θ). So

```
Rep(tθ) = [ cos θ  -sin θ ]
          [ sin θ   cos θ ]
```

For θ = π/6: (3, −2) ↦ (3·√3/2 + 2·½, 3·½ − 2·√3/2) ≈ **(3.598, −0.232)**.

**Traps:**
- Columns come from the **domain** basis; coordinates are taken in the **codomain** basis.
- The matrix size is **(dim codomain) x (dim domain)**.
- Before you multiply, convert v into **B-coordinates**; after you multiply, convert the result **back** from D-coordinates.

### Exam practice - Unit I

| Question type | Method box |
|---|---|
| Is W a subspace? | Sec. 1.3 |
| Is v in span S? Describe span S | Sec. 1.4 |
| Independent or dependent? | Sec. 2.2 |
| Basis and dimension of W | Sec. 3.3 |
| Bases of the four fundamental subspaces | Sec. 4.3 |
| Is h linear? | Sec. 5.1 |
| Range, null space, verify rank-nullity | Sec. 6.1 |
| Matrix of h with respect to B, D | Sec. 7.2 |

1. Show that {(x, y, z) | x − 2y + z = 0} is a subspace of ℝ³. Find a basis and its dimension. (8)
2. Describe the span of {3x − x², 2x} in P₂. Is 1 + x in it? (6)
3. Find the four fundamental subspaces of A = [1 3 7; 2 3 8; 0 1 2; 4 0 4] and verify the dimension relations. (10)
4. Find the range space and null space of h : M₂ₓ₂ → P₃, h = (a + b + 2d) + cx² + cx³. Verify the rank-nullity theorem. (10)
5. Find the matrix of h(a₁, a₂, a₃) = (2a₁ + a₂) − a₃x with respect to the bases of Worked problem 14. (8)
6. Write the matrix of rotation by θ and rotate (3, −2) by π/6. (5)

Answer to 2, the part "is 1 + x in it?": no. 1 + x has constant term 1 ≠ 0.

---

# Part II - Unit IV: Random Variables and Probability Distributions

## 8. Random Variables, pmf, pdf, CDF, Mean and Variance

### 8.1 Idea

A **random variable** is a rule that gives **a number to every outcome** of a random experiment. Example: toss a coin 3 times; X = number of heads. HHH → 3; HHT, HTH, THH → 2; TTH, THT, HTT → 1; TTT → 0. [RV p. 1] Formally, X is a function from the sample space S to ℝ.

| | Discrete (DRV) | Continuous (CRV) |
|---|---|---|
| Values | Countable: 0, 1, 2, ... (usually counts) | All values in an interval (measurements) |
| Examples | Die face; marks; number of children; defective bulbs in a box | Rainfall; height, weight, age; time to run a mile |
| Probability at one point | P(X = c) can be > 0 | **P(X = c) = 0 always** |
| Described by | **pmf** p(x) = P(X = x) | **pdf** f(x); probability = **area** |

[RV p. 1-2]

### 8.2 pmf and pdf

- **pmf** (discrete): (i) p(xᵢ) ≥ 0; (ii) Σ p(xᵢ) = 1. The pairs {xᵢ, p(xᵢ)} are the **probability distribution**. [RV p. 1]
- **pdf** (continuous): (i) f(x) ≥ 0; (ii) ∫ f(x) dx over (−∞, ∞) = 1; and **P(a < X < b) = ∫ₐᵇ f(x) dx**. [RV p. 2]
- For a CRV, < and ≤ give the same probability, because a single point has probability 0. [RV p. 2; OS p. 340]

**Warning:** f(x) is **not** a probability. It can be larger than 1 (for example 6x(1 − x) reaches 1.5). Only **areas** under f are probabilities.

### 8.3 CDF (cumulative distribution function)

```
F(x) = P(X ≤ x)
Discrete:   F(x) = Σ p(xᵢ) over all xᵢ ≤ x            (a step function)
Continuous: F(x) = ∫ from -∞ to x of f(t) dt          (a smooth curve)
```

[RV p. 2] Properties that follow from the definition: F rises from 0 (far left) to 1 (far right) and never decreases; **P(a < X ≤ b) = F(b) − F(a)**; for a CRV, f(x) = F′(x).

Example: for the distribution x = −2, 0, 1, 2 with p = 0.2, 0.4, 0.3, 0.1 [RV DRV-1], F jumps by p(x) at each x: F = 0.2 on [−2, 0), 0.6 on [0, 1), 0.9 on [1, 2), 1 from 2 on.

![Discrete CDF](img/lap_cdf_step.png)

### 8.4 Mean and variance

[RV p. 2-3]

```
Discrete:    µ = E(X) = Σ x·p(x)          E(X²) = Σ x²·p(x)
Continuous:  µ = E(X) = ∫ x·f(x) dx        E(X²) = ∫ x²·f(x) dx
Variance:    σ² = V(X) = E[(X − µ)²] = E(X²) − [E(X)]²        (use the second form)
SD:          σ = √V(X)
```

**Properties:** E(a) = a; E(aX + b) = aE(X) + b; E(X + Y) = E(X) + E(Y); V(a) = 0; **V(aX) = a²V(X)**; **V(aX + b) = a²V(X)** (adding a constant does not change the spread). [RV p. 3]

**Trap:** V(2X) = 4V(X), not 2V(X). V(X + 4) = V(X).

### 8.5 Worked problems: discrete

**DRV problem 1 [RV DRV-1].** x: −2, 0, 1, 2; p: 0.2, 0.4, 0.3, 0.1. Find E(X), E(2X + 4), E(X² + 2), V(X), SD(X), V(2X).
- E(X) = −0.4 + 0 + 0.3 + 0.2 = **0.1**.
- E(2X + 4) = 2(0.1) + 4 = **4.2** (by the property; no new table).
- E(X²) = 4(0.2) + 0 + 1(0.3) + 4(0.1) = **1.5**; E(X² + 2) = **3.5**.
- V(X) = 1.5 − 0.1² = **1.49**; SD = √1.49 = **1.2206**; V(2X) = 4 × 1.49 = **5.96**.

**DRV problem 2: missing probability [RV DRV-2].** x: 2, 4, 6, 8, 10; p: 1/8, 1/6, A, 1/4, 1/12.
- Σp = 1 → A + 1/8 + 1/6 + 1/4 + 1/12 = 1 → A + 15/24 = 1 → **A = 3/8**.
- E(X) = 2/8 + 4/6 + 18/8 + 2 + 10/12 = **6**; E(X²) = 4/8 + 16/6 + 36(3/8) + 64/4 + 100/12 = **41**; V(X) = 41 − 36 = **5**.

**DRV problem 4: build the distribution first [RV DRV-4].** A bag has 5 red and 3 blue marbles. Draw 2. Rs 5 per red, Rs 8 per blue. Find the expected amount.
1. Possible amounts: 2 red → 10; 1 red + 1 blue → 13; 2 blue → 16.
2. Probabilities with combinations (8C2 = 28): P(10) = 5C2/28 = 10/28; P(13) = (5C1·3C1)/28 = 15/28; P(16) = 3C2/28 = 3/28. (Check: sum = 28/28 ✓.)
3. E(X) = (100 + 195 + 48)/28 = 343/28 = **12.25**.

**DRV problem 8 (tricky: quadratic in k) [RV DRV-8].** p(x) for x = 0..7: 0, k, 2k, 2k, 3k, k², 2k², 7k² + k.
1. Σp = 1 → 10k² + 9k = 1 → 10k² + 9k − 1 = 0 → (10k − 1)(k + 1) = 0 → k = 0.1 or k = −1.
2. **Reject k = −1** (a probability cannot be negative). **k = 0.1.**
3. P(X < 6) = 8k + k² = 0.81; P(X ≥ 6) = 9k² + k = 0.19 (check: 0.81 + 0.19 = 1 ✓); P(0 < X < 5) = 8k = 0.8.
4. E(X) = 1(0.1) + 2(0.2) + 3(0.2) + 4(0.3) + 5(0.01) + 6(0.02) + 7(0.17) = **3.66**.

**DRV problem 9 (tricky: infinite geometric series) [RV DRV-9].** p(x) = 2⁻ˣ, x = 1, 2, 3, ...
1. **Is it a pmf?** p(x) > 0, and Σ 2⁻ˣ = 1/2 + 1/4 + ... = (1/2)/(1 − 1/2) = **1** ✓ (geometric series a/(1 − r)).
2. P(X even) = 1/4 + 1/16 + ... = (1/4)/(1 − 1/4) = **1/3**.
3. P(X divisible by 3) = 1/8 + 1/64 + ... = (1/8)/(1 − 1/8) = **1/7**.
4. P(X ≥ 5) = (1/32)/(1 − 1/2) = **1/16**, or 1 − (1/2 + 1/4 + 1/8 + 1/16) = 1/16 ✓.
- **Insight:** for "even" the series starts at x = 2 with ratio 1/4; for "divisible by 3" it starts at x = 3 with ratio 1/8.

### 8.6 Worked problems: continuous

**General method for any CRV problem:**
1. Write the **support** (where f > 0). Every integral uses only those limits.
2. "Find k (or A)" → set the total area = 1.
3. Find the CDF F(x) once; then P(a < X < b) = F(b) − F(a).
4. "Find the median, a percentile, or c" → set F(c) = the given value and solve.
5. **Reject roots outside the support**, and write one line saying why.

**CRV problem 1 (tricky) [RV CRV-1].** f(x) = 6x(1 − x), 0 ≤ x ≤ 1. (i) Check the pdf. (ii) P(2/3 < X < 1). (iii) b with P(X < b) = P(X > b).

![pdf 6x(1-x)](img/lap_pdf_6x1x.png)

- (i) f ≥ 0 on [0, 1]; ∫₀¹(6x − 6x²)dx = [3x² − 2x³]₀¹ = 1 ✓. Keep **F(x) = 3x² − 2x³**.
- (ii) F(1) − F(2/3) = 1 − (4/3 − 16/27) = 1 − 20/27 = **7/27**.
- (iii) Equal halves → F(b) = 1/2 → 3b² − 2b³ = 1/2 → 4b³ − 6b² + 1 = 0. Try b = 1/2: 0.5 − 1.5 + 1 = 0 ✓. Factor: (2b − 1)(2b² − 2b − 1) = 0 → b = 1/2 or (1 ± √3)/2 = 1.366, −0.366. **Only b = 0.5 lies in [0, 1].**
- **Shortcut:** f(1 − x) = f(x), so f is symmetric about 1/2, and the median = 1/2.

**CRV problem 3: find A, then probabilities [RV CRV-3].** f(x) = A·e^(−x/5), x ≥ 0 (minutes on the phone).
1. ∫₀^∞ A e^(−x/5) dx = A·[−5e^(−x/5)]₀^∞ = 5A = 1 → **A = 1/5**.
2. CDF: F(x) = 1 − e^(−x/5).
3. P(X > 10) = e^(−2) = **0.1353**; P(X < 5) = 1 − e^(−1) = **0.6322**; P(5 < X < 10) = e^(−1) − e^(−2) = **0.2325**.

**CRV problem 4: mean and variance [RV CRV-4].** f(x) = 3x², 0 < x < 1.
- E(X) = ∫₀¹ 3x³ dx = **3/4**; E(X²) = ∫₀¹ 3x⁴ dx = 3/5; V(X) = 3/5 − 9/16 = **3/80 = 0.0375**.

**CRV problem 5: piecewise pdf [RV CRV-5].** f = kx on [0, 2); 2k on [2, 4); −kx + 6k on [4, 6).
1. Areas: ∫₀² kx dx = 2k; ∫₂⁴ 2k dx = 4k; ∫₄⁶ (−kx + 6k) dx = 2k. Total 8k = 1 → **k = 1/8**.
2. E(X) = **3**. Shortcut: the shape is symmetric about x = 3 (it rises on [0, 2], stays flat, then falls on [4, 6]).

**CRV problem 6: find c (percentile) [RV CRV-6].** f(x) = 0.25e^(−0.25x), x > 0. Find c with P(X < c) = 0.05.
1. F(c) = 1 − e^(−0.25c) = 0.05 → e^(−0.25c) = 0.95 → −0.25c = ln 0.95 = −0.05129 → **c = 0.2051**.

**CRV problem 7: not a pdf [RV CRV-7].** f = 2x on (0, 1], 4 − 2x on (1, 2). f ≥ 0, but the area = ∫₀¹ 2x dx + ∫₁² (4 − 2x) dx = 1 + 1 = **2 ≠ 1** → **not a pdf**. (Both conditions must hold.)

## 9. Binomial Distribution

### 9.1 When to use it (check all three)

[OS Sec. 4.3, p. 237]
1. A **fixed number n** of trials.
2. Each trial has **only two outcomes**: success (probability p) or failure (q = 1 − p).
3. Trials are **independent**, with the same p every time.

X = number of successes in n trials. Notation: **X ~ B(n, p)**. [OS p. 239] One trial (n = 1) is a **Bernoulli trial**. [OS p. 237]

### 9.2 Formulas

```
P(X = x) = nCx · pˣ · q⁽ⁿ⁻ˣ⁾,   x = 0, 1, ..., n
mean µ = np,   variance σ² = npq,   SD σ = √(npq)
```

Mean and variance: [OS p. 237]. **Why the pmf formula has this form:** one particular order with x successes and n − x failures has probability pˣqⁿ⁻ˣ (independent trials multiply), and nCx different orders give x successes. So we multiply.

**Words → inequality:** "at least 40" = P(X ≥ 40); "at most 12" = P(X ≤ 12); "more than 3" = P(X > 3) = P(X ≥ 4) (discrete!). [OS p. 239-240] **Complement trick:** P(X ≥ 1) = 1 − P(X = 0), and P(X > 12) = 1 − P(X ≤ 12). [OS p. 240]

### 9.3 Worked problems

**OS Ex. 4.11 (p. 238).** A coin weighted to p(head) = 0.25 is flipped 5 times. Find P(more than 3 heads).
1. X ~ B(5, 0.25), q = 0.75. "More than 3" = **X = 4 or 5**.
2. P(4) = 5C4 (0.25)⁴(0.75) = 5 × 0.00390625 × 0.75 = **0.0146**.
3. P(5) = (0.25)⁵ = **0.0010**.
4. P(X > 3) = 0.0146 + 0.0010 = **0.0156**.
- Full pmf: P(0..5) = 0.2373, 0.3955, 0.2637, 0.0879, 0.0146, 0.0010. The graph is **skewed right**, because p < 0.5. [OS p. 238]

![Binomial n=5 p=0.25](img/lap_binom_5_025.png)

**OS Ex. 4.13 (p. 239-240).** 41% of adult workers have only a high school diploma. 20 are chosen. Find P(at most 12), the expected number, and the SD.
1. X ~ B(20, 0.41), q = 0.59.
2. P(X ≤ 12) = Σ for x = 0..12 of 20Cx (0.41)ˣ(0.59)²⁰⁻ˣ = **0.9738** (by calculator; by hand, add 13 terms, or use 1 − [P(13) + ... + P(20)], which has 8 terms).
3. Expected number µ = np = 20 × 0.41 = **8.2**; σ = √(20 × 0.41 × 0.59) = **2.20**.

![Binomial n=20 p=0.41](img/lap_binom_20_041.png)

**OS Ex. 4.12 (setup) (p. 238-239).** 70% of students do homework on time; class of 50; P(at least 40)? Binomial because: two outcomes, fixed n = 50, the same p = 0.70, independent students. X ~ B(50, 0.70), question **P(X ≥ 40)**. (Computed: 0.0789.)

## 10. Poisson Distribution

### 10.1 When to use it

[OS Sec. 4.6, p. 250]
1. X = **number of events in a fixed interval** of time or space (calls per hour, typing errors per 100 pages), with a known **average rate**, events independent.
2. As an **approximation to the binomial** when **n is large and p is small** (for example p = 0.01, n = 1000), with µ = np.

Notation: X ~ P(µ); µ (or λ) = the mean **for the interval of interest**; **σ = √µ**. [OS p. 252]

### 10.2 Formulas

```
P(X = x) = e^(−µ) · µˣ / x!,   x = 0, 1, 2, ...     (no upper limit)
mean = µ,   variance = µ,   SD = √µ
```

The mean and SD are from OpenStax (p. 252); OpenStax evaluates the pmf with a calculator.

**Step 0, always: rescale the rate to the asked interval.** If the rate is 12 per 30 minutes, the rate per 5 minutes is 12 × 5/30 = 2. [OS Ex. 4.26, p. 250]

### 10.3 Worked problems

**OS Ex. 4.26 (p. 250).** 12 loaves per half hour on average. P(exactly 3 loaves in 5 minutes)?
1. µ = 12 × (5/30) = **2**.
2. P(X = 3) = e⁻² · 2³/3! = 0.1353 × 8/6 = **0.1804**.

**OS Ex. 4.29 (p. 252): tricky, "more than one".** Leah gets about 6 calls between 8 and 10 a.m. P(more than one call in the next 15 minutes)?
1. 2 hours = eight 15-minute intervals → µ = 6/8 = **0.75**.
2. "More than 1" = 2, 3, 4, ... (infinitely many terms) → use the **complement**: P(X > 1) = 1 − P(0) − P(1).
3. P(0) = e^(−0.75) = 0.4724; P(1) = 0.75 × 0.4724 = 0.3543.
4. P(X > 1) = 1 − 0.4724 − 0.3543 = **0.1734**.

**OS Ex. 4.27 (p. 251).** 6 bad cheques per day on average. P(fewer than 5)? = P(0) + ... + P(4) = e⁻⁶(1 + 6 + 18 + 36 + 54) = 115e⁻⁶ = **0.2851**.

**OS Ex. 4.28 (p. 251).** A reporter says "uh" 2 times per broadcast on average. P(more than 2)? = 1 − e⁻²(1 + 2 + 2) = 1 − 5e⁻² = **0.3233**.

![Poisson pmfs](img/lap_poisson.png)

| | Binomial | Poisson |
|---|---|---|
| Counts | Successes in **n fixed trials** | Events in a **fixed interval** |
| Values | 0 to n | 0, 1, 2, ... (no maximum) |
| Parameters | n, p | µ |
| Mean, variance | np, npq | µ, µ |

## 11. Uniform Distribution

### 11.1 Idea and formulas

All values between a and b are **equally likely**. The graph is a **flat rectangle**, so probabilities are **rectangle areas**. [OS Sec. 5.2, p. 295] Notation X ~ U(a, b).

```
f(x) = 1/(b − a),  a ≤ x ≤ b
F(x) = (x − a)/(b − a)
P(c < X < d) = (d − c)/(b − a)          (base × height)
µ = (a + b)/2,     σ² = (b − a)²/12,    σ = √((b − a)²/12)
```

Check with OpenStax's numbers for U(0, 23): µ = 11.50, σ = 6.64. [OS p. 296]

### 11.2 Worked problem (OS Ex. 5.2-5.3, p. 295-297)

A baby's smiling time X ~ U(0, 23) seconds; f(x) = 1/23.

**(a) P(2 < X < 18)** = (18 − 2) × (1/23) = 16/23 = **0.6957**.

![Uniform](img/lap_uniform.png)

**(b) 90th percentile k:** P(X < k) = 0.90 → (k − 0)/23 = 0.90 → **k = 20.7 seconds**.

**(c) Tricky (conditional): P(X > 12 | X > 8).**
- **Way 1 (new sample space):** given X > 8, X is uniform on (8, 23), so f = 1/15. P = (23 − 12)/15 = **11/15 = 0.7333**.
- **Way 2 (formula):** P(A | B) = P(A and B)/P(B) = P(X > 12)/P(X > 8) = (11/23)/(15/23) = **11/15**.
- "X > 12 and X > 8" is just "X > 12". [OS p. 297]

## 12. Normal Distribution

### 12.1 Idea and formulas

The bell curve. It is **symmetric about µ**, and **mean = median**. Changing µ **shifts** the curve; a larger σ makes it **wider and lower**, because the area must stay 1. Notation X ~ N(µ, σ). [OS p. 336]

```
f(x) = 1/(σ√(2π)) · e^(−(x − µ)²/(2σ²)),   −∞ < x < ∞
Standardize:   z = (x − µ)/σ        and back:   x = µ + zσ
P(X < x) = P(Z < z) = Φ(z)   from the standard normal table (area to the LEFT)
P(X > x) = 1 − Φ(z);   P(a < X < b) = Φ(z_b) − Φ(z_a);   Φ(−z) = 1 − Φ(z)
```

z = how many **standard deviations** x lies from the mean (positive = right, negative = left). [OS Sec. 6.1, p. 336-337] The standard normal Z ~ N(0, 1). OpenStax gives the tables in its Appendix H. [OS p. 341]

**Empirical rule (68-95-99.7):** about 68% of values lie within µ ± 1σ, 95% within ± 2σ, and 99.7% within ± 3σ. [OS p. 338]

![Empirical rule](img/lap_empirical_rule.png)

**Method for every normal question:**
1. Write X ~ N(µ, σ) and the question as an inequality.
2. **Draw the bell, mark µ and x, and shade** the asked area. (The sketch catches most sign errors.)
3. Convert to z = (x − µ)/σ.
4. Table → area to the **left**. For "greater than", use 1 − area.
5. **Reverse problems** (percentile, cutoff k): find z from the table for the given area, then **x = µ + zσ**.

### 12.2 Worked problems

**z-scores (OS Ex. 6.2-6.3, p. 337-338).**
- X ~ N(5, 2): x = 10 → z = (10 − 5)/2 = **2.5** (2.5 SD to the right); x = −3 → z = −4.
- Heights X ~ N(170, 6.28): x = 168 → z = **−0.32**; z = 1.27 → x = 170 + 1.27 × 6.28 = **177.98 cm**.
- z-scores **compare different scales**: x = 17 in N(5, 6) and y = 4 in N(2, 1) both have z = 2, so they are equally unusual.

**Empirical rule (OS Ex. 6.6, p. 340).** Y ~ N(172.36, 6.34): 68% between 166.02 and 178.70; 95% between 159.68 and 185.04; 99.7% between 153.34 and 191.38.

**OS Ex. 6.8 (p. 341-342).** Exam scores X ~ N(63, 5).
- **(a) P(X > 65):** z = (65 − 63)/5 = 0.4; table Φ(0.4) = 0.6554; P = 1 − 0.6554 = **0.3446**.

![Normal N(63,5)](img/lap_normal_6_8.png)

- **(b) P(X < 85):** z = 22/5 = 4.4, far in the right tail → **≈ 1**.
- **(c) 90th percentile k (reverse problem):** we need the area to the left = 0.90 → table: z ≈ 1.28 → k = 63 + 1.28 × 5 = **69.4**.

**Traps:**
- The table gives the **left** area. Read "more than" questions carefully.
- Use σ, **not** σ². In N(63, 5), OpenStax writes the **standard deviation** second.
- For a continuous variable, P(X ≥ x) = P(X > x).

### Exam practice - Unit IV

1. Define DRV and CRV with two examples each. State the conditions for a pmf and a pdf. (5)
2. p(x) = k, 3k, 5k, ..., 13k for x = 0..6. Find k, P(X ≥ 5), E(X), V(X). [RV DRV-7] (8)
3. f(x) = 6x(1 − x) on [0, 1]: check the pdf, find P(2/3 < X < 1) and the median. (8)
4. Find A for f(x) = Ae^(−x/5), x ≥ 0, and P(X > 10). (6)
5. A coin with P(head) = 0.25 is flipped 5 times. Find P(more than 3 heads), the mean and the SD. (6)
6. 6 calls arrive in 2 hours on average. Find P(more than 1 call in 15 minutes). (5)
7. X ~ U(0, 23). Find P(2 < X < 18), the 90th percentile, and P(X > 12 | X > 8). (8)
8. X ~ N(63, 5). Find P(X > 65) and the 90th percentile. (6)

Answer to 2: 49k = 1 → k = 1/49; P(X ≥ 5) = 24/49; E(X) = 4.1428; V(X) = 2.701. [RV DRV-7]

---

# Appendix: Formula and Method Sheet

**Unit I**

```
Subspace:     nonempty + closed under r1·s1 + r2·s2        (0 ∉ W → not a subspace)
Span [S]:     all linear combinations;  always a subspace
Independent:  c1v1 + ... + cnvn = 0  ⟹  all ci = 0         (no free variable after reduction)
Basis:        independent + spanning;  unique coordinates Rep_B(v)
Dimension:    dim ℝⁿ = n,  dim Pₙ = n + 1;  n vectors in n-dim space: independent ⟺ spanning
Rank:         row rank = column rank = number of pivots
Four subspaces (A is m×n, rank r):  C(A) r,  C(Aᵀ) r,  N(A) n − r,  N(Aᵀ) m − r
Linear map:   h(c1v1 + c2v2) = c1h(v1) + c2h(v2);   h(0) = 0
Rank-nullity: rank(h) + nullity(h) = dim(domain)
Matrix:       column j = Rep_D(h(βj));   Rep_D(h(v)) = H · Rep_B(v);   size (dim W) × (dim V)
Rotation:     [cos θ  −sin θ; sin θ  cos θ]
```

**Unit IV**

```
pmf: p ≥ 0, Σp = 1          pdf: f ≥ 0, ∫f = 1, P(a<X<b) = ∫ f       CRV: P(X = c) = 0
CDF: F(x) = P(X ≤ x);  P(a < X ≤ b) = F(b) − F(a);  f = F′
E(X) = Σ x p  or  ∫ x f;   V(X) = E(X²) − [E(X)]²;   E(aX + b) = aE(X) + b;   V(aX + b) = a²V(X)
Binomial B(n, p):  nCx pˣ qⁿ⁻ˣ;   µ = np;   σ² = npq
Poisson P(µ):      e^(−µ) µˣ / x!;   µ = σ²;   rescale the rate to the interval first
Uniform U(a, b):   f = 1/(b − a);   µ = (a + b)/2;   σ² = (b − a)²/12
Normal N(µ, σ):    z = (x − µ)/σ;   x = µ + zσ;   68-95-99.7 rule;   table = left area
```
