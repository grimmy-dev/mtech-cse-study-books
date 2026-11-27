# Advanced Data Structures - CIE 1 Study Book

**Scope:** Unit I (complete) and Unit II without Maximum Flow.
**Course:** MCE312IA, 4 credits (3:0:1). Theory CIE: three tests of 50 marks (two regular, one improvement). [Syllabus]
**Sources:** facilitator slides in `resources/advanced_data_structures/`, cited by deck and page:

| Tag | Deck |
|---|---|
| [AT pN] | 1. Unit-I-AnalysisTechq_1 |
| [ADT pN] | 2. Unit-I-AbstractDataTypes_2 |
| [CA pN] | 3. Unit-I-CacheAwareEfficientAlgo_3 |
| [GR pN] | 1. Unit-2-Graphs |
| [TS pN] | 2. Unit-2-TopologicalSort |
| [DJ pN] | 3. Unit-2-DijkstraAlgo |
| [BF pN] | 4. Unit-2-BellmanFord |
| [DAG pN] | 5. Unit-2-ShotestPath in DAG |
| [MST pN] | 6. Unit-2-MST |
| [SCC pN] | 8. StronglyConnectedComponents |

The prescribed text (Cormen et al., *Introduction to Algorithms*, 3rd ed.) is not free, so the book cites only the slides. Several slide examples are CLRS figures. All worked examples are from the slides; all figures are slide pages.
**Not in the slides:** "Empirical Performance Analysis" (EL component). It is not covered here.

---

# Part I - Unit I

## 1. Algorithmic Complexity Measures

### 1.1 Asymptotic analysis

**Asymptotic analysis** expresses the running time of an algorithm in mathematical units, to find its limits ("run-time performance"). The goal is the **best-case, worst-case and average-case** time for a task. **Asymptotic notation** describes how the running time **grows as the input size n increases**. [AT p2]

We do not count exact steps, because this is tedious and not useful: operations take different times, and caching changes times from run to run. We want **categories** of running time. Example: f1(n) = n², f2(n) = 2n + 100, f3(n) = 3n + 1. f2 and f3 are in the same category (linear); f1 grows faster. [AT p4-5]

- **Upper bound:** the **maximum** time a program can take for inputs of size n (maximum guaranteed time).
- **Lower bound:** the **minimum** time it takes (minimum guaranteed time). [AT p3]

### 1.2 O, Ω and Θ

[AT p11, p15, p19]

```
O(g(n)) = { f(n) : there exist positive constants c and n0 such that
                   0 ≤ f(n) ≤ c·g(n) for all n ≥ n0 }            upper bound

Ω(g(n)) = { f(n) : there exist positive constants c and n0 such that
                   0 ≤ c·g(n) ≤ f(n) for all n ≥ n0 }            lower bound

Θ(g(n)) = { f(n) : there exist positive constants c1, c2 and n0 such that
                   0 ≤ c1·g(n) ≤ f(n) ≤ c2·g(n) for all n ≥ n0 }  tight bound
```

- **Big O:** f(n) is bounded **above** by a constant multiple of g(n), for all large n. We are most interested in Big O, because it bounds the running time from above. [AT p10-12]
- **Omega:** f(n) is bounded **below** by a constant multiple of g(n). [AT p14]
- **Theta:** f(n) is bounded **above and below** by constant multiples of g(n) (different constants). **f is Θ(g) if and only if f is O(g) and Ω(g).** [AT p17-18]
- Examples: 3n², ½n² + 100 and n² + 5n + 40 are all O(n²), Ω(n²) and Θ(n²); 3n² + n log n is also Θ(n²). [AT p11-19]

**Comparison of functions** (an analogy with numbers a and b): [AT p41]

| Notation | Like |
|---|---|
| f(n) = O(g(n)) | a ≤ b |
| f(n) = Ω(g(n)) | a ≥ b |
| f(n) = Θ(g(n)) | a = b |
| f(n) = o(g(n)) | a < b |
| f(n) = ω(g(n)) | a > b |

### 1.3 Worst, best and average case

- **Worst case:** the longest running time over all inputs of size n.
- **Best case:** the shortest running time.
- **Average case:** the running time on random data. [AT p24]

Do **not** confuse the cases with O, Ω and Θ. The cases are **situations** (which input); asymptotic notation **bounds** the running time in a given situation. A common mistake is to confuse **worst case** with **upper bound**: an upper bound is about a **growth rate**; the worst case is about the **worst input** among inputs of a given size. [AT p24, p35]

### 1.4 Proving and disproving a bound

To prove a bound, **find constants c and n0** that satisfy the inequality. [AT p25-26]

**Slide example: show 5n² - 15n + 100 is Θ(n²).**
- **O(n²):** we need 5n² - 15n + 100 ≤ cn² for n > n0. Divide by n²: 5 - 15/n + 100/n² ≤ c. Take **n0 = 1, c = 5 + 100 = 105**: 100/n² only gets smaller as n grows, and -15/n lies between -15 and 0, so we can ignore it.
- **Ω(n²):** we need 5n² - 15n + 100 ≥ cn². Take **n0 = 4, c = 5 - 15/4 = 1.25** (or any smaller value): 15/n only decreases, and 100/n² is always positive, so we can ignore it.

To **disprove** a bound, **assume it is true**: then constants c and n0 exist. Derive a **contradiction**. [AT p28]

### 1.5 Rules of thumb

[AT p29-30]
- Drop **multiplicative constants**: 14n² → n²; 7 log n → log n.
- Drop **lower-order terms**: n + 5 → n; n² + n → n².
- n^a dominates n^b if a > b: n^1.5 dominates n^1.4.
- a^n dominates b^n if a > b: 3^n dominates 2^n.
- **Any exponential dominates any polynomial**: 3^n dominates n^5.
- **Any polynomial dominates any logarithm**: n dominates log n; n² dominates n log n; n^½ dominates log n.
- **Do not drop terms in different variables**: n² + m stays n² + m.

**Common growth classes:** [AT p32-34]

| Class | Name | Example |
|---|---|---|
| O(1) | Constant | Add two 32-bit numbers; even/odd test; delete from a doubly linked list |
| O(log n) | Logarithmic | Binary search (discards half of the input each step) |
| O(n) | Linear | Find an item in a linked list; largest element of an array |
| O(n log n) | Log-linear | MergeSort, FFT (divide and conquer with linear recombine) |
| O(n²) | Quadratic | Insertion sort (double nested loop) |
| O(2^n) | Exponential | Enumerate all subsets; TSP by dynamic programming |
| O(n!) | Factorial | Enumerate all permutations; determinant by minors |

