# 🧠 DSA ULTRA-HIGH-YIELD EXAM CHEAT SHEET
**Course:** CS F211 — Data Structures and Algorithms (BITS Pilani)
**Target:** Mid-Sem / Comprehensive / Interview Revision (15–20 min readthrough)

---

# 📑 MASTER INDEX
1. Algorithm Analysis & Asymptotic Notation
2. Recurrence Relations & Master Theorem
3. Comparison Sorts (Insertion / Bubble / Selection / Merge / Quick / Heap)
4. Linear-Time Sorts (Counting / Radix / Bucket)
5. Stacks, Queues, Linked Lists
6. Heaps & Priority Queues
7. Hash Tables (Chaining, Open Addressing, Universal Hashing)
8. Bloom Filters
9. Binary Trees & Traversals
10. Binary Search Trees (BST)
11. AVL Trees
12. Red-Black Trees
13. Graphs — Representation & Properties
14. Graph Traversal (DFS, BFS)
15. Transitive Closure (Floyd–Warshall)
16. Shortest Paths (Dijkstra)
17. Minimum Spanning Trees (Kruskal, Prim, Borůvka)

---

# 1. Algorithm Analysis & Asymptotic Notation

## Core Idea
Measure how running time/space grows as input size n → ∞. Ignore constants and lower-order terms.

## Important Definitions
- **Algorithm:** Well-defined computational procedure transforming inputs → outputs.
- **Problem instance:** Specific input.
- **Correctness:** Halts with correct output on every valid input.
- **Data Structure:** Way to store/organize data to facilitate access & modification.
- **ADT:** Specification of values + operations, independent of implementation.

## Asymptotic Notations
| Notation | Meaning | Bound | Definition |
|---|---|---|---|
| **O(g)** | Upper bound | ≤ | ∃ c, n₀: 0 ≤ f(n) ≤ c·g(n) ∀ n ≥ n₀ |
| **Ω(g)** | Lower bound | ≥ | ∃ c, n₀: 0 ≤ c·g(n) ≤ f(n) ∀ n ≥ n₀ |
| **Θ(g)** | Tight bound | = | ∃ c₁,c₂,n₀: c₁g(n) ≤ f(n) ≤ c₂g(n) |
| **o(g)** | Strict upper | < | f grows strictly slower than g |
| **ω(g)** | Strict lower | > | f grows strictly faster than g |

## Properties
- **Transitivity:** f=O(g) & g=O(h) ⇒ f=O(h)
- **Reflexivity:** f=O(f), f=Θ(f)
- **Symmetry:** f=Θ(g) ⇔ g=Θ(f)
- **Polynomial Theorem:** f(n)=aₘnᵐ+…+a₀ ⇒ f(n)=Θ(nᵐ)

## Growth Rate Hierarchy (Memorize!)
**O(1) < O(log log n) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!) < O(nⁿ)**

## Memory Tricks
- **O = "Oh no, at most"** (upper)
- **Ω = "Omega, at least"** (lower)
- **Θ = "Theta, tightly"** (sandwich)
- Quick test: `lim f(n)/g(n) = 0` → o, `=∞` → ω, `=c` → Θ

## Common Pitfalls
- Saying "f(n) = O(n)" when really f = Θ(n) — O is a *bound*, not equality.
- Forgetting constants matter for small n; asymptotic is only for large n.
- Confusing best-case vs average-case vs worst-case.

---

# 2. Recurrence Relations & Master Theorem

## Standard Recurrences (MUST MEMORIZE)
| Recurrence | Solution | Example |
|---|---|---|
| T(n) = T(n−1) + O(1) | **O(n)** | Factorial, sum of N |
| T(n) = T(n−1) + O(n) | **O(n²)** | Insertion sort worst, QuickSort worst |
| T(n) = 2T(n−1) + O(1) | **O(2ⁿ)** | Tower of Hanoi |
| T(n) = T(n−1) + T(n−2) + O(1) | **O(φⁿ) ≈ O(1.618ⁿ)** | Naive Fibonacci |
| T(n) = T(n/2) + O(1) | **O(log n)** | Binary Search |
| T(n) = T(n/2) + O(n) | **O(n)** | QuickSelect (avg) |
| T(n) = 2T(n/2) + O(1) | **O(n)** | Tree traversal |
| T(n) = 2T(n/2) + O(n) | **O(n log n)** | Merge Sort, QuickSort best |
| T(n) = 2T(n/2) + O(n log n) | **O(n log² n)** | — |
| T(n) = 9T(n/3) + O(n) | **O(n²)** | Master Th. Case 1 |
| T(n) = T(2n/3) + O(1) | **O(log n)** | — |
| T(n) = √n · T(√n) + O(n) | **O(n log log n)** | — |

## Master Theorem
For **T(n) = aT(n/b) + f(n)** where a ≥ 1, b > 1:
Compare f(n) with **n^(log_b a)**:

| Case | Condition | T(n) |
|---|---|---|
| **1** | f(n) = O(n^(log_b a − ε)) | **Θ(n^(log_b a))** |
| **2** | f(n) = Θ(n^(log_b a)) | **Θ(n^(log_b a) · log n)** |
| **3** | f(n) = Ω(n^(log_b a + ε)) AND regularity (a·f(n/b) ≤ c·f(n)) | **Θ(f(n))** |

## ⚠ When Master Theorem FAILS
- f(n) lies between cases (e.g., **T(n)=2T(n/2)+n log n** — asymptotically larger than n, but not *polynomially* larger).
- Solve via **recursion tree** or **Akra–Bazzi**.

## Memory Trick
Think "**a leaves at depth log_b n**, each of size 1 ⇒ n^(log_b a) leaves" — compare leaf cost vs root cost f(n).

## Common Pitfalls
- Forgetting the **regularity condition** in Case 3.
- Applying it when f(n) is *not* polynomial in nature.
- Confusing log_b a calculation.

---

# 3. Comparison Sorting Algorithms

## Lower Bound Theorem
Any comparison-based sort needs **Ω(n log n)** comparisons in the worst case.
**Proof:** Decision tree of height h has ≤ 2ʰ leaves; need ≥ n! leaves ⇒ h ≥ log(n!) = Ω(n log n).

