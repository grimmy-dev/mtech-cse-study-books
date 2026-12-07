# Advanced Data Structures - CIE 1 Study Book

M.Tech CSE · Semester 1 · Course MCE312IA (4 credits, 3:0:1)
**CIE 1 scope:** Unit I (complete) and Unit II without Maximum Flow.

## Sources

| Tag | Source | Type |
|---|---|---|
| [AT pN] | `1. Unit-I-AnalysisTechq_1.pdf` | Facilitator slides |
| [ADT pN] | `2. Unit-I-AbstractDataTypes_2.pdf` | Facilitator slides |
| [CA pN] | `3. Unit-I-CacheAwareEfficientAlgo_3.pdf` | Facilitator slides |
| [GR pN] | `1. Unit-2-Graphs.pdf` | Facilitator slides |
| [TS pN] | `2. Unit-2-TopologicalSort.pdf` | Facilitator slides |
| [DJ pN] | `3. Unit-2-DijkstraAlgo.pdf` | Facilitator slides |
| [BF pN] | `4. Unit-2-BellmanFord.pdf` | Facilitator slides |
| [DAG pN] | `5. Unit-2-ShotestPath in DAG.pdf` | Facilitator slides |
| [MST pN] | `6. Unit-2-MST.pdf` | Facilitator slides |
| [SCC pN] | `8. StronglyConnectedComponents.pdf` | Facilitator slides |
| [Erk p. N] | J. Erickson, *Algorithms*, 1st ed. (2019), CC BY 4.0, printed page N | Textbook |
| [Erk-UF p. N] | J. Erickson, *Lecture 11: Disjoint Sets* (2018), CC BY-NC-SA 4.0, page N | Author's notes |
| [ODS p. N] | P. Morin, *Open Data Structures* (Java ed. 0.1G), CC BY, printed page N | Textbook |
| [SW 1.4] | R. Sedgewick, K. Wayne, *Algorithms* 4e booksite, Sec. 1.4 "Analysis of Algorithms" (algs4.cs.princeton.edu/14analysis) | Author's site |

The slides are the main source. Many slide examples come from Cormen et al. (CLRS, the prescribed text, not free). The open textbooks fill only the syllabus points that the slides do not explain: lower bounds, analysis types, disjoint-set heuristics, empirical analysis, and the DFS and MST theory. All slide decks are in `resources/advanced_data_structures/`.

## Contents