### 1.6 The Master Theorem

For a **divide-and-conquer** algorithm that splits a problem of size n into **a** subproblems of size **n/b**, with **f(n)** the cost to divide and combine: [AT p48-50]

```
T(n) = a·T(n/b) + f(n),   T(1) = c,   a ≥ 1, b ≥ 2, c > 0,   f(n) = Θ(n^d), d ≥ 0

         Θ(n^d)            if a < b^d
T(n) =   Θ(n^d · log n)    if a = b^d
         Θ(n^(log_b a))    if a > b^d
```

T(n) must be **monotonically increasing**. [AT p50]

**Slide examples:** [AT p51-55]

| Recurrence | a, b, d | Test | Result |
|---|---|---|---|
| T(n) = 9T(n/3) + n | 9, 3, 1 | 9 > 3¹ | Θ(n^log₃9) = **Θ(n²)** |
| T(n) = T(n/2) + ½n² + n | 1, 2, 2 | 1 < 2² | **Θ(n²)** |
| T(n) = 2T(n/4) + √n + 42 | 2, 4, ½ | 2 = 4^½ | Θ(n^½ log n) = **Θ(√n log n)** |
| T(n) = 3T(n/2) + ¾n + 1 | 3, 2, 1 | 3 > 2¹ | **Θ(n^log₂3)** |

In the last example, log₂3 ≈ 1.5849..., so we **cannot** write Θ(n^1.584): n^1.584 is not Θ(n^1.5849). [AT p55]

**When the Master Theorem does not apply:** T(n) is not monotone (for example sin n); f(n) is not a polynomial (for example T(n) = 2T(n/2) + 2^n); b is not a constant. The theorem gives the asymptotic class but does not **solve** the recurrence exactly. [AT p52]

## 2. Abstract Data Types

### 2.1 What an ADT is

An **abstract data type (ADT)** is a **collection of data together with a set of operations** on that data. Its **specification** says **what** the operations do, **not how** they are implemented. **Data structures** are part of the ADT's **implementation**. A programmer can use an ADT without knowing its implementation. [ADT p2]

An **exception** is the error condition when an operation cannot run; the operation "throws" it. Example: pop or top on an empty stack throws **EmptyStackException**. [ADT p40]

### 2.2 Stack

A stack is a **Last-In First-Out (LIFO)** list, like a pile of plates. It can be **fixed-size or dynamic**, and it can be implemented with an **array** or a **linked list**. [ADT p12-13]

| Operation | Meaning |
|---|---|
| push(x) | Insert x on top |
| pop() | Remove and return the top element |
| top() / peek() | Return the top element without removing it |
| isEmpty(), isFull(), size() | Status |

[ADT p14, p38]

**ADT axioms:** **Pop(Push(S, v)) = S** and **Top(Push(S, v)) = v**. [ADT p38]

**Array implementation:** a fixed-size array and an index **top** (initially -1). Push: if top ≥ max → **overflow**, else `array[++top] = x`. Pop: if top < 0 → **underflow**, else return `array[top--]`. [ADT p18-20, p27]

**Linked-list implementation:** a pointer **top** to the first node; the first node is the stack top. Push: new node t, `t->next = top; top = t`. Pop: `x = top->data; t = top; top = top->next; delete t`. The stack is "full" only when `new` fails. [ADT p27-29]

| Operation | Fixed array | Expandable array (doubling) | Singly linked list |
|---|---|---|---|
| pop() | O(1) | O(1) | O(1) |
| push(o) | O(1) | O(n) worst, O(1) best and average | O(1) |
| top() | O(1) | O(1) | O(1) |
| size(), isEmpty() | O(1) | O(1) | O(1) |

[ADT p44]

**Application: infix to postfix.** In **infix**, operators are between operands (A+B*C). In **postfix** (**Reverse Polish Notation**), operands come before their operators (ABC*+). Postfix needs **no precedence rules and no parentheses**. [ADT p36-37]

Rules (scan left to right): [ADT p34-35]
1. **Operand** → print it.
2. **Left parenthesis** → push.
3. **Right parenthesis** → pop and print until a left parenthesis; discard both parentheses.
4. **Operator:** if the stack is empty or has "(" on top → push. If it has **higher** precedence than the top → push. If **lower** → pop and print the top, then test again. If **equal** → use associativity: left-to-right → pop and print, then push; right-to-left → push.
5. **End of input** → pop and print all operators.

**Slide trace: A * (B + C * D) + E** [ADT p36]