## Master Comparison Table
| Algorithm | Best | Average | Worst | Space | Stable | In-place | Use Case |
|---|---|---|---|---|---|---|---|
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ | Small/nearly-sorted arrays |
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ | Teaching only |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | ❌ | ✅ | Minimize swaps |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | ❌ | Stable, predictable, linked lists |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) avg | ❌ | ✅ | General-purpose, in-memory |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | ✅ | Worst-case guarantee, in-place |

## 3.1 Insertion Sort
- **Idea:** Build sorted prefix; insert each new element into correct position by shifting.
- **Pseudocode logic:**
  ```
  for j = 2 to n:
      key = A[j]; i = j-1
      while i > 0 and A[i] > key:
          A[i+1] = A[i]; i--
      A[i+1] = key
  ```
- **Best (already sorted):** O(n) — only n−1 comparisons.
- **Worst (reverse sorted):** O(n²) — n(n−1)/2 comparisons.
- **Disadvantage:** Quadratic on random arrays.
- **Memory trick:** Like sorting playing cards in hand.

## 3.2 Bubble Sort
- **Idea:** Repeatedly swap adjacent out-of-order pairs.
- **Optimization:** Stop early if no swaps in a pass → O(n) best.
- **Disadvantage:** Many swaps → slow in practice.

## 3.3 Selection Sort
- **Idea:** Find min of unsorted part, swap to front.
- Always O(n²) — does **n** comparisons regardless of input.
- **Not stable** (long-distance swap breaks order).
- **Advantage:** Minimum number of swaps (O(n)) — useful when writes are expensive.

## 3.4 Merge Sort
- **Idea:** Divide & Conquer — split in half, sort recursively, merge.
- **Recurrence:** T(n) = 2T(n/2) + Θ(n) ⇒ **O(n log n)**.
- **Merge step:** Compare heads of two sorted halves; copy smaller. O(n) time, O(n) extra space.
- **Stable, NOT in-place.**
- **When to use:** Linked lists (O(1) extra), external sorting, when stability needed.
- **Disadvantage:** O(n) auxiliary space.

## 3.5 Quick Sort
- **Idea:** Pick pivot, partition (≤ pivot | > pivot), recurse.
- **Hoare Partition pseudocode:**
  ```
  x = A[p]; i = p-1; j = r+1
  while TRUE:
      repeat j-- until A[j] ≤ x
      repeat i++ until A[i] ≥ x
      if i < j: swap A[i], A[j]
      else: return j
  ```
- **Best case (balanced):** T(n)=2T(n/2)+Θ(n) ⇒ **O(n log n)**.
- **Worst case (sorted input + first/last pivot):** T(n)=T(n-1)+Θ(n) ⇒ **O(n²)**.
- **Pivot strategies:** Random, median-of-three (first/middle/last).
- **Optimizations:** Switch to insertion sort for N ≤ 10 (saves ~15% time).
- **When to use:** General-purpose; cache-friendly; usually fastest in practice.

## 3.6 Heap Sort
- **Idea:** Build max-heap → repeatedly extract max to end → heapify shrinking heap.
- **Algorithm:**
  ```
  HEAPSORT(A):
      BUILD-MAX-HEAP(A)         // O(n)
      for i = n downto 2:
          swap A[1] ↔ A[i]      // place max
          MAX-HEAPIFY(A, 1, i-1) // O(log n)
  ```
- **All cases:** O(n log n) — guaranteed.
- **In-place but NOT stable.**
- **Disadvantage:** Poor cache locality (large heap jumps).

## 🔥 Quick vs Merge (exam favorite)
| Factor | Quick Sort | Merge Sort |
|---|---|---|
| Worst case | O(n²) | O(n log n) |
| Stable | ❌ | ✅ |
| In-place | ✅ | ❌ |
| Comparisons | More | Fewer |
| Moves | Fewer | More |
| Cache | Excellent | OK |
| Used in | C++ STL | Java sort, linked lists |

## Common Pitfalls
- Saying QuickSort is O(n log n) always — it's only **average**.
- Forgetting Merge Sort needs O(n) extra space.
- Insertion sort is best for **small or nearly sorted** — not always slow.
- Heap Sort is in-place but **not stable**.

---

# 4. Linear-Time (Non-Comparison) Sorts