- Part I - Unit I
  - [1. Algorithmic complexity measures](#1-algorithmic-complexity-measures) · [2. Abstract data types](#2-abstract-data-types) · [3. Cache-aware and cache-efficient algorithms](#3-cache-aware-and-cache-efficient-algorithms) · [4. Empirical performance analysis](#4-empirical-performance-analysis-brief)
- Part II - Unit II
  - [5. Graphs and representations](#5-graphs-and-representations) · [6. Breadth-first search](#6-breadth-first-search) · [7. Depth-first search](#7-depth-first-search) · [8. Topological sort](#8-topological-sort) · [9. Shortest paths](#9-shortest-paths) · [10. Minimum spanning trees](#10-minimum-spanning-trees) · [11. Strongly connected components](#11-strongly-connected-components)
- [CIE practice paper](#cie-practice-paper) · [Revision appendix](#revision-appendix)

## Coverage map

| Syllabus topic | Sec. | Depth | Main source |
|---|---|---|---|
| Asymptotic analysis, worst case, average case | 1 | Core | AT, ODS |
| Lower bounds | 1.5 | Core | AT, ODS |
| Stacks, queues, lists, dictionary | 2.2-2.4, 2.6 | Core | ADT |
| Disjoint sets | 2.5 | Core | ADT, Erk-UF |
| Memory hierarchy, locality, cache misses, cache-aware design, practical performance | 3 | Core | CA |
| Empirical performance analysis (EL component) | 4 | Brief | SW 1.4, CA |
| Graph representations | 5 | Core | GR |
| BFS and DFS with applications | 6, 7 | Core | GR, Erk |
| Topological sort | 8 | Core | TS, Erk |
| Dijkstra, Bellman-Ford, shortest paths in a DAG | 9 | Core | DJ, BF, DAG |
| MST: Prim and Kruskal with applications | 10 | Core | MST, Erk |
| Strongly connected components | 11 | Core | SCC |
| Maximum flow | - | Not in CIE 1 | - |

---

# Part I - Unit I

## 1. Algorithmic Complexity Measures

> **Key idea:** we do not count exact steps. We describe how the running time **grows** when the input size n grows, and we put algorithms into growth classes.

### 1.1 Concept

**Asymptotic analysis** calculates the running time of an algorithm in mathematical units, to find the limits of a program ("run-time performance"). It finds the **best-case, worst-case and average-case** time. [AT p2]

We do not count the exact number of steps. This is tedious and not useful: different operations take different times, and the same program can run at different speeds from run to run (caching, other processes). We want **categories** of running time. Example: f₁(n) = n² steps, f₂(n) = 2n + 100, f₃(n) = 3n + 1. f₂ and f₃ are in the same category (linear). f₁ grows faster than both. [AT p4-5]

| Term | Meaning |
|---|---|
| **Upper bound** | the **maximum** time a program can take for inputs of size n (maximum guaranteed time) |
| **Lower bound** | the **minimum** time a program takes for inputs of size n (minimum guaranteed time) |

[AT p3]

### 1.2 O, Ω and Θ

```
O(g(n)) = { f(n) : there exist positive constants c and n₀ such that
                   0 ≤ f(n) ≤ c·g(n)  for all n ≥ n₀ }                upper bound

Ω(g(n)) = { f(n) : there exist positive constants c and n₀ such that
                   0 ≤ c·g(n) ≤ f(n)  for all n ≥ n₀ }                lower bound

Θ(g(n)) = { f(n) : there exist positive constants c₁, c₂ and n₀ such that
                   0 ≤ c₁·g(n) ≤ f(n) ≤ c₂·g(n)  for all n ≥ n₀ }     tight bound

f(n) = Θ(g(n))   ⟺   f(n) = O(g(n))  and  f(n) = Ω(g(n))
```

| Symbol | Name | Meaning |
|---|---|---|
| f(n) | cost function | running time (steps) of the algorithm on input size n |
| g(n) | comparison function | a simple function such as n, n², n log n |
| c, c₁, c₂ | constants | fixed positive numbers, independent of n |
| n₀ | threshold | the bound must hold only for n ≥ n₀ (large inputs) |

[AT p8-19]

- **Big O:** f(n) is bounded **above** by a constant multiple of g(n) for all large n. We use O most, because it bounds the running time from above. [AT p9-12]
- **Omega:** f(n) is bounded **below** by a constant multiple of g(n). [AT p14]
- **Theta:** f(n) is bounded **above and below** by constant multiples of g(n), with different constants. [AT p17-18]
- Examples: 3n², ½n² + 100, n² + 5n + 40 and 3n² + n log n are all **Θ(n²)**. [AT p19]

![Fig 1.1 - Relations between Theta, O, Omega](img/ads_bounds_relations.png)
*Fig. 1.1 - Θ, O and Ω as regions. Source: slide [AT p23] (figure from CLRS).*

**How to read it:** in each plot, f(n) is the wavy curve and the yellow band is where the bound allows f to be. Left (Θ): after n₀, f stays **between** c₁g(n) and c₂g(n). Middle (O): after n₀, f stays **below** cg(n). Right (Ω): after n₀, f stays **above** cg(n). Before n₀ the function may do anything: only large n matters.

**Comparison of functions** (analogy with two numbers a and b): [AT p41]

| Notation | Like | Meaning |
|---|---|---|
| f(n) = O(g(n)) | a ≤ b | f grows no faster than g |
| f(n) = Ω(g(n)) | a ≥ b | f grows at least as fast as g |
| f(n) = Θ(g(n)) | a = b | same growth |
| f(n) = o(g(n)) | a < b | f grows strictly slower |
| f(n) = ω(g(n)) | a > b | f grows strictly faster |

### 1.3 Worst case, best case, average case

| Case | Question it answers | Source |
|---|---|---|
| **Worst case** | what is the longest running time over all inputs of size n? | AT p24 |
| **Best case** | what is the shortest running time? | AT p24 |
| **Average case** | what is the running time on random (typical) data? | AT p24 |

Morin names three kinds of running-time guarantee for a data structure: [ODS p. 20]

```
Worst-case f(n)   one operation NEVER takes longer than f(n)
Amortized  f(n)   a sequence of m operations takes at most m·f(n) in total;
                  one operation may take longer, but the average over the
                  sequence is at most f(n)
Expected   f(n)   the running time is a random variable (random choices made
                  by the data structure) and its expected value is at most f(n)
```

**Example (stack on an expandable array):** a push that finds the array full must copy all n elements into a bigger array, so the **worst case** of one push is **O(n)**. But copying happens rarely, so the push is **O(1) on average**. [ADT p44] Sedgewick and Wayne state the same fact as an **amortized** bound: for a resizing-array stack, any sequence of N operations from empty takes time proportional to N, that is, **amortized constant time** per operation. [SW 1.4]

> **Trap (common misunderstanding):** do not confuse **worst case** with **upper bound**. An upper bound (O) describes a **growth rate**. The worst case describes the **worst input** among all inputs of one size. Each case (worst, best, average) has its own O, Ω and Θ. [AT p35]

### 1.4 Proving and disproving a bound

To **prove** a bound, find constants c and n₀ that make the inequality true. To **disprove** a bound, assume it is true (so c and n₀ exist) and derive a **contradiction**. [AT p25-28]

```
PROBLEM 1.1                                                     [AT p25-26]
Show that 5n² − 15n + 100 is Θ(n²).

→ O(n²):  need 5n² − 15n + 100 ≤ c·n² for n > n₀
          divide by n²:  5 − 15/n + 100/n² ≤ c
          −15/n lies between −15 and 0, so drop it (it only lowers the left side)
          100/n² ≤ 100 for n ≥ 1
          take n₀ = 1, c = 5 + 100 = 105
→ Ω(n²):  need 5n² − 15n + 100 ≥ c·n² for n > n₀
          divide by n²:  5 − 15/n + 100/n² ≥ c
          100/n² > 0, so drop it (it only raises the left side)
          for n ≥ 4: 5 − 15/n ≥ 5 − 15/4 = 1.25
          take n₀ = 4, c = 1.25 (or any smaller positive value)

Answer   O(n²) and Ω(n²) hold, so 5n² − 15n + 100 = Θ(n²).
```

```
PROBLEM 1.2   (disproof)                                        [AT p27-28]
Is 5n² = O(n)?

Step 1   Assume yes: there are c and n₀ with 5n² ≤ c·n for all n > n₀
Step 2   Divide by n:  5n ≤ c for all n > n₀
Step 3   c is a fixed constant, but 5n grows without limit.
         For n > c/5 the inequality fails.  Contradiction.

Answer   No. 5n² is NOT O(n).
```

### 1.5 Lower bounds

The term "lower bound" has two meanings. Keep them apart in an answer.

1. **Lower bound of a function (Ω):** the running time of one algorithm is at least c·g(n) for large n (Sec. 1.2). [AT p3, p13]
2. **Lower bound of a problem:** **every** algorithm that solves the problem (in a given model) needs at least this much time. This bound tells us when to stop searching for a faster algorithm.

**Example: comparison-based sorting needs Ω(n log n) comparisons.** [ODS p. 235-237]

A deterministic comparison sort on n distinct elements is a **binary comparison tree**. Each internal node compares two elements a[i] and a[j]; the result (< or >) selects the left or right subtree. Each leaf is one output order (a permutation).

![Fig 1.2 - Comparison tree for n = 3](img/ads_ods_comparison_tree.png)
*Fig. 1.2 - A comparison tree that sorts a[0], a[1], a[2]. Source: Morin, Open Data Structures, Fig. 11.5, p. 236.*

**How to read it:** start at the root and compare a[0] with a[1]. Follow the edge that matches the result, and compare again. Each leaf gives the sorted order for that path. There are **3! = 6 leaves**, and the longest root-to-leaf path has **3 comparisons**.

```
Argument (decision-tree lower bound)                            [ODS p. 236-237]
1.  The tree must have at least n! leaves.
    (If two input orders reach the same leaf, one of them is sorted wrongly.)
2.  A binary tree with k leaves has height at least log₂ k.
3.  So some input needs at least log₂(n!) comparisons.
4.  log₂(n!) = log n + log(n − 1) + ... + log 1 = n log n − O(n)

Theorem   Every deterministic comparison-based sort performs at least
          log₂(n!) = n log n − O(n) comparisons on some input.
          → comparison sorting is Ω(n log n) in the worst case.
          The result also holds for randomized comparison sorts.
```

Consequence: MergeSort and HeapSort, with O(n log n) comparisons, are **asymptotically optimal** among comparison sorts. [ODS p. 235]

### 1.6 Rules of thumb and growth classes

[AT p29-30]
- Drop **multiplicative constants**: 14n² → n²; 7 log n → log n.
- Drop **lower-order terms**: n + 5 → n; n² + n → n².
- nᵃ dominates nᵇ if a > b: n^1.5 dominates n^1.4.
- aⁿ dominates bⁿ if a > b: 3ⁿ dominates 2ⁿ.
- **Any exponential dominates any polynomial**: 3ⁿ dominates n⁵.
- **Any polynomial dominates any logarithm**: n dominates log n; n² dominates n log n.
- **Do not drop terms in different variables**: n² + m stays n² + m.

| Class | Name | Slide example [AT p32-34] |
|---|---|---|
| O(1) | constant | add two 32-bit numbers; even/odd test |
| O(log n) | logarithmic | binary search (discards half the input each step) |
| O(n) | linear | find an item in a linked list; largest element of an array |
| O(n log n) | log-linear | MergeSort (divide and conquer with linear recombine) |
| O(n²) | quadratic | insertion sort (double nested loop) |
| O(2ⁿ) | exponential | enumerate all subsets |
| O(n!) | factorial | enumerate all permutations |

![Fig 1.3 - Practical complexity](img/ads_growth_chart.png)
*Fig. 1.3 - Growth of n, log n, n log n, n², n³ and 2ⁿ for n = 1 to 20. Source: slide [AT p36].*

**How to read it:** at n = 20, log n and n are still near the floor, n log n rises slowly, n² leaves the chart near n = 16, and n³ and 2ⁿ leave it before n = 8. The order of growth matters more than any constant once n is large.

### 1.7 Summations used in analysis

Loops give sums. These closed forms appear in the slides. [AT p43-46]

```
Constant           Σ_{i=a}^{b} 1          = b − a + 1
Arithmetic         Σ_{i=1}^{n} i          = n(n + 1)/2                = Θ(n²)
Quadratic          Σ_{i=1}^{n} i²         = n(n + 1)(2n + 1)/6        = Θ(n³)
Cubic              Σ_{i=1}^{n} i³         = n²(n + 1)²/4              = Θ(n⁴)
Geometric          Σ_{k=0}^{n} xᵏ         = (xⁿ⁺¹ − 1)/(x − 1),  x ≠ 1
                   Σ_{k=0}^{∞} xᵏ         = 1/(1 − x),           |x| < 1
Linear-geometric   Σ_{i=1}^{n} i·cⁱ       = (n·cⁿ⁺² − (n + 1)·cⁿ⁺¹ + c)/(c − 1)²,  c ≠ 1
Harmonic           Hₙ = Σ_{k=1}^{n} 1/k   = ln n + O(1)
Telescoping        Σ_{k=1}^{n} (aₖ − aₖ₋₁) = aₙ − a₀
Differentiating    Σ_{k=0}^{∞} k·xᵏ       = x/(1 − x)²,          |x| < 1
```

### 1.8 The Master Theorem

For a **divide-and-conquer** algorithm that splits a problem of size n into **a** subproblems of size **n/b**, with cost **f(n)** to divide and combine: [AT p48-50]

```
T(n) = a·T(n/b) + f(n),    T(1) = c,    a ≥ 1,  b ≥ 2,  c > 0,  f(n) = Θ(nᵈ), d ≥ 0

        Θ(nᵈ)              if a < bᵈ      (combine work dominates)
T(n) =  Θ(nᵈ · log n)      if a = bᵈ      (work equal at every level)
        Θ(n^(log_b a))     if a > bᵈ      (leaves dominate)
```

| Symbol | Name | Meaning |
|---|---|---|
| a | branching factor | number of subproblems |
| b | shrink factor | each subproblem has size n/b |
| d | combine exponent | divide + combine cost is Θ(nᵈ) |
| log_b a | critical exponent | compare it with d |

T(n) must be **monotonically increasing**. [AT p50]

```
PROBLEM 1.3   (four slide recurrences)                          [AT p51-55]

→ T(n) = 9T(n/3) + n:          a = 9, b = 3, d = 1;  9 > 3¹  →  Θ(n^log₃9) = Θ(n²)
→ T(n) = T(n/2) + ½n² + n:     a = 1, b = 2, d = 2;  1 < 2²  →  Θ(n²)
→ T(n) = 2T(n/4) + √n + 42:    a = 2, b = 4, d = ½;  2 = 4^½ →  Θ(√n · log n)
→ T(n) = 3T(n/2) + ¾n + 1:     a = 3, b = 2, d = 1;  3 > 2¹  →  Θ(n^log₂3)

Note     log₂3 = 1.5849..., so do NOT write Θ(n^1.584):
         n^1.584 is not Θ(n^1.5849). Keep the exact exponent log₂3.
```

**When the Master Theorem does not apply** [AT p52]: T(n) is not monotone (for example sin n); f(n) is not a polynomial (for example T(n) = 2T(n/2) + 2ⁿ); b is not a constant. The theorem gives only the asymptotic class; it does not solve the recurrence exactly.

---

## 2. Abstract Data Types

> **Key idea:** an ADT says **what** operations do, not **how**. The data structure behind it can change without changing the program that uses it.

### 2.1 Concept

An **abstract data type (ADT)** is a **collection of data together with a set of operations** on that data. Its **specification** says what the operations do, not how they are implemented. **Data structures** are part of the **implementation** of an ADT. A program can use an ADT without knowing its implementation. [ADT p2]

![Fig 2.1 - ADT illustration](img/ads_adt_illustration.png)
*Fig. 2.1 - An application program talks to an ADT only through its public functions (the interface). Source: slide [ADT p3].*

**How to read it:** the application program on the left calls the **public functions** through the interface. The **private functions** and the **data structures** (an array or a linked list in memory) are inside the ADT and hidden. If we replace the array with a linked list, the application does not change.

An **exception** is the error condition when an operation cannot run; the operation "throws" it. Example: pop or top on an empty stack throws **EmptyStackException**. [ADT p40]

### 2.2 Stack

A stack is a **Last-In First-Out (LIFO)** list, like a pile of plates: the last item put on is the first item taken off. It can be **fixed-size or dynamic**, and it can use an **array** or a **linked list**. [ADT p12-13]

| Operation | Meaning |
|---|---|
| push(x) | insert x on top |
| pop() | remove and return the top element |
| top() / peek() | return the top element without removing it |
| isEmpty(), isFull(), size() | status |

[ADT p14, p38]

```
Stack ADT axioms                                                [ADT p38]
Pop(Push(S, v)) = S          (push then pop gives back the same stack)
Top(Push(S, v)) = v          (the top is the last value pushed)
```

**Array implementation** [ADT p15-20, p27]:

```
top = −1                                   (empty stack)
push(x):  if top ≥ MAX − 1 → overflow   else  array[++top] = x
pop():    if top < 0       → underflow  else  return array[top−−]
```

**Linked-list implementation** [ADT p24-29]: a pointer **top** to the first node; the first node is the stack top.

```
push(x):  t = new node(x);  t→next = top;  top = t
pop():    x = top→data;  t = top;  top = top→next;  delete t;  return x
```

The linked stack is "full" only when `new` fails (no free memory).

| Operation | Fixed array | Expandable array (doubling) | Singly linked list |
|---|---|---|---|
| pop() | O(1) | O(1) | O(1) |
| push(o) | O(1) | O(n) worst, O(1) average | O(1) |
| top() | O(1) | O(1) | O(1) |
| size(), isEmpty() | O(1) | O(1) | O(1) |

[ADT p44]

**Application: infix to postfix.** In **infix**, operators are between operands (A + B * C). In **postfix** (**Reverse Polish Notation**), operands come before their operators (A B C * +). Postfix needs **no precedence rules and no parentheses**, so a machine evaluates it with one stack in one left-to-right pass. [ADT p36-37]

Rules (scan left to right, use a stack for operators): [ADT p33-35]
1. **Operand** → print it.
2. **Left parenthesis** → push it.
3. **Right parenthesis** → pop and print until a left parenthesis; discard both parentheses.
4. **Operator:** if the stack is empty or has "(" on top → push. If its precedence is **higher** than the top → push. If **lower** → pop and print the top, then test again. If **equal** → use associativity: left-to-right → pop and print, then push; right-to-left → push.
5. **End of input** → pop and print all operators.

```
PROBLEM 2.1   (infix to postfix)                                [ADT p36]
Convert A * (B + C * D) + E.

Symbol   Stack    Output         Reason
A                 A              operand
*        *        A              stack empty → push
(        * (      A              push "("
B        * (      A B            operand
+        * ( +    A B            "(" on top → push
C        * ( +    A B C          operand
*        * ( + *  A B C          * higher than + → push
D        * ( + *  A B C D        operand
)        *        A B C D * +    pop until "("
+        +        A B C D * + *  + lower than * → pop *, then push +
E        +        A B C D * + * E
end               A B C D * + * E +

Answer   A B C D * + * E +
More     (A+B)*C → AB+C*      A+B*C+D → ABC*+D+
         (A+B)*(C+D) → AB+CD+*      A*B+C*D → AB*CD*+          [ADT p32]
```

```
PROBLEM 2.2   (trace stack operations)                          [ADT p41, p43]
→ push(5), push(3), push(7), push(pop() + 1), peek()
     after pushes: (5, 3, 7);  pop() = 7, push 8 → (5, 3, 8);  peek() = 8
→ push(6), push(5), push(pop() * 2)
     pop() = 5, push 10 → stack (6, 10), top = 10
```

```
PROBLEM 2.3   (reverse a stack)                                 [ADT p42]
def reverse(stack):
    new_stack = Stack()
    while stack.size() != 0:
        new_stack.push(stack.pop())
    return new_stack
Cost     n pops and n pushes → O(n)
```

### 2.3 Queue

A queue is a **First-In First-Out (FIFO)** list, **open at both ends**: insert (**enqueue**) at the **rear**, remove (**dequeue**) from the **front**. It can use arrays or linked lists. [ADT p46-47]

ADT operations: New(), Enqueue(Q, o), Dequeue(Q), Front(Q), Size(Q), IsEmpty(Q). Dequeue and Front give an **error on an empty queue**. [ADT p56]

```
Queue ADT axioms                                                [ADT p56]
Front(Enqueue(New(), v))              = v
Dequeue(Enqueue(New(), v))            = New()
Front(Enqueue(Enqueue(Q, w), v))      = Front(Enqueue(Q, w))
Dequeue(Enqueue(Enqueue(Q, w), v))    = Enqueue(Dequeue(Enqueue(Q, w)), v)
```

Read the last two axioms as: "adding v at the rear does not change what is at the front".

**Linked-list queue** [ADT p47-54]: two pointers, **front** (delete side) and **rear** (insert side).

```
enqueue(x):  t = new node(x)
             if queue empty: front = rear = t
             else: rear→next = t;  rear = t
dequeue():   t = front;  front = front→next;  delete t
peek():      return front→data
isEmpty():   front == NULL
```

Each operation is **O(1)**. Slide run: enqueue 10, 20, 30, 40, 50; dequeue removes 10; size = 4; peek = 20. [ADT p54]

**Problem with a simple array queue:** after some dequeues, the front index moves forward. Free cells stay at the start of the array, but enqueue cannot use them, because the rear is at the end. The usable storage shrinks. **Fix: circular array indexing**, where the index wraps from the last cell to cell 0. [ADT p55]

Complexity is the same as the stack table: O(1) for all operations, except enqueue on an expandable array (O(n) worst). [ADT p59]

**Applications:** direct: waiting lists, access to shared resources (printer), multiprogramming. Indirect: auxiliary structure in algorithms (BFS, Sec. 6), component of other data structures. [ADT p60]

**Deque** (double-ended queue): insert and remove at **both ends** (insertFirst, insertLast, removeFirst, removeLast, first, last). On a **doubly linked list** all are O(1). On a **singly linked list**, removal at the tail is O(n), because we cannot reach the node before the tail. A deque can act as **both a stack and a queue**. [ADT p84-86]

### 2.4 List

A **linked list** is a structure that can change during execution. **Pointers** connect successive elements, and the **last element points to NULL**. It grows and shrinks as needed and does not waste space. We must keep a pointer to the **first element (head)**. [ADT p61, p65-66]

```
Insert after node curr:        tmp = new node
                               tmp→next = curr→next
                               curr→next = tmp
Delete the node after curr:    tmp = curr→next
                               curr→next = tmp→next
                               free(tmp)
```

In words: to insert, the new node first links to its successor, then the predecessor links to the new node (the other order loses the rest of the list). To delete, the predecessor's pointer skips the deleted node. [ADT p67-71]

| Arrays suit | Linked lists suit |
|---|---|
| insert/delete at the end | insert/delete anywhere |
| **random access** to any element (O(1)) | **sequential access** |
| searching for a value (binary search if sorted) | unknown number of elements |

[ADT p72]

**Types:** **singly linked (linear)**; **circular** (the last node points back to the first); **doubly linked** (pointers in both directions; traverse forward or backward; keep head and tail). Basic operations: create, traverse, search, insert, delete, concatenate. [ADT p62-64, p73-83]

### 2.5 Disjoint Sets

A **disjoint-set** data structure (union-find) stores a collection of **non-overlapping** dynamic sets. The number and content of the sets can change, but they always stay disjoint. Each set has a **representative** (leader) element that names it: S = {a, b, c} can be named a. [ADT p88-91; Erk-UF p. 1]

| Operation | Meaning |
|---|---|
| **Make-Set(x)** | create the singleton set {x}; x is its representative |
| **Union(x, y)** | replace the sets Sx and Sy with Sx ∪ Sy |
| **Find-Set(x)** | return the representative of the set that contains x |

[ADT p91, p93-94]

```
PROBLEM 2.4   (operations)                                      [ADT p92]
Make-Set(a), Make-Set(b), Make-Set(c), Make-Set(d)  →  {a} {b} {c} {d}
Union(a, b)                                          →  {a, b} {c} {d}
Union(c, d)                                          →  {a, b} {c, d}
Find-Set(b) = a,   Find-Set(d) = c
Union(b, d)                                          →  {a, b, c, d}
```

**Representation as reversed trees** [Erk-UF p. 1-2]: each element points to a **parent**; the representative points to itself and is the **root**. Find follows parent pointers up to the root. Union makes one root the child of the other.

```
MakeSet(x):  parent(x) = x
Find(x):     while x ≠ parent(x): x = parent(x)
             return x
Union(x, y): x = Find(x);  y = Find(y);  parent(y) = x
```

Without care, a sequence of unions can build a long chain, and Find costs **Θ(n)**. Two heuristics fix this:

```
Union by rank (depth)                                           [Erk-UF p. 2, 4-5]
  keep rank(x) = upper bound on tree height; MakeSet sets rank 0
  Union: attach the root with SMALLER rank under the root with larger rank;
         if ranks are equal, pick one as the new root and add 1 to its rank
  → a root of rank d has at least 2ᵈ elements, so height ≤ log₂ n
  → Find and Union are O(log n) in the worst case

Path compression                                                [Erk-UF p. 4]
  Find(x): if x ≠ parent(x): parent(x) = Find(parent(x))
           return parent(x)
  → every node on the search path now points straight to the root

Both together → amortized cost per operation O(log* n): almost constant
  (log* n = number of times you apply log before the value is below 1)
```

**Linked-list representation** (slides): each set is a linked list; every element keeps a pointer to the leader. Find is O(1). Union rewrites the leader pointers of one list. With the **weighted-union heuristic** (always rewrite the **smaller** list), a sequence of m Make-Set and n Union operations takes **O(m + n log n)** time, because each element changes leader at most log n times (its set at least doubles each time). [Erk-UF p. 3-4; MST p42-46]

**Applications:** network connectivity; **cycle detection** in an undirected graph; **Kruskal's MST** (Sec. 10.5); connected components of a graph as edges are added; games. [ADT p95-96; Erk-UF p. 1]

![Fig 2.2 - Cycle detection with disjoint sets](img/ads_dsu_cycle.png)
*Fig. 2.2 - Graph 1 has a cycle; Graph 2 has none. Source: slide [ADT p99].*

**How to read it:** Graph 1 has the edges 0-1, 0-4, 1-3, 4-5, 4-2 and 2-3; the last edge closes the loop 0-4-2-3-1-0. Graph 2 has the same edges except 2-3, so it is a tree with no cycle.

```
PROBLEM 2.5   (cycle detection on Fig. 2.2)                     [ADT p99-100]
Rule     for each edge (u, v):  if Find(u) = Find(v) → cycle
                                 else Union(u, v)

Graph 1  edges 0-1, 0-4, 1-3, 4-5, 4-2, 2-3
→ 0-1:  different sets → Union    {0,1} {2} {3} {4} {5}
→ 0-4:  different      → Union    {0,1,4} {2} {3} {5}
→ 1-3:  different      → Union    {0,1,3,4} {2} {5}
→ 4-5:  different      → Union    {0,1,3,4,5} {2}
→ 4-2:  different      → Union    {0,1,2,3,4,5}
→ 2-3:  Find(2) = Find(3)  → CYCLE (2-3 closes 2-4-0-1-3-2)

Graph 2  edges 0-1, 0-4, 1-3, 4-5, 4-2
→ all five edges join different sets → NO cycle (6 vertices, 5 edges: a tree)
```

### 2.6 Dictionary and Set

The **Dictionary (Map)** ADT stores **(key, value) pairs**. Keys are **unique** and **comparable**; values need not be unique. Example: words are keys, their explanations are values. [ADT p101-103]

| Operation | Meaning |
|---|---|
| create, destroy | make or remove the dictionary |
| isEmpty | test for no pairs |
| **insert / put(k, v)** | add the pair; if k exists, replace its old value |
| **find / get(k)** | return the value of k; null or an exception if k is missing |
| **delete / remove(k)** | remove the pair; an exception if k is missing |

[ADT p103-110, p117-119]

Dictionaries are often implemented as **hash tables**. A dictionary is **unordered**; it is arranged for fast retrieval by key. [ADT p104]

| Implementation (n pairs) | Insert | Find | Delete |
|---|---|---|---|
| unsorted array | O(1) | O(n) | O(n) |
| unsorted linked list | O(1) | O(n) | O(n) |
| sorted array | O(n) (shift) | O(log n) (binary search) | O(n) |
| sorted linked list | O(n) | O(n) | O(n) |
| hash table | O(1) | O(1) | O(1) |

[ADT p126, p128] (Hash-table costs are average-case; hashing is in Unit III.)

**Uses:** router tables, OS page tables, compiler symbol tables, databases, inverted indexes, phone directories. [ADT p127]

```
PROBLEM 2.6   (dictionary and set operations)                   [ADT p115-116, p124-125]
→ scores = {13:23, 9:84, 46:22, 23:75};  scores[23]           = 75
→ countries["Ireland"] = ["Dublin", 11]; countries["Ireland"][1] = 11
→ Set([1, 2, 3, 4, 1, 4])                                    = {1, 2, 3, 4}  (duplicates removed)
→ Set([1, 3, 5, 7]).union(Set([2, 3, 4, 5]))                 = {1, 2, 3, 4, 5, 7}
→ Set([1, 3, 5, 7]).intersection(Set([2, 3, 4, 5]))          = {3, 5}
→ Set([1, 2, 3]).subset(Set([2, 3, 4]))                      = False (1 is not in set 2)
```

The **Set** ADT stores **only keys**: unique, unordered, unindexed. A set is a dictionary without values, so the same structures work for both. [ADT p120-122]

```
SCENARIO 2.1   (pick the ADT)                                   [ADT p12-128]
(a) The browser "Back" button returns to the last page visited.
(b) A shared office printer must print jobs in the order they arrive.
(c) A phone app looks up a contact's number from the name.
(d) A network admin must know, as cables are added, whether two computers
    are already connected.

(a) last visited = first returned → STACK (push on visit, pop on Back)
(b) first come, first served → QUEUE (enqueue at rear, dequeue at front)
(c) key → value lookup by a unique name → DICTIONARY (hash table: O(1) average)
(d) groups that only merge, "same group?" queries → DISJOINT SETS
    (Union when a cable joins two networks; Find-Set(u) = Find-Set(v) → connected)
```

---

## 3. Cache-Aware and Cache-Efficient Algorithms

> **Key idea:** two programs with the same O(·) can differ 10x in real time, because one reads memory in the order the cache likes and the other does not.

### 3.1 Why caches matter

Processor speed has grown much faster than memory speed. The asymptotic complexity of an algorithm is fixed, but its **wall-clock time** often depends on how well its **memory access pattern** matches the cache. The same O(n²) routine can run **10 to 50 times faster** with a cache-friendly access order. A main-memory access costs about **100 times** a register access. The **cache line** (commonly **64 B**) is the unit of transfer between DRAM and the cache: the hardware never fetches one byte, it fetches the whole line. [CA p2]

### 3.2 Memory hierarchy

Faster memory is **smaller** and **more expensive per byte**. Each level trades capacity for speed. [CA p3]

| Level | Latency (approx.) | Size (typical) |
|---|---|---|
| Registers | < 1 cycle | ~1 KB |
| L1 cache | ~4 cycles (~1 ns) | 32-64 KB |
| L2 cache | ~12 cycles (~4 ns) | 256 KB-1 MB |
| L3 cache | ~40 cycles (~15 ns) | a few to tens of MB |
| Main memory (DRAM) | ~200 cycles (~100 ns) | GBs |
| SSD / disk | 10 µs to several ms | TBs |

### 3.3 Locality of reference

| Locality | Meaning | Example [CA p4] |
|---|---|---|
| **Temporal** | a location used now is likely to be **used again soon** | x in `sum += a[i] * x` is reused in every iteration |
| **Spatial** | locations **near** a used address are likely to be used soon | `sum += a[i]` reads a[0], a[1], a[2] in order |

Caches exploit both: a fetched **line** brings the neighbours (spatial), and it stays in the cache for a while (temporal).

### 3.4 Cache misses: the three C's

| Miss | Cause | Note |
|---|---|---|
| **Compulsory** (cold) | first access to a block | unavoidable unless prefetched |
| **Capacity** | working set larger than the cache | useful blocks are evicted and fetched again |
| **Conflict** | several blocks map to the same set (limited associativity) | they evict each other although space exists elsewhere |

[CA p5] Cache-aware design targets **capacity and conflict** misses.

### 3.5 Cache-aware design: access order and blocking

```
PROBLEM 3.1   (row-major vs column-major traversal)             [CA p6]
N × N matrix of doubles (8 B), stored row-major. Cache line 64 B.
Count the cache misses for N = 1024.

Given    one line holds 64 / 8 = 8 doubles
→ Row order (i, j):    consecutive j are adjacent in memory
                        → 1 miss per 8 elements → N²/8 = 1,048,576/8 = 131,072
→ Column order (j, i): consecutive i are N elements apart → a new line each time
                        → ~1 miss per element → N² = 1,048,576

Answer   column order has 8× more misses: same algorithm, same O(N²),
         same output. Only the access order differs.
```

![Fig 3.1 - Row vs column traversal](img/ads_cache_rowcol.png)
*Fig. 3.1 - Row-major and column-major traversal of a row-major matrix. Source: slide [CA p6].*

**How to read it:** in row order the arrows run along a row, inside one cache line, so 7 of every 8 reads hit. In column order each step jumps to the next row, to a different line, so almost every read misses.

**Cache-aware** algorithms use explicit knowledge of the **line size, cache capacity M and associativity**. They restructure the computation so that **each block of data fits in the cache and is fully reused before eviction**. The main technique is **blocking (tiling)**. [CA p7]

```
Blocking condition (matrix multiply, three B × B tiles in cache)   [CA p7-8]
3 · B² · (element size) ≤ M
```

| Symbol | Name | Meaning |
|---|---|---|
| B | tile side | each tile is B × B elements |
| M | cache capacity | bytes in the target cache level |
| 3 | tiles in use | one tile each of A, B and C |

```
PROBLEM 3.2   (tile size)                                       [CA p8]
C = A·B, N = 1024, double = 8 B, L1 data cache M = 32 KB. Choose B.

Step 1   3 · B² · 8 ≤ 32,768
Step 2   B² ≤ 32,768 / 24 = 1365.3   →   B ≤ 36.9
Step 3   round down to B = 32 (fits, and aligns with cache lines)
Step 4   misses per tile pass ≈ 3·(N/B)²·(B²/8) = 3N²/8 line fetches;
         each tile is reused B = 32 times

Answer   B = 32. The naive triple loop re-fetches matrix B again and again:
         Θ(N³) memory traffic. The blocked loop loads each tile once and
         reuses it ~32 times: traffic falls by about B times.
```

### 3.6 Cache-aware vs cache-oblivious

**Cache-oblivious** algorithms reach asymptotically optimal cache behaviour **without knowing** the cache size, line size or associativity. They use **recursive divide and conquer**: the problem keeps splitting until a subproblem fits in whatever cache level it reaches. [CA p9]

| | Cache-aware | Cache-oblivious |
|---|---|---|
| needs cache parameters (B, M)? | yes, tuned to hardware | no |
| technique | explicit loop blocking / tiling | recursive divide and conquer |
| cache levels | tuned for one level at a time | near-optimal at every level |
| example | blocked matrix multiply | cache-oblivious matrix multiply, funnelsort |
| tuning | manual, hardware-specific | automatic, harder to reason about |

### 3.7 Practical performance considerations

[CA p10, p12]
- **False sharing:** independent variables on the **same line**, written by different threads, bounce the line between cores. Pad or align hot fields.
- **AoS vs SoA:** Array-of-Structures wastes bandwidth on unused fields; **Structure-of-Arrays** touches only the needed field.
- **Prefetching:** sequential access lets the hardware prefetcher hide latency; irregular access may need explicit prefetch hints.
- **Loop interchange and fusion:** reorder loops for **stride-1** access; fuse loops that walk the same data.
- **Alignment** of hot structures to **64 B** boundaries, so one record does not span two lines.
- **Profile before optimizing:** perf, VTune, Cachegrind show real miss rates. Intuition about caches is often wrong.

![Fig 3.2 - Naive vs cache-optimized code](img/ads_cache_payoff.png)
*Fig. 3.2 - Relative time of N = 1024 matrix multiply (naive = 100). Source: slide [CA p11]; the slide marks the values as illustrative of published trends.*

**How to read it:** loop reordering for stride-1 access cuts the time to 62; blocking with B = 32 cuts it to 22; blocking plus vectorization to 11. The O(N³) operation count is the same in all four bars.

```
SCENARIO 3.1   (a slow image filter)                            [CA p6-9]
A filter loops over a 4096 × 4096 image stored row-major, with the outer loop
over columns and the inner loop over rows. It runs far slower than its O(n²) cost suggests.

→ inner loop over rows = consecutive reads are 4096 elements apart → a new
  cache line almost every read (column-major access of row-major data)
→ swap the loops (loop interchange): inner loop over columns → stride-1 access,
  one miss per line instead of one per element
→ for operations that reuse data (e.g. filters on neighbourhoods, matrix
  multiply), process the image in cache-sized TILES (blocking)
Answer   the algorithm and its O(n²) cost stay the same; only the memory
         access order changes, and that removes most of the cache misses.
```

---

## 4. Empirical Performance Analysis [Brief]

> **Key idea:** theory predicts the growth rate; experiments measure real time and memory on a real machine. Use both.

This topic is the **EL (experiential learning) component** of Unit I. The slides only touch it (profiling, [CA p10, p12]); the main source is Sedgewick and Wayne, Sec. 1.4.

| | Theoretical analysis | Empirical analysis |
|---|---|---|
| gives | order of growth (O, Θ), for all n | measured time and memory, for tested n |
| ignores | constants, caches, compiler, garbage collection | inputs that were not tested |
| needs | the algorithm only | an implementation, a machine and inputs |

**Scientific method for running time** [SW 1.4]: **observe** (measure precisely) → **hypothesize** a model that fits the observations → **predict** with the model → **verify** with new observations → **validate** by repeating. Experiments must be **reproducible**; hypotheses must be **falsifiable**.

**Benchmarking methodology** [SW 1.4]:
- **Execution time measurement:** a stopwatch measures elapsed time of the call under test. Make each run take long enough to measure (about 1 second to 1 minute). Repeat runs and use the same machine and settings.
- **Doubling test:** run on random inputs of size N, 2N, 4N, ..., and print the time and the **ratio** T(2N)/T(N).
- **Cost model:** choose one basic operation to count (for 3-sum: array accesses). Brute-force 3-sum uses **~N³/2 array accesses**.
- **Input models:** the result depends on the input; test the input kinds the program will really meet.

```
Doubling ratio (scalability analysis)
If  T(N) ~ a·N^b   then   T(2N)/T(N) → (2N)^b / N^b = 2^b
→ ratio ≈ 2  → b = 1 (linear)       ratio ≈ 4 → b = 2 (quadratic)
→ ratio ≈ 8  → b = 3 (cubic, as for brute-force 3-sum)
Predict:  T(2N) ≈ 2^b · T(N)
```

**Memory usage** [SW 1.4] (typical 64-bit Java machine): count the variables and weight them by size. An object has about **16 bytes** of overhead, padded to a multiple of 8 bytes. A reference uses **8 bytes**. An array of primitives has a **24-byte header** plus its values.

**Performance profiling** [CA p10, p12]: a profiler (perf, VTune, Cachegrind) shows where the time goes and the real cache-miss rates. Profile **before** you optimize.

> **Trap:** measured times include system effects (caching, garbage collection, just-in-time compilation) that the asymptotic model ignores. [SW 1.4]

---

# Part II - Unit II: Graph Algorithms

## 5. Graphs and Representations

> **Key idea:** a graph is vertices plus edges. Store it as a matrix when it is dense, as adjacency lists when it is sparse.

### 5.1 Terms

A **graph** G = (V, E) has a set of **vertices** V (nodes) and a set of **edges** E; each edge is a pair (v, w). The **degree** of a vertex is the number of edges that touch it. Example: V = {a, b, c, d}, E = {(a,c), (b,c), (b,d), (c,d)} → degrees a = 1, b = 2, c = 3, d = 2. [GR p3] Examples of graphs: web pages and links, methods in a program and calls, people and friendships. [GR p2, p4]

| Term | Meaning |
|---|---|
| **Path** | a sequence of vertices with an edge between each consecutive pair |
| **Simple path** | no vertex repeats |
| **Path length** | number of edges (vertices − 1) |
| **Cycle** | a path that starts and ends at the same vertex |
| **Acyclic graph** | no cycles |
| **Loop** | an edge from a vertex to itself |
| **Adjacent (neighbour)** | two vertices joined directly by an edge |
| **Reachable** | a path exists from one vertex to the other |
| **Connected** | every vertex is reachable from every other |
| **Weighted graph** | each edge has a cost |
| **Directed graph (digraph)** | edges are one-way; each vertex has in-degree and out-degree |
| **DAG** | directed acyclic graph |
| **Tree** | a connected acyclic undirected graph |
| **Spanning tree** | a subgraph T = (V, E′) that is a tree and contains all vertices |

[GR p5-16, p25]

### 5.2 Adjacency matrix and adjacency list

| | Adjacency matrix | Adjacency list |
|---|---|---|
| structure | n × n array; A[i][j] = 1 if edge (i, j) exists, else 0 | array of n lists; A[i] lists the neighbours of i |
| space | **Θ(n²)** | **Θ(n + m)** |
| edge test (i, j) | **O(1)** | O(deg(i)), not O(1) |
| list neighbours of v | Θ(n) (scan a row) | Θ(deg(v)) |
| best for | **dense** graphs, m = Θ(n²) | **sparse** graphs, m = O(n) |

[GR p17-23] (n = |V|, m = |E|)

```
Handshake lemma                                                 [GR p23]
Σ_{v ∈ V} deg(v) = 2m       (each undirected edge is counted at both ends)
→ total length of all adjacency lists = 2m  →  list space Θ(n + m)
```

---

## 6. Breadth-First Search

> **Key idea:** BFS explores in layers: first all vertices 1 edge away, then 2 edges away, and so on. A queue keeps this order.

### 6.1 Algorithm

A generic search keeps a collection S of vertices to visit. If S is a **queue**, the search is **BFS**; if S is a **stack**, it is **DFS**. [GR p24]

```
BFS(s):                                                         [GR p28-31]
  mark s visited; enqueue s
  while Q not empty:
     v = dequeue
     for each neighbour w of v:
        if w not visited:
           mark w visited; enqueue w

BFS-all(G):  for each vertex v: if v not visited: BFS(v)       (covers all components)
```

### 6.2 Trace

![Fig 6.1 - BFS example graph](img/ads_bfs_graph.png)
*Fig. 6.1 - Example graph for BFS from vertex 2. Source: slide [GR p32].*

**How to read it:** left, the graph with source vertex 2 highlighted; middle, its **adjacency list** (one row per vertex); right, the **visited table**, all False at the start; the queue Q starts empty. The trace in Problem 6.1 fills the queue and the table step by step.

```
PROBLEM 6.1   (BFS from vertex 2)                               [GR p32-44]

Dequeue   Newly visited    Queue after
start     2                {2}
2         8, 1, 4          {8, 1, 4}
8         0, 9             {1, 4, 0, 9}
1         3, 7             {4, 0, 9, 3, 7}
4         -                {0, 9, 3, 7}
0         -                {9, 3, 7}
9         -                {3, 7}
3         5                {7, 5}
7         6                {5, 6}
5         -                {6}
6         -                { }

Answer   queue empty, all 10 vertices visited → a path exists from 2 to
         every vertex.
Layers   0: {2}   1: {8, 1, 4}   2: {0, 9, 3, 7}   3: {5, 6}
```

### 6.3 Complexity

```
Adjacency list:    O(n + m)                                     [GR p45-47]
   each vertex enters the queue at most once;
   processing v costs deg(v) + 1;  Σ (deg(v) + 1) = 2m + n
Adjacency matrix:  O(n²)
   finding the neighbours of v scans a whole row of n entries, for each of n vertices
```

### 6.4 Applications

[GR p48; Erk p. 278-281]

| Application | How BFS solves it |
|---|---|
| **Shortest paths by number of edges** from s | the layer number of v is the shortest distance dist(s, v); the parent links form a shortest-path tree |
| **Connected components** | run BFS-all; each call BFS(v) from the outer loop visits exactly one component |
| **Is the graph connected?** | one BFS visits all vertices ⟺ connected |
| **Spanning tree** of a connected graph | the tree edges (v, w) where w was first visited form a spanning tree |
| **Cycle test** (undirected) | a cycle exists if BFS meets an already visited vertex that is not the parent |
| **Odd-cycle test** | an edge inside one layer closes an odd cycle |

**Why BFS gives shortest hop distances** (Erickson, Lemma 8.1, p. 280): BFS removes all vertices at distance i − 1 from the queue before any vertex at distance i, and every vertex it adds in that phase gets distance i. So when v is first reached, the label i is the smallest number of edges from s to v. If the edges have **different weights**, this fails; use Dijkstra (Sec. 9.3).

---

## 7. Depth-First Search

> **Key idea:** DFS goes as deep as possible along one path, then backs up to the last vertex with an unexplored edge. The recursion stack keeps this order.

### 7.1 Algorithm and timestamps

DFS searches **as deep as possible**, then **backtracks** until it finds a new path. Each vertex gets a **discovery time** d[v] (when DFS first visits it) and a **finishing time** f[v] (when all its descendants are done). [GR p53]

```
DFS-all(G):                                                     [GR p54-55]
  for each vertex u: if u unmarked: DFS(u)
DFS(u):
  mark u;  d[u] = ++time
  for each out-neighbour v of u:
     if v unmarked: parent(v) = u;  DFS(v)
  f[u] = ++time
```

The parent links form the **DFS tree** (a forest if DFS restarts). DFS uses the **call stack** (or an explicit stack). With adjacency lists it runs in **O(V + E)**: each vertex is visited once and each edge is examined once (twice if undirected). [GR p24; TS p25]

![Fig 7.1 - DFS tree](img/ads_dfs_tree.png)
*Fig. 7.1 - A graph G and its DFS tree from vertex 0. Source: slide [GR p57].*

**How to read it:** the right side is the graph; the left side is the tree that DFS from 0 builds. The path 0 → 1 → 4 → 2 → 5 → 6 shows DFS going deep first. DFS backs up to 5 for 7 → 8, then to 2 for 9 → 11 → 10. The graph edges that are not in the tree join a vertex to one of its ancestors.

```
PROBLEM 7.1   (directed DFS from A)                             [GR p62-79]
Adjacency lists:  A: F, G     C: A, D     D: C, F     E: C, D, G     F: E     G: -

→ dfs(A) → dfs(F) → dfs(E) → dfs(C)          (C's neighbour A already visited)
→ dfs(C) → dfs(D)                            (D's neighbours C, F already visited)
→ back to E → dfs(G)                         (E's neighbour D visited; G new)
→ back to F, then A (A's neighbour G visited)

Answer   visit order A, F, E, C, D, G.  Reachable from A: {A, C, D, E, F, G}.
```

### 7.2 Classification of edges (directed graph)

For an edge u → v, compare the active intervals [d, f] of u and v. Exactly one of these holds. [Erk p. 229-230]

```
Tree edge      DFS(u) called DFS(v) directly             d[u] < d[v] < f[v] < f[u]
Forward edge   v is a descendant of u, not a child       d[u] < d[v] < f[v] < f[u]
Back edge      v is an ancestor of u (v still active)    d[v] < d[u] < f[u] < f[v]
Cross edge     v was already finished                    f[v] < d[u]
(f[u] < d[v] is impossible for an edge u → v)
```

![Fig 7.2 - DFS edge classes](img/ads_erk_dfs_edges.png)
*Fig. 7.2 - Tree, forward, back and cross edges and the nested active intervals. Source: Erickson, Algorithms, Fig. 6.5, p. 230.*

**How to read it:** top left is a small digraph with each edge labelled by its class. Top right shows each vertex as a bar from its discovery time to its finishing time: s holds the whole range [1, 10], t sits inside s, u inside t, and v and w inside u. A tree or forward edge goes from an outer bar to an inner bar; a back edge goes from an inner bar to an outer bar; a cross edge goes to a bar that ended before the source bar began.

**Parenthesis structure** (Erickson, Lemma 6.1, p. 230): u is an ancestor of v in the DFS forest ⟺ d[u] ≤ d[v] < f[v] ≤ f[u]. The intervals of two vertices are either **nested** or **disjoint**, never partly overlapping.

### 7.3 Applications

| Application | How DFS solves it | Source |
|---|---|---|
| **Reachability** | DFS(s) marks exactly the vertices reachable from s | GR p62-79 |
| **Cycle detection** (directed) | a cycle exists ⟺ DFS finds a **back edge** (an edge to an active vertex); O(V + E) | Erk p. 231 |
| **Topological sort** | reverse postorder (decreasing f[v]) of a DAG | Sec. 8 |
| **Strongly connected components** | two DFS passes (Kosaraju-Sharir) | Sec. 11 |
| **Connected components** (undirected) | each DFS call from the outer loop covers one component | GR p48, p54 |

```
IsAcyclic(G):                                                   [Erk p. 231]
  for all v: v.status = New
  for all v: if v.status = New and IsAcyclicDFS(v) = False: return False
  return True
IsAcyclicDFS(v):
  v.status = Active
  for each edge v → w:
     if w.status = Active: return False          (back edge → cycle)
     if w.status = New and IsAcyclicDFS(w) = False: return False
  v.status = Finished
  return True
```

| | BFS | DFS |
|---|---|---|
| structure | queue | stack (recursion) |
| order | layer by layer | deep first, then backtrack |
| gives | shortest hop distances | discovery/finish times, edge classes |
| typical use | unweighted shortest paths, components | cycle detection, topological sort, SCC |
| time (lists) | O(V + E) | O(V + E) |

---

## 8. Topological Sort

> **Key idea:** order the tasks of a DAG so that every arrow points forward: each task comes after everything it depends on.

### 8.1 Concept

A **DAG** shows **precedence**: an edge x → y means x must happen before y. Examples: courses and prerequisites, parallel code, recompiling files, spreadsheet cell updates. [TS p2-7]

A **topological sort** is a **linear order of all vertices** such that for every edge (u, v), **u comes before v**. It exists **only for a DAG** (the last vertex of a cycle would need an edge pointing back), and a DAG can have **many** valid orders. [TS p5-8; Erk p. 232]

![Fig 8.1 - Topological sort example](img/ads_topo.png)
*Fig. 8.1 - Example DAG. Source: slide [TS p8].*

**How to read it:** arrows show precedence (B before C and D, A before D, C and D before E and F). The list on the left gives several valid orders: every one keeps each arrow pointing forward. The question at the bottom asks where an unconnected vertex G could go (anywhere).

Edges: B→C, B→D, A→D, C→E, C→F, D→E, D→F. Valid orders include [A, B, C, D, E, F], [B, A, D, C, F, E], [B, C, A, D, E, F]. An unconnected vertex G could go anywhere. [TS p8]

### 8.2 Method 1: DFS finishing times

1. Run DFS(G) to get the finishing time f[v] of each vertex.
2. As each vertex finishes, insert it at the **front** of a linked list.
3. Return the list: the vertices in **decreasing f[v]**.

Cost: DFS O(V + E) + V insertions of O(1) → **O(V + E)**. [TS p5, p25]

**Why it works** [Erk p. 232]: in a DAG there is no back edge, so for every edge u → v we have **f[u] > f[v]**. Sorting by decreasing f puts u before v. ("Topological order = reversed postorder".)

### 8.3 Method 2: in-degree queue (source removal)

```
TopologicalSort(G):                                             [TS p9-16]
  indeg[v] = in-degree of v, for all v
  Q = all vertices with indeg 0
  order = []
  while Q not empty:
     v = dequeue;  append v to order
     for each edge v → w:
        indeg[w] = indeg[w] − 1
        if indeg[w] = 0: enqueue w
  if |order| = |V|: return order
  else: the graph has a CYCLE (some vertices never reach in-degree 0)
```

```
PROBLEM 8.1   (in-degree method on Fig. 8.1)                    [TS p17-23]

Step   Dequeue   In-degrees after       Queue     Order
start  -         A0 B0 C1 D2 E2 F2      {B, A}    -
1      B         C0 D1                  {A, C}    B
2      A         D0                     {C, D}    B, A
3      C         E1 F1                  {D}       B, A, C
4      D         E0 F0                  {F, E}    B, A, C, D
5      F         -                      {E}       B, A, C, D, F
6      E         -                      { }       B, A, C, D, F, E

Answer   B, A, C, D, F, E   (6 of 6 vertices output → the graph is a DAG)
Time     build in-degrees O(V + E); each vertex dequeued once O(V);
         each edge decrements once O(E)  →  O(V + E)            [TS p24]
```

---

## 9. Shortest Paths

> **Key idea:** all three algorithms start with distance estimates of ∞ and repeatedly **relax** edges. They differ only in the order of the relaxations.

### 9.1 Definitions

Model a road map as a weighted directed graph: vertices = cities, edges = roads, weights = distances. [DJ p2]

```
Weight of a path p = ⟨v₀, v₁, ..., vₖ⟩:   w(p) = Σ_{i=1}^{k} w(vᵢ₋₁, vᵢ)

Shortest-path weight:   δ(u, v) = min { w(p) : p is a path from u to v }   if a path exists
                                = ∞                                         otherwise
```

| Symbol | Name | Meaning |
|---|---|---|
| w(u, v) | edge weight | cost of edge u → v (may be negative) |
| δ(u, v) | shortest-path weight | the true smallest cost from u to v |
| d[v] | distance estimate | current upper bound on δ(s, v); starts at ∞ |
| π[v] | predecessor | previous vertex on the best known path; π values form the **shortest-path tree** |

[DJ p3, p11]

**Variants** [DJ p4-5; DAG p5-9]:
- **Single-source:** from s to every vertex (the main problem).
- **Single-destination:** to t from every vertex → **reverse all edges** → single-source.
- **Single-pair:** u to v. No known method is faster than single-source in the worst case, so we solve single-source.
- **All-pairs:** every u to every v (Floyd-Warshall; not in this unit).

### 9.2 Negative weights and cycles

[DJ p6-9; BF p10-12]
- A **negative-weight cycle** reachable from s makes δ(s, v) = **−∞** for every vertex on or after the cycle: each extra trip round the cycle lowers the weight again. Slide example: cycle (e, f, e) has weight 3 + (−6) = −3, so δ(s, e) = δ(s, f) = δ(s, g) = −∞.
- A positive cycle does not matter: cycle (c, d, c) has weight 6 − 3 = 3, and δ(s, c) = w(s, c) = 5.
- Unreachable vertices have δ = **∞**.
- A shortest path contains **no cycle**: negative → path undefined; positive → removing it gives a shorter path; zero → no reason to use it. So a shortest path has **at most |V| − 1 edges**.

![Fig 9.1 - Negative cycle](img/ads_neg_cycle.png)
*Fig. 9.1 - "What is the shortest path from A to E?" Source: slide [BF p11].*

**How to read it:** the cycle through C, D and E has total weight 3 + 5 + (−10) = −2 < 0. Each extra trip round it lowers the cost by 2, so there is **no** shortest path from A to E.

### 9.3 Initialization and relaxation

```
INITIALIZE-SINGLE-SOURCE(V, s):                                 [BF p5-6]
  for each v ∈ V:  d[v] = ∞;  π[v] = NIL
  d[s] = 0

RELAX(u, v, w):
  if d[v] > d[u] + w(u, v):
     d[v] = d[u] + w(u, v)
     π[v] = u
```

**Relaxing** edge (u, v) asks: "is the path to v **through u** better than the best path known so far?" After RELAX, d[v] ≤ d[u] + w(u, v). d[v] only goes down, and it never goes below δ(s, v).

| Algorithm | Negative edges | Graph | Order of relaxation | Time |
|---|---|---|---|---|
| Dijkstra | **not allowed** | any | greedy: closest unfinished vertex | O(E log V) (binary heap) |
| Bellman-Ford | allowed; **detects** negative cycles | any | all edges, V − 1 times | O(VE) |
| DAG shortest paths | allowed | **DAG only** | topological order, once | O(V + E) |

[DJ p10; BF p23; DAG p23]

### 9.4 Dijkstra's algorithm

Dijkstra solves single-source shortest paths on directed or undirected graphs with **nonnegative weights**. It is **greedy**: each step takes the unfinished vertex with the **smallest d** and makes its distance final. It is a weighted form of BFS; if all weights are equal, BFS is enough. [DJ p10, p14, p41]

```
DIJKSTRA(G, s):                                                 [DJ p15, p42]
  INITIALIZE-SINGLE-SOURCE(G, s)
  S = Ø                              (vertices with final distance)
  Q = V[G]                           (min-priority queue keyed on d[v])
  while Q ≠ Ø:
     u = EXTRACT-MIN(Q)
     S = S ∪ {u}
     for each v ∈ Adj[u]:
        RELAX(u, v, w)               (a decrease in d[v] = DECREASE-KEY)
```

![Fig 9.2 - Dijkstra example 1](img/ads_dijkstra_1.png)
*Fig. 9.2 - Dijkstra example graph, source A. Source: slide [DJ p16].*

**How to read it:** the graph (right) has source A with d = 0. The table (left) is the d values row by row: each row is one EXTRACT-MIN, and the boxed value is the vertex fixed in that step. S grows in the order A, C, E, B, D.

```
PROBLEM 9.1   (Dijkstra, source A)                              [DJ p16-25]
Edges  A→B 10, A→C 3, B→C 1, C→B 4, B→D 2, C→D 8, C→E 2, D→E 7, E→D 9

Extract   d[A]   d[B]   d[C]   d[D]   d[E]     Relaxations that improve
init      0      ∞      ∞      ∞      ∞
A         0      10     3      ∞      ∞        B = 0+10, C = 0+3
C                7      3      11     5        B = 3+4, D = 3+8, E = 3+2
E                7             11     5        E→D: 5+9 = 14 > 11, no change
B                7             9               D = 7+2
D                              9               D→E: 9+7 > 5, no change

Answer   order of S: A, C, E, B, D
         A 0;  B 7 (A→C→B);  C 3;  D 9 (A→C→B→D);  E 5 (A→C→E)
```

```
PROBLEM 9.2   (two more slide runs)                             [DJ p43-53]
→ CLRS graph, source s:  final d = s 0, x 5, y 7, u 8, v 9
→ Example 3, source A, edges A→B 7, A→C 12, B→C 2, B→D 9, C→E 10, E→D 4,
  D→F 1, E→F 5:
     final B 7, C 9 (via B), D 16 (via B), F 17 (via D), E 19 (via C)
     shortest-path tree: A→B, B→C, B→D, D→F, C→E
```

![Fig 9.3 - Dijkstra example 2](img/ads_dijkstra_2.png)
*Fig. 9.3 - Dijkstra on the CLRS graph. Source: slide [DJ p43-49].*

**How to read it:** the numbers inside the vertices are the final distances from s (s 0, x 5, y 7, u 8, v 9); the highlighted (yellow) edges form the **shortest-path tree** that the π pointers describe.

![Fig 9.4 - Dijkstra example 3](img/ads_dijkstra_3.png)
*Fig. 9.4 - Dijkstra example 3. Source: slide [DJ p51-53].*

**How to read it:** the top drawing shows the graph with the final distance beside each vertex (B 7, C 9, D 16, E 19, F 17); the bottom drawing keeps only the **shortest-path tree** edges A→B, B→C, B→D, C→E, D→F.

**Why it works** [DJ p28]: two facts. (1) **Triangle inequality:** δ(u, v) ≤ δ(u, x) + δ(x, v). (2) **Optimal substructure:** a subpath of a shortest path is itself a shortest path. When u has the smallest d among unfinished vertices, any other path to u must leave S through some unfinished vertex x with d[x] ≥ d[u], and the rest of that path has nonnegative weight. So no other path can be shorter: d[u] = δ(s, u) when u enters S.

**Negative edges break Dijkstra** [DJ p38-40]: the argument above needs "the rest of the path has nonnegative weight". With a negative edge, a vertex can be fixed too early, and a later negative edge could give it a shorter path.

```
Running time                                                    [DJ p26, p50]
Array / linked list:               O(V² + E)
Binary heap + adjacency list:      V EXTRACT-MIN × O(log V) + E DECREASE-KEY × O(log V)
                                   = O((V + E) log V) = O(E log V)  (connected graph)
```

**Applications:** traffic information systems, maps (Google Maps), network routing, epidemiology (contact networks). Finding the shortest path to **every** vertex costs about the same as to one vertex. [DJ p29-31]

### 9.5 Bellman-Ford algorithm

Bellman-Ford uses **dynamic programming**: it first finds the best paths that use **one edge**, then **two edges**, and so on. It allows **negative edge weights** and **detects negative-weight cycles** reachable from s. [BF p1-3, p7]

```
BELLMAN-FORD(V, E, w, s):                                       [BF p4]
  INITIALIZE-SINGLE-SOURCE(V, s)
  for i = 1 to |V| − 1:
     for each edge (u, v) ∈ E:
        RELAX(u, v, w)
  for each edge (u, v) ∈ E:
     if d[v] > d[u] + w(u, v):
        return FALSE                 (negative cycle reachable from s)
  return TRUE
```

**Why |V| − 1 passes** [BF p19, p22]: a shortest path has at most |V| − 1 edges (Sec. 9.2). After pass i, every vertex whose shortest path has at most i edges has the correct d. So |V| − 1 passes are enough. If an edge can **still** be relaxed after that, the only explanation is a **negative cycle**.

**Running time:** init Θ(V) + (V − 1) passes × O(E) + final check O(E) = **O(VE)**. [BF p23]

![Fig 9.5 - Bellman-Ford passes](img/ads_bf_1.png)
*Fig. 9.5 - Bellman-Ford on the CLRS graph, source s. Source: slide [BF p20-21].*

**How to read it:** the four small graphs are the state after passes 1 to 4; the number in each vertex is its current d. With the edge order printed at the top, values fall pass by pass until pass 4 gives the final d (s 0, t 2, x 4, y 7, z −2).

```
PROBLEM 9.3   (Bellman-Ford, CLRS graph)                        [BF p20-21]
Edge order (t,x), (t,y), (t,z), (x,t), (y,x), (y,z), (z,x), (z,s), (s,t), (s,y)
Answer   after 4 passes:  d = s 0, t 2, x 4, y 7, z −2   → TRUE (no negative cycle)
```

![Fig 9.6 - Bellman-Ford example 2](img/ads_bf_2.png)
*Fig. 9.6 - Bellman-Ford example 2, source S. Source: slide [BF p24].*

**How to read it:** green numbers beside the vertices are the final distances from S after iteration 7 (A 5, B 5, C 6, D 9, E 7, F 9, G 8); negative edges such as F→A −4 and E→B −2 make paths through G and F cheaper than the direct S→A edge.

```
PROBLEM 9.4   (Bellman-Ford with negative edges)                [BF p24-31]
Edges  S→A 10, S→G 8, G→F 1, F→A −4, F→E −1, A→E 2, E→B −2,
       B→A 1, B→C 1, C→D 3, D→E −1

→ G = 8           (S→G)
→ F = 8 + 1 = 9   (S→G→F)
→ A = 9 − 4 = 5   (better than S→A = 10)
→ E = 5 + 2 = 7   (A→E; F→E gives 9 − 1 = 8, worse)
→ B = 7 − 2 = 5
→ C = 5 + 1 = 6
→ D = 6 + 3 = 9   (D→E: 9 − 1 = 8 > 7, no change)

Answer   S 0, A 5, B 5, C 6, D 9, E 7, F 9, G 8   (stable after 7 iterations)
```

```
PROBLEM 9.5   (negative-cycle check)                            [BF p22]
Cycle (s, b), (b, c), (c, s). After the V − 1 passes: d[b] = −1,
but d[s] + w(s, b) = −4.
→ d[b] > d[s] + w(s, b) still holds → an edge can still be relaxed
Answer   BELLMAN-FORD returns FALSE: a negative cycle is reachable from s.
```

### 9.6 Shortest paths in a DAG

A DAG has **no cycles**, so it has **no negative cycles** even with negative edges, and shortest paths are always defined. A DAG can be **topologically sorted**, so all edges point forward. If we relax the outgoing edges of each vertex **in topological order**, each vertex is final before we use it, and **one pass** is enough. [DAG p12-13]

```
DAG-SHORTEST-PATHS(G, w, s):                                    [DAG p14]
  topologically sort the vertices of G
  INITIALIZE-SINGLE-SOURCE(G, s)
  for each vertex u in topological order:
     for each v ∈ Adj[u]:
        RELAX(u, v, w)

Time  topological sort O(V + E) + init O(V) + each edge relaxed once O(E)
      = O(V + E)   (Bellman-Ford would take O(VE))          [DAG p23, p33-34]
```

![Fig 9.7 - DAG shortest paths 1](img/ads_dag_1.png)
*Fig. 9.7 - DAG shortest paths on the CLRS graph, source s. Source: slide [DAG p16-22].*

**How to read it:** the vertices are drawn in topological order r, s, t, u, v, w, so every edge points right. The numbers in the circles are the final distances from s (r ∞, s 0, t 2, u 6, v 5, w 3); the red edges form the shortest-path tree.

```
PROBLEM 9.6   (CLRS DAG, source s)                              [DAG p16-22]
Order    r, s, t, u, v, w
Edges    r→s 5, r→t 3, s→t 2, s→u 6, t→u 7, t→v 4, t→w 2, u→v −1, u→w 1, v→w −2

→ u = r:  d[r] = ∞, no change (r comes before s: unreachable)
→ u = s:  t = 2,  u = 6
→ u = t:  u: 2+7 = 9 > 6 no;  v = 2+4 = 6;  w = 2+2 = 4
→ u = u:  v = 6−1 = 5;  w: 6+1 = 7 > 4 no
→ u = v:  w = 5−2 = 3
→ u = w:  no edges

Answer   r ∞, s 0, t 2, u 6, v 5, w 3
```

![Fig 9.8 - DAG shortest paths 2](img/ads_dag_2.png)
*Fig. 9.8 - DAG example 2, source 0. Source: slide [DAG p30-32].*

**How to read it:** a DAG on vertices 0 to 4 with source 0; edge weights include −3 on 2→3. Vertex 1 has no incoming edge from 0, so it stays unreachable (∞).

```
PROBLEM 9.7   (DAG, source 0)                                   [DAG p30-32]
Edges    1→0 3, 1→2 2, 1→3 5, 0→2 4, 2→4 2, 2→3 −3, 4→3 2
Order    [1, 0, 2, 4, 3]
Start    dist = [0, ∞, ∞, ∞, ∞]

→ u = 1:  dist[1] = ∞, nothing changes
→ u = 0:  dist[2] = 0 + 4 = 4
→ u = 2:  dist[3] = 4 − 3 = 1;  dist[4] = 4 + 2 = 6
→ u = 4:  dist[3] = min(1, 6 + 2) = 1
→ u = 3:  no out-edges

Answer   dist = [0, ∞, 4, 1, 6]
```

```
SCENARIO 9.1   (pick the shortest-path algorithm)               [DJ; BF; DAG]
(a) A maps app finds the fastest route; road travel times are positive.
(b) A currency trader converts money along exchange-rate edges and wants to know
    whether some cycle of trades makes a profit (edge weight = −log of the rate).
(c) A project plan is a DAG of tasks with durations; find the earliest finish
    path costs from the start task.
(d) All edges have the same weight (every hop costs 1).

(a) non-negative weights → DIJKSTRA, O(E log V) with a heap
(b) negative weights; a profitable cycle = a NEGATIVE CYCLE → BELLMAN-FORD,
    which detects it in its final check
(c) acyclic graph → DAG SHORTEST PATHS: topological order, one pass, O(V + E)
(d) equal weights → plain BFS gives shortest paths (Dijkstra not needed)
```

---

## 10. Minimum Spanning Trees

> **Key idea:** connect all vertices with the cheapest set of edges. Greedy works: the cheapest edge that crosses any cut is always safe to take.

### 10.1 Definition and applications

G = (V, E) is a **connected, undirected** graph with weight w(u, v) on each edge. We want an **acyclic** subset T ⊆ E that **connects all vertices** with **minimum total weight**: [MST p1-2]

```
W(T) = Σ_{(u,v) ∈ T} w(u, v)      →  minimum over all spanning trees T
A spanning tree of n vertices has exactly n − 1 edges.
```

The MST is **not always unique**. In the slide's CLRS graph, replacing (b, c) with (a, h) gives another MST of the same weight. [MST p3] With **distinct** edge weights, the MST is unique. [Erk p. 259]

![Fig 10.1 - MST example](img/ads_mst_1.png)
*Fig. 10.1 - An MST of the CLRS graph. Source: slide [MST p3].*

**How to read it:** the thick blue edges form a minimum spanning tree of the 9-vertex graph. The red note says the MST is not unique: replacing edge (b, c) with (a, h), both weight 8, gives another tree of the same total weight.

**Applications:** layout of cable TV or computer networks at lowest cost; house wiring with the least cable; electrical networks; circuit design; communication networks; hub-and-spoke transport. [MST p4-9, p29]

**Bottleneck spanning tree:** a spanning tree whose **largest edge weight is minimum** over all spanning trees. **Every MST is also a bottleneck spanning tree.** [MST p18]

### 10.2 Why greedy works: the safe-edge (cut) property

Both algorithms grow an edge set A that is always a subset of some MST. Each step adds a **safe edge**: an edge that keeps this true. [MST p13; Erk p. 259-260]

```
Lemma (Prim, 1957)                                              [Erk p. 260]
For any subset S of the vertices, the minimum spanning tree contains
the minimum-weight edge with exactly one endpoint in S.

Proof (exchange argument)
1. Let e be the lightest edge with one endpoint in S. Let T be a spanning
   tree WITHOUT e.
2. T has a path between the endpoints of e. The path starts inside S and
   ends outside S, so it has an edge e′ with exactly one endpoint in S.
3. T − e′ + e is again a spanning tree.
4. w(e) < w(e′) (e is the lightest such edge), so T − e′ + e is lighter.
   So T is not minimum. The MST must contain e.
```

![Fig 10.2 - Safe edge](img/ads_erk_safe_edge.png)
*Fig. 10.2 - Every safe edge is in the MST. Black vertices form S. Source: Erickson, Algorithms, Fig. 7.2, p. 260.*

**How to read it:** the red path is the tree path between the two ends of e. It crosses from black (S) to white at edge e′. Swap e′ out and e in: the result is still a spanning tree and it is lighter.

- **Kruskal:** A is a **forest**. The safe edge is the **least-weight edge in the whole graph that connects two different trees**. [MST p13]
- **Prim:** A is **one tree**. The safe edge is the **least-weight edge that connects the tree to a vertex not in the tree**. [MST p13]

In both cases the chosen edge is the lightest edge leaving some set S (a tree of the forest), so the lemma says it is safe.

### 10.3 Prim's algorithm

Discovered by Jarník (1930), rediscovered by Prim (1957). Greedy: at every step it takes the cheapest edge that grows the tree. [MST p10-11]

```
PRIM (idea)                                                     [MST p12]
  pick any vertex u;  V′ = {u};  E′ = Ø
  while V′ ≠ V:
     choose a least-cost edge e = (x, y) with x ∈ V′, y ∈ V − V′
     V′ = V′ ∪ {y};  E′ = E′ ∪ {e}

PRIM (heap version)                                             [MST p32, p62]
  key[v] = ∞ for all v;  key[root] = 0;  Q = all vertices (min-heap on key)
  while Q not empty:
     u = EXTRACT-MIN(Q);  mark u
     for each edge (u, v) with v unmarked and w(u, v) < key[v]:
        key[v] = w(u, v);  prev[v] = u          (DECREASE-KEY)
```

![Fig 10.3 - Prim on graph G](img/ads_prim.png)
*Fig. 10.3 - Graph G for the Prim and Kruskal traces. Source: slide [MST p50].*

**How to read it:** left, graph G with its edge weights; top right, the heap-based Prim pseudocode; bottom right, the MST that Prim builds from F, with each vertex's final key (the weight of the edge that joined it): A 1, C 4, E 5, B 4, D 2, F 0.

```
PROBLEM 10.1   (Prim on graph G, root F)                        [MST p50-62]
Edges  A-C 1, A-B 4, A-D 3, B-C 4, B-D 4, C-D 2, C-F 4, D-F 6, E-F 5

Extract   key   Updates to keys
F         0     C 4, D 6, E 5
C         4     A 1, B 4, D 2
A         1     A-B 4 = key[B] no change;  A-D 3 > key[D] = 2 no change
D         2     B-D 4 = key[B] no change
B         4     (prev C)
E         5     (prev F)

Answer   MST edges F-C 4, C-A 1, C-D 2, C-B 4, F-E 5.   Total = 16
```

```
Running time (same structure as Dijkstra)                       [MST p63-67]
                   MakeHeap   V × ExtractMin   E × DecreaseKey   Total
Array              O(V)       O(V²)            O(E)              O(V²)
Binary heap        O(V)       O(V log V)       O(E log V)        O(E log V)
Fibonacci heap     O(V)       O(V log V)       O(E)              O(V log V + E)
```

### 10.4 Kruskal's algorithm

Joseph Kruskal, 1956: **add the smallest edge that connects two trees not already connected**. [MST p19-20, p36]

```
KRUSKAL                                                         [MST p19; ADT p97-98]
  sort edges in non-decreasing order of weight: e₁, e₂, ..., eₘ
  for each vertex v: Make-Set(v)
  E′ = Ø
  for each edge (u, v) in sorted order:
     if Find-Set(u) ≠ Find-Set(v):          (different trees → no cycle)
        E′ = E′ ∪ {(u, v)};  Union(u, v)
     stop when |E′| = n − 1
```

![Fig 10.4 - Kruskal on graph G](img/ads_kruskal.png)
*Fig. 10.4 - Kruskal on graph G. Source: slide [MST p36-41].*

**How to read it:** left, graph G; right, the MST that Kruskal builds by always adding the smallest edge that joins two different sets: A-C 1, C-D 2, A-B 4, C-F 4, E-F 5 (total 16).

```
PROBLEM 10.2   (Kruskal on graph G)                             [MST p36-41]
Sorted   A-C 1, C-D 2, A-D 3, A-B 4, B-C 4, B-D 4, C-F 4, E-F 5, D-F 6

→ A-C 1   accept   {A,C}
→ C-D 2   accept   {A,C,D}
→ A-D 3   reject   A and D in the same set (cycle A-C-D)
→ A-B 4   accept   {A,B,C,D}
→ B-C 4   reject   same set
→ B-D 4   reject   same set
→ C-F 4   accept   {A,B,C,D,F}
→ E-F 5   accept   {A,B,C,D,E,F}   5 edges = V − 1 → stop

Answer   MST A-C 1, C-D 2, A-B 4, C-F 4, E-F 5.   Total = 16
Note     Prim gave C-B 4 instead of A-B 4: equal weights → two different
         MSTs with the same total weight 16.
```

```
Running time                                                    [MST p42-46]
Sorting:                           O(E log E)
V Make-Set, 2E Find-Set, V − 1 Union
Disjoint sets as plain linked lists:   Union total O(VE)     → O(VE + E log E)
Linked lists + heuristics:              total O(E log V)      → O(E log V + E log E)
→ Kruskal = O(E log E)   (sorting dominates; log E ≤ 2 log V, so also O(E log V))
```

| | Prim | Kruskal |
|---|---|---|
| grows | one tree from a root | a forest whose trees merge |
| picks | cheapest edge leaving the tree | cheapest edge overall that joins two trees |
| data structure | priority queue | sorting + disjoint sets |
| time | O(E log V) (binary heap) | O(E log E) |
| better for | dense graphs (array version O(V²)) | sparse graphs |

```
SCENARIO 10.1   (connect a campus)                              [MST p4-9]
A university must lay fibre between 12 buildings. The cost of each possible
trench is known. Every building must be connected, and cost must be minimum.

→ buildings = vertices, possible trenches = weighted undirected edges
→ "connect all, no wasted loops, minimum total cost" = MINIMUM SPANNING TREE
→ sparse campus map → KRUSKAL (sort edges, add the cheapest that joins two sets);
  dense map (almost every pair possible) → PRIM with an array, O(V²)
→ the result has exactly 12 − 1 = 11 trenches
```

---

## 11. Strongly Connected Components

> **Key idea:** in a directed graph, an SCC is a maximal group of vertices where each vertex can reach every other. Two DFS passes find all of them in linear time.

### 11.1 Definitions

- **Connected (undirected) graph:** every vertex can reach every other. A **connected component** is a maximal connected subgraph; a vertex with no edges is a component by itself. [SCC p2-3]
- **Strongly connected (directed) graph:** a path exists between **all pairs in both directions**. [SCC p6]
- **Strongly connected component (SCC):** a **maximal** set C of vertices where every pair u, v ∈ C has a path u ⇝ v **and** a path v ⇝ u. No other vertex can be added. [SCC p4]
- **Weakly connected:** replacing every directed edge by an undirected edge gives a connected graph. [SCC p7]
- **Component graph G^SCC:** one vertex per SCC, and an edge between two SCCs if G has an edge between them. G^SCC is always a **DAG**. It summarizes the reachability of G. [SCC p8, p17]

![Fig 11.1 - SCC example](img/ads_scc_1.png)
*Fig. 11.1 - A digraph with SCCs {A}, {B}, {C, D, E, F}, {J, K}. Source: slide [SCC p5].*

**How to read it:** a directed graph whose strongly connected components are {A}, {B}, {C, D, E, F} and {J, K}: inside each group every vertex can reach every other along the arrows; between groups the arrows go one way only.

### 11.2 Transpose

The **transpose** G^T has **every edge reversed**. In the adjacency matrix, rows become columns (Mᵀ). G and G^T have **the same SCCs**: reversing every edge keeps "u reaches v and v reaches u". [SCC p9-10]

### 11.3 Algorithm (Kosaraju-Sharir)

```
SCC(G):                                                         [SCC p12, p49]
1. call DFS(G) to compute the finishing time f[u] of each vertex
2. compute G^T
3. call DFS(G^T), but in the main loop take vertices in DECREASING f[u]
   (from step 1)
4. output the vertices of each tree of the step-3 DFS forest as one SCC

Time  two DFS runs + transpose = O(V + E)                       [SCC p50]
```

**Why it works (idea):** the vertex with the largest f[u] lies in a **source** SCC of G (no edge enters that SCC from outside). In G^T, that SCC becomes a **sink**: DFS from it cannot leave it. So the first DFS tree in step 3 is exactly one SCC. Remove it and repeat the argument for the next largest f. [SCC p17; Erk Sec. 6.6, Lemma 6.3]

```
PROBLEM 11.1   (Kosaraju-Sharir)                                [SCC p14-17]

Step 1   DFS(G), times (discovery/finish):
         A 1/16,  C 2/9,  D 3/8,  F 4/7,  J 5/6,
         H 10/15, G 11/14, I 12/13,  B 17/18,  E 19/20
Step 2   build G^T (all edges reversed)
Step 3   decreasing finish:  E, B, A, H, G, I, C, D, F, J
→ DFS(E) in G^T:  {E}
→ DFS(B):         {B}
→ DFS(A):         {A}
→ DFS(H):         {H, I, G}
→ G, I already visited → skip
→ DFS(C):         {C, J, F, D}
→ J, F, D already visited → skip

Answer   five SCCs: {E}, {B}, {A}, {H, I, G}, {C, J, F, D}
```

![Fig 11.2 - SCC step 1](img/ads_scc_2.png)
*Fig. 11.2 - Step 1: DFS on G with discovery/finish times. Source: slide [SCC p14].*

**How to read it:** step 1 runs DFS from A; each vertex shows its discovery/finish time (for example A 1/16, B 17/18). The finish times give the order for step 3.

![Fig 11.3 - SCC step 2](img/ads_scc_3.png)
*Fig. 11.3 - Step 2: the transpose G^T. Source: slide [SCC p15].*

**How to read it:** step 2 draws the transpose G^T: the same vertices with every arrow reversed. DFS on this graph, in decreasing finish time, visits exactly one SCC per tree.

```
SCENARIO 11.1   (graph algorithms in real systems)              [GR; TS; SCC; Erk Ch 6]
(a) A university must print an order in which a student can take all courses,
    respecting prerequisites.
(b) A build tool must refuse to build when modules import each other in a loop.
(c) A social network wants groups of users who can all reach each other through
    "follows" links.
(d) A game must find the fewest moves on a grid map.

(a) prerequisites = DAG → TOPOLOGICAL SORT (in-degree queue or DFS finish order)
(b) circular imports = a directed cycle → DFS finds a BACK EDGE (or the in-degree
    method leaves vertices unprocessed)
(c) mutual reachability in a directed graph → STRONGLY CONNECTED COMPONENTS
    (Kosaraju-Sharir, O(V + E))
(d) unweighted moves → BFS from the start square
```

---

# CIE Practice Paper

**Max marks 50 · Answer all questions.** All questions follow the slide examples; full answers are in the sections named.

| Q | Question | Marks | See |
|---|---|---|---|
| 1a | Define O, Ω and Θ. Prove that 5n² − 15n + 100 = Θ(n²). | 6 | Sec. 1.2, 1.4 |
| 1b | State the Master Theorem. Solve T(n) = 2T(n/4) + √n + 42 and T(n) = 3T(n/2) + ¾n + 1. | 4 | Sec. 1.8 |
| 2a | Explain the decision-tree lower bound for comparison sorting. | 5 | Sec. 1.5 |
| 2b | Convert A * (B + C * D) + E to postfix, showing the stack. | 5 | Sec. 2.2 |
| 3a | Explain the disjoint-set ADT, union by rank and path compression. Detect a cycle in Graph 1 of Fig. 2.2. | 6 | Sec. 2.5 |
| 3b | Compute the cache misses for row-major and column-major traversal of a 1024 × 1024 double matrix (64 B lines). Find the tile size for a 32 KB L1 cache. | 4 | Sec. 3.5 |
| 4a | Trace Dijkstra on the A-E graph (Fig. 9.2). Why does it fail with negative edges? | 6 | Sec. 9.4 |
| 4b | Give the in-degree topological sort and trace it on Fig. 8.1. | 4 | Sec. 8.3 |
| 5a | State the safe-edge lemma. Trace Prim (root F) and Kruskal on graph G. | 6 | Sec. 10.2-10.4 |
| 5b | Give the Kosaraju-Sharir algorithm and its running time. | 4 | Sec. 11.3 |

```
Answer key (short)
1b   Θ(√n log n);  Θ(n^log₂3)
2b   A B C D * + * E +
3a   cycle found at edge 2-3
3b   131,072 vs 1,048,576 misses;  B = 32
4a   A 0, B 7, C 3, D 9, E 5
4b   B, A, C, D, F, E
5a   total weight 16 (both)
5b   O(V + E)
```

---

# Revision Appendix

## A. Complexity sheet

```
ASYMPTOTICS
  O ≤,  Ω ≥,  Θ =,  o <,  ω >          Θ ⟺ O and Ω
  Master: a vs bᵈ → Θ(nᵈ) | Θ(nᵈ log n) | Θ(n^log_b a)
  Comparison sort lower bound: log₂(n!) = Ω(n log n)
  Doubling ratio T(2N)/T(N) → 2^b  for T ~ aN^b

ADTs                              op cost
  stack push/pop/top               O(1)   (expandable array push: O(n) worst, O(1) amortized)
  queue enqueue/dequeue            O(1)   (circular array or linked list)
  deque (doubly linked)            O(1) at both ends
  dictionary: hash O(1) avg;  sorted array find O(log n), insert/delete O(n)
  disjoint sets: rank only O(log n); rank + path compression O(log* n) amortized;
                 linked lists + weighted union: m Make-Set + n Union = O(m + n log n)

CACHE
  row-major misses N²/8 vs column N²  (8 doubles per 64 B line)
  tiling 3·B²·size ≤ M  → B = 32 for 32 KB, doubles

GRAPHS                            time
  BFS / DFS (lists)                O(V + E);  matrix O(V²)
  topological sort                 O(V + E)
  Dijkstra (binary heap)           O(E log V);  array O(V² + E)
  Bellman-Ford                     O(VE)
  DAG shortest paths               O(V + E)
  Prim (binary heap)               O(E log V);  array O(V²);  Fibonacci O(V log V + E)
  Kruskal                          O(E log E)
  SCC (Kosaraju-Sharir)            O(V + E)
```

## B. Key terms

| Term | One-line meaning |
|---|---|
| Asymptotic analysis | growth of running time as n → ∞ |
| Upper / lower bound | maximum / minimum guaranteed time |
| Amortized cost | average cost per operation over a worst-case sequence |
| Problem lower bound | time that every algorithm for the problem needs |
| ADT | data + operations, specified without implementation |
| LIFO / FIFO | stack order / queue order |
| Disjoint sets | non-overlapping sets with Make-Set, Union, Find-Set |
| Path compression | Find points every visited node straight to the root |
| Union by rank | attach the shorter tree under the taller tree |
| Temporal / spatial locality | reuse soon / use neighbours soon |
| Compulsory / capacity / conflict miss | first touch / cache too small / same set |
| Blocking (tiling) | work on cache-sized blocks, reuse before eviction |
| Cache-oblivious | optimal cache use without knowing cache parameters |
| Adjacency matrix / list | Θ(n²) array / Θ(n + m) lists |
| Back edge | DFS edge to an ancestor; directed cycle ⟺ back edge |
| Topological sort | order where every edge points forward |
| Relaxation | d[v] = min(d[v], d[u] + w(u, v)) |
| Negative cycle | cycle with total weight < 0; makes δ = −∞ |
| Safe edge | lightest edge leaving a set S; always in the MST |
| SCC | maximal set with paths in both directions between every pair |
| Transpose G^T | G with every edge reversed |

## C. Figure index

| Fig. | File | Topic | Source |
|---|---|---|---|
| 1.1 | `img/ads_bounds_relations.png` | Θ, O, Ω regions | AT p23 |
| 1.2 | `img/ads_ods_comparison_tree.png` | comparison tree, n = 3 | ODS p. 236 |
| 1.3 | `img/ads_growth_chart.png` | growth of common functions | AT p36 |
| 2.1 | `img/ads_adt_illustration.png` | ADT interface | ADT p3 |
| 2.2 | `img/ads_dsu_cycle.png` | cycle detection with disjoint sets | ADT p99 |
| 3.1 | `img/ads_cache_rowcol.png` | row vs column traversal | CA p6 |
| 3.2 | `img/ads_cache_payoff.png` | naive vs cache-optimized code | CA p11 |
| 6.1 | `img/ads_bfs_graph.png` | BFS example | GR p32 |
| 7.1 | `img/ads_dfs_tree.png` | DFS tree | GR p57 |
| 7.2 | `img/ads_erk_dfs_edges.png` | DFS edge classes | Erk p. 230 |
| 8.1 | `img/ads_topo.png` | topological sort DAG | TS p8 |
| 9.1 | `img/ads_neg_cycle.png` | negative cycle | BF p11 |
| 9.2-9.4 | `img/ads_dijkstra_1/2/3.png` | Dijkstra examples | DJ |
| 9.5-9.6 | `img/ads_bf_1/2.png` | Bellman-Ford examples | BF |
| 9.7-9.8 | `img/ads_dag_1/2.png` | DAG shortest paths | DAG |
| 10.1 | `img/ads_mst_1.png` | MST example | MST p3 |
| 10.2 | `img/ads_erk_safe_edge.png` | safe-edge exchange | Erk p. 260 |
| 10.3-10.4 | `img/ads_prim.png`, `img/ads_kruskal.png` | Prim, Kruskal on G | MST |
| 11.1-11.3 | `img/ads_scc_1/2/3.png` | SCC example and steps | SCC |