| Symbol | Stack | Postfix |
|---|---|---|
| A | | A |
| * | * | A |
| ( | *( | A |
| B | *( | AB |
| + | *(+ | AB |
| C | *(+ | ABC |
| * | *(+* | ABC |
| D | *(+* | ABCD |
| ) | * | ABCD*+ |
| + | + | ABCD*+* |
| E | + | ABCD*+*E |
| end | | **ABCD*+*E+** |

More conversions: (A+B)*C → AB+C*; A+B*C+D → ABC*+D+; (A+B)*(C+D) → AB+CD+*; A*B+C*D → AB*CD*+. [ADT p32]

### 2.3 Queue

A queue is a **First-In First-Out (FIFO)** list, **open at both ends**: insert (**enqueue**) at the **rear**, remove (**dequeue**) from the **front**. It can use arrays or linked lists. [ADT p46-47]

ADT operations: New(), Enqueue(Q, o), Dequeue(Q), Front(Q), Size(Q), IsEmpty(Q). Dequeue and Front give an **error on an empty queue**. [ADT p56] Axioms:

```
Front(Enqueue(New(), v)) = v
Dequeue(Enqueue(New(), v)) = New()
Front(Enqueue(Enqueue(Q, w), v)) = Front(Enqueue(Q, w))
Dequeue(Enqueue(Enqueue(Q, w), v)) = Enqueue(Dequeue(Enqueue(Q, w)), v)
```

**Linked-list queue:** two pointers, **front** (delete side) and **rear** (insert side). **Enqueue:** create a node; set `rear->next` to it; it becomes the new rear (if the queue was empty, front = rear = new node). **Dequeue:** temp = front; front = front->next; delete temp. Peek returns front's value; the queue is empty when front is NULL; a **size** counter goes up on enqueue and down on dequeue. Slide run: enqueue 10, 20, 30, 40, 50; dequeue → removes 10; size = 4; peek = 20. Each operation is **O(1)**. [ADT p47-54]

**Problem with a simple array queue:** after some dequeues, the front moves forward. Free space stays at the start, but enqueue is not possible at the end, so the **usable storage shrinks**. Fix: **circular array indexing**. [ADT p55]

Complexity is the same as for the stack table: O(1) for all, except enqueue on an expandable array (O(n) worst). [ADT p59]

**Applications:** direct: waiting lists, access to shared resources (printer), multiprogramming. Indirect: auxiliary structure for algorithms (for example BFS), component of other data structures. [ADT p60]

**Deque** (double-ended queue): insert and remove at **both ends** (insertFirst, insertLast, removeFirst, removeLast, first, last). On a **doubly linked list** all are O(1). On a **singly linked list**, removal at one end is O(n). A deque can implement **both a stack and a queue**. [ADT p85-86]

### 2.4 List

A **linked list** is a structure that can change during execution. **Pointers** connect successive elements, and the **last element points to NULL**. It grows or shrinks as needed and does not waste space. We must keep a pointer to the **first element (head)**. [ADT p65-66]

**Insertion after node curr:** create tmp; `tmp->next = curr->next; curr->next = tmp`. **Deletion of the node after curr:** `tmp = curr->next; curr->next = tmp->next; free(tmp)`. In words: for insertion, the new record links to its successor, and the predecessor links to the new record. For deletion, the predecessor's pointer skips the deleted node. [ADT p67-71]

| Arrays suit | Linked lists suit |
|---|---|
| Insert/delete at the end | Insert/delete anywhere |
| **Random access** to any element | **Sequential access** |
| Searching for a value | Unknown number of elements |

[ADT p72]

**Types:** **singly linked (linear)**; **circular** (last node points back to the first); **doubly linked** (pointers in both directions; traverse forward or backward; keep head and tail). Basic operations: create, traverse, insert, delete, concatenate. [ADT p73-76]

### 2.5 Disjoint sets

A **disjoint-set** data structure stores a collection of **non-overlapping** dynamic sets. The number and content of sets can change, but they always stay disjoint. Each set has a **representative** element that names it (S = {a, b, c} can be named a). An **array** is enough to implement it. [ADT p88-91]

| Operation | Meaning |
|---|---|
| **Make-Set(x)** | Create the singleton set {x} |
| **Union(x, y)** | Replace the sets Sx and Sy with Sx ∪ Sy |
| **Find-Set(x)** | Return the representative of the set that contains x |

[ADT p91]

**Slide example:** Make-Set(a), Make-Set(b), Make-Set(c), Make-Set(d); Union(a, b); Union(c, d); **Find-Set(b) returns a**; **Find-Set(d) returns c**; Union(b, d) joins all four. [ADT p92]

**Applications:** network connectivity; **cycle detection** in an undirected graph; **Kruskal's MST**; games. Disjoint sets in a graph are its **connected components**. [ADT p95-96]

**Cycle detection** (undirected graph): for each edge (u, v): find the sets of u and v. If they are the **same set**, the edge makes a **cycle** (u was already reachable from v). Otherwise, **Union** them. [ADT p100]

**Kruskal with disjoint sets:** Make-Set(v) for all v. For each edge (u, v) in increasing weight: Union(u, v) **unless Find-Set(u) = Find-Set(v)**. Each set is one tree of the forest. [ADT p97-98]

### 2.6 Dictionary and Set

The **Dictionary (Map)** ADT stores **(key, value) pairs**. Keys must be **unique** and **comparable**; values need not be unique. Operations: create, isEmpty, **insert/put(k, v)** (replaces the old value if k exists), **find/get(k)** (null or exception if missing), **delete/remove(k)**, destroy. Example: words are keys, explanations are values. [ADT p102-103]

- Dictionaries are often implemented as **hash tables**; a dictionary is **unordered**, arranged for fast retrieval by key. [ADT p104]
- Slide exercise: scores = {13:23, 9:84, 46:22, 23:75} → scores[23] = **75**. countries["Ireland"] = ["Dublin", 11]; countries["Ireland"][1] = 11. [ADT p115-116]
- **Uses:** router tables, OS page tables, compiler symbol tables, databases, inverted indexes, phone directories. [ADT p127]

Worst-case cost with n pairs: [ADT p128]

| Implementation | Insert | Find | Delete |
|---|---|---|---|
| Unsorted array | O(1) | O(n) | O(n) |
| Unsorted linked list | O(1) | O(n) | O(n) |
| Sorted array | O(n) (shifting) | O(log n) | O(n) |
| Sorted linked list | O(n) | O(n) | O(n) |
| Hash table | O(1) | O(1) | O(1) |

[ADT p126, p128]

The **Set** ADT stores **only keys**: unique, unordered, unindexed. A set is a dictionary with no values, so the same structures work for both. Sets with mathematical operations (union, intersection, isSubset) may need other structures. [ADT p120-122]

## 3. Cache-Aware and Cache-Efficient Algorithms

### 3.1 Why caches matter

Processor speed has grown much faster than memory speed. The asymptotic complexity of an algorithm stays fixed, but its **wall-clock time** often depends on how well its **memory access pattern** matches the cache. The same O(n²) routine can run **10 to 50 times faster** with a cache-friendly access order. A main-memory access costs about **100 times** a register access. The **cache line** (commonly **64 B**) is the unit of transfer between DRAM and cache. [CA p2]

### 3.2 Memory hierarchy

Faster memory is **smaller** and **more expensive per byte**; each level trades capacity for speed. [CA p3]

| Level | Latency (approx.) | Size (typical) |
|---|---|---|
| Registers | < 1 cycle | ~1 KB |
| L1 cache | ~4 cycles (~1 ns) | 32-64 KB |
| L2 cache | ~12 cycles (~4 ns) | 256 KB-1 MB |
| L3 cache | ~40 cycles (~15 ns) | few-tens of MB |
| Main memory (DRAM) | ~200 cycles (~100 ns) | GBs |
| SSD / disk | 10 µs to several ms | TBs |

### 3.3 Locality of reference

[CA p4]
- **Temporal locality:** a recently used location is likely to be **used again soon**. Example: x in `sum += a[i] * x` is reused in every iteration.
- **Spatial locality:** locations **near** a recently used address are likely to be used soon. Example: `sum += a[i]` reads a[0], a[1], a[2] in order.

Caches use both: a fetched **line** (spatial) stays **close** (temporal), so nearby and recent data is served without going to main memory.

### 3.4 Cache misses: the three C's

[CA p5]

| Miss | Cause | Note |
|---|---|---|
| **Compulsory** ("cold") | First access to a block | Unavoidable unless prefetched |
| **Capacity** | Working set larger than the cache | Useful blocks are evicted and fetched again |
| **Conflict** | Several blocks map to the same set (limited associativity) | Evict each other although space exists elsewhere |

Cache-aware design targets **capacity and conflict** misses.

### 3.5 Slide example: row-major vs column-major traversal

N x N matrix of doubles (8 B), stored **row-major**; cache line 64 B = **8 doubles**. [CA p6]

![Row vs column traversal](img/ads_cache_rowcol.png)

| | Row-major order (i, j) | Column-major order (j, i) |
|---|---|---|
| Access | Consecutive j stay in the same line | Consecutive i jump N elements → new line nearly every time |
| Misses | 1 per 8 elements → **N²/8** | ~1 per element → **N²** |
| N = 1024 | **131,072** | **1,048,576** |

An **8x reduction** in misses from access order alone: same algorithm, same complexity, same output.

### 3.6 Blocking (tiling)

**Cache-aware** algorithms use explicit knowledge of the **line size, cache capacity M and associativity**. They restructure the computation so that **each block of data fits in the cache and is fully reused before eviction**. [CA p7]

**Blocking condition** for matrix multiply (three matrices in the working set), with tile side B:

```
3 · B² · (element size) ≤ M
```

**Slide example:** N = 1024, double = 8 B, L1 data cache M = 32 KB, C = A·B. [CA p8]
1. 3 · B² · 8 B ≤ 32,768 B.
2. B² ≤ 1365.3 → **B ≤ 36.9**.
3. Round to **B = 32** (fits well and aligns with cache lines).
4. Misses per tile pass ≈ 3·(N/B)²·(B²/8) = 3N²/8 line fetches, and each tile is reused **B times**.

The **naive** triple loop re-fetches all of matrix B repeatedly: **Θ(N³)** memory traffic. The **blocked** loop loads each tile once and reuses it about 32 times: memory traffic falls by about **B times**. [CA p8]

### 3.7 Cache-aware vs cache-oblivious

**Cache-oblivious** algorithms reach asymptotically optimal cache behavior **without knowing** cache size, line size or associativity. They use **recursive divide-and-conquer** that keeps splitting until a subproblem fits in whatever cache level it reaches. [CA p9]

| | Cache-aware | Cache-oblivious |
|---|---|---|
| Needs cache parameters (B, M)? | Yes, tuned to hardware | No |
| Technique | Explicit loop blocking/tiling | Recursive divide and conquer |
| Cache levels | Tuned for one level at a time | Near-optimal at every level |
| Example | Blocked matrix multiply | Cache-oblivious matrix multiply, funnelsort |
| Tuning | Manual, hardware-specific | Automatic, harder to reason about |

### 3.8 Practical performance considerations

[CA p10, p12]
- **False sharing:** independent variables on the **same line**, written by different threads, bounce the line between cores. Pad or align hot fields.
- **AoS vs SoA:** Array-of-Structures wastes bandwidth on unused fields; **Structure-of-Arrays** touches only the needed data.
- **Prefetching:** sequential access lets the hardware prefetcher hide latency; irregular access may need explicit hints.
- **Loop interchange and fusion:** reorder loops for **stride-1** access; fuse loops over the same data.
- **Alignment** of hot structures to **64 B** boundaries, so one record does not span two lines.
- **Profile before optimizing:** perf, VTune, Cachegrind show real miss rates. Intuition about caches is often wrong.

### Exam practice - Unit I

1. Define O, Ω and Θ. Prove that 5n² - 15n + 100 is Θ(n²). (8)
2. Distinguish worst case from upper bound. (4)
3. State the Master Theorem. Solve T(n) = 2T(n/4) + √n + 42 and T(n) = 3T(n/2) + ¾n + 1. (8)
4. Define the stack ADT with its axioms. Compare array and linked-list stacks. (6)
5. Convert A * (B + C * D) + E to postfix, showing the stack at each step. (6)
6. What is the problem with an array queue, and how does a circular array fix it? Give the queue axioms. (6)
7. Explain the disjoint-set ADT. Show how it detects a cycle in an undirected graph. (6)
8. Compare dictionary implementations by insert, find and delete cost. (5)
9. Explain the memory hierarchy, locality and the three C's of cache misses. (8)
10. Compute cache misses for row-major and column-major traversal of a 1024 x 1024 double matrix (64 B lines). (5)
11. Find the tile size B for blocked matrix multiply with a 32 KB L1 cache. Compare cache-aware and cache-oblivious algorithms. (8)

---

# Part II - Unit II: Graph Algorithms

## 4. Graphs and Representations

### 4.1 Terms

A **graph** G = (V, E): a set of **vertices** V (nodes) and a set of **edges** E, each edge a pair (v, w). The **degree** of a vertex is the number of edges touching it. Example: V = {a, b, c, d}, E = {(a,c), (b,c), (b,d), (c,d)}: degrees a = 1, b = 2, c = 3, d = 2. [GR p3]

| Term | Meaning |
|---|---|
| **Path** | A sequence of vertices with an edge between each consecutive pair |
| **Simple path** | No vertex repeats |
| **Path length** | Number of vertices minus 1 (number of edges) |
| **Cycle** | A simple path that starts and ends at the same vertex |
| **Acyclic graph** | No cycles |
| **Loop** | An edge from a vertex to itself |
| **Adjacent (neighbor)** | Two vertices joined directly by an edge |
| **Reachable** | A path exists from one vertex to the other |
| **Connected** | Every vertex is reachable from every other |
| **Weighted graph** | Each edge has a cost; most graphs do not allow negative weights |
| **Directed graph (digraph)** | Edges are one-way; each vertex has an in-degree and out-degree |
| **Tree** | A connected acyclic graph |
| **Spanning tree** | A subgraph T = (V, E') that is a tree and covers all of V |

[GR p5-16] A binary tree is a DAG where in-degree ≤ 1 and out-degree ≤ 2, with exactly one path from the root to each node; a linked list is a DAG with in/out degree ≤ 1. [GR p25]

### 4.2 Adjacency matrix and adjacency list

**Adjacency matrix:** a 2-D array A[0..n-1][0..n-1]; A[i][j] = 1 if edge (i, j) exists, else 0. **Space Θ(n²)**, wasteful for few edges; good for **dense** graphs (|E| = Θ(|V|²)). Edge test in **O(1)**. [GR p18, p20]

**Adjacency list:** an array A[0..n-1] of lists; A[i] holds the vertices adjacent to i. Better for **sparse** graphs. Since Σ deg(v) = **2m** (each edge counts at both ends), space is **Θ(n + m)**. If m = O(n²), both use Θ(n²); if m = O(n), the list is much better. Edge test is **not O(1)**. [GR p19-23]

## 5. Graph Traversals: BFS and DFS

A generic search keeps a collection S of vertices to visit. If S is a **queue**, the search is **BFS**; if S is a **stack**, it is **DFS**. [GR p24]

### 5.1 Breadth-First Search

BFS visits vertices **layer by layer** from the source: first all neighbors (layer 1), then their neighbors (layer 2). It needs **FIFO**, so it uses a **queue** and a **visited table**. To cover all components: for each vertex v, if not visited, BFS(v). [GR p28-31]

```
BFS(s):
  mark s visited; enqueue s
  while Q not empty:
    v = dequeue
    for each neighbor w of v:
      if w not visited: mark w visited; enqueue w
```

**Slide trace (source 2):** [GR p32-44]

![BFS example graph](img/ads_bfs_graph.png)

| Dequeue | Newly visited (enqueued) | Queue after |
|---|---|---|
| (start) | 2 | {2} |
| 2 | 8, 1, 4 | {8, 1, 4} |
| 8 | 0, 9 | {1, 4, 0, 9} |
| 1 | 3, 7 | {4, 0, 9, 3, 7} |
| 4 | - | {0, 9, 3, 7} |
| 0 | - | {9, 3, 7} |
| 9 | - | {3, 7} |
| 3 | 5 | {7, 5} |
| 7 | 6 | {5, 6} |
| 5 | - | {6} |
| 6 | - | { } |

The queue is empty, and all vertices are visited: **a path exists from 2 to every vertex**. [GR p44]

**Complexity:** [GR p45-47]
- **Adjacency list: O(n + m).** Each vertex enters Q at most once; processing v costs deg(v) + 1; Σ(deg(v) + 1) = 2m + n.
- **Adjacency matrix: O(n²)**, independent of m, because finding the neighbors of v scans a whole row.

**Applications:** connected components; cycle test; spanning tree of a connected graph; **shortest paths (by number of edges)** from s; odd-cycle test. [GR p48]

### 5.2 Depth-First Search

DFS searches **as deep as possible**, then **backtracks** until it finds a new path. Each vertex gets a **discovery time** and a **finishing time** (timestamps). [GR p53]

```
for u = 1..n: if u UNMARKED: DFS(u)
DFS(u):
  MARK u
  for each out-neighbor v of u:
    if v UNMARKED: parent(v) = u; DFS(v)
```

The parent links form the **DFS tree** (forest). [GR p54-55]

**Slide trace (directed):** adjacency lists A: F, G; C: A, D; D: C, F; E: C, D, G; F: E; G: none. [GR p62-79]
dfs(A) → dfs(F) → dfs(E) → dfs(C) (A already visited) → dfs(D) (C, F visited) → return to E → dfs(G) → return to F, A.
Visit order: **A, F, E, C, D, G**. **Reachable from A: A, C, D, E, F, G.**

DFS uses the **call stack** (or an explicit stack). With adjacency lists it runs in **O(V + E)**. [GR p24; TS p25]

## 6. Topological Sort

A **DAG** (directed acyclic graph) shows **precedence**: an edge x → y means x must finish before y (courses and prerequisites, parallel code, recompiling files, spreadsheet cell updates). [TS p2-7]

A **topological sort** is a **linear order of all vertices** such that for every edge (u, v), **u comes before v**. It exists only for a DAG; there can be **many** valid orders. [TS p5-8]

![Topological sort example](img/ads_topo.png)

Edges: B→C, B→D, A→D, C→E, C→F, D→E, D→F. Valid orders include [A, B, C, D, E, F], [B, A, D, C, F, E], [B, C, A, D, E, F]. An unconnected vertex G could go anywhere. [TS p8]

**Method 1: DFS finishing times.** [TS p5, p25]
1. Run DFS(G) to get the finishing time f[v] of each vertex.
2. As each vertex finishes, insert it at the **front** of a linked list.
3. Return the list (vertices in **decreasing f[v]**).
Cost: DFS O(V + E) + V insertions of O(1) = **O(V + E)**.

**Method 2: in-degree queue.** [TS p9, p16]
1. map = in-degree of each vertex; queue = all vertices with in-degree 0.
2. Repeat until the queue is empty: dequeue v; append v to the order; decrease the in-degree of each neighbor of v; enqueue any neighbor whose in-degree becomes 0.
3. If all vertices are output → success. Otherwise → the graph has a **cycle**.

**Slide trace** on the graph above: [TS p17-23]

| Step | Dequeue | In-degree map after | Queue | Order |
|---|---|---|---|---|
| start | - | A0 B0 C1 D2 E2 F2 | {B, A} | { } |
| 1 | B | C0 D1 | {A, C} | B |
| 2 | A | D0 | {C, D} | B, A |
| 3 | C | E1 F1 | {D} | B, A, C |
| 4 | D | E0 F0 | {F, E} | B, A, C, D |
| 5 | F | - | {E} | B, A, C, D, F |
| 6 | E | - | { } | **B, A, C, D, F, E** |

Runtime: building the map O(V); each vertex is dequeued once O(V); all in-degree updates O(E) → **O(V + E)**. [TS p24]

## 7. Shortest Paths

### 7.1 Definitions

Model a road map as a weighted graph: vertices = cities, edges = roads, weights = distances. [DJ p2]

```
weight of path p = <v0, v1, ..., vk>:   w(p) = Σ w(v(i-1), v(i))
δ(u, v) = min { w(p) : p is a path from u to v }   if a path exists
        = ∞                                         otherwise
```

There can be several shortest paths. [DJ p3]

**Variants:** [DJ p4-5; DAG p5-8]
- **Single-source:** from s to every vertex. (The main problem.)
- **Single-destination:** to t from every vertex. **Reverse all edges** → single-source.
- **Single-pair:** u to v. No known method beats single-source, so we solve single-source.
- **All-pairs:** every u to every v (Floyd-Warshall). [DAG p9]

**Negative weights and cycles.** [DJ p6-9]
- A **negative-weight cycle** reachable from s makes δ(s, v) = **-∞** for vertices on or after it: going round the cycle again always lowers the weight. Slide example: cycle (e, f, e) has weight 3 + (-6) = -3, so δ(s, e) = δ(s, f) = δ(s, g) = -∞.
- A positive cycle (c, d, c) with weight 6 - 3 = 3 does not matter: δ(s, c) = w(s, c) = 5.
- Unreachable vertices have δ = **∞**.
- Shortest paths contain **no cycles**: negative → undefined; positive → removing it gives a shorter path; zero → no reason to use it.

**Notation:** d[v] = current **estimate** of δ(s, v) (starts at ∞, decreases toward δ); π[v] = **predecessor** on the path; the π values form the **shortest-path tree**. [DJ p11]

**Initialization and relaxation** (used by all three algorithms): [BF p5-6]

```
INITIALIZE-SINGLE-SOURCE(V, s):
  for each v: d[v] = ∞; π[v] = NIL
  d[s] = 0

RELAX(u, v, w):
  if d[v] > d[u] + w(u, v):
     d[v] = d[u] + w(u, v); π[v] = u
```

**Relaxing** edge (u, v) tests whether going **through u** improves the best path to v. After relaxation, d[v] ≤ d[u] + w(u, v). [BF p6]

| Algorithm | Negative edges | Graph | Time |
|---|---|---|---|
| Dijkstra | **Not allowed** | Any | O(E log V) with a binary heap |
| Bellman-Ford | Allowed; **detects** negative cycles | Any | O(VE) |
| DAG shortest paths | Allowed | **DAG only** | O(V + E) |

[DJ p10; BF p23; DAG p23]

### 7.2 Dijkstra's algorithm

Dijkstra solves single-source shortest paths on **directed or undirected** graphs with **nonnegative weights**. It is **greedy**: each step takes the unvisited vertex with the **smallest distance** and fixes it. It generalizes BFS; if all weights are equal, use BFS. [DJ p14, p41]

```
DIJKSTRA(G, s):
  INITIALIZE-SINGLE-SOURCE(G, s)
  S = Ø                         (vertices with final distance)
  Q = V[G]                      (min-priority queue keyed on d[v])
  while Q ≠ Ø:
     u = EXTRACT-MIN(Q)
     S = S ∪ {u}
     for each v in Adj[u]:
        RELAX(u, v)             (may cause DECREASE-KEY)
```

[DJ p15, p42]

**Slide example 1** (source A): [DJ p16-25]

![Dijkstra example 1](img/ads_dijkstra_1.png)

Edges: A→B 10, A→C 3, B→C 1, C→B 4, B→D 2, C→D 8, C→E 2, D→E 7, E→D 9.

| Extract | d[A] | d[B] | d[C] | d[D] | d[E] |
|---|---|---|---|---|---|
| init | **0** | ∞ | ∞ | ∞ | ∞ |
| A | | 10 | **3** | ∞ | ∞ |
| C | | 7 | | 11 | **5** |
| E | | **7** | | 11 | |
| B | | | | **9** | |
| D | | | | | |

Order of S: **{A, C, E, B, D}**. Final: A 0, B 7 (A→C→B), C 3, D 9 (A→C→B→D), E 5 (A→C→E).

**Slide example 2** (CLRS graph, source s): final d: **s 0, x 5, y 7, u 8, v 9**. [DJ p43-49]

![Dijkstra example 2](img/ads_dijkstra_2.png)

**Slide example 3** (source A): edges A→B 7, A→C 12, B→C 2, B→D 9, C→E 10, E→D 4, D→F 1, E→F 5. Final: **B 7, C 9 (via B), D 16 (via B), F 17 (via D), E 19 (via C)**. Shortest-path tree: A→B, B→C, B→D, D→F, C→E. [DJ p51-53]

![Dijkstra example 3](img/ads_dijkstra_3.png)

**Why it works:** two lemmas. (1) **Triangle inequality**: δ(u, v) ≤ δ(u, x) + δ(x, v). (2) **A subpath of a shortest path is itself a shortest path.** So when a vertex enters S, its shortest path is already known. [DJ p28]

**Negative edges break Dijkstra:** a vertex is fixed early, and a later negative edge could have given a shorter path. Dijkstra works only for **nonnegative** weights. [DJ p38-40]

**Running time:** [DJ p26, p50]
- Array or linked list: **O(|V|² + |E|)**.
- Binary heap (priority queue) with adjacency list: **O((|E| + |V|) log |V|)**: V EXTRACT-MINs at O(log V) each, E DECREASE-KEYs at O(log V) each → **O(E log V)**.

Computing the shortest path to **every** vertex costs about the same as to one vertex. **Applications:** traffic information systems, maps (Google Maps), network routing, epidemiology (contact networks). [DJ p29-31]

### 7.3 Bellman-Ford algorithm

Bellman-Ford is **dynamic programming**: it first finds the best paths using **one edge**, then **two edges**, and so on (bottom-up). It allows **negative edge weights** and **detects negative-weight cycles** reachable from s. [BF p1, p7]

```
BELLMAN-FORD(V, E, w, s):
  INITIALIZE-SINGLE-SOURCE(V, s)
  for i = 1 to |V| - 1:
     for each edge (u, v) in E:
        RELAX(u, v, w)
  for each edge (u, v) in E:
     if d[v] > d[u] + w(u, v):
        return FALSE              (negative cycle)
  return TRUE
```

[BF p4]

**Idea:** a shortest path has at most |V| - 1 edges. Each pass relaxes **every edge** once, so |V| - 1 passes are enough. If after that some edge can still be relaxed, a **negative cycle** exists. [BF p19, p22]

**Running time:** init Θ(V) + (V - 1) passes x O(E) + final check O(E) = **O(VE)**. [BF p23]

**Slide example 1** (CLRS graph, source s; edge order (t,x), (t,y), (t,z), (x,t), (y,x), (y,z), (z,x), (z,s), (s,t), (s,y)): after 4 passes, **d: s 0, t 2, x 4, y 7, z -2**. [BF p20-21]

![Bellman-Ford passes](img/ads_bf_1.png)

**Slide example 2** (source S): edges S→A 10, S→G 8, G→F 1, F→A -4, F→E -1, A→E 2, E→B -2, B→A 1, B→C 1, C→D 3, D→E -1. Final after 7 iterations: **S 0, A 5, B 5, C 6, D 9, E 7, F 9, G 8**. For example: G = 8, F = 8 + 1 = 9, A = 9 - 4 = 5 (better than 10), E = 5 + 2 = 7, B = 7 - 2 = 5, C = 6, D = 9. [BF p24-31]

![Bellman-Ford example 2](img/ads_bf_2.png)

**Negative-cycle check (slide):** on the cycle (s, b), (b, c), (c, s), after the passes d[b] = -1 but d[s] + w(s, b) = -4. Since d[b] > d[s] + w(s, b), the algorithm returns **FALSE**. [BF p22]

### 7.4 Shortest paths in a DAG

A DAG has **no cycles**, so it has **no negative cycles** even with negative edges, and shortest paths are always defined. A DAG can be **topologically sorted**, so all edges point forward. If we relax vertices in that order, **one pass** is enough. [DAG p12-13]

```
DAG-SHORTEST-PATHS(G, s):
  topologically sort the vertices of G
  INITIALIZE-SINGLE-SOURCE(G, s)
  for each vertex u in topological order:
     for each v in Adj[u]:
        RELAX(u, v)
```

**Time: O(V + E)** (topological sort O(V + E), init O(V), each edge relaxed once O(E)). Bellman-Ford would take O(VE). Space O(V). [DAG p14, p23, p33-34]

**Slide example 1** (CLRS, source s; order r, s, t, u, v, w): edges r→s 5, r→t 3, s→t 2, s→u 6, t→u 7, t→v 4, t→w 2, u→v -1, u→w 1, v→w -2. Final: **r ∞, s 0, t 2, u 6, v 5, w 3**. (r comes before s, so it is unreachable.) [DAG p16-22]

![DAG shortest paths 1](img/ads_dag_1.png)

**Slide example 2** (source 0): edges 1→0 3, 1→2 2, 1→3 5, 0→2 4, 2→4 2, 2→3 -3, 4→3 2. Topological order **[1, 0, 2, 4, 3]**. [DAG p30-32]
- Start: dist = [0, ∞, ∞, ∞, ∞].
- u = 1: dist[1] = ∞, so nothing changes.
- u = 0: dist[2] = 4.
- u = 2: dist[3] = 4 - 3 = 1; dist[4] = 4 + 2 = 6.
- u = 4: dist[3] = min(1, 6 + 2) = 1.
- u = 3: no neighbors.
- **Final dist = [0, ∞, 4, 1, 6].**

![DAG shortest paths 2](img/ads_dag_2.png)

## 8. Minimum Spanning Trees

### 8.1 Definition

G = (V, E) is a **connected, undirected** graph with weight w(u, v) on each edge. We want an **acyclic** subset T ⊆ E that **connects all vertices** with **minimum total weight** W(T) = Σ w(u, v). T is a **spanning tree**; the problem is the **minimum-spanning-tree (MST)** problem. [MST p1-2; GR p16]

The MST is **not always unique**. In the slide's CLRS graph, replacing (b, c) with (a, h) gives another MST of the same weight. [MST p3]

![MST example](img/ads_mst_1.png)

**Applications:** cable TV or network layout at lowest cost, house wiring with the least cable, circuit design, communication networks, hub-and-spoke transport. [MST p4-5, p29]

**Bottleneck spanning tree:** a spanning tree whose **largest edge weight is minimum** over all spanning trees. **Every MST is also a bottleneck spanning tree.** [MST p18]

### 8.2 Generic MST: Prim and Kruskal

Both are **greedy** forms of a generic algorithm that adds a **safe edge** each step. [MST p13]
- **Kruskal:** the set A is a **forest**. The safe edge is the **least-weight edge in the graph that connects two different components**.
- **Prim:** A is a **single tree**. The safe edge is the **least-weight edge connecting the tree to a vertex not in the tree**.

### 8.3 Prim's algorithm

Discovered by Jarník (1930), rediscovered by Prim (1957). [MST p10]

```
Step 1: pick any vertex u; V' = {u}, E' = Ø
Step 2: while V' ≠ V:
          choose a least-cost edge e = (x, y) with x ∈ V', y ∈ V - V'
          V' = V' ∪ {y};  E' = E' ∪ {e}
```

[MST p12] Heap version: key[v] = ∞ for all except the root (key 0). Repeat: u = EXTRACT-MIN; mark u visited; for each edge (u, v) with v unvisited and w(u, v) < key[v]: DECREASE-KEY(v, w(u, v)); prev[v] = u. [MST p32, p62]

**Slide example** (graph G, root F): [MST p50-62]

![Prim on G](img/ads_prim.png)

Edges of G: A-C 1, A-B 4, A-D 3, B-C 4, B-D 4, C-D 2, C-F 4, D-F 6, E-F 5.
- Extract F (key 0): keys C 4, D 6, E 5.
- Extract **C** (4): A 1, B 4, D 2.
- Extract **A** (1): no improvement (A-B 4, A-D 3 > D's key 2).
- Extract **D** (2): B-D 4 does not improve B.
- Extract **B** (4, via C).
- Extract **E** (5, via F).
- MST edges: F-C 4, C-A 1, C-D 2, C-B 4, F-E 5. **Total = 16.**

**Running time** (same as Dijkstra): [MST p63-67]

| | MakeHeap | V x ExtractMin | E x DecreaseKey | Total |
|---|---|---|---|---|
| Array | O(V) | O(V²) | O(E) | **O(V²)** |
| Binary heap | O(V) | O(V log V) | O(E log V) | **O(E log V)** |
| Fibonacci heap | O(V) | O(V log V) | O(E) | **O(V log V + E)** |

### 8.4 Kruskal's algorithm

Joseph Kruskal, 1956. **Add the smallest edge that connects two sets not already connected.** [MST p19, p36]

```
Step 1: sort the edges in non-decreasing order of cost: e1, e2, ..., em
Step 2: E' = Ø; i = 1; count = 0
        while count < n - 1 and i ≤ m:
           if (V, E' ∪ {ei}) is acyclic:
              E' = E' ∪ {ei}; count = count + 1
           i = i + 1
```

[MST p19] The acyclic test uses **disjoint sets**: add (u, v) only if Find-Set(u) ≠ Find-Set(v), then Union(u, v). [ADT p97-98]

**Slide example** (same graph G): [MST p36-41]

![Kruskal on G](img/ads_kruskal.png)

Sorted edges: A-C 1, C-D 2, A-D 3, A-B 4, B-C 4, B-D 4, C-F 4, E-F 5, D-F 6.
- A-C 1 ✓; C-D 2 ✓; A-D 3 ✗ (cycle A-C-D); A-B 4 ✓; B-C 4 ✗; B-D 4 ✗; C-F 4 ✓; E-F 5 ✓ (now 5 edges = V - 1, stop).
- MST: A-C 1, C-D 2, A-B 4, C-F 4, E-F 5. **Total = 16** (same weight as Prim; the tree differs because of equal weights).

**Running time:** [MST p42-46]
- Sorting: **O(E log E)**. V Make-Set, 2E Find-Set, V - 1 Union.
- Disjoint sets as plain linked lists: O(VE + E log E).
- Linked lists **with heuristics**: Find-Set costs O(E log V) in total, so Kruskal is **O(E log E)** overall.

| | Prim | Kruskal |
|---|---|---|
| Grows | One tree from a root | A forest that merges |
| Picks | Cheapest edge leaving the tree | Cheapest edge overall that joins two components |
| Structure | Priority queue | Sorting + disjoint sets |
| Time | O(E log V) (binary heap) | O(E log E) |

## 9. Strongly Connected Components

### 9.1 Definitions

- **Connected (undirected) graph:** every vertex can reach every other by some path. A **connected component** is a maximal subgraph with this property; a vertex with no edges is a component by itself. [SCC p2]
- **Strongly connected (directed) graph:** a path exists between **all pairs in both directions**. [SCC p6]
- **Strongly connected component (SCC):** a **maximal** subgraph C where every pair of vertices is connected **in both directions**, and no other vertex is connected to all of C in both directions. Direction matters. [SCC p4]
- **Weakly connected:** replacing all directed edges with undirected ones gives a connected graph. [SCC p7]
- **Component graph G^SCC:** one vertex per SCC; an edge where an edge joins the two SCCs in G. It summarizes the **reachability** of the original graph. [SCC p8, p17]

**Slide example:** SCCs {A}, {B}, {C, D, E, F}, {J, K}. [SCC p5]

![SCC problem](img/ads_scc_1.png)

### 9.2 Transpose

The **transpose** G^T has **every edge reversed**; in the adjacency matrix, rows become columns (M^T). [SCC p9-10]

### 9.3 Algorithm (Kosaraju-Sharir)

[SCC p12, p49]
1. Call **DFS(G)** to compute the **finishing time f[u]** of each vertex.
2. Compute **G^T**.
3. Call **DFS(G^T)**, but in the main loop take vertices in **decreasing f[u]** (from step 1).
4. Output the vertices of **each tree** of the step-3 DFS forest as one SCC.

Running time: **O(E + V)**. [SCC p50]

**Slide example:** [SCC p14-17]

![SCC step 1: DFS with times](img/ads_scc_2.png)

Step 1 times (discovery/finish): A 1/16, C 2/9, D 3/8, F 4/7, J 5/6, H 10/15, G 11/14, I 12/13, B 17/18, E 19/20.

![SCC step 2: transpose](img/ads_scc_3.png)

Step 3, decreasing finish order: **E, B, A, H, G, I, C, D, F, J**.
- DFS(E): {E}
- DFS(B): {B}
- DFS(A): {A}
- DFS(H): {H, I, G}
- G, I already visited → skip
- DFS(C): {C, J, F, D}
- J, F, D already visited → skip

Result: **five SCCs: {E}, {B}, {A}, {H, I, G}, {C, J, F, D}**.

### Exam practice - Unit II

1. Compare adjacency matrix and adjacency list by space and edge-test time. Why is Σ deg(v) = 2m? (5)
2. Write BFS. Trace it from vertex 2 on the slide graph, showing the queue. Derive its complexity for both representations. (10)
3. Write DFS. Trace the directed example from A and list the reachable vertices. (6)
4. Define topological sort. Give both algorithms and trace the in-degree method. (10)
5. Why do negative cycles make shortest paths undefined? Why do shortest paths contain no cycles? (5)
6. Write Dijkstra's algorithm. Trace it on the A-E example. Why does it fail with negative edges? Give its running time. (10)
7. Write Bellman-Ford. How does it detect a negative cycle? What is its running time? (8)
8. Write the DAG shortest-path algorithm and trace it on the 5-vertex example from vertex 0. (8)
9. Define MST. Compare Prim and Kruskal. Trace both on graph G. (10)
10. Define SCC. Give the Kosaraju algorithm and apply it to the slide example. (10)

---

# Appendix: Revision Notes

**Asymptotics:** O ≤, Ω ≥, Θ = (find c, n0). Θ iff O and Ω. Cases (worst/best/average) ≠ bounds. Exponential > polynomial > log. Master: a vs b^d → Θ(n^d), Θ(n^d log n), Θ(n^log_b a).

**ADTs:** stack LIFO (push/pop/top; Pop(Push(S,v)) = S). Queue FIFO (front/rear; circular array). Deque both ends. List: insert/delete by pointer change; singly, circular, doubly. Disjoint sets: Make-Set, Union, Find-Set; cycle test, Kruskal. Dictionary: unique keys; hash table O(1); sorted array find O(log n).

**Cache:** hierarchy registers → L1 → L2 → L3 → DRAM → disk. Temporal and spatial locality. Misses: compulsory, capacity, conflict. Row-major N²/8 vs column N² misses. Tiling 3B²·size ≤ M → B = 32 for 32 KB. Cache-oblivious = recursive, parameter-free.

**Graphs:** matrix Θ(n²), O(1) edge test; list Θ(n + m). BFS queue, O(n + m), shortest hop paths. DFS stack/recursion, discovery/finish times, O(V + E).

**Topo sort:** DAG only; DFS decreasing finish time, or in-degree queue; O(V + E); leftover vertices = cycle.

**Shortest paths:** INIT, RELAX. Dijkstra: greedy, nonnegative, O(E log V). Bellman-Ford: V - 1 passes, negative edges, detects negative cycles, O(VE). DAG: topo order, one pass, O(V + E).

**MST:** Prim = one tree, cheapest edge out, heap, O(E log V). Kruskal = sorted edges + disjoint sets, O(E log E). Graph G MST weight = 16. MST is a bottleneck spanning tree.

**SCC:** DFS(G) finish times → G^T → DFS in decreasing finish → each tree = SCC. O(V + E).
