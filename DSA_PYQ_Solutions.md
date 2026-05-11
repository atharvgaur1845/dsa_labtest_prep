# 🎯 DSA COMPREHENSIVE EXAM — SOLVED PREVIOUS YEAR PAPERS
**Course:** CS F211 — Data Structures and Algorithms
**Papers Covered:** 2023-2024 (Set A) + 2022-2023
**Goal:** Get you fully ready for your upcoming Compre exam

> **HOW TO USE THIS DOC:** First read the answer, then the *Why/Memory Trick* below it. After two readings, cover the answer and self-test. The patterns repeat across years.

---

# 📘 PAPER 1: 2023-2024 — PART A (CLOSED BOOK, 55M)

## 1M QUESTIONS

### Q1. Time complexity of Kruskal's WITHOUT Union-Find
**Answer:** **O(VE)** or equivalently **O(E²)**
**Why:** Sorting edges = O(E log E). Without UF, checking "are u and v in same component?" needs a BFS/DFS per edge ⇒ O(V+E) per check × E edges = O(E(V+E)) ≈ **O(VE)**.
**Memory trick:** "No UF = full traversal per edge ⇒ VE."

### Q2. Traversal for bipartite check
**Answer:** **BFS**
**Why:** BFS gives natural 2-coloring by level (even level = color 0, odd = color 1). If any edge connects same-color vertices → not bipartite.

### Q3. Traversal for strong connectivity (directed)
**Answer:** **DFS**
**Why:** DFS captures reachability; strong-connectivity reduces to "all reachable from u in G AND in G^R".

### Q4. Min number of traversals for strong connectivity
**Answer:** **2** (one DFS on G, one on G^R = reverse-edges graph)
**Memory trick:** "Forward + Reverse = 2 DFS = Strongly Connected"

### Q5. Dijkstra fails on which kind of weighted graph?
**Answer:** **Graphs with negative edge weights** (or negative-weight cycles)

### Q6. Why Dijkstra fails on negative weights?
**Answer:** Dijkstra's **greedy choice** finalizes a vertex u when D[u] is minimum in PQ, assuming no shorter path exists later. A **negative edge** discovered afterward could provide a shorter path through an already-finalized vertex — violating greedy optimality.

### Q7. Best MST algorithm for parallel multi-threading
**Answer:** **Borůvka's Algorithm**

### Q8. Why Borůvka works better in parallel?
**Answer:** In every round, **each connected component independently** finds its minimum outgoing edge → all components can run their minimum-finding in parallel. Kruskal/Prim are sequential by nature (must process edges/vertices one-by-one in sorted order).

### Q9. Exploited for cache efficiency
**Answer:** **Locality of reference** (spatial + temporal locality)
**Memory trick:** "Cache loves arrays, hates linked lists" — arrays have spatial locality.

### Q10. Number of queues to emulate a stack
**Answer:** **2 queues**
**How:** Push: enqueue to Q1. Pop: move all but last from Q1→Q2, dequeue last, swap labels.

### Q11. Fastest cycle detection in linked list
**Answer:** **Floyd's Cycle Detection Algorithm** (a.k.a. **Tortoise & Hare** / slow-fast pointers)
**Why:** O(n) time, O(1) extra space. Slow advances 1, fast advances 2; if they meet → cycle.

### Q12. One instance where asymptotic analysis fails
**Answer:** **Small input sizes** where lower-order terms and constants dominate the running time.
(Other valid: when hidden constants are huge — e.g., 100n vs 0.01n²: for n < 10000, n² is faster despite asymptotically worse.)

### Q13. Precise reason for failure
**Answer:** Big-O **ignores constants and lower-order terms**. For small n (or when constants are large), these ignored quantities can dominate the dominant-term, making the asymptotic comparison misleading.

### Q14. Is heap segment of memory same as heap data structure?
**Answer:** **NO — they are different.**
- **Heap segment of memory**: Region of program memory used for dynamic allocation (`malloc`/`new`). Unstructured pool.
- **Heap data structure**: A specific tree-based structure (max-heap/min-heap) satisfying the heap-order property.
**Memory trick:** "Same name, completely different beasts."

### Q15. Can we reconstruct BST from pre-order + post-order?
**Answer:** **YES** — for a BST, **pre-order alone is sufficient** because the in-order is implicitly the **sorted version** of pre-order's values. Pre-order + post-order is more than enough.
**Note:** For *general* binary trees, pre+post is NOT sufficient.

### Q16. Why Quicksort performs poorly on linked lists?
**Answer:** Linked lists have no **random access** (O(n) to reach pivot), and Hoare's two-pointer partition needs **backward traversal** (impossible in singly-LL); also poor cache locality.

### Q17. Best NON-array representation for Quicksort with O(1) aux space
**Answer:** **Doubly Linked List (DLL)**
**Why:** DLL has both `prev` and `next` pointers ⇒ supports the two-pointer Hoare partition (one pointer from head, one from tail, moving inward). Just 3 pointers needed ⇒ O(1) space.