| Algorithm | Time | Space | Stable | Assumption |
|---|---|---|---|---|
| **Counting Sort** | O(n+k) | O(n+k) | ✅ | Integers in [0..k] |
| **Radix Sort** | O(d(n+k')) | O(n+k') | ✅ | d-digit numbers, base k' |
| **Bucket Sort** | O(n) expected | O(n) | ✅ | Uniform distribution |

## 4.1 Counting Sort
- **Idea:** Count occurrences of each key, then compute cumulative counts → place elements in output.
- **Pseudocode:**
  ```
  for i=1..k:  C[i] = 0
  for j=1..n:  C[A[j]]++
  for i=2..k:  C[i] += C[i-1]    // cumulative
  for j=n downto 1:
      B[C[A[j]]] = A[j]
      C[A[j]]--
  ```
- **Stable** because we traverse in reverse.
- **Pros:** Linear time when k = O(n).
- **Cons:** Only integers, not in-place, O(n+k) space.

## 4.2 Radix Sort
- **Idea:** Sort by least significant digit (LSD) first using a **stable sort** (typically counting sort).
- **Total time:** O(d·(n+k)) — linear when d const & k=O(n).
- **Cons:** Doesn't sort in place; bad for floats/strings of varying length.
- **Example:** Sort 1M 64-bit ints as 4 digits in base 2¹⁶ → 4 passes.

## 4.3 Bucket Sort
- **Idea:** Distribute into n buckets by `⌊n·A[i]⌋`, sort each with insertion sort, concatenate.
- **Expected O(n)** only under uniform distribution (else degrades).
- **Cons:** Bad if distribution unknown/skewed.

## Memory Trick
- **C**ounting → **C**ount and place
- **R**adix → **R**ight to left, digit by digit
- **B**ucket → **B**in by range

## Common Pitfalls
- Counting sort needs **stable order preservation** when working as a subroutine in radix.
- Radix can fail/become slow if d is large (e.g., very long strings).
- Bucket sort is NOT worst-case O(n) — worst case is O(n²) if all fall in one bucket.

---

# 5. Stacks, Queues, Linked Lists

## 5.1 Stack (LIFO)
| Operation | Time |
|---|---|
| push, pop, top, isEmpty, size | O(1) |

- **Implementations:** Array (fixed/growable), Singly Linked List (top at head).
- **Applications:** Browser history, undo, function call stack, expression evaluation, DFS.
- **Growable stack:**
  - Incremental (add c each time): n pushes → **O(n²)** total.
  - **Doubling** (size ×2 each time): n pushes → **O(n)** total (amortized O(1)).

## 5.2 Queue (FIFO)
| Operation | Time |
|---|---|
| enqueue, dequeue, front, isEmpty | O(1) |

- **Circular array implementation:** Use `head`, `tail` mod array size.
- **Applications:** BFS, scheduling, buffers, print queues.

## 5.3 Linked Lists
| List Type | Insert head | Insert tail | Delete head | Delete tail | Search |
|---|---|---|---|---|---|
| Singly | O(1) | O(1)* | O(1) | **O(n)** | O(n) |
| Doubly | O(1) | O(1)* | O(1) | O(1) | O(n) |
| Circular Doubly | O(1) | O(1) | O(1) | O(1) | O(n) |

(*) With tail pointer.

- **Why singly can't remove tail in O(1)?** No back-pointer; must traverse from head.
- **Doubly LL:** Each node stores `prev, data, next` — uses more memory but supports O(1) tail removal.

## Common Interview Questions
- **Implement queue using 2 stacks** — push to S1, pop from S2 (transfer when empty); amortized O(1).
- **Implement stack using 2 queues** — push O(1), pop O(n) (or vice versa).
- **Detect cycle in LL** — Floyd's Tortoise & Hare (slow + fast pointers).
- **Reverse LL** — iterative 3-pointer or recursive.

## Common Pitfalls
- Forgetting to update `tail` pointer when inserting/deleting.
- Off-by-one in circular queue: distinguish "full" vs "empty" using a count or "one slot wasted" convention.

---

# 6. Heaps & Priority Queues

## Core Idea
**Nearly-complete binary tree** stored as array, where parent ≥ children (max-heap) or parent ≤ children (min-heap).

## Array Indexing (1-indexed)
- **PARENT(i) = i/2**
- **LEFT(i) = 2i**
- **RIGHT(i) = 2i+1**

## Key Properties
- Height of n-element heap: **⌊log n⌋**.
- Leaves are at indices **⌊n/2⌋+1 … n** (so n/2 internal nodes).
- Max number of nodes at height h: **⌈n/2^(h+1)⌉**.

## Operations (Max-Heap)
| Operation | Time |
|---|---|
| HEAP-MAXIMUM | **O(1)** |
| MAX-HEAPIFY | **O(log n)** |
| BUILD-MAX-HEAP | **O(n)** *(tight bound, not n log n!)* |
| HEAP-EXTRACT-MAX | **O(log n)** |
| MAX-HEAP-INSERT | **O(log n)** |
| HEAP-INCREASE-KEY | **O(log n)** |
| HEAPSORT | **O(n log n)** |

## MAX-HEAPIFY (sift-down)
```
MAX-HEAPIFY(A, i, n):
    l = 2i; r = 2i+1; largest = i
    if l ≤ n and A[l] > A[largest]: largest = l
    if r ≤ n and A[r] > A[largest]: largest = r
    if largest ≠ i:
        swap A[i] ↔ A[largest]
        MAX-HEAPIFY(A, largest, n)
```

## BUILD-MAX-HEAP
```
for i = n/2 downto 1:
    MAX-HEAPIFY(A, i, n)
```
**Why O(n) not O(n log n)?** Most nodes are near leaves (height 0); sum Σ ⌈n/2^(h+1)⌉ · h = O(n).

## HEAP-EXTRACT-MAX
```
max = A[1]
A[1] = A[n]; n--
MAX-HEAPIFY(A, 1, n)
return max
```

## MAX-HEAP-INSERT (sift-up)
```
A[n+1] = -∞; n++
HEAP-INCREASE-KEY(A, n, key)

HEAP-INCREASE-KEY(A, i, key):
    A[i] = key
    while i > 1 and A[parent(i)] < A[i]:
        swap A[i] ↔ A[parent(i)]
        i = parent(i)
```

## Classic Problems (Exam Favorites)
1. **k-th largest in stream:** Maintain min-heap of size k.
2. **Median of stream:** Two heaps — max-heap (lower half) + min-heap (upper half), balance sizes.
3. **Merge k sorted arrays:** Min-heap of (value, array_idx, elem_idx). **Time:** O(N log k), Space: O(k).
4. **Top k frequent elements:** Hash count + min-heap of size k.
5. **2nd largest in max-heap:** Must be a **child of root** — O(1) lookup of 2 candidates.

## Memory Tricks
- "Heap = **H**ierarchical **E**fficient **A**rray-based **P**riority"
- BUILD-HEAP is O(n) — count the work by **levels**, not nodes.
- Use **min-heap** for "largest k" (so smallest can be popped); **max-heap** for "smallest k".

## Common Pitfalls
- Saying BUILD-HEAP is O(n log n) — it's O(n).
- Forgetting 1-indexed formulas (in 0-indexed: parent=(i-1)/2, left=2i+1, right=2i+2).
- Heapsort is **not stable**.

---

# 7. Hash Tables

## Core Idea
Map keys to slots using hash function h: U → {0…m−1}. Allow O(1) expected operations.

## Direct Addressing
- Array T[0..|U|−1]; T[k] = x.
- O(1) but wastes space when |U| huge & few keys.

## Load Factor
**α = n/m** (n = keys stored, m = table size).

## 7.1 Hash Functions
| Method | Formula | Notes |
|---|---|---|
| **Division** | h(k) = k mod m | Fast; choose m = prime, not near 2^p |
| **Multiplication** | h(k) = ⌊m·(kA mod 1)⌋ | A ≈ (√5−1)/2 (Knuth); m = 2^p OK |
| **Universal** | h_{a,b}(k) = ((ak+b) mod p) mod m | p > all keys, a∈[1,p−1], b∈[0,p−1] |

**Simple uniform hashing assumption:** Each key equally likely to hash to any slot.

## 7.2 Collision Resolution — Chaining
- Each slot stores a **linked list** of colliding keys.
- **Operations:**
  - Insert: O(1) (head of list).
  - Search/Delete: **O(1+α)** average, **O(n)** worst.
- **Doubly-linked list:** O(1) delete given pointer.

## 7.3 Open Addressing
All keys stored in the table itself. Probe sequence ⟨h(k,0), h(k,1), …, h(k,m−1)⟩ must be a permutation of slots.

| Probing | h(k, i) | Clustering | Load Factor |
|---|---|---|---|
| **Linear** | (h'(k) + i) mod m | Primary clustering | Works well α < 0.7 |
| **Quadratic** | (h'(k) + c₁i + c₂i²) mod m | Secondary clustering | Works well α < 0.5 |
| **Double Hashing** | (h₁(k) + i·h₂(k)) mod m | Minimal | Best; needs gcd(h₂(k), m)=1 |

- **Primary clustering** (linear): consecutive filled slots build up → cluster grows in proportion to its size.
- **Secondary clustering** (quadratic): same initial probe → same sequence.
- **Double hashing requirement:** h₂(k) relatively prime to m (use m prime, or m=2^p with h₂ always odd).

## 7.4 Deletion in Open Addressing
- **Cannot** simply set slot to NIL (breaks probe sequences for other keys).
- Use sentinel **"DELETED"**: insert treats it as empty; search treats it as occupied.
- Issue: Search time no longer depends only on α → **chaining is preferred when deletes are common**.

## Universal Hashing
A family H is universal if for any k≠ℓ: **Pr[h(k)=h(ℓ)] ≤ 1/m**.
- Random selection from H defeats adversarial inputs.
- Expected chain length: O(1 + α).

## Hash Table vs Balanced BST (must-know)
| Property | Hash Table | Balanced BST |
|---|---|---|
| Search | O(1) avg, O(n) worst | O(log n) always |
| Insert/Delete | O(1) avg | O(log n) |
| Ordered ops | ❌ | ✅ |
| Range queries | ❌ | ✅ |
| Space | O(n) | O(n) |
| Cache behavior | Better | Worse |

## Common Pitfalls
- Using m = power of 2 with division → only lower bits matter.
- Linear probing degrades rapidly above α = 0.7.
- Setting deleted slot to NIL breaks open-addressing searches.

---

# 8. Bloom Filters

## Core Idea
**Space-efficient probabilistic** set: tells "**definitely not in set**" or "**possibly in set**" (false positives allowed, **never false negatives**).

## Structure
- Bit array B of size **m** (all 0s).
- **k** independent hash functions h₁…h_k.

## Operations
- **Insert(x):** For i=1..k, set B[h_i(x)] = 1.
- **Query(x):** If ALL B[h_i(x)] = 1 → "maybe present"; else "definitely absent".

## False Positive Probability
**P ≈ (1 − e^(−kn/m))^k**

Where: m = bits, n = inserted elements, k = hash functions.

## Optimal k
**k_opt = (m/n) · ln 2 ≈ 0.693 · (m/n)**

## Pros vs Cons
| ✅ Pros | ❌ Cons |
|---|---|
| Very memory-efficient | False positives |
| O(k) lookup | No deletion (standard version) |
| No false negatives | Can't list elements |

## Applications
- Web caches (summary cache) — check before fetching.
- Spam filtering, distributed databases (LevelDB, Cassandra).
- Network packet routing.

## Memory Tricks
- **"Bloom = Maybe-in / Definitely-out"**.
- Larger m ↓ FP; larger n ↑ FP; tune k to balance.

## Common Pitfalls
- Confusing FP and FN: Bloom NEVER has false negatives.
- Cannot delete (use Counting Bloom Filter for that).
- Choosing k too large = wasted ops, too small = high collisions.

---

# 9. Binary Trees & Traversals

## Definitions
- **Binary tree:** Each node ≤ 2 children.
- **Full / Proper:** Every node has 0 or 2 children.
- **Complete:** All levels full except last; last filled left-to-right.
- **Perfect:** All internal nodes have 2 children, all leaves at same depth.

## Key Formulas (Perfect Binary Tree)
- Nodes at level i: **2ⁱ**.
- Total nodes (height h): **2^(h+1) − 1**.
- Leaves: **2^h = (n+1)/2**.
- Height: **h = log₂(n+1) − 1**.

## Heights & Bounds
- Min height for n nodes: **⌈log₂(n+1) − 1⌉**.
- Max height (general): **n − 1** (degenerate, like linked list).
- Max height (proper): **(n−1)/2**.

## Tree Traversals
| Traversal | Order | Use case |
|---|---|---|
| **Preorder** | Root → Left → Right | Copy tree, prefix expression |
| **Inorder** | Left → Root → Right | BST gives sorted order |
| **Postorder** | Left → Right → Root | Delete tree, postfix eval, `du` command |
| **Level-order (BFS)** | Level by level | Tree printing, shortest path in unweighted |

All traversals are **O(n)** time, **O(h)** space (recursion stack).

## 🔥 Tree Reconstruction
| Given | Unique? |
|---|---|
| Inorder + Preorder | ✅ Yes |
| Inorder + Postorder | ✅ Yes |
| Preorder + Postorder | ❌ No (unless full binary tree) |

## Memory Tricks
- **In**order → left-root-right → "**in**fix"
- **Pre**order → root-left-right → "**pre**fix"
- **Post**order → left-right-root → "**post**fix"

---

# 10. Binary Search Trees (BST)

## Core Property
For every node x: **all keys in left subtree ≤ x.key < all keys in right subtree**.

## Operations (h = height)
| Operation | Average | Worst |
|---|---|---|
| Search, Insert, Delete | O(log n) | O(h) = O(n) |
| Min, Max, Successor, Predecessor | O(h) | O(n) |

⚠ **Worst case O(n)** when keys inserted in sorted order → degenerate to LL.

## Search (Iterative)
```
x = root
while x ≠ NIL and k ≠ x.key:
    if k < x.key: x = x.left
    else: x = x.right
return x
```

## Tree Minimum
```
while d.left ≠ NIL: d = d.left
return d
```

## Successor (key insight!)
- **Case 1:** Right subtree non-empty → `TreeMinimum(x.right)`.
- **Case 2:** Right subtree empty → walk up until reaching a node that is the **left child** of its parent; return that parent.

## Insertion
- Search for position; insert as new leaf. **O(h)**.

## Deletion (3 cases) — CRITICAL FOR EXAMS
1. **z is a leaf** → simply delete.
2. **z has 1 child** → replace z with its child.
3. **z has 2 children** → find **in-order successor** `y` (= TreeMinimum(z.right)); replace z's key with y's key; delete y (which has ≤ 1 child).

## Inorder Traversal of BST → Sorted Output!
This is the defining property — common exam trick.

## Common Pitfalls
- Forgetting that inorder of BST is sorted.
- Using wrong successor for deletion (must be in-order successor).
- Worst-case O(n) — always mention this when comparing with balanced trees.

---

# 11. AVL Trees

## Core Idea
**Self-balancing BST**: for every node, |height(left) − height(right)| ≤ 1.

## Height Bound
**h = O(log n)** — proved via Fibonacci-like recurrence n(h) ≥ n(h−1) + n(h−2) + 1, giving n(h) = Ω((φ)^h).

## Operations (all O(log n))
| Operation | Time |
|---|---|
| Search, Insert, Delete | O(log n) |
| Rotation | O(1) |

## Rotations (Imbalance Cases)
After insertion, identify **z** = lowest unbalanced ancestor, **y** = z's taller child, **x** = y's taller child.

| Case | Imbalance | Rotation |
|---|---|---|
| **LL** (x left of y, y left of z) | Left-Left | Single Right rotation at z |
| **RR** | Right-Right | Single Left rotation at z |
| **LR** (x right of y, y left of z) | Left-Right | Left at y, then Right at z (double) |
| **RL** | Right-Left | Right at y, then Left at z (double) |

## Generic Rotation (rotate X, Y, Z)
- Let a, b, c = left-to-right ordering of {X,Y,Z}.
- Let T₀, T₁, T₂, T₃ = left-to-right ordering of other subtrees.
- After: **b** becomes new root; **a** becomes left child of b with subtrees T₀, T₁; **c** becomes right child with T₂, T₃.

## Deletion
- Delete as BST.
- Walk up; rebalance via rotation; **may need multiple rotations** (up to O(log n)) — unlike insertion which needs at most one.

## AVL vs Hash Table
| Factor | AVL | Hash Table |
|---|---|---|
| Worst-case | O(log n) | O(n) |
| Average | O(log n) | O(1) |
| Ordered ops | ✅ (min, range queries) | ❌ |
| Implementation | Complex (rotations) | Simpler |
| Cache locality | Poor (pointer chasing) | Better |

**When to use AVL:** Strict O(log n) bound required; ordered ops (find min, in-order, range).

## Common Pitfalls
- Forgetting that **deletion may cascade** rotations up to root.
- Confusing single vs double rotation cases (b==Y → single; b==X → double).
- Updating height on the way back up.

---

# 12. Red-Black Trees

## Core Idea
Self-balancing BST using **node colors** (red/black) with weaker but easier-to-maintain balance.

## 5 Properties
1. Every node is **red or black**.
2. **Root is black**.
3. Every **external (NIL) node is black**.
4. If a node is red, **both children are black** (no two reds in a row).
5. For each node, all paths from it to descendant NIL contain the **same number of black nodes** (black-height bh(x)).

## Key Theorems
- **Theorem 1:** Subtree at x has ≥ **2^bh(x) − 1** internal nodes.
- **Theorem 2:** At least **half** the nodes on any root-to-NIL path are black ⇒ bh(root) ≥ h/2.
- **Theorem 3:** No path is more than **twice** as long as another.
- **Theorem 4:** **h ≤ 2 log(n+1)** ⇒ all ops O(log n).

## Operations
| Operation | Time |
|---|---|
| Search, Min, Max, Successor, Predecessor | **O(log n)** |
| Insert, Delete | **O(log n)** (with rotations + recoloring) |

## Insertion Algorithm (Sketch)
1. Insert like BST, color new node **red**.
2. If parent is black → done.
3. If parent is red (double-red violation) → fix based on uncle's color:
   - **Uncle red** → recolor (parent + uncle black, grandparent red); recurse up.
   - **Uncle black** → restructure (rotate) + recolor.

## Deletion Algorithm (Sketch — Double Black)
1. Delete like BST. If deleted node was red, done.
2. If deleted node was black, replacement gets "double-black" mark.
3. Resolve via cases (sibling color, sibling's children's colors): restructure or recolor.

## RB-Tree vs (2,4)-Tree
- Every RB tree is equivalent to a (2,4)-tree (B-tree-like).
- 3 red children + black parent = 4-node, etc.

## RB-Tree vs AVL
| Factor | RB Tree | AVL |
|---|---|---|
| Balance | Loose (h ≤ 2 log n) | Strict (h ≤ 1.44 log n) |
| Search | Slower (taller) | Faster |
| Insert/Delete | Fewer rotations | More rotations |
| Used in | C++ map, Java TreeMap, Linux kernel | DBs needing tight read latency |

## Common Pitfalls
- Forgetting the **root is always black** (after any fixup, recolor root black).
- Double-red is during *insertion*; double-black is during *deletion*.
- NIL nodes count as black for black-height calculations.

---

# 13. Graphs — Representation

## Definitions
- **G = (V, E)** where V = vertices, E = edges.
- **|V| = n**, **|E| = m**.
- **Directed (digraph):** edges have orientation.
- **Undirected:** edges symmetric.
- **Weighted:** edges have weights w(u,v).
- **Simple:** no self-loops, no parallel edges.
- **Complete:** m = n(n−1)/2 (undirected).
- **Sparse:** m ≪ n² ; **Dense:** m ≈ n².
- **Path:** seq v₁…v_k where consecutive pairs are edges.
- **Simple path:** no repeated vertices.
- **Cycle:** simple path with v₁ = v_k.
- **DAG:** Directed Acyclic Graph.
- **Connected:** any two vertices have a path.
- **Strongly connected (directed):** path in both directions between any pair.
- **Spanning tree:** subgraph that is a tree containing all V.

## Key Facts
- Sum of degrees = **2m** (undirected).
- Tree has **m = n−1**.
- For undirected G: if m < n−1, G is disconnected.

## Representations
| | Adjacency Matrix | Adjacency List | Edge List |
|---|---|---|---|
| Space | **O(n²)** | **O(n+m)** | **O(m)** |
| Has edge (u,v)? | **O(1)** | O(deg(u)) ≤ O(n) | O(m) |
| Neighbors of v | O(n) | **O(deg(v))** | O(m) |
| Add vertex | O(n²) | **O(1)** | O(1) |
| Add edge | **O(1)** | **O(1)** | **O(1)** |
| Remove vertex | O(n²) | O(n+m) | O(m) |
| Remove edge | **O(1)** | O(min(d(u),d(v))) | O(m) |
| Iterate all edges | O(n²) | O(n+m) | **O(m)** |

## When to Use Which
- **Adjacency Matrix:** dense graphs, frequent edge-exists queries, small n.
- **Adjacency List:** sparse graphs, traversal-heavy (DFS/BFS), variable-degree, default choice.
- **Edge List:** Kruskal's algorithm (sort edges), enumeration-heavy.

## Memory Trick
"**M**atrix for **M**any edges (dense); **L**ist for **L**ess edges (sparse)."

---

# 14. Graph Traversal — DFS & BFS

## 14.1 Depth-First Search (DFS)

### Idea
Explore one path as deep as possible, **backtrack** when stuck.

### Algorithm
```
DFS(G, v):
    v.visited = TRUE
    for each u in adj(v):
        if not visited((v,u)):
            if not u.visited:
                (v,u).label = TREE
                DFS(G, u)
            else:
                (v,u).label = BACK
```

### Complexity
- **Time:** O(|V| + |E|) [adjacency list]
- **Space:** O(|V|) for visited + recursion stack

### DFS Tree
- Tree edges (discovery edges) form a **spanning tree** of the connected component.
- Other edges = back edges (in undirected) / back, forward, cross (in directed).

### Applications (all O(V+E))
- Connectivity test, Connected components.
- **Topological sort** (DAG): post-order reverse.
- **Cycle detection**: back edge ⇒ cycle.
- Strongly Connected Components (Kosaraju, Tarjan).
- Path between two vertices.
- Spanning forest.

### Strong Connectivity (Directed) — 2-DFS Trick
```
isStrongConn(G):
    DFS from arbitrary u → all reachable?
    Build G^R (reverse all edges)
    DFS from same u in G^R → all reachable?
    Both YES ⇒ strongly connected
```
Time: **O(V + E)**.

## 14.2 Breadth-First Search (BFS)

### Idea
Explore level by level using a **FIFO queue**.

### Algorithm
```
BFS(G, s):
    Q = [s]; s.visited = TRUE
    while Q not empty:
        u = dequeue(Q)
        for each w in adj(u):
            if not visited:
                (u,w) = TREE_EDGE
                enqueue(Q, w)
            else if not explored:
                (u,w) = CROSS_EDGE
```

### Complexity
- **Time:** O(V + E)
- **Space:** O(V)

### BFS Tree Property
**BFS computes shortest paths in unweighted graphs** (distance = number of edges).

### Applications
- Shortest path in **unweighted** graphs.
- Test bipartiteness.
- Level-order tree traversal.
- Web crawlers, social network "degrees of separation".
- Network broadcasting.

## DFS vs BFS
| Aspect | DFS | BFS |
|---|---|---|
| Data structure | Stack (recursion) | Queue |
| Memory | O(h) (h=path depth) | O(w) (w=max width) |
| Shortest path (unweighted) | ❌ | ✅ |
| Topological sort | ✅ | (Kahn's also uses BFS) |
| Cycle detection | Easier | Possible |
| Use for deep / maze | DFS | — |
| Use for shortest/closest | — | BFS |

## Memory Tricks
- **DFS = Deep Far Search** → goes deep first.
- **BFS = Broad First Search** → spreads wide first.

---

# 15. Transitive Closure — Floyd-Warshall

## Core Idea
For directed graph G, compute G⁺ where edge (u,v) exists iff there's **any path** from u to v in G.

## Recurrence
Number vertices v₁…v_n. Define H_k as set of edges achievable using intermediates from {v₁…v_k}.
- H₀ = G.
- **H_k = H_{k−1} ∪ {(v_i, v_j) | (v_i, v_k) ∈ H_{k−1} and (v_k, v_j) ∈ H_{k−1}}**.
- H_n = transitive closure.

## Algorithm
```
FloydWarshall(G):
    H[0] = G
    for k = 1 to n:
        H[k] = H[k-1]
        for i = 1 to n:
            if i == k: continue
            for j = 1 to n:
                if j == k: continue
                if (vi, vk) and (vk, vj) in H[k-1]:
                    add (vi, vj) to H[k]
    return H[n]
```

## Complexity
- **Time:** **O(n³)**
- **Space:** O(n²) (can be done in-place; use H[k%2]).

## Floyd-Warshall vs n×DFS
| Method | Adj Matrix | Adj List |
|---|---|---|
| Floyd-Warshall | O(n³) | O(n³) |
| n × DFS | O(n³) | **O(n(n+m))** |

⇒ **DFS-based is better for sparse graphs** (m ≪ n²).

## When to Use FW
- Dense graphs.
- Need **all-pairs shortest paths** (modified FW with `min(dist, dist[i][k]+dist[k][j])`).
- Negative edges allowed (no negative cycles).

---

# 16. Single-Source Shortest Paths — Dijkstra

## Problem
Given weighted graph G = (V, E, w) with **non-negative** weights and source s, find shortest paths s → t for all t.

## Optimal Substructure
**d(u,v) = d(u,j) + d(j,k) + d(k,v)** for any j,k on the shortest path.

## Edge Relaxation
Given estimates L(s,u), L(s,v) and edge (u,v):
```
if L(s,v) > L(s,u) + w(u,v):
    L(s,v) = L(s,u) + w(u,v)
```

## Greedy Strategy
- Maintain cloud **C** of finalized vertices.
- Repeatedly pick **closest** vertex u ∉ C; add to C; relax all outgoing edges.

## Algorithm
```
Dijkstra(G, s):
    for each v in V: D[v] = ∞
    D[s] = 0
    Q = priority queue of V (key = D[v])
    C = {}
    while Q not empty:
        u = extractMin(Q)
        C = C ∪ {u}
        for each (u, z) in E:
            if D[z] > D[u] + w(u,z):
                D[z] = D[u] + w(u,z)
                decreaseKey(Q, z)
    return D
```

## Complexity
| Implementation | Time |
|---|---|
| **Binary heap** | **O((n+m) log n) = O(m log n)** |
| **Fibonacci heap** | O(m + n log n) |
| **Unsorted array** | O(n² + m) — better for **dense graphs** |

## Limitations / Assumptions
- **Non-negative weights only** — fails with negative weights.
- For negative weights → **Bellman-Ford** (O(nm)).
- Simple graph (one edge per pair) for cleanest analysis.

## Correctness Lemma
When a vertex u is removed from Q (added to cloud), D[u] = d(s,u). Proof by contradiction on the first violating vertex.

## Common Pitfalls
- Applying Dijkstra to graphs with negative edges.
- Forgetting to update priority (decrease-key) after relaxation.
- Saying it's O(n²) always — depends on data structure.

---

# 17. Minimum Spanning Tree (MST)

## Definition
For weighted connected undirected graph G, an MST is a **spanning tree with minimum total edge weight**.

## Key Property (Cut Property)
For any partition V = V₁ ∪ V₂, the **minimum-weight edge** crossing the cut is in **some** MST.

## Three Algorithms
| Algorithm | Approach | Time (binary heap) | Best for |
|---|---|---|---|
| **Kruskal's** | Sort edges; add if no cycle (union-find) | **O(m log n)** | Sparse graphs |
| **Prim's** | Grow from one vertex; pick min edge out | **O(m log n)** | Dense graphs (with adj matrix → O(n²)) |
| **Borůvka's** | Each component picks min outgoing edge; merge in rounds | O(m log n) | Parallel |

## 17.1 Kruskal's Algorithm
**Idea:** Sort all edges; add edge if it doesn't form a cycle (i.e., connects two different clusters).

```
KruskalMST(G):
    for each v in V: C(v) = {v}        // each vertex its own cluster
    Q = priority queue of all edges (by weight)
    T = empty
    while |T| < n-1:
        (u,v) = extractMin(Q)
        if C(u) ≠ C(v):
            T = T ∪ {(u,v)}
            merge C(u) and C(v)
    return T
```

**Complexity:** O((n+m) log n) = **O(m log n)**.
- Sort edges: O(m log m) = O(m log n) since m ≤ n².
- Union–Find: nearly O(1) amortized using union-by-rank + path compression.

## 17.2 Prim's Algorithm
**Idea:** Like Dijkstra but key[v] = min weight edge from v to current tree T.

```
PrimMST(G, r):
    for each v in V: key[v] = ∞; parent[v] = NIL
    key[r] = 0
    Q = priority queue of V
    while Q not empty:
        u = extractMin(Q)
        for each (u,z) in E:
            if z in Q and w(u,z) < key[z]:
                key[z] = w(u,z)
                parent[z] = u
                decreaseKey(Q, z)
```

**Complexity:**
- Binary heap: **O((n+m) log n) = O(m log n)**.
- Fibonacci heap: O(m + n log n).
- Array: O(n²) — best for dense.

## 17.3 Borůvka's Algorithm
**Idea:** Each component simultaneously selects its minimum outgoing edge; merge connected components; repeat.
- Each round halves the number of components ⇒ **O(log n) rounds**.
- **Time:** O((n+m) log n) ≈ **O(m log n)**.
- Naturally parallelizable.

## Prim vs Kruskal vs Borůvka
| Factor | Prim | Kruskal | Borůvka |
|---|---|---|---|
| Strategy | Grow one tree | Merge clusters via min edges | Parallel cluster merging |
| Data | Priority queue of vertices | Edge sort + Union-Find | Per-cluster min edge |
| Best for | Dense (with array: O(n²)) | Sparse + edge-list ready | Parallel/distributed |
| Output | One tree from root | Forest converging to tree | Forest converging to tree |

## Common Pitfalls
- Using Prim/Kruskal on **directed** graphs (MST is for undirected).
- Forgetting tie-breaking — if weights all distinct, MST is unique; otherwise multiple MSTs.
- Confusing MST with shortest path tree (Dijkstra's tree).

---

# 🎯 GLOBAL COMPLEXITY MASTER TABLE

| Algorithm / Op | Time | Space | Stable? | In-place? |
|---|---|---|---|---|
| Insertion sort | O(n²) avg, O(n) best | O(1) | ✅ | ✅ |
| Bubble sort | O(n²) | O(1) | ✅ | ✅ |
| Selection sort | O(n²) | O(1) | ❌ | ✅ |
| Merge sort | O(n log n) | O(n) | ✅ | ❌ |
| Quick sort | O(n log n) avg, O(n²) worst | O(log n) | ❌ | ✅ |
| Heap sort | O(n log n) | O(1) | ❌ | ✅ |
| Counting sort | O(n + k) | O(n + k) | ✅ | ❌ |
| Radix sort | O(d(n + k)) | O(n + k) | ✅ | ❌ |
| Bucket sort | O(n) expected | O(n) | ✅ | ❌ |
| Binary Search | O(log n) | O(1) | — | — |
| BST search/insert/delete | O(h), worst O(n) | O(n) | — | — |
| AVL search/insert/delete | O(log n) | O(n) | — | — |
| RB-Tree ops | O(log n) | O(n) | — | — |
| Hash table (chaining, avg) | O(1+α) | O(n+m) | — | — |
| Heap insert/extract | O(log n) | O(n) | — | — |
| Build heap | O(n) | O(1) | — | ✅ |
| DFS / BFS | O(V + E) | O(V) | — | — |
| Floyd-Warshall | O(V³) | O(V²) | — | — |
| Dijkstra (binary heap) | O((V+E) log V) | O(V) | — | — |
| Bellman-Ford | O(VE) | O(V) | — | — |
| Kruskal MST | O(E log V) | O(V+E) | — | — |
| Prim MST | O(E log V) | O(V+E) | — | — |

---

# 🚨 MOST PROBABLE EXAM QUESTIONS

## Theory
1. Define O, Ω, Θ formally. When is f(n) = O(n) but f(n) ≠ Θ(n)?
2. State & apply Master Theorem; solve T(n) = 9T(n/3) + n, T(n)=2T(n/2)+n log n.
3. Prove: any comparison sort needs Ω(n log n) (decision tree).
4. Why is BUILD-HEAP O(n), not O(n log n)?
5. Compare Insertion / Merge / Quick / Heap sort — when to use each.
6. Why does QuickSort degrade to O(n²)? When does this occur?
7. Explain primary vs secondary clustering in open addressing.
8. Why can't we just NIL a deleted slot in open addressing? Use of DELETED marker.
9. Derive false positive probability formula for Bloom filter.
10. Prove RB tree has h ≤ 2 log(n+1).
11. Why is the height of AVL tree O(log n)? (Fibonacci-like proof.)
12. DFS vs BFS — when is each preferred?
13. Why does Dijkstra fail on negative weights? Counterexample?
14. Prove the cut property of MST.
15. Compare adjacency list vs adjacency matrix.
16. Can a tree have a unique inorder + preorder? Why not preorder + postorder?

## Coding / Algorithmic
1. Implement insertion sort / merge sort / quick sort recursively.
2. Build max-heap from unsorted array; perform heap sort.
3. Implement HEAP-EXTRACT-MAX, HEAP-INSERT.
4. Hash table with chaining; with linear/quadratic/double-hashing probing.
5. Insert/delete in BST (handle 3 deletion cases).
6. AVL rotations — single and double; insert a node and rebalance.
7. RB-tree insertion with recoloring + rotation.
8. DFS (recursive + iterative with stack); detect cycle.
9. BFS for shortest path in unweighted graph; bipartite check.
10. Kruskal's with Union-Find; Prim's with priority queue.
11. Dijkstra implementation.
12. Floyd-Warshall implementation (transitive closure or all-pairs shortest path).
13. k-th largest in stream (min-heap of k).
14. Median in stream (two heaps).
15. Merge k sorted arrays (min-heap of k heads).
16. Detect cycle in directed/undirected graph.
17. Topological sort.
18. Convert postfix expression to expression tree (use stack).
19. Detect duplicate in array using hash set.
20. Longest consecutive sequence (hash set).
21. Group anagrams (hash map keyed by sorted string).

---

# ⚡ ULTRA-COMPRESSED REVISION BULLETS

**Asymptotic**
- O = upper, Ω = lower, Θ = tight. Ignore constants.
- Sums: Σi = n(n+1)/2 ≈ n²/2; Σ1/i ≈ ln n; Σ2ⁱ = 2ⁿ⁺¹−1.

**Recurrence**
- T(n)=aT(n/b)+f(n): compare with n^(log_b a). Case 1/2/3.
- T(n)=T(n-1)+O(1) → O(n); T(n)=T(n-1)+O(n) → O(n²).
- T(n)=2T(n/2)+O(n) → O(n log n).

**Sorting**
- All comparison sorts ≥ Ω(n log n).
- Quick: avg O(n log n), worst O(n²), in-place, unstable.
- Merge: always O(n log n), stable, NOT in-place.
- Heap: always O(n log n), in-place, NOT stable.
- Counting/Radix/Bucket: linear under assumptions.

**Heap**
- Parent i/2, Left 2i, Right 2i+1.
- BUILD-HEAP O(n); heapify O(log n).
- Use min-heap for "top k largest"; max-heap for "top k smallest"; two heaps for median.

**Hashing**
- α = n/m. Chaining O(1+α). Linear probing needs α<0.7.
- Bloom: bit array + k hashes; FP=(1−e^(−kn/m))^k; no FN.

**BST/AVL/RB**
- BST: O(h), worst O(n).
- AVL: strict balance (diff ≤ 1), h ≤ 1.44 log n.
- RB: 5 properties, h ≤ 2 log(n+1).

**Graphs**
- Adj list: O(n+m) space; Adj matrix: O(n²).
- DFS/BFS: O(V+E). DFS = stack/recursion; BFS = queue.
- BFS gives shortest path in unweighted.
- Floyd-Warshall: O(V³). Dijkstra: O((V+E) log V), non-negative weights.
- Kruskal/Prim: O(E log V). MST is for undirected.

---

# 🧩 MEMORY HOOKS / MNEMONICS

- **"In Bubbles, Sneaky Mergers Quickly Heap up"** — Insertion, Bubble, Selection, Merge, Quick, Heap (the comparison sorts).
- **"CRB"** — Counting, Radix, Bucket (linear sorts).
- **"DFS = Diving"** (deep); **"BFS = Broadcasting"** (wide).
- **"DKP"** — Dijkstra (non-negative), Kruskal (clusters), Prim (greedy grow).
- **"Heap is **always** log n; Hash is **expected** O(1)"**.
- **"Bloom never lies about absence"** (no false negatives).
- **"LL, RR easy / LR, RL double"** for AVL.
- **"Red-red bad, Black-black sad"** — RB violations.

---

# ❌ COMMON EXAM MISTAKES (AVOID THESE)

1. Stating QuickSort is O(n log n) without "average case".
2. Confusing O and Θ.
3. Saying BUILD-HEAP is O(n log n).
4. Forgetting Merge Sort needs O(n) space.
5. Forgetting that Heap Sort & Quick Sort are NOT stable.
6. Applying Master Theorem when f(n) lies between cases.
7. Open-addressing: setting deleted slot to NIL (use DELETED sentinel).
8. Bloom filter has false negatives — WRONG; only false positives.
9. Saying BST is always O(log n) — only when balanced.
10. AVL deletion = single rotation — WRONG; cascade up to root.
11. Applying Dijkstra with negative edges.
12. Floyd-Warshall is faster than n DFS on sparse — WRONG; opposite.
13. MST is unique — WRONG unless all weights distinct.
14. Forgetting "regularity" condition in Master Theorem Case 3.
15. Drawing BFS/DFS forgetting back/cross/forward edge classification.

---

# ✅ FINAL CHECKLIST BEFORE EXAM

- [ ] Memorized **complexity table** (sorts, trees, graph algos).
- [ ] Can state & apply **Master Theorem**.
- [ ] Trace through **MAX-HEAPIFY, BUILD-HEAP, HEAP-EXTRACT-MAX**.
- [ ] Can do **Hoare partition** by hand.
- [ ] Know **3 BST deletion cases**.
- [ ] Can perform **all 4 AVL rotations** (LL, LR, RR, RL).
- [ ] Memorized **RB tree 5 properties**.
- [ ] Can run **DFS and BFS** on a small graph.
- [ ] Can run **Dijkstra, Kruskal, Prim** on a graph.
- [ ] Know **collision resolution** schemes (chaining, linear, quadratic, double).
- [ ] **Bloom filter** insertion/query + false-positive formula.
- [ ] All key **recurrence solutions** memorized.

---
✦ End of Cheat Sheet — Good Luck! ✦