### Q18. Heap sort on linked list with O(1) aux space?
**Answer:** **NO**.
**Why:** Heap relies on **O(1) random access** to parent (i/2), left child (2i), right child (2i+1) — this requires array indexing. In a linked list, parent/child access becomes O(n), making MAX-HEAPIFY = O(n²) instead of O(log n) ⇒ overall heap sort = O(n³). Worse than even bubble sort.

### Q19. Stacks support _____ operations in O(1) (one word)
**Answer:** **LIFO** (Last-In, First-Out)

### Q20. Queues support _____ operations in O(1) (one word)
**Answer:** **FIFO** (First-In, First-Out)

---

## 3M QUESTIONS (Graph G: A-B=13, A-D=10, B-C=5, B-D=17, B-E=20, B-F=18, C-F=30, E-F=22)

### Q21. DFS from C, smallest edge first
**Trace:**
- Visit C. Adj: B(5), F(30). Smallest = B(5). Go to B.
- Visit B. Adj unvisited: A(13), D(17), E(20), F(18). Smallest = A(13). Go to A.
- Visit A. Adj unvisited: D(10). Go to D.
- Visit D. Adj: A(visited), B(17,visited). Back to A.
- Back to B. Next unvisited smallest: F(18). Go to F.
- Visit F. Adj: B(visited), C(30,visited), E(22). Go to E.
- Visit E. Adj all visited.

**Answer:** **C, B, A, D, F, E**

### Q22. Back edges in DFS traversal
**Answer:** **(D, B), (F, C), (E, B)**
**Why each is a back edge (not tree edge):**
- (D,B): When at D, B is already visited (ancestor in DFS tree).
- (F,C): C is ancestor of F.
- (E,B): B is ancestor of E.

### Q23. BFS from C, smallest edge first
**Trace:**
- Q=[C]. Dequeue C. Add unvisited adj smallest-first: B(5), F(30). → Q=[B,F].
- Dequeue B. Add unvisited adj smallest-first: A(13), D(17), E(20). → Q=[F,A,D,E].
- Dequeue F. No new vertices.
- Dequeue A, D, E in turn — no new vertices.

**Answer:** **C, B, F, A, D, E**

### Q24. Prim's MST from F — first 5 edges
**Trace:**
| Step | Tree contains | New edge added | key updates |
|---|---|---|---|
| 0 | {F} | — | key[B]=18, key[C]=30, key[E]=22 |
| 1 | {F,B} (via F-B=18) | **(F,B)** | key[A]=13, key[C]=5, key[D]=17, key[E]=20 |
| 2 | {F,B,C} (via B-C=5) | **(B,C)** | — |
| 3 | {F,B,C,A} (via B-A=13) | **(B,A)** | key[D]=10 (via A-D) |
| 4 | {F,B,C,A,D} (via A-D=10) | **(A,D)** | — |
| 5 | {F,B,C,A,D,E} (via B-E=20) | **(B,E)** | — |

**Answer:** **(F,B), (B,C), (B,A), (A,D), (B,E)** with weights 18+5+13+10+20 = **66** (total MST cost).

### Q25. Array vs Linked List — 3 factors

| Factor | Array | Linked List |
|---|---|---|
| **Memory layout** | Contiguous block | Scattered nodes via pointers |
| **Random access** | O(1) via index | O(n) — must traverse |
| **Insert/delete at middle** | O(n) — shift elements | O(1) given the node pointer |
| **Memory overhead** | Just data | Data + pointer(s) per node |
| **Cache locality** | Excellent | Poor |
| **Size** | Fixed (or expensive resize) | Dynamic, grows easily |

*(Pick any 3 for full marks)*

---

## Q26–31: Other Questions

### Q26. mirrorImage() — Recursive function (5M)
```c
typedef struct { char x; Node *left; Node *right; } Node;

Node* mirrorImage(Node* root) {
    if (root == NULL) return NULL;
    
    Node* newNode = (Node*) malloc(sizeof(Node));
    newNode->x = root->x;
    
    // KEY INSIGHT: swap left/right while recursing
    newNode->left  = mirrorImage(root->right);
    newNode->right = mirrorImage(root->left);
    
    return newNode;
}
```

### Q27. Time complexity of mirrorImage()
**Answer:** **O(n)** — visits each node exactly once.

### Q28. Huffman Coding for frequencies A=5, B=9, C=12, D=13, E=16, F=45

**Build steps** (always combine 2 smallest):
1. A(5) + B(9) = AB(14)  → list: C(12), D(13), AB(14), E(16), F(45)
2. C(12) + D(13) = CD(25)  → list: AB(14), E(16), CD(25), F(45)
3. AB(14) + E(16) = ABE(30)  → list: CD(25), ABE(30), F(45)
4. CD(25) + ABE(30) = CDABE(55)  → list: F(45), CDABE(55)
5. F(45) + CDABE(55) = ROOT(100) ✓

**Tree (0=left, 1=right):**
```
                Root(100)
               /        \
            F(45)      55
                       /  \
                   CD(25) ABE(30)
                    / \    /   \
                   C   D  AB    E
                          / \
                         A   B
```

**Final Optimal Prefix Codes:**

| Char | Freq | Code | Length |
|---|---|---|---|
| A | 5 | **1100** | 4 |
| B | 9 | **1101** | 4 |
| C | 12 | **100** | 3 |
| D | 13 | **101** | 3 |
| E | 16 | **111** | 3 |
| F | 45 | **0** | 1 |

**Total bits** = 5·4 + 9·4 + 12·3 + 13·3 + 16·3 + 45·1 = **224 bits**.

### Q29. Dijkstra from D — distances and paths (4M)

| Step | Extract | D[A] | D[B] | D[C] | D[D] | D[E] | D[F] |
|---|---|---|---|---|---|---|---|
| Init | — | ∞ | ∞ | ∞ | **0** | ∞ | ∞ |
| 1 | D | 10 | 17 | ∞ | 0 | ∞ | ∞ |
| 2 | A | 10 | 17 | ∞ | 0 | ∞ | ∞ |
| 3 | B | 10 | 17 | 22 | 0 | 37 | 35 |
| 4 | C | 10 | 17 | 22 | 0 | 37 | 35 |
| 5 | F | 10 | 17 | 22 | 0 | 37 | 35 |
| 6 | E | 10 | 17 | 22 | 0 | 37 | 35 |

**Shortest paths from D:**
| Destination | Distance | Path |
|---|---|---|
| A | **10** | D → A |
| B | **17** | D → B |
| C | **22** | D → B → C |
| E | **37** | D → B → E |
| F | **35** | D → B → F |

### Q30. Recurrence for IN-PLACE merge sort (1M)
**Answer:** **T(n) = 2T(n/2) + Θ(n²)**
**Why:** Simple in-place merge (without extra buffer) takes Θ(n²), not Θ(n).

### Q31. Solve T(n) = 2T(n/2) + Θ(n²)  (4M)
**Master Theorem:** a=2, b=2, f(n) = n².
- n^(log_b a) = n^1 = n.
- Compare f(n)=n² with n¹: f(n) = Ω(n^(1+ε)) for ε=1 ⇒ **Case 3**.
- Regularity check: a·f(n/b) = 2·(n/2)² = n²/2 ≤ ½·n² ⇒ regularity holds with c = ½.

⇒ **T(n) = Θ(n²)**

**Memory trick:** "In-place merge sort is **slow** (n²) — that's why we use extra space for the O(n log n) version."

---

# 📗 PAPER 1: 2023-2024 — PART B (OPEN BOOK, 25M)

**Setup:** BST T of integers, height h, n nodes. Given scalar x, scalar k.

## (a) Find k closest elements to x by |a−b|, with O(1) auxiliary space, no time restriction. (10M)

### Algorithm in English Steps:

**Step 1:** Initialize `prev_dist = -1` (tracks distance of the previously found closest), `prev_value = none` (for tie-breaking).

**Step 2:** **Repeat k times** (one pass per closest element):
- **Step 2a:** Initialize `best_dist = +∞`, `best_node = NULL`.
- **Step 2b:** Perform an **in-order traversal of T using Morris Traversal** (which uses O(1) auxiliary space because it temporarily threads links into the tree, restoring them as it goes).
- **Step 2c:** For each visited node v, compute `d = |v.value − x|`.
- **Step 2d:** If `d > prev_dist` OR (`d == prev_dist` AND `v.value > prev_value`):
  - And if `d < best_dist`, set `best_dist = d`, `best_node = v`.
- **Step 2e:** After full traversal, output `best_node`. Update `prev_dist = best_dist`, `prev_value = best_node.value`.

**Step 3:** After k iterations, k closest nodes have been outputted in order of increasing distance.

**Key insight:** Tie-breaking by value ensures uniqueness when multiple nodes share the same distance.

## (b) Time complexity of (a) — Justify (3M)
**Answer:** **O(k·n)**
**Justification:** Each Morris in-order traversal visits every node in O(n) and uses O(1) space. We do this k times (once per closest element). Total = O(k·n).

## (c) Find all points in T within distance ε of x, in O(log n) average time. No space restriction. (12M)

**Key insight:** This is a **range query** on a BST over the interval **[x − ε, x + ε]**.

### Algorithm in English Steps:

**Step 1:** Compute the boundary values `L = x − ε` and `U = x + ε`.

**Step 2:** Perform a **bounded recursive range search** starting from the root:
- **Step 2a:** Let current node be `v`. If `v` is NULL, return.
- **Step 2b:** **If `v.value > U`**: All values in v's right subtree are > U (BST property). Recurse only into v.left.
- **Step 2c:** **If `v.value < L`**: All values in v's left subtree are < L. Recurse only into v.right.
- **Step 2d:** **If `L ≤ v.value ≤ U`**:
  - Output (add) `v.value` to the answer set.
  - Recurse into BOTH v.left and v.right (both subtrees may have qualifying values).

**Step 3:** Return the collected answer set.

### Why O(log n) average case
The algorithm only fully explores nodes lying in the range [L, U]. Outside the range, it follows only one side of the tree. On a balanced BST, the boundary path (from root to leftmost qualifying node and to rightmost qualifying node) has length **O(log n)**. So total time is **O(log n + m)** where m is output size. Under typical "small output" average-case assumption, this is **O(log n)**.

---

# 📘 PAPER 2: 2022-2023 — PART A (CLOSED BOOK, 35M)

### Q1. Data structure for efficient BFS
**Answer:** **Queue** (FIFO)

### Q2. Data structure for efficient DFS
**Answer:** **Stack** (or recursion, which uses an implicit call stack)

### Q3. Graph traversal for bipartite check
**Answer:** **BFS**

### Q4. Graph traversal for planar graph check
**Answer:** **DFS**
**Why:** Linear-time planarity testing algorithms (Hopcroft–Tarjan, Boyer–Myrvold) are all DFS-based.

### Q5. Most efficient cycle detection
**Answer:** **DFS** — a **back edge** during DFS directly indicates a cycle. Runs in O(V+E).

### Q6. Data structure for Huffman Encoding
**Answer:** **Min-heap** (priority queue) — to repeatedly extract the two minimum-frequency nodes in O(log n).

### Q7. Two data structures for Kruskal's
**(i)** **Min-heap / Priority Queue** (for edges sorted by weight)
**(ii)** **Disjoint Set Union (DSU) / Union-Find** (for tracking connected components)

### Q8. B-tree of degree t, height h: min and max keys
**Min keys** = **2t^h − 1**
- Root has 1 key minimum.
- Level 1: 2 nodes, each with (t−1) keys.
- Level i: 2t^(i−1) nodes, each with (t−1) keys.
- Sum: 1 + 2(t−1)(1 + t + t² + … + t^(h−1)) = 2t^h − 1.

**Max keys** = **(2t)^(h+1) − 1**
- Each node has (2t−1) keys; number of nodes = ((2t)^(h+1) − 1)/(2t − 1).
- Total keys = (2t−1) · ((2t)^(h+1) − 1)/(2t−1) = (2t)^(h+1) − 1.

### Q9. Time complexity of Search() with binary search inside B-tree nodes
**Answer:** **O(log n)** (= O(log_t n · log t) = O(log n / log t · log t) = O(log n))
**Why:** Height of B-tree is O(log_t n); binary search within each node is O(log t). Multiplying: O(log n).

### Q10. DFS time on adjacency MATRIX
**Answer:** **O(V²)** = **O(n²)**
**Why:** For each vertex, we scan its entire row of the matrix (O(V) per vertex) → O(V²) total.

### Q11. Max difference between depths of two leaves in a MAX-HEAP
**Answer:** **1**
**Why:** A heap is a **nearly complete binary tree**: all levels are full except possibly the last, which fills left-to-right. So leaves can be only at the last 2 levels, differing by at most 1.

### Q12. Order to insert {1,2,3,4,5,6,7} into AVL with NO rotations
**Answer:** **4, 2, 6, 1, 3, 5, 7**
**Reasoning:** Insert in BST-balanced order: pick median → medians of halves → leaves.
**Verification:** After all 7 insertions, the tree is perfectly balanced (height 2, no |bf| > 1 at any node).
```
        4
       / \
      2   6
     /\   /\
    1  3 5  7
```

### Q13. Reconstruct tree from Pre-order: M,T,R,D,H,G,Q,Z,K,N,P and In-order: R,T,H,D,M,Z,Q,K,G,N,P

**Step 1:** Root = first of preorder = **M**. In inorder, M splits into:
- Left = {R, T, H, D}
- Right = {Z, Q, K, G, N, P}

**Step 2:** Left subtree (preorder: T,R,D,H | inorder: R,T,H,D)
- Root = T. Inorder split: {R} | {H, D}.
- T.left = R (leaf).
- T.right subtree (preorder: D,H | inorder: H,D): Root=D, D.left=H.

**Step 3:** Right subtree (preorder: G,Q,Z,K,N,P | inorder: Z,Q,K,G,N,P)
- Root = G. Inorder split: {Z, Q, K} | {N, P}.
- G.left subtree (preorder: Q,Z,K | inorder: Z,Q,K): Root=Q, Q.left=Z, Q.right=K.
- G.right subtree (preorder: N,P | inorder: N,P): Root=N, N.right=P.

**Final Tree:**
```
              M
             / \
            T   G
           / \ / \
          R  D Q  N
            /  /\  \
           H  Z  K  P
```

**Post-order traversal:** Left → Right → Root recursively.
**Answer:** **R, H, D, T, Z, K, Q, P, N, G, M**

### Q14. Average case time to select an element greater than the smallest in BST
**Answer:** **O(log n) average case**
**Justification:** Asking for the *next greater element after the smallest* (= in-order successor of the minimum). Minimum = leftmost node. Its successor is either its parent (if no right child) or `min(min.right)`. Both are O(log n) average in a balanced BST.

*(If interpreted as "any element > smallest", answer is O(1) — return root if it has a left child.)*

### Q15. Traversal to move from smallest to highest with least cost
**Answer:** **In-order traversal**
**Justification:** In-order visits BST nodes in **sorted ascending order** — going from smallest to largest. Total cost = O(n), which is optimal (must touch each node).

### Q16. Single C statement to check if Vx, Vy are in same component using disjoint-set
```c
if (find(Vx) == find(Vy)) // they belong to the same connected component
```

### Q17. Sparse vs Dense graph representations
**(a) Sparse graph → Adjacency LIST**
**Justification:** Space = O(V+E). When E ≪ V², this is much smaller than O(V²). Most operations also faster since we don't store non-existent edges.

**(b) Dense graph → Adjacency MATRIX**
**Justification:** Space = O(V²), which is comparable to O(E) when E ≈ V². Plus, edge existence queries (matrix[i][j]) are O(1) — better than O(V) on adjacency list.

### Q18. Priority Queue vs Heap
**Answer:** A **priority queue** is an **ADT** (interface/specification) — operations: insert, extractMin/Max. A **heap** is a **concrete data structure** (implementation) — a tree-based structure satisfying heap-order property. A priority queue can also be implemented with sorted arrays, BST, etc., but heap is the most popular implementation.

### Q19. Topological ordering for the given graph
Graph edges (from image): 1→2, 1→3, 2→5, 2→4, 3→4, 4→6
**Answer:** **1, 2, 3, 4, 5, 6** (or 1, 3, 2, 4, 5, 6 — many valid orderings)

### Q20. Tightest upper bound for DFS using adjacency matrix
**Answer:** **O(n²)** (where n = |V|)

### Q21. Data structure for Dijkstra on unweighted graphs
**Answer:** **Queue (FIFO)** — for unweighted graphs, edge weights are all 1, so BFS is equivalent to Dijkstra and runs in O(V+E).

### Q22. Most efficient shortest-path algorithm in unweighted undirected connected graph from S
**Answer:** **Run BFS starting from S; the BFS distance (level/depth) of each node from S gives the shortest path length** (in terms of number of edges).

---

# 📗 PAPER 2: 2022-2023 — PART B (OPEN BOOK, 65M)

## Q1. Smallest missing positive integer, O(n) time, O(1) space (6M)

**Idea:** Cyclic placement — place each positive integer `k` (where 1 ≤ k ≤ n) at index `k − 1`. Then scan for the first index where this doesn't hold.

```pseudo
function smallestMissingPositive(nums):
    n = length(nums)
    
    // Step 1: Place nums[i] = i+1 wherever possible
    for i = 0 to n-1:
        while nums[i] >= 1 and nums[i] <= n and nums[nums[i] - 1] != nums[i]:
            swap(nums[i], nums[nums[i] - 1])
    
    // Step 2: First index i where nums[i] != i+1 → missing
    for i = 0 to n-1:
        if nums[i] != i + 1:
            return i + 1
    
    // All positions filled correctly → next positive missing
    return n + 1
```

**Complexity:** Each element is swapped to its correct slot at most once → **O(n) time, O(1) extra space**.

## Q2. Verify Binary Tree is a BST, n>2 (6M)

**Idea:** Recursive bounds — every node must lie strictly between (min_so_far, max_so_far).

```pseudo
function isBST(root, minVal = -INF, maxVal = +INF):
    if root == NULL:
        return TRUE
    if root.key <= minVal OR root.key >= maxVal:
        return FALSE
    return isBST(root.left,  minVal,    root.key) AND
           isBST(root.right, root.key,  maxVal)
```

**Alternative (in-order check):**
```pseudo
function isBSTInorder(root):
    prev = -INF
    inorderTraversal(root):
        if not isBSTInorder(root.left): return FALSE
        if root.key <= prev: return FALSE
        prev = root.key
        if not isBSTInorder(root.right): return FALSE
    return TRUE
```

**Complexity:** O(n) time, O(h) recursion space.

## Q3. Palindrome check with single stack — push & pop only (6M)

**Idea:** Push first half on stack, then compare second half by popping.

```pseudo
function isPalindrome(s):
    n = length(s)
    stack = empty
    
    // Push first half
    for i = 0 to floor(n/2) - 1:
        push(stack, s[i])
    
    // Determine where second half starts (skip middle char if odd length)
    start = (n is even) ? n/2 : n/2 + 1
    
    // Compare second half with popped stack values
    for i = start to n-1:
        if isEmpty(stack) or pop(stack) != s[i]:
            return FALSE
    
    return TRUE
```

**Complexity:** O(n) time, O(n/2) space.

## Q4. Even numbers less than k-th smallest in BST, best time (6M)

**Idea:** Use in-order traversal which yields sorted order. Stop after visiting k−1 nodes.

```pseudo
function evenLessThanKth(root, k):
    count = 0
    result = []
    
    function inorder(node):
        if node == NULL or count >= k - 1:
            return
        inorder(node.left)
        if count >= k - 1:
            return
        count = count + 1
        if count >= k:  // reached k-th smallest, stop
            return
        if node.key % 2 == 0:
            append(result, node.key)
        inorder(node.right)
    
    inorder(root)
    return result
```

**Complexity:** **O(k)** average (visiting only the k smallest); **O(k + h)** strict for skewed trees.

## Q5. Evaluate an arithmetic expression — most efficient (4M)

**Idea:** Two-pass stack-based approach OR Shunting-Yard + Postfix Evaluation.

**Algorithm: Evaluate Postfix Expression Using Single Stack**
```pseudo
function evalPostfix(tokens):
    stack = empty
    for each token t in tokens:
        if t is operand:
            push(stack, t)
        else if t is operator:
            b = pop(stack)         // RHS first
            a = pop(stack)         // LHS second
            res = apply(t, a, b)
            push(stack, res)
    return pop(stack)              // final result
```

For **infix** input: First convert infix → postfix using Shunting-Yard (operator stack), then evaluate postfix as above.

**Complexity:** O(n) time, O(n) space.

## Q6. Min-heap A=[A,B,C,D,E,F,G,H,I,J] (10 items) (5M)

**Heap structure (1-indexed):**
- A(1)'s children: B(2), C(3)
- B(2)'s children: D(4), E(5)
- C(3)'s children: F(6), G(7)
- D(4)'s children: H(8), I(9)
- E(5)'s children: J(10)
- F, G, H, I, J are leaves.

**Heap property:** parent ≤ both children.

### (a) Smallest integer — possible items
**Answer:** **A** (only — it's the root, must be smallest).

### (b) Third smallest integer — possible items
**Reasoning:**
- 1st smallest is A (root).
- 2nd smallest must be a direct child of A: **B or C**.
- 3rd smallest:
  - If 2nd is B: 3rd is min(C, D, E) → could be **C, D, or E**.
  - If 2nd is C: 3rd is min(B, F, G) → could be **B, F, or G**.
- Union: **{B, C, D, E, F, G}**

### (c) Largest integer — possible items
**Reasoning:** Largest must be a leaf. Leaves are at indices ⌊n/2⌋+1 to n = indices 6 to 10.
**Answer:** **F, G, H, I, J**

## Q7. Science project committee (4M + 4M)

### (a) Return top n projects in O(|A| + n log |A|)

**Algorithm (5 sentences):**
1. Build a max-heap directly from A using BUILD-MAX-HEAP, with `mi` (score) as the priority key — this takes **O(|A|)** by the standard build-heap analysis.
2. Then, perform `EXTRACT-MAX` exactly n times to retrieve the top n projects with highest scores.
3. Each EXTRACT-MAX costs **O(log |A|)**, so n extractions cost **O(n log |A|)**.
4. Output the registration number `ri` of each extracted project.
5. Total time: **O(|A| + n log |A|)**. Ties are broken arbitrarily based on heap-extraction order.

### (b) Return registration numbers with mi > threshold t

**Algorithm (5 sentences):**
1. Perform a single linear scan over A.
2. For each pair (mi, ri), check if `mi > t`.
3. If yes, output the registration number `ri`.
4. **Time complexity: O(|A|)**, since each element is examined exactly once.
5. **Space complexity: O(k)** for output (or O(1) auxiliary if just streaming output), where k = number of qualifying registrants.

## Q8. Find leaders in an array (6M)

**Idea:** Traverse from RIGHT to LEFT, tracking max seen so far. Element is leader iff it's ≥ that max.

```pseudo
function findLeaders(A):
    n = length(A)
    if n == 0: return []
    
    leaders = empty list
    maxRight = A[n-1]
    append(leaders, A[n-1])      // rightmost is always a leader
    
    for i = n-2 downto 0:
        if A[i] >= maxRight:
            append(leaders, A[i])
            maxRight = A[i]
    
    reverse(leaders)              // restore original left-to-right order
    return leaders
```

**Complexity:** **O(n) time, O(1) auxiliary space** (excluding output).

## Q9. EV Charging shortest path

### (a) m = ∞ → standard Dijkstra (3M)
Run **standard Dijkstra** from Pilani (s) to Goa (d) ignoring charging stations entirely. Output the shortest path and its total length.

### (b) m = 101 miles (3M)
Modify the algorithm: between any two consecutive charging stations along the path, the cumulative weight must be ≤ 101.
**Approach:**
1. Identify all charging stations C ⊆ V.
2. For every pair (u, v) ∈ C × C, compute the shortest path between u and v in G **restricted to** paths whose total weight ≤ 101 (use BFS-like exploration capping distance).
3. Build a **supergraph** H with vertices = C and edge weight = computed shortest distance (or ∞ if none ≤ 101).
4. Run Dijkstra on H from s to d.
5. Output the path (expanded back into original vertices).

### (c) Using Dijkstra with augmented state (4M)
**Idea:** Augment the state to track remaining fuel.

**Algorithm:**
- Define state = (current_vertex, miles_since_last_charge).
- Run Dijkstra on this state space:
  - From state (u, f), edge to neighbor v with weight w(u,v) yields:
    - New_f = (v ∈ C) ? 0 : f + w(u,v).
    - Transition is valid only if New_f ≤ m (= 101).
    - Cost of transition = w(u,v).
- Source state: (s, 0). Goal: any (d, *).
- Output shortest cumulative weight from (s,0) to (d, *).

**Complexity:** O((V·m + E·m) log(V·m)) in the worst case.

## Q10. Spiral order traversal — findSpiral (8M)

**Idea:** Use **two stacks** to alternate direction. One stack pops children L-to-R, the other R-to-L.

```c
#include <stdlib.h>

// Assume Stack ADT with push, pop, isEmpty available.
int* findSpiral(Node *root) {
    if (root == NULL) return NULL;
    
    // Allocate result array (assume at most some max size, or count nodes first)
    int *result = (int*) malloc(MAX_NODES * sizeof(int));
    int idx = 0;
    
    Stack *s1 = createStack();   // pops in normal direction (LTR for current level)
    Stack *s2 = createStack();   // pops in reverse direction (RTL for current level)
    
    push(s1, root);
    
    while (!isEmpty(s1) || !isEmpty(s2)) {
        // Process s1: LTR
        while (!isEmpty(s1)) {
            Node *t = pop(s1);
            result[idx++] = t->data;
            // For next level (will be reversed), push right first then left into s2
            if (t->right) push(s2, t->right);
            if (t->left)  push(s2, t->left);
        }
        // Process s2: RTL
        while (!isEmpty(s2)) {
            Node *t = pop(s2);
            result[idx++] = t->data;
            // For next level (back to LTR), push left first then right into s1
            if (t->left)  push(s1, t->left);
            if (t->right) push(s1, t->right);
        }
    }
    
    return result;
}
```

**Trace for given tree (root=1, level2: 2,3, level3: 7,6,5,4 from L to R):**
- Start: s1=[1].
- Pop 1 → result=[1]. Push 1's right (3) to s2, then left (2). s2=[3,2] (top=2).
- Pop 2 → result=[1,2]. Push 2's left(7) and right(6) to s1. s1=[7,6] (top=6).
- Pop 3 → result=[1,2,3]. Push 3's left(5) and right(4) to s1. s1=[7,6,5,4] (top=4).
- Pop 4,5,6,7 from s1 → result=[1,2,3,4,5,6,7] ✓

**Complexity:** O(N) time, O(N) auxiliary space.

---

# 🔥 EXAM-READY KEY PATTERNS (DRILLED FROM BOTH PAPERS)

## Pattern 1: Graph Traversal Cheat Sheet
| Task | Traversal | Why |
|---|---|---|
| Bipartite check | **BFS** | Level-based 2-coloring |
| Strong connectivity | **DFS** (×2: G and G^R) | Reachability |
| Cycle detection | **DFS** | Back edge = cycle |
| Planarity testing | **DFS** | Hopcroft-Tarjan algorithm |
| Topological sort | **DFS** (or Kahn's BFS) | Post-order reverse |
| Shortest unweighted path | **BFS** | Level = distance |
| Shortest weighted path (≥0) | **Dijkstra** | Greedy + relaxation |
| Shortest weighted path (negative ok) | **Bellman-Ford** | DP-based |
| All-pairs shortest paths | **Floyd-Warshall O(V³)** | Dense graphs |

## Pattern 2: MST Algorithms — When to Use Which
| Algorithm | Best for | Data Structure |
|---|---|---|
| **Kruskal** | Sparse graphs, edges pre-sorted | Min-heap + Union-Find |
| **Prim** | Dense graphs (with adj matrix → O(V²)) | Priority queue |
| **Borůvka** | Parallel/multi-threaded MST | Per-component min edge |

## Pattern 3: Sorting Recurrences (memorize!)
| Algorithm | Recurrence | Complexity |
|---|---|---|
| Merge sort (standard) | T(n) = 2T(n/2) + Θ(n) | Θ(n log n) |
| Merge sort (in-place) | T(n) = 2T(n/2) + Θ(n²) | **Θ(n²)** |
| Quicksort best | T(n) = 2T(n/2) + Θ(n) | Θ(n log n) |
| Quicksort worst | T(n) = T(n−1) + Θ(n) | Θ(n²) |
| Heap sort | — | Θ(n log n) always |
| Binary search | T(n) = T(n/2) + Θ(1) | Θ(log n) |

## Pattern 4: Heap Properties — Quick Facts
- **Smallest in min-heap:** root only.
- **2nd smallest in min-heap:** one of root's children.
- **3rd smallest in min-heap:** {2 root's children, 2 grandchildren of 2nd-smallest} ⇒ 4 candidates but typically expressed as set of root's children's children.
- **Largest in min-heap:** any leaf (indices ⌊n/2⌋+1 to n).
- **Build-heap:** O(n) NOT O(n log n).
- **Max difference between leaf depths:** **1** (nearly complete binary tree).

## Pattern 5: BST Operations Cheat Sheet
- **Reconstruct from preorder + inorder:** unique ✓
- **Reconstruct from postorder + inorder:** unique ✓
- **Reconstruct from preorder + postorder:** ✗ (general tree); ✓ for full binary tree.
- **Reconstruct BST from preorder alone:** ✓ (in-order = sorted preorder).
- **In-order of BST:** sorted ascending.
- **Insertion order for balanced AVL (no rotations):** insert medians recursively.

## Pattern 6: Hash, Stack, Queue Quick Facts
- **Cycle detection in LL:** Floyd's Tortoise-Hare (O(n) time, O(1) space).
- **Stack from queues:** 2 queues required.
- **Queue from stacks:** 2 stacks required.
- **LIFO = Stack; FIFO = Queue.**
- **Stacks support LIFO; queues support FIFO.**

## Pattern 7: Common Q-Types in This Exam (predict from past papers!)

| Type | Expected Marks | Approach |
|---|---|---|
| 1-line fill-in (closed) | 1M each | Quick term recognition |
| Trace DFS/BFS on graph | 3M | Step-by-step with smallest-edge tiebreak |
| Apply Prim/Kruskal | 3-5M | Track edges added in order |
| Apply Dijkstra | 4M | Table of D[v] per iteration |
| Build Huffman code | 6M | Merge two smallest repeatedly |
| Recurrence for sort/recursion | 1M | Match against standard list |
| Solve recurrence (Master) | 4M | a, b, f(n), compare to n^(log_b a) |
| BST recursive code (mirror, isBST) | 5-6M | Recurse left/right, base case NULL |
| In-place algorithm under constraints | 6-10M | Multi-pass or clever pointer manipulation |
| Range query / BST search | 12M | Bounded recursion + boundary analysis |
| Pseudocode for problem solving | 6-8M | Choose right ADT (stack/heap/queue) |

---

# 🚨 EASY-TO-FORGET FACTS (TATTOO THESE TO YOUR BRAIN)

1. **In-place merge sort = Θ(n²)** (because in-place merge is Θ(n²)).
2. **DFS on adjacency matrix = O(V²)**, not O(V+E).
3. **BFS solves shortest path on UNWEIGHTED graphs** in O(V+E).
4. **Dijkstra fails on negative edges** (counterexample: u → v with weight 5, v → w with weight −10).
5. **Borůvka is parallel-friendly** because each component independently finds its min edge.
6. **Kruskal needs Union-Find** to be O(E log V); without it → O(VE).
7. **Heap data structure ≠ heap memory segment.** (Same word, different concepts.)
8. **A leaf in min-heap can be the largest;** non-leaves cannot.
9. **For BST: preorder uniquely determines the tree.** (Because in-order = sorted preorder.)
10. **For full binary tree: preorder + postorder uniquely determines** the tree. (Not for general BT.)
11. **Floyd's Tortoise-Hare:** fastest cycle detection in LL — O(n) time, O(1) space.
12. **2 queues = stack; 2 stacks = queue.**
13. **AVL balanced insertion order:** 4, 2, 6, 1, 3, 5, 7 (median first, then median of halves).
14. **Quicksort fails on LL** because no random access + can't do Hoare partition without reverse traversal.
15. **DLL enables in-place quicksort** with O(1) aux space (two-pointer from both ends).
16. **B-tree min keys = 2t^h − 1; max keys = (2t)^(h+1) − 1.**
17. **Search in B-tree with binary search inside = O(log n).** (log_t n × log t = log n.)
18. **Asymptotic analysis fails for small n** because constants dominate.
19. **Adjacency list = sparse; Adjacency matrix = dense.**
20. **Priority Queue (ADT) is implemented by Heap (DS).** Not the same.

---

# 🎯 STRATEGIC TIPS FOR YOUR EXAM

## Closed Book (~80M)

**Time allocation (assuming 2h):**
- MSQ + 1M fill-ins: **~25 min** (1 min each)
- Short answers (2-3M): **~30 min**
- Proofs/algorithms (5-6M): **~40 min**
- Problem solving (>6M): **~25 min**

**Pitfalls to avoid:**
- For "complexity" questions, always specify whether average/worst/best.
- For graph traversal questions, **always trace step-by-step** with a table.
- For recurrences, **state the case of Master Theorem** you're using.
- For sorting, **always check stable/in-place/best-worst**.
- For "which traversal" questions, justify in **one tight line**.

## Open Book (~40M)

**Time allocation (~60 min):**
- Modeling questions: identify the abstract structure first (graph? BST? heap?).
- Algorithm design: **write English steps first**, then pseudocode if asked.
- Always state **time and space complexity** at the end.

**Pitfalls:**
- "Suboptimal solutions not credited" → always optimize.
- "Pseudocode only" → don't write C-style with malloc; use simple `function ... :` style.
- Don't forget edge cases (empty input, single element, k > n, etc.).

---

# ✅ FINAL READINESS CHECKLIST

Before the exam, make sure you can answer these from memory (no notes):

- [ ] State and apply **Master Theorem** to: T(n) = 2T(n/2) + n, T(n) = 2T(n/2) + n², T(n) = 4T(n/2) + n².
- [ ] Trace **DFS, BFS, Dijkstra, Prim, Kruskal** on any 6-node weighted graph.
- [ ] Build a **Huffman code** for any 6-character frequency table.
- [ ] Write recursive code for: **tree mirror, isBST, in-order traversal**.
- [ ] List the **5 properties of a Red-Black tree**.
- [ ] Explain **why Dijkstra fails on negative weights** (counterexample).
- [ ] Compare **Kruskal, Prim, Borůvka** for parallel use.
- [ ] State complexities of **all comparison and non-comparison sorts**.
- [ ] Explain **two-stack approach** for spiral order traversal.
- [ ] Solve "**k-th smallest in BST**" and "**find all in range [L,U]**".
- [ ] Reconstruct binary tree from **inorder + preorder/postorder**.
- [ ] Implement **Floyd's cycle detection** in linked list.
- [ ] Differentiate **priority queue (ADT) vs heap (DS)** in one sentence.
- [ ] State **min/max keys in a B-tree** of degree t, height h.
- [ ] Explain **why heap sort needs O(1) array indexing** (and fails on LL).

---

🎓 **Good luck — you've got this.** Repeat: *"Search before answering, justify with complexity, beware of edge cases."*
