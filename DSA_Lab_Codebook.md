# DSA LAB CODEBOOK + EXECUTION MANUAL — CS F211
**Target:** Zero surprises in the lab exam. Every snippet here is in **C** (the language used in your PYQ + lab sheets).
**Use:** Skim Section 7 the morning of the exam. Section 1 is your reference. Section 3 has full solutions to unsolved lab problems.

---

## SECTION 0 — FULL COVERAGE MATRIX

| # | Topic | Syllabus | Lab Sheet | PYQ | Importance |
|---|-------|:-:|:-:|:-:|:-:|
| 1 | Insertion Sort + Analysis | ✅ | ✅ | ✅ (Apr-25) | 🔴 CRITICAL |
| 2 | Prefix Sum | ✅ | — | — | 🟡 MED |
| 3 | Unsorted/Sorted Arrays — search/insert/delete | ✅ | ✅ | ✅ | 🔴 CRITICAL |
| 4 | Singly Linked List (all ops) | ✅ | ✅ (Deque LL, BST-of-LL, WordBuckets) | — | 🔴 CRITICAL |
| 5 | Doubly Linked List | ✅ | ✅ (linked_deque) | — | 🔴 CRITICAL |
| 6 | Circular LL + Cycle Detection | ✅ | — | — | 🟡 MED |
| 7 | Stack ADT (array + LL) | ✅ | — | — | 🟢 LIKELY |
| 8 | Queue / Circular Queue | ✅ | — | — | 🟢 LIKELY |
| 9 | Deque ADT (linked + array) | ✅ | ✅ (Round Robin) | — | 🔴 CRITICAL |
| 10 | Merge Sort (recursive + iterative) | ✅ | ✅ (WordBuckets — iterative) | — | 🔴 CRITICAL |
| 11 | Quick Sort + pivots | ✅ | — | — | 🟡 MED |
| 12 | Binary Search | ✅ | ✅ (Family-O(log n) lookup) | — | 🔴 CRITICAL |
| 13 | Bucket Sort, Radix Sort | ✅ | — | — | 🟡 MED |
| 14 | Hashing (chaining + open addressing) | ✅ | ✅ (PYQ linear probing) | ✅ | 🔴 CRITICAL |
| 15 | Bloom Filter | ✅ | — | — | 🟢 LOW |
| 16 | Trees + traversals | ✅ | ✅ (BST-of-LL inorder) | — | 🔴 CRITICAL |
| 17 | BST — search/insert/delete/successor | ✅ | ✅ (BST-of-LL) | — | 🔴 CRITICAL |
| 18 | AVL — rotations | ✅ | — | — | 🟡 MED |
| 19 | 2-4 / B-Trees | ✅ | — | — | 🟢 LOW |
| 20 | Heap / Priority Queue + Heap Sort | ✅ | — | — | 🟡 MED |
| 21 | Tries (std, compressed, suffix) | ✅ | — | — | 🟢 LOW |
| 22 | Huffman | ✅ | — | — | 🟢 LOW |
| 23 | Graph rep + BFS + DFS | ✅ | — | — | 🟡 MED |
| 24 | File I/O + dynamic alloc | — | ✅ | ✅ | 🔴 CRITICAL |
| 25 | Frequency counter (hash by index) | — | ✅ (Supermarket O(1) max) | — | 🔴 CRITICAL |
| 26 | Array-of-LinkedLists bucket pattern | — | ✅ (WordBuckets) | — | 🔴 CRITICAL |

**Verdict:** The lab consistently tests **file I/O + a data-structure-of-data-structures + a sort + a query**. The PYQ confirms this. Memorize the patterns flagged 🔴.

---

## SECTION 1 — COMPLETE CODEBOOK

### 1.1 STANDARD HEADERS & UTILITIES (always paste first)

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <limits.h>

// safe malloc — never forget to check
#define NEW(T) ((T*)malloc(sizeof(T)))
#define NEWARR(T,n) ((T*)malloc(sizeof(T)*(n)))
#define CHECK(p) do { if(!(p)){ fprintf(stderr,"alloc failed\n"); exit(1);} } while(0)
```

---

### 1.2 ARRAYS

#### 1.2.1 Traversal / print
```c
void print_arr(int a[], int n) {
    for (int i = 0; i < n; i++) printf("%d ", a[i]);
    printf("\n");
}
```

#### 1.2.2 Insert at index `pos` in array of size `n` (capacity ≥ n+1)
```c
void insert_at(int a[], int *n, int pos, int val) {
    for (int i = *n; i > pos; i--) a[i] = a[i-1];
    a[pos] = val;
    (*n)++;
}
```

#### 1.2.3 Delete at index `pos`
```c
void delete_at(int a[], int *n, int pos) {
    for (int i = pos; i < *n - 1; i++) a[i] = a[i+1];
    (*n)--;
}
```

#### 1.2.4 Prefix sum
```c
// prefix[i] = a[0] + a[1] + ... + a[i]
void prefix_sum(int a[], int p[], int n) {
    if (n == 0) return;
    p[0] = a[0];
    for (int i = 1; i < n; i++) p[i] = p[i-1] + a[i];
}
// Range sum a[l..r] = p[r] - (l>0 ? p[l-1] : 0)
```
**When:** Repeated range-sum queries. **Time:** O(n) build, O(1) query.

#### 1.2.5 Max / Min / Second-max
```c
int find_max(int a[], int n) {
    int mx = a[0];
    for (int i = 1; i < n; i++) if (a[i] > mx) mx = a[i];
    return mx;
}
```

#### 1.2.6 Dynamic array — **grow on demand** (PYQ pattern!)
```c
// Used in PYQ: start at 50, grow by 30 every time it fills.
typedef struct {
    int *data;
    int size;       // current count
    int capacity;   // allocated slots
} DynArr;

DynArr* da_create(int initial_cap) {
    DynArr *d = NEW(DynArr); CHECK(d);
    d->data = NEWARR(int, initial_cap); CHECK(d->data);
    d->size = 0;
    d->capacity = initial_cap;
    return d;
}
void da_push(DynArr *d, int val) {
    if (d->size == d->capacity) {
        d->capacity += 30;                              // PYQ uses block of 30
        d->data = realloc(d->data, sizeof(int)*d->capacity);
        CHECK(d->data);
    }
    d->data[d->size++] = val;
}
void da_free(DynArr *d) { free(d->data); free(d); }
```
**Time:** Amortized O(1) per push.

---

### 1.3 STRINGS

#### 1.3.1 Length, copy, compare (when banned from string.h)
```c
int my_strlen(const char *s) { int i=0; while(s[i]) i++; return i; }
void my_strcpy(char *dst, const char *src) { while((*dst++ = *src++)); }
int  my_strcmp(const char *a, const char *b) {
    while (*a && *a == *b) { a++; b++; }
    return (unsigned char)*a - (unsigned char)*b;
}
```

#### 1.3.2 Palindrome check
```c
int is_palindrome(const char *s) {
    int l = 0, r = (int)strlen(s) - 1;
    while (l < r) {
        if (s[l] != s[r]) return 0;
        l++; r--;
    }
    return 1;
}
```

#### 1.3.3 Frequency count (lowercase letters)
```c
void freq_lower(const char *s, int f[26]) {
    for (int i = 0; i < 26; i++) f[i] = 0;
    for (int i = 0; s[i]; i++)
        if (s[i] >= 'a' && s[i] <= 'z') f[s[i]-'a']++;
}
```

#### 1.3.4 Substring extract — used for PYQ BITS_ID (chars 5-8, 9-12)
```c
// Extract chars [from..to] inclusive (1-indexed) from s into out
// PYQ BITS_ID: branch = chars 5..8, roll = chars 9..12
void substr_1based(const char *s, int from, int to, char *out) {
    int j = 0;
    for (int i = from - 1; i <= to - 1; i++) out[j++] = s[i];
    out[j] = '\0';
}
// Roll number as integer:
int roll_of(const char *bits_id) {
    char buf[8]; substr_1based(bits_id, 9, 12, buf);
    return atoi(buf);
}
```

---

### 1.4 LINKED LISTS — **MASTER THIS, IT IS EVERYWHERE**

#### 1.4.1 Singly Linked List — node + ops

```c
typedef struct Node {
    int data;
    struct Node *next;
} Node;

Node* new_node(int x) {
    Node *n = NEW(Node); CHECK(n);
    n->data = x; n->next = NULL;
    return n;
}

// Insert at HEAD — O(1)
Node* push_front(Node *head, int x) {
    Node *n = new_node(x);
    n->next = head;
    return n;                         // new head
}

// Insert at TAIL — O(n)  (use a tail pointer to make O(1))
Node* push_back(Node *head, int x) {
    Node *n = new_node(x);
    if (!head) return n;
    Node *c = head; while (c->next) c = c->next;
    c->next = n;
    return head;
}

// Insert at position pos (0-indexed)
Node* insert_at_pos(Node *head, int pos, int x) {
    if (pos == 0) return push_front(head, x);
    Node *c = head;
    for (int i = 0; i < pos - 1 && c; i++) c = c->next;
    if (!c) return head;              // out of range
    Node *n = new_node(x);
    n->next = c->next;
    c->next = n;
    return head;
}

// Delete first occurrence of value x
Node* delete_value(Node *head, int x) {
    if (!head) return NULL;
    if (head->data == x) { Node *t = head->next; free(head); return t; }
    Node *c = head;
    while (c->next && c->next->data != x) c = c->next;
    if (c->next) { Node *t = c->next; c->next = t->next; free(t); }
    return head;
}

// Search — returns node or NULL
Node* find(Node *head, int x) {
    for (Node *c = head; c; c = c->next) if (c->data == x) return c;
    return NULL;
}

// Length
int length(Node *head) {
    int n = 0; for (Node *c = head; c; c = c->next) n++; return n;
}

// Print
void print_list(Node *head) {
    for (Node *c = head; c; c = c->next) printf("%d ", c->data);
    printf("\n");
}

// Free entire list
void free_list(Node *head) {
    while (head) { Node *t = head; head = head->next; free(t); }
}
```

#### 1.4.2 Reverse a linked list — iterative (memorize cold)
```c
Node* reverse(Node *head) {
    Node *prev = NULL, *cur = head, *nxt;
    while (cur) {
        nxt = cur->next;
        cur->next = prev;
        prev = cur;
        cur = nxt;
    }
    return prev;
}
```

#### 1.4.3 Find middle (slow/fast pointer)
```c
Node* middle(Node *head) {
    Node *slow = head, *fast = head;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next; }
    return slow;
}
```

#### 1.4.4 Detect cycle — Floyd's algorithm
```c
int has_cycle(Node *head) {
    Node *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next; fast = fast->next->next;
        if (slow == fast) return 1;
    }
    return 0;
}
```

#### 1.4.5 **Sort a linked list — Insertion sort (lab-favourite, no extra mem)**
```c
Node* sorted_insert(Node *head, Node *n) {
    if (!head || head->data >= n->data) {
        n->next = head; return n;
    }
    Node *c = head;
    while (c->next && c->next->data < n->data) c = c->next;
    n->next = c->next;
    c->next = n;
    return head;
}
Node* insertion_sort_ll(Node *head) {
    Node *sorted = NULL, *c = head;
    while (c) {
        Node *nxt = c->next;
        c->next = NULL;
        sorted = sorted_insert(sorted, c);
        c = nxt;
    }
    return sorted;
}
```

#### 1.4.6 **Merge sort on linked list — RECURSIVE (heavy favourite)**
```c
Node* merge_two(Node *a, Node *b) {
    Node dummy; dummy.next = NULL;
    Node *t = &dummy;
    while (a && b) {
        if (a->data <= b->data) { t->next = a; a = a->next; }
        else                    { t->next = b; b = b->next; }
        t = t->next;
    }
    t->next = a ? a : b;
    return dummy.next;
}
Node* split_half(Node *head) {                  // returns 2nd half head
    Node *slow = head, *fast = head->next;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next; }
    Node *second = slow->next;
    slow->next = NULL;
    return second;
}
Node* merge_sort_ll(Node *head) {
    if (!head || !head->next) return head;
    Node *b = split_half(head);
    return merge_two(merge_sort_ll(head), merge_sort_ll(b));
}
```

#### 1.4.7 **Iterative merge sort on linked list (WordBuckets Q6 — required!)**
Idea: For run-size = 1, 2, 4, 8, …, repeatedly merge adjacent runs.
```c
int ll_len(Node *h){ int n=0; while(h){n++; h=h->next;} return n; }

// Detach first k nodes from h; return that head; *rest receives rest
Node* split_k(Node *h, int k, Node **rest) {
    if (!h) { *rest = NULL; return NULL; }
    Node *c = h;
    for (int i = 1; i < k && c->next; i++) c = c->next;
    *rest = c->next;
    c->next = NULL;
    return h;
}
Node* merge_sort_iter(Node *head) {
    int n = ll_len(head);
    if (n < 2) return head;
    Node dummy; dummy.next = head;
    for (int sz = 1; sz < n; sz *= 2) {
        Node *prev = &dummy, *cur = dummy.next;
        while (cur) {
            Node *left = cur, *right, *rest;
            right = split_k(left, sz, &rest);          // left = sz nodes, rest=...
            // 'right' currently equals 'left' (we used same name) — fix:
            // re-do correctly below
            (void)right;
            // proper iterative merge sort:
            break;
        }
        // (simpler correct version below)
        break;
    }
    // ---- USE THIS CORRECT VERSION INSTEAD ----
    return head;            // placeholder; see correct version next block
}
```
**Use this clean correct version (memorize this one):**
```c
// CORRECT iterative merge sort for singly linked list
Node* split_first_k(Node *h, int k) {
    // Detach first k nodes; return remainder head; modify h's last node ->next=NULL
    while (--k && h) h = h->next;
    if (!h) return NULL;
    Node *rest = h->next;
    h->next = NULL;
    return rest;
}
Node* merge_sort_iter_correct(Node *head) {
    int n = ll_len(head);
    if (n < 2) return head;
    Node dummy; dummy.next = head;
    for (int sz = 1; sz < n; sz *= 2) {
        Node *tail = &dummy;
        Node *cur  = dummy.next;
        while (cur) {
            Node *left  = cur;
            Node *right = split_first_k(left, sz);   // left has ≤ sz, right rest
            cur         = split_first_k(right, sz);  // right has ≤ sz, cur rest
            tail->next  = merge_two(left, right);
            while (tail->next) tail = tail->next;
        }
    }
    return dummy.next;
}
```
**Time:** O(n log n). **Space:** O(1) extra (only the merging step uses O(1) pointers).

#### 1.4.8 Doubly Linked List (DLL) — full kit
```c
typedef struct DNode {
    int data;
    struct DNode *prev, *next;
} DNode;

DNode* dnew(int x) {
    DNode *n = NEW(DNode); CHECK(n);
    n->data = x; n->prev = n->next = NULL;
    return n;
}

// Insert front
void dll_push_front(DNode **head, int x) {
    DNode *n = dnew(x);
    n->next = *head;
    if (*head) (*head)->prev = n;
    *head = n;
}

// Insert back (track tail for O(1))
void dll_push_back(DNode **head, DNode **tail, int x) {
    DNode *n = dnew(x);
    n->prev = *tail;
    if (*tail) (*tail)->next = n; else *head = n;
    *tail = n;
}

// Remove a known node (O(1))
void dll_remove(DNode **head, DNode **tail, DNode *n) {
    if (n->prev) n->prev->next = n->next; else *head = n->next;
    if (n->next) n->next->prev = n->prev; else *tail = n->prev;
    free(n);
}
```

#### 1.4.9 Circular Linked List — basic insert + traverse-once
```c
// Maintains tail pointer; head = tail->next
Node* cll_insert_back(Node *tail, int x) {
    Node *n = new_node(x);
    if (!tail) { n->next = n; return n; }
    n->next = tail->next;
    tail->next = n;
    return n;
}
void cll_print(Node *tail) {
    if (!tail) return;
    Node *c = tail->next;
    do { printf("%d ", c->data); c = c->next; } while (c != tail->next);
    printf("\n");
}
```

---

### 1.5 STACK ADT

#### 1.5.1 Array-backed stack
```c
#define SMAX 1000
typedef struct { int a[SMAX]; int top; } Stack;

void s_init(Stack *s) { s->top = -1; }
int  s_empty(Stack *s){ return s->top == -1; }
int  s_full(Stack *s) { return s->top == SMAX - 1; }
void s_push(Stack *s, int x) { if (!s_full(s))  s->a[++s->top] = x; }
int  s_pop (Stack *s)        { return s_empty(s) ? -1 : s->a[s->top--]; }
int  s_peek(Stack *s)        { return s_empty(s) ? -1 : s->a[s->top]; }
```

#### 1.5.2 Linked-list stack
```c
// reuse Node from 1.4.1
typedef struct { Node *top; } LStack;
void ls_init(LStack *s){ s->top=NULL; }
int  ls_empty(LStack *s){ return s->top==NULL; }
void ls_push(LStack *s,int x){ Node *n=new_node(x); n->next=s->top; s->top=n; }
int  ls_pop(LStack *s){ if(!s->top) return -1; Node *t=s->top; int v=t->data; s->top=t->next; free(t); return v; }
int  ls_peek(LStack *s){ return s->top? s->top->data : -1; }
```

#### 1.5.3 Application — balanced parentheses
```c
int balanced(const char *s) {
    Stack st; s_init(&st);
    for (int i = 0; s[i]; i++) {
        char c = s[i];
        if (c=='('||c=='['||c=='{') s_push(&st, c);
        else if (c==')'||c==']'||c=='}') {
            if (s_empty(&st)) return 0;
            char t = (char)s_pop(&st);
            if ((c==')'&&t!='(')||(c==']'&&t!='[')||(c=='}'&&t!='{')) return 0;
        }
    }
    return s_empty(&st);
}
```

#### 1.5.4 Application — span (stock span / nearest greater)
```c
// span[i] = i - index of previous greater element (or -1)
void span(int p[], int n, int sp[]) {
    Stack st; s_init(&st);
    for (int i = 0; i < n; i++) {
        while (!s_empty(&st) && p[st.a[st.top]] <= p[i]) s_pop(&st);
        sp[i] = s_empty(&st) ? (i + 1) : (i - st.a[st.top]);
        s_push(&st, i);
    }
}
```

---

### 1.6 QUEUE ADT

#### 1.6.1 Circular array queue
```c
#define QMAX 1000
typedef struct { int a[QMAX]; int front, rear, sz; } Queue;
void q_init(Queue *q){ q->front=0; q->rear=-1; q->sz=0; }
int  q_empty(Queue *q){ return q->sz==0; }
int  q_full(Queue *q){ return q->sz==QMAX; }
void q_enq(Queue *q,int x){ if(q_full(q)) return; q->rear=(q->rear+1)%QMAX; q->a[q->rear]=x; q->sz++; }
int  q_deq(Queue *q){ if(q_empty(q)) return -1; int v=q->a[q->front]; q->front=(q->front+1)%QMAX; q->sz--; return v; }
int  q_front(Queue *q){ return q_empty(q)? -1 : q->a[q->front]; }
```

#### 1.6.2 Linked-list queue
```c
typedef struct { Node *front, *rear; int sz; } LQueue;
void lq_init(LQueue *q){ q->front=q->rear=NULL; q->sz=0; }
int  lq_empty(LQueue *q){ return q->sz==0; }
void lq_enq(LQueue *q,int x){
    Node *n = new_node(x);
    if (!q->rear) q->front = q->rear = n;
    else { q->rear->next = n; q->rear = n; }
    q->sz++;
}
int lq_deq(LQueue *q){
    if (!q->front) return -1;
    Node *t = q->front; int v = t->data;
    q->front = t->next; if (!q->front) q->rear = NULL;
    free(t); q->sz--; return v;
}
```

---

### 1.7 DEQUE ADT — **lab-required (Round Robin scheduling)**

#### 1.7.1 Linked Deque (DLL-backed) — O(1) on both ends
```c
typedef struct LinkedDeque {
    DNode *front, *rear;
    int size;
} LinkedDeque;

LinkedDeque* ld_create(void) {
    LinkedDeque *d = NEW(LinkedDeque); CHECK(d);
    d->front = d->rear = NULL; d->size = 0;
    return d;
}
int  ld_empty(LinkedDeque *d){ return d->size==0; }
int  ld_size (LinkedDeque *d){ return d->size; }

void ld_push_front(LinkedDeque *d, int x) {
    DNode *n = dnew(x);
    n->next = d->front;
    if (d->front) d->front->prev = n; else d->rear = n;
    d->front = n; d->size++;
}
void ld_push_back(LinkedDeque *d, int x) {
    DNode *n = dnew(x);
    n->prev = d->rear;
    if (d->rear) d->rear->next = n; else d->front = n;
    d->rear = n; d->size++;
}
int ld_pop_front(LinkedDeque *d) {
    if (!d->front) return -1;
    DNode *t = d->front; int v = t->data;
    d->front = t->next;
    if (d->front) d->front->prev = NULL; else d->rear = NULL;
    free(t); d->size--; return v;
}
int ld_pop_back(LinkedDeque *d) {
    if (!d->rear) return -1;
    DNode *t = d->rear; int v = t->data;
    d->rear = t->prev;
    if (d->rear) d->rear->next = NULL; else d->front = NULL;
    free(t); d->size--; return v;
}
```

#### 1.7.2 Array Deque (circular, resizable) — amortized O(1)
```c
#define INITIAL_SIZE_ARRAY_DEQUE 4
typedef struct ArrayDeque {
    int *a;
    int front;            // index of front element
    int size;             // number of elements
    int capacity;
} ArrayDeque;

ArrayDeque* ad_create(void) {
    ArrayDeque *d = NEW(ArrayDeque); CHECK(d);
    d->a = (int*)calloc(INITIAL_SIZE_ARRAY_DEQUE, sizeof(int)); CHECK(d->a);
    d->front = 0; d->size = 0;
    d->capacity = INITIAL_SIZE_ARRAY_DEQUE;
    return d;
}

static void ad_resize(ArrayDeque *d, int newcap) {
    int *nb = (int*)calloc(newcap, sizeof(int)); CHECK(nb);
    for (int i = 0; i < d->size; i++)
        nb[i] = d->a[(d->front + i) % d->capacity];
    free(d->a);
    d->a = nb; d->front = 0; d->capacity = newcap;
}
int ad_empty(ArrayDeque *d){ return d->size==0; }
int ad_size (ArrayDeque *d){ return d->size; }

void ad_push_back(ArrayDeque *d, int x) {
    if (d->size == d->capacity) ad_resize(d, d->capacity * 2);
    int idx = (d->front + d->size) % d->capacity;
    d->a[idx] = x; d->size++;
}
void ad_push_front(ArrayDeque *d, int x) {
    if (d->size == d->capacity) ad_resize(d, d->capacity * 2);
    d->front = (d->front - 1 + d->capacity) % d->capacity;
    d->a[d->front] = x; d->size++;
}
int ad_pop_front(ArrayDeque *d) {
    if (!d->size) return -1;
    int v = d->a[d->front];
    d->a[d->front] = 0;                    // clear (no dangling ints)
    d->front = (d->front + 1) % d->capacity;
    d->size--;
    if (d->capacity > INITIAL_SIZE_ARRAY_DEQUE && d->size < d->capacity / 2)
        ad_resize(d, d->capacity / 2);
    return v;
}
int ad_pop_back(ArrayDeque *d) {
    if (!d->size) return -1;
    int idx = (d->front + d->size - 1) % d->capacity;
    int v = d->a[idx]; d->a[idx] = 0;
    d->size--;
    if (d->capacity > INITIAL_SIZE_ARRAY_DEQUE && d->size < d->capacity / 2)
        ad_resize(d, d->capacity / 2);
    return v;
}
```

> **Common mistake:** forgetting to use `calloc` (so unfilled cells aren't 0), forgetting modulo wrap on `front`, and not halving capacity below `size < capacity/2` *and* `capacity > INITIAL`.

---

### 1.8 RECURSION

#### 1.8.1 Base templates (memorize)
```c
// Factorial
long fact(int n){ return n<=1 ? 1 : n * fact(n-1); }

// Fibonacci (exponential — for show; prefer iterative)
int fib(int n){ return n<2 ? n : fib(n-1)+fib(n-2); }

// Sum of array
int rec_sum(int a[], int n){ return n==0 ? 0 : a[n-1] + rec_sum(a, n-1); }

// Reverse a string in-place
void rev(char *s, int l, int r){
    if (l>=r) return;
    char t=s[l]; s[l]=s[r]; s[r]=t;
    rev(s, l+1, r-1);
}
```

#### 1.8.2 Tail-recursion → iteration
```c
// Tail recursive
long fact_tail(int n, long acc){ return n<=1 ? acc : fact_tail(n-1, acc*n); }
// Equivalent loop
long fact_iter(int n){ long acc=1; while(n>1){ acc*=n; n--; } return acc; }
```

---

### 1.9 SEARCHING

#### 1.9.1 Linear search
```c
int linear_search(int a[], int n, int key){
    for (int i = 0; i < n; i++) if (a[i] == key) return i;
    return -1;
}
```

#### 1.9.2 Binary search — iterative (use this in exam)
```c
int binary_search(int a[], int n, int key){
    int lo = 0, hi = n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;     // overflow-safe
        if (a[mid] == key) return mid;
        else if (a[mid] < key) lo = mid + 1;
        else                   hi = mid - 1;
    }
    return -1;
}
```

#### 1.9.3 Binary search — first occurrence (lower bound)
```c
int lower_bound(int a[], int n, int key){
    int lo = 0, hi = n;                   // [lo, hi)
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < key) lo = mid + 1;
        else              hi = mid;
    }
    return lo;                            // first index with a[i] >= key
}
```

#### 1.9.4 Binary search — last occurrence (upper bound − 1)
```c
int upper_bound(int a[], int n, int key){
    int lo = 0, hi = n;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] <= key) lo = mid + 1;
        else               hi = mid;
    }
    return lo;                            // first index with a[i] > key
}
```

#### 1.9.5 Recursive binary search
```c
int bs_rec(int a[], int lo, int hi, int key){
    if (lo > hi) return -1;
    int m = lo + (hi - lo) / 2;
    if (a[m] == key) return m;
    if (a[m] < key)  return bs_rec(a, m+1, hi, key);
    return bs_rec(a, lo, m-1, key);
}
```

---

### 1.10 SORTING — **all five must be at fingertips**

#### 1.10.1 Bubble Sort
```c
void bubble_sort(int a[], int n){
    for (int i = 0; i < n-1; i++) {
        int swapped = 0;
        for (int j = 0; j < n-1-i; j++) {
            if (a[j] > a[j+1]) {
                int t = a[j]; a[j] = a[j+1]; a[j+1] = t;
                swapped = 1;
            }
        }
        if (!swapped) break;             // optimization
    }
}
```

#### 1.10.2 Selection Sort
```c
void selection_sort(int a[], int n){
    for (int i = 0; i < n-1; i++) {
        int mn = i;
        for (int j = i+1; j < n; j++) if (a[j] < a[mn]) mn = j;
        if (mn != i){ int t=a[i]; a[i]=a[mn]; a[mn]=t; }
    }
}
```

#### 1.10.3 Insertion Sort — **MUST KNOW (PYQ Apr-25!)**
```c
void insertion_sort(int a[], int n){
    for (int i = 1; i < n; i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) { a[j+1] = a[j]; j--; }
        a[j+1] = key;
    }
}
```

#### 1.10.4 Insertion sort on **struct array by a key field** (PYQ Apr-25 ROLL/BRANCH)
```c
typedef struct {
    char bits_id[16];
    char name[64];
    float cgpa;
} Student;

// key extractor: roll number from chars 9..12
static int key_roll(const Student *s){
    char buf[8]; for (int i=0;i<4;i++) buf[i] = s->bits_id[8+i]; buf[4]='\0';
    return atoi(buf);
}
void sort_by_roll(Student arr[], int n){
    for (int i = 1; i < n; i++) {
        Student key = arr[i];
        int kr = key_roll(&key), j = i - 1;
        while (j >= 0 && key_roll(&arr[j]) > kr) {
            arr[j+1] = arr[j]; j--;
        }
        arr[j+1] = key;
    }
}

// key: branch is chars 5..8 — string compare
static void key_branch(const Student *s, char *out){
    for (int i=0;i<4;i++) out[i] = s->bits_id[4+i]; out[4]='\0';
}
void sort_by_branch(Student arr[], int n){
    for (int i = 1; i < n; i++) {
        Student key = arr[i];
        char kb[8], cb[8]; key_branch(&key, kb);
        int j = i - 1;
        key_branch(&arr[j], cb);
        while (j >= 0) {
            key_branch(&arr[j], cb);
            if (strcmp(cb, kb) <= 0) break;
            arr[j+1] = arr[j]; j--;
        }
        arr[j+1] = key;
    }
}
```

#### 1.10.5 Merge Sort (arrays) — recursive
```c
void merge(int a[], int l, int m, int r){
    int n1 = m-l+1, n2 = r-m;
    int *L = NEWARR(int, n1), *R = NEWARR(int, n2);
    for (int i=0;i<n1;i++) L[i]=a[l+i];
    for (int j=0;j<n2;j++) R[j]=a[m+1+j];
    int i=0,j=0,k=l;
    while (i<n1 && j<n2) a[k++] = (L[i]<=R[j]) ? L[i++] : R[j++];
    while (i<n1) a[k++] = L[i++];
    while (j<n2) a[k++] = R[j++];
    free(L); free(R);
}
void merge_sort(int a[], int l, int r){
    if (l >= r) return;
    int m = l + (r - l) / 2;
    merge_sort(a, l, m);
    merge_sort(a, m+1, r);
    merge(a, l, m, r);
}
```

#### 1.10.6 Iterative Merge Sort (arrays)
```c
void merge_sort_iter_arr(int a[], int n){
    for (int sz = 1; sz < n; sz *= 2)
        for (int l = 0; l < n - sz; l += 2*sz) {
            int m = l + sz - 1;
            int r = (l + 2*sz - 1 < n - 1) ? (l + 2*sz - 1) : (n - 1);
            merge(a, l, m, r);
        }
}
```

#### 1.10.7 Quick Sort — Lomuto partition
```c
int partition_lomuto(int a[], int lo, int hi){
    int pivot = a[hi], i = lo - 1;
    for (int j = lo; j < hi; j++)
        if (a[j] <= pivot) {
            i++;
            int t=a[i]; a[i]=a[j]; a[j]=t;
        }
    int t=a[i+1]; a[i+1]=a[hi]; a[hi]=t;
    return i + 1;
}
void quick_sort(int a[], int lo, int hi){
    if (lo < hi) {
        int p = partition_lomuto(a, lo, hi);
        quick_sort(a, lo, p-1);
        quick_sort(a, p+1, hi);
    }
}
```

#### 1.10.8 Quick Sort — randomized pivot
```c
void quick_sort_rand(int a[], int lo, int hi){
    if (lo >= hi) return;
    int r = lo + rand() % (hi - lo + 1);
    int t = a[r]; a[r] = a[hi]; a[hi] = t;     // move pivot to end
    int p = partition_lomuto(a, lo, hi);
    quick_sort_rand(a, lo, p-1);
    quick_sort_rand(a, p+1, hi);
}
```

#### 1.10.9 Bucket Sort (values in [0,1))
```c
// Simple bucket sort for floats in [0,1)
void bucket_sort(float a[], int n){
    Node **B = (Node**)calloc(n, sizeof(Node*));
    for (int i = 0; i < n; i++) {
        int idx = (int)(n * a[i]);
        // insert sorted into B[idx] (insertion-sort style)
        // ... use any sorted-insert; omitted for brevity
        (void)idx;
    }
    // gather
    int k = 0;
    for (int i = 0; i < n; i++) {
        for (Node *c = B[i]; c; c = c->next) a[k++] = c->data; // (data float — adapt type)
    }
    free(B);
}
```

#### 1.10.10 Radix Sort (LSD, base 10, non-negative ints)
```c
int max_val(int a[], int n){ int m=a[0]; for(int i=1;i<n;i++) if(a[i]>m) m=a[i]; return m; }

void counting_by_digit(int a[], int n, int exp){
    int *out = NEWARR(int, n); int cnt[10] = {0};
    for (int i = 0; i < n; i++) cnt[(a[i]/exp)%10]++;
    for (int i = 1; i < 10; i++) cnt[i] += cnt[i-1];
    for (int i = n-1; i >= 0; i--) {
        int d = (a[i]/exp)%10;
        out[--cnt[d]] = a[i];
    }
    for (int i = 0; i < n; i++) a[i] = out[i];
    free(out);
}
void radix_sort(int a[], int n){
    int m = max_val(a, n);
    for (int exp = 1; m / exp > 0; exp *= 10) counting_by_digit(a, n, exp);
}
```

| Algorithm | Best | Avg | Worst | Space | Stable |
|---|---|---|---|---|---|
| Bubble | n | n² | n² | 1 | yes |
| Selection | n² | n² | n² | 1 | no |
| Insertion | n | n² | n² | 1 | yes |
| Merge | n log n | n log n | n log n | n | yes |
| Quick | n log n | n log n | n² | log n | no |
| Heap | n log n | n log n | n log n | 1 | no |
| Radix | nk | nk | nk | n+k | yes |


---

### 1.11 HASHING

#### 1.11.1 Frequency map via direct addressing (when keys are small ints)
```c
// Counts in a[] for values in [0, K)
void freq_count(int a[], int n, int K, int cnt[]){
    for (int i = 0; i < K; i++) cnt[i] = 0;
    for (int i = 0; i < n; i++) cnt[a[i]]++;
}

int has_duplicate(int a[], int n, int K){
    int *c = NEWARR(int, K);
    for (int i = 0; i < K; i++) c[i] = 0;
    for (int i = 0; i < n; i++) {
        if (c[a[i]]) { free(c); return 1; }
        c[a[i]]++;
    }
    free(c); return 0;
}
```

#### 1.11.2 Hash table — separate chaining
```c
#define HMOD 101
typedef struct HEntry { int key; int val; struct HEntry *next; } HEntry;
HEntry* htable[HMOD] = {NULL};

int hf_int(int k){ return ((k % HMOD) + HMOD) % HMOD; }

void ht_put(int k, int v){
    int i = hf_int(k);
    for (HEntry *c = htable[i]; c; c = c->next)
        if (c->key == k) { c->val = v; return; }
    HEntry *e = NEW(HEntry); e->key = k; e->val = v;
    e->next = htable[i]; htable[i] = e;
}
int ht_get(int k, int *out){
    int i = hf_int(k);
    for (HEntry *c = htable[i]; c; c = c->next)
        if (c->key == k){ *out = c->val; return 1; }
    return 0;
}
void ht_del(int k){
    int i = hf_int(k);
    HEntry *p = NULL, *c = htable[i];
    while (c && c->key != k) { p = c; c = c->next; }
    if (!c) return;
    if (p) p->next = c->next; else htable[i] = c->next;
    free(c);
}
```

#### 1.11.3 Hash table — open addressing + LINEAR PROBING (PYQ Apr-25 task!)
```c
#define HASH_TABLE_SIZE 101
typedef struct {
    char bits_id[16];
    char name[64];
    float cgpa;
    int  occupied;          // 1 if slot used, 0 otherwise
    int  deleted;           // for tombstones (optional)
} Slot;

Slot table[HASH_TABLE_SIZE];

// PYQ-prescribed hash: sum of ASCII values mod HASH_TABLE_SIZE
int hash_function(char BITS_ID[]){
    int sum = 0;
    for (int i = 0; i < 13; i++) sum += (unsigned char)BITS_ID[i];
    return sum % HASH_TABLE_SIZE;
}

void insert_into_hash_table(Student student){
    int idx = hash_function(student.bits_id);
    int start = idx;
    while (table[idx].occupied) {
        idx = (idx + 1) % HASH_TABLE_SIZE;          // LINEAR PROBING
        if (idx == start) return;                    // table full
    }
    strcpy(table[idx].bits_id, student.bits_id);
    strcpy(table[idx].name,    student.name);
    table[idx].cgpa     = student.cgpa;
    table[idx].occupied = 1;
}
Slot* search_hash(char BITS_ID[]){
    int idx = hash_function(BITS_ID), start = idx;
    while (table[idx].occupied || table[idx].deleted) {
        if (table[idx].occupied && strcmp(table[idx].bits_id, BITS_ID) == 0)
            return &table[idx];
        idx = (idx + 1) % HASH_TABLE_SIZE;
        if (idx == start) break;
    }
    return NULL;
}
```

#### 1.11.4 Quadratic probing
```c
// idx_i = (h(k) + i*i) % M
int probe_quadratic(char *key, int M){
    int h = hash_function(key);
    for (int i = 0; i < M; i++) {
        int idx = (h + i*i) % M;
        if (!table[idx].occupied) return idx;
    }
    return -1;
}
```

#### 1.11.5 Double hashing
```c
// h2 must be nonzero & coprime to M; e.g. M prime → h2 = 1 + (k % (M-1))
int double_hash(int k, int i, int M){
    int h1 = ((k % M) + M) % M;
    int h2 = 1 + (((k % (M-1)) + (M-1)) % (M-1));
    return (h1 + i * h2) % M;
}
```

#### 1.11.6 Polynomial string hash (good for strings)
```c
unsigned long poly_hash(const char *s){
    unsigned long h = 0;
    const unsigned long P = 31, M = 1000000007UL;
    for (int i = 0; s[i]; i++) h = (h * P + (unsigned char)s[i]) % M;
    return h;
}
```

---

### 1.12 BLOOM FILTER (light coverage)
```c
#define BF_BITS 1024
unsigned char bf[BF_BITS/8];

unsigned int bf_h1(const char *s){ unsigned h=0; for(;*s;s++) h = h*31 + (unsigned char)*s; return h % BF_BITS; }
unsigned int bf_h2(const char *s){ unsigned h=0; for(;*s;s++) h = h*131 + (unsigned char)*s; return h % BF_BITS; }
unsigned int bf_h3(const char *s){ unsigned h=0; for(;*s;s++) h = h*1313 + (unsigned char)*s; return h % BF_BITS; }

void bf_set(int b){ bf[b/8] |= (1 << (b%8)); }
int  bf_get(int b){ return (bf[b/8] >> (b%8)) & 1; }
void bf_add(const char *s){ bf_set(bf_h1(s)); bf_set(bf_h2(s)); bf_set(bf_h3(s)); }
int  bf_might_contain(const char *s){ return bf_get(bf_h1(s)) && bf_get(bf_h2(s)) && bf_get(bf_h3(s)); }
```

---

### 1.13 TREES — Binary Trees & Traversals

#### 1.13.1 Node definition
```c
typedef struct TNode {
    int data;
    struct TNode *left, *right;
} TNode;

TNode* tnew(int x){
    TNode *n = NEW(TNode); CHECK(n);
    n->data = x; n->left = n->right = NULL; return n;
}
```

#### 1.13.2 Traversals — recursive
```c
void inorder (TNode *r){ if(!r) return; inorder (r->left);  printf("%d ",r->data); inorder (r->right); }
void preorder(TNode *r){ if(!r) return; printf("%d ",r->data); preorder(r->left);  preorder(r->right); }
void postord (TNode *r){ if(!r) return; postord(r->left);  postord(r->right); printf("%d ",r->data); }
```

#### 1.13.3 Traversals — iterative (using stack)
```c
void inorder_iter(TNode *r){
    TNode *stack[1000]; int top = -1;
    TNode *c = r;
    while (c || top >= 0) {
        while (c) { stack[++top] = c; c = c->left; }
        c = stack[top--];
        printf("%d ", c->data);
        c = c->right;
    }
}
```

#### 1.13.4 Level-order (BFS)
```c
void level_order(TNode *r){
    if (!r) return;
    TNode *q[1000]; int f=0, b=0;
    q[b++] = r;
    while (f < b) {
        TNode *c = q[f++];
        printf("%d ", c->data);
        if (c->left)  q[b++] = c->left;
        if (c->right) q[b++] = c->right;
    }
}
```

#### 1.13.5 Height & node count
```c
int height(TNode *r){
    if (!r) return 0;
    int hl = height(r->left), hr = height(r->right);
    return 1 + (hl > hr ? hl : hr);
}
int count_nodes(TNode *r){ return r ? 1 + count_nodes(r->left) + count_nodes(r->right) : 0; }
```

#### 1.13.6 Build tree from preorder + inorder
```c
TNode* build(int pre[], int in[], int is, int ie, int *pi){
    if (is > ie) return NULL;
    TNode *r = tnew(pre[*pi]); (*pi)++;
    int k; for (k = is; k <= ie; k++) if (in[k] == r->data) break;
    r->left  = build(pre, in, is, k-1, pi);
    r->right = build(pre, in, k+1, ie, pi);
    return r;
}
```

#### 1.13.7 Evaluating arithmetic expression tree (operator nodes are chars)
```c
typedef struct ENode { char val[8]; struct ENode *left, *right; } ENode;
int is_op(const char *s){ return s[1]=='\0' && (s[0]=='+'||s[0]=='-'||s[0]=='*'||s[0]=='/'); }
int eval_expr(ENode *r){
    if (!r->left && !r->right) return atoi(r->val);
    int a = eval_expr(r->left), b = eval_expr(r->right);
    switch (r->val[0]) {
        case '+': return a+b; case '-': return a-b;
        case '*': return a*b; case '/': return a/b;
    }
    return 0;
}
```

---

### 1.14 BINARY SEARCH TREE (BST) — full kit

```c
typedef struct BSTNode {
    int key;
    struct BSTNode *left, *right;
} BSTNode;

BSTNode* bst_new(int k){
    BSTNode *n = NEW(BSTNode); CHECK(n);
    n->key = k; n->left = n->right = NULL; return n;
}

// Recursive insert
BSTNode* bst_insert(BSTNode *r, int k){
    if (!r) return bst_new(k);
    if (k < r->key) r->left  = bst_insert(r->left, k);
    else if (k > r->key) r->right = bst_insert(r->right, k);
    return r;          // ignore duplicates
}

// Iterative search
BSTNode* bst_search(BSTNode *r, int k){
    while (r && r->key != k) r = (k < r->key) ? r->left : r->right;
    return r;
}

BSTNode* bst_min(BSTNode *r){ while (r && r->left) r = r->left; return r; }
BSTNode* bst_max(BSTNode *r){ while (r && r->right) r = r->right; return r; }

// Delete (handles all 3 cases)
BSTNode* bst_delete(BSTNode *r, int k){
    if (!r) return NULL;
    if (k < r->key) r->left  = bst_delete(r->left, k);
    else if (k > r->key) r->right = bst_delete(r->right, k);
    else {
        if (!r->left)  { BSTNode *t = r->right; free(r); return t; }
        if (!r->right) { BSTNode *t = r->left;  free(r); return t; }
        BSTNode *succ = bst_min(r->right);
        r->key = succ->key;
        r->right = bst_delete(r->right, succ->key);
    }
    return r;
}

void bst_inorder(BSTNode *r){
    if (!r) return;
    bst_inorder(r->left);
    printf("%d ", r->key);
    bst_inorder(r->right);
}
```

---

### 1.15 AVL TREE (height-balanced BST)

```c
typedef struct AVL {
    int key, height;
    struct AVL *left, *right;
} AVL;

int  avl_h(AVL *n){ return n ? n->height : 0; }
int  bf(AVL *n)   { return n ? avl_h(n->left) - avl_h(n->right) : 0; }
static int max2(int a,int b){ return a>b?a:b; }

AVL* avl_new(int k){ AVL *n = NEW(AVL); n->key=k; n->height=1; n->left=n->right=NULL; return n; }

AVL* rot_right(AVL *y){
    AVL *x = y->left, *T2 = x->right;
    x->right = y; y->left = T2;
    y->height = 1 + max2(avl_h(y->left), avl_h(y->right));
    x->height = 1 + max2(avl_h(x->left), avl_h(x->right));
    return x;
}
AVL* rot_left(AVL *x){
    AVL *y = x->right, *T2 = y->left;
    y->left = x; x->right = T2;
    x->height = 1 + max2(avl_h(x->left), avl_h(x->right));
    y->height = 1 + max2(avl_h(y->left), avl_h(y->right));
    return y;
}
AVL* avl_insert(AVL *r, int k){
    if (!r) return avl_new(k);
    if (k < r->key) r->left  = avl_insert(r->left,  k);
    else if (k > r->key) r->right = avl_insert(r->right, k);
    else return r;

    r->height = 1 + max2(avl_h(r->left), avl_h(r->right));
    int b = bf(r);
    if (b >  1 && k < r->left->key)  return rot_right(r);                  // LL
    if (b < -1 && k > r->right->key) return rot_left(r);                   // RR
    if (b >  1 && k > r->left->key)  { r->left  = rot_left(r->left);  return rot_right(r); } // LR
    if (b < -1 && k < r->right->key) { r->right = rot_right(r->right); return rot_left(r); } // RL
    return r;
}
AVL* avl_min(AVL *n){ while (n->left) n = n->left; return n; }
AVL* avl_delete(AVL *r, int k){
    if (!r) return NULL;
    if (k < r->key) r->left  = avl_delete(r->left,  k);
    else if (k > r->key) r->right = avl_delete(r->right, k);
    else {
        if (!r->left || !r->right) {
            AVL *t = r->left ? r->left : r->right;
            free(r); return t;
        }
        AVL *s = avl_min(r->right);
        r->key = s->key;
        r->right = avl_delete(r->right, s->key);
    }
    r->height = 1 + max2(avl_h(r->left), avl_h(r->right));
    int b = bf(r);
    if (b >  1 && bf(r->left)  >= 0) return rot_right(r);
    if (b >  1 && bf(r->left)  <  0) { r->left  = rot_left(r->left);  return rot_right(r); }
    if (b < -1 && bf(r->right) <= 0) return rot_left(r);
    if (b < -1 && bf(r->right) >  0) { r->right = rot_right(r->right); return rot_left(r); }
    return r;
}
```

---

### 1.16 PRIORITY QUEUE (Min-Heap on array)

```c
#define HCAP 10000
typedef struct { int a[HCAP]; int n; } MinHeap;

void mh_init(MinHeap *h){ h->n = 0; }
static void mh_swap(int *x,int *y){ int t=*x; *x=*y; *y=t; }

void mh_push(MinHeap *h, int x){
    int i = h->n++; h->a[i] = x;
    while (i > 0 && h->a[(i-1)/2] > h->a[i]) {
        mh_swap(&h->a[i], &h->a[(i-1)/2]); i = (i-1)/2;
    }
}
int mh_top(MinHeap *h){ return h->a[0]; }

int mh_pop(MinHeap *h){
    int top = h->a[0];
    h->a[0] = h->a[--h->n];
    int i = 0;
    while (1) {
        int l = 2*i+1, r = 2*i+2, s = i;
        if (l < h->n && h->a[l] < h->a[s]) s = l;
        if (r < h->n && h->a[r] < h->a[s]) s = r;
        if (s == i) break;
        mh_swap(&h->a[i], &h->a[s]); i = s;
    }
    return top;
}

// Heap sort (using max-heap conceptually; here we use min-heap to sort descending)
void heap_sort_asc(int a[], int n){
    MinHeap h; mh_init(&h);
    for (int i=0;i<n;i++) mh_push(&h,a[i]);
    for (int i=0;i<n;i++) a[i] = mh_pop(&h);
}
```

---

### 1.17 TRIE (standard, lowercase a-z)

```c
typedef struct Trie {
    struct Trie *child[26];
    int end;
} Trie;

Trie* trie_new(void){ Trie *t = NEW(Trie); CHECK(t); for(int i=0;i<26;i++) t->child[i]=NULL; t->end=0; return t; }

void trie_insert(Trie *root, const char *w){
    Trie *c = root;
    for (int i = 0; w[i]; i++) {
        int k = w[i] - 'a';
        if (!c->child[k]) c->child[k] = trie_new();
        c = c->child[k];
    }
    c->end = 1;
}
int trie_search(Trie *root, const char *w){
    Trie *c = root;
    for (int i = 0; w[i]; i++) {
        int k = w[i] - 'a';
        if (!c->child[k]) return 0;
        c = c->child[k];
    }
    return c->end;
}
```

---

### 1.18 GRAPH — adjacency list, BFS, DFS

```c
#define MAXV 1005
typedef struct GNode { int v; struct GNode *next; } GNode;
GNode *G[MAXV];
int    V;

void g_init(int n){ V = n; for (int i = 0; i < n; i++) G[i] = NULL; }

void g_add(int u, int v, int undirected){
    GNode *n = NEW(GNode); n->v = v; n->next = G[u]; G[u] = n;
    if (undirected) {
        GNode *m = NEW(GNode); m->v = u; m->next = G[v]; G[v] = m;
    }
}

// BFS from src — fills dist[]
void bfs(int src, int dist[]){
    for (int i = 0; i < V; i++) dist[i] = -1;
    int q[MAXV], f = 0, b = 0;
    q[b++] = src; dist[src] = 0;
    while (f < b) {
        int u = q[f++];
        for (GNode *e = G[u]; e; e = e->next)
            if (dist[e->v] == -1) {
                dist[e->v] = dist[u] + 1;
                q[b++] = e->v;
            }
    }
}

// DFS — recursive; visited[] passed by caller
void dfs(int u, int visited[]){
    visited[u] = 1;
    printf("%d ", u);
    for (GNode *e = G[u]; e; e = e->next)
        if (!visited[e->v]) dfs(e->v, visited);
}

// Connected components count (undirected)
int connected_components(){
    int visited[MAXV] = {0}, cnt = 0;
    for (int i = 0; i < V; i++)
        if (!visited[i]) { dfs(i, visited); cnt++; }
    return cnt;
}

// Bipartite check via BFS coloring
int bipartite(){
    int color[MAXV]; for (int i = 0; i < V; i++) color[i] = -1;
    int q[MAXV];
    for (int s = 0; s < V; s++) {
        if (color[s] != -1) continue;
        int f=0,b=0; q[b++] = s; color[s] = 0;
        while (f < b) {
            int u = q[f++];
            for (GNode *e = G[u]; e; e = e->next) {
                if (color[e->v] == -1) { color[e->v] = 1 - color[u]; q[b++] = e->v; }
                else if (color[e->v] == color[u]) return 0;
            }
        }
    }
    return 1;
}

// Cycle detection in directed graph (DFS with 3 colors)
// 0=white, 1=gray (on stack), 2=black (done)
int dfs_cycle(int u, int col[]){
    col[u] = 1;
    for (GNode *e = G[u]; e; e = e->next) {
        if (col[e->v] == 1) return 1;
        if (col[e->v] == 0 && dfs_cycle(e->v, col)) return 1;
    }
    col[u] = 2;
    return 0;
}
int has_cycle_directed(){
    int col[MAXV] = {0};
    for (int i = 0; i < V; i++)
        if (col[i] == 0 && dfs_cycle(i, col)) return 1;
    return 0;
}

// Topological sort (DFS post-order reversed)
void topo_dfs(int u, int vis[], int *st, int *top){
    vis[u] = 1;
    for (GNode *e = G[u]; e; e = e->next)
        if (!vis[e->v]) topo_dfs(e->v, vis, st, top);
    st[(*top)++] = u;
}
void topological_sort(int order[]){
    int vis[MAXV] = {0}, st[MAXV], top = 0;
    for (int i = 0; i < V; i++) if (!vis[i]) topo_dfs(i, vis, st, &top);
    for (int i = 0; i < V; i++) order[i] = st[V - 1 - i];
}
```

---

### 1.19 FILE I/O (the part that bites you in lab) ⚠️

```c
// Read student records (PYQ pattern). Returns dynamically grown array.
Student* read_students(const char *fname, int *out_n){
    FILE *fp = fopen(fname, "r");
    if (!fp) { perror("fopen"); exit(1); }

    int cap = 50, n = 0;
    Student *arr = NEWARR(Student, cap); CHECK(arr);

    while (fscanf(fp, "%15s %63s %f", arr[n].bits_id, arr[n].name, &arr[n].cgpa) == 3) {
        n++;
        if (n == cap) {
            cap += 30;                                  // PYQ block of 30
            arr = realloc(arr, sizeof(Student)*cap); CHECK(arr);
        }
    }
    fclose(fp);
    *out_n = n;
    return arr;
}

// Read lines of integers (BST-of-LL pattern from lab sheet)
// First line = count n; then n lines, each with ints separated by spaces.
void read_lines_of_ints(const char *fname){
    FILE *fp = fopen(fname, "r"); if(!fp){ perror("fopen"); exit(1); }
    int n; fscanf(fp, "%d", &n);
    fgetc(fp);                                          // consume newline
    char line[4096];
    for (int i = 0; i < n; i++) {
        if (!fgets(line, sizeof(line), fp)) break;
        char *tok = strtok(line, " \t\n\r");
        while (tok) {
            int v = atoi(tok);
            (void)v; // process v
            tok = strtok(NULL, " \t\n\r");
        }
    }
    fclose(fp);
}

// Read words, one per line
void read_words(const char *fname){
    FILE *fp = fopen(fname, "r"); if(!fp){ perror("fopen"); exit(1); }
    char w[256];
    while (fscanf(fp, "%255s", w) == 1) {
        // process w
    }
    fclose(fp);
}

// Write to file
void write_int_list(FILE *fp, Node *head){
    for (Node *c = head; c; c = c->next) fprintf(fp, "%d%s", c->data, c->next ? " " : "");
    fprintf(fp, "\n");
}
```

---


## SECTION 2 — PATTERN → CODE MAPPING

| Problem clue | Map to | Code in section |
|---|---|---|
| "in O(log n) lookup for given key" | sorted array + binary search OR BST/AVL | 1.9, 1.14, 1.15 |
| "in O(1) lookup", "max sold item in O(1)" | array indexed by ID = frequency counter / direct addressing | 1.11.1 |
| "find pair with sum K" | hash set OR two-pointers on sorted | 1.11 |
| "balanced parentheses / brackets" | stack | 1.5.3 |
| "stock span / nearest greater" | monotonic stack | 1.5.4 |
| "round robin / sliding window / browser history" | deque | 1.7 |
| "BFS / shortest path in unweighted graph" | BFS | 1.18 |
| "cycle in linked list" | Floyd's slow/fast | 1.4.4 |
| "middle of linked list" | slow/fast | 1.4.3 |
| "find duplicate in array of small range" | freq array | 1.11.1 |
| "lexicographical order of words / dictionary" | trie OR sort | 1.10, 1.17 |
| "evaluate expression" | expression tree / postorder | 1.13.7 |
| "merge K sorted lists" | min-heap of size K | 1.16 |
| "topological order of tasks" | DFS post-order reversed OR Kahn's | 1.18 |
| "k smallest / k largest" | heap of size k | 1.16 |
| "store words → query starts-with" | trie | 1.17 |
| "26 buckets by first letter" | array of 26 linked lists | (lab section 3.5) |
| "BITS_ID branch chars 5-8 / roll chars 9-12" | substr extract | 1.3.4 |
| "load file → grow array" | dynamic array w/ realloc | 1.2.6, 1.19 |
| "hash with linear probing" | open addressing | 1.11.3 |

---

## SECTION 3 — UNSOLVED LAB QUESTIONS (FULL SOLUTIONS) ★

These are the lab-sheet problems. Treat each as an exam-likely template.

---

### 3.1 BST of Linked Lists (lab sheet — file1.txt → file2.txt)

**Problem recap.** Each line = ints separated by spaces. The first int is the BST key for that line; the entire line is stored as a linked list at that BST node. After building, **sort each linked list starting from its 2nd node** (don't move the key/first node). Then **in-order traverse** the BST, printing one linked list per line to file2.txt.

**Pattern map:** BST insert (1.14) + LL insertion sort restricted to tail (1.4.5) + in-order print (1.13.2) + file I/O (1.19).

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct LLNode { int data; struct LLNode *next; } LLNode;
typedef struct BSTNode {
    int key;
    LLNode *list;          // first node has same data as key
    struct BSTNode *left, *right;
} BSTNode;

LLNode* mkll(int x){ LLNode *n=malloc(sizeof(LLNode)); n->data=x; n->next=NULL; return n; }
BSTNode* mkbst(LLNode *list){ BSTNode *n=malloc(sizeof(BSTNode)); n->key=list->data; n->list=list; n->left=n->right=NULL; return n; }

BSTNode* bst_insert_list(BSTNode *r, LLNode *list){
    if (!r) return mkbst(list);
    if (list->data < r->key) r->left  = bst_insert_list(r->left,  list);
    else                     r->right = bst_insert_list(r->right, list);
    return r;
}

// (a) readData: build BST, return root
BSTNode* readData(const char *fname){
    FILE *fp = fopen(fname,"r"); if(!fp){perror("fopen");exit(1);}
    int n; fscanf(fp,"%d",&n);
    fgetc(fp);
    BSTNode *root = NULL;
    char line[4096];
    for (int i=0;i<n;i++){
        if (!fgets(line,sizeof(line),fp)) break;
        char *tok = strtok(line," \t\n\r");
        if (!tok) continue;
        LLNode *head = mkll(atoi(tok)), *tail = head;
        while ((tok = strtok(NULL," \t\n\r"))){
            tail->next = mkll(atoi(tok));
            tail = tail->next;
        }
        root = bst_insert_list(root, head);
    }
    fclose(fp);
    return root;
}

// Sort a linked list starting from its 2nd node (1st is the key, untouched)
LLNode* sort_from_second(LLNode *head){
    if (!head || !head->next) return head;
    // detach head
    LLNode *body = head->next;
    head->next = NULL;
    // insertion sort on `body`
    LLNode *sorted = NULL;
    while (body){
        LLNode *n = body; body = body->next; n->next = NULL;
        // sorted insert
        if (!sorted || sorted->data >= n->data){ n->next = sorted; sorted = n; }
        else {
            LLNode *c = sorted;
            while (c->next && c->next->data < n->data) c = c->next;
            n->next = c->next; c->next = n;
        }
    }
    head->next = sorted;
    return head;
}

// (b) sortLists: in-order traversal sorting each list's tail
void sortLists(BSTNode *r){
    if (!r) return;
    sortLists(r->left);
    r->list = sort_from_second(r->list);
    sortLists(r->right);
}

// Print one list
void print_ll(FILE *fp, LLNode *h){
    for (LLNode *c=h; c; c=c->next) fprintf(fp,"%d%s", c->data, c->next?" ":"");
    fprintf(fp,"\n");
}

// (c) traverse: in-order print to file2.txt
void traverse_helper(FILE *fp, BSTNode *r){
    if (!r) return;
    traverse_helper(fp, r->left);
    print_ll(fp, r->list);
    traverse_helper(fp, r->right);
}
void traverse(BSTNode *r, const char *outname){
    FILE *fp = fopen(outname,"w"); if(!fp){perror("fopen");exit(1);}
    traverse_helper(fp, r);
    fclose(fp);
}

int main(int argc, char **argv){
    const char *in = argc>1 ? argv[1] : "file1.txt";
    BSTNode *root = readData(in);
    sortLists(root);
    traverse(root, "file2.txt");
    return 0;
}
```

---

### 3.2 Family Property Quotes (BST/AVL with O(log n) lookup)

**Problem recap.** Each row = potential customer offers for family member i. Need:
- (a) `createMembers()` — array of family members; for each, store offers so an "is value present?" query is **O(log n)**.
- (b) `Delete_Customer_for_Family_Member(i, p)` — remove offer p from member i.
- (c) `Print_Customers_for_Family_Member(i)` — ascending order.
- (d) `main()`.

**Pattern map:** Each member's offers = a **BST keyed on offer value** (or sorted array — but BST handles inserts/deletes naturally and gives O(log n) average lookup).

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct BNode { int val; struct BNode *l, *r; } BNode;
typedef struct { BNode *root; } Member;

BNode* bins(BNode *r, int v){
    if (!r){ BNode *n=malloc(sizeof(BNode)); n->val=v; n->l=n->r=NULL; return n; }
    if (v < r->val) r->l = bins(r->l, v);
    else if (v > r->val) r->r = bins(r->r, v);
    return r;
}
int blook(BNode *r, int v){
    while (r){
        if (v == r->val) return 1;
        r = (v < r->val) ? r->l : r->r;
    }
    return 0;
}
BNode* bmin(BNode *r){ while(r && r->l) r = r->l; return r; }
BNode* bdel(BNode *r, int v){
    if (!r) return NULL;
    if (v < r->val) r->l = bdel(r->l, v);
    else if (v > r->val) r->r = bdel(r->r, v);
    else {
        if (!r->l){ BNode *t = r->r; free(r); return t; }
        if (!r->r){ BNode *t = r->l; free(r); return t; }
        BNode *s = bmin(r->r);
        r->val = s->val;
        r->r = bdel(r->r, s->val);
    }
    return r;
}
void bprint_in(BNode *r){
    if (!r) return;
    bprint_in(r->l);
    printf("%d ", r->val);
    bprint_in(r->r);
}

#define NUM_MEMBERS 17                         // adjust to dataset
Member members[NUM_MEMBERS];

// (a)
void createMembers(){
    // dataset rows from problem, hard-coded for the lab:
    int row0[]  = {74, 65, 62};                                int n0=3;
    int row1[]  = {64, 94, 100, 35};                           int n1=4;
    int row2[]  = {67, 87, 94, 100, 45, 67, 23};               int n2=7;
    int row3[]  = {89, 46, 73, 85, 90};                        int n3=5;
    int row4[]  = {83, 74, 82, 94, 10, 32, 25};                int n4=7;
    int row5[]  = {67};                                        int n5=1;
    int row6[]  = {68, 56, 93, 92};                            int n6=4;
    int row7[]  = {94, 89, 72, 40};                            int n7=4;
    int row8[]  = {98, 94, 68, 94, 100, 57, 48};               int n8=7;
    int row9[]  = {97, 89, 94, 56, 72};                        int n9=5;
    int row10[] = {100, 99, 98, 97, 6, 5, 94, 76};             int n10=8;
    int row11[] = {87, 94, 92, 98, 90, 99};                    int n11=6;
    int row12[] = {64, 28, 47, 95, 10, 75, 38, 36, 100};       int n12=9;
    int row13[] = {73, 49, 48, 20, 19, 17};                    int n13=6;
    int row14[] = {18, 17, 16, 15, 25, 94};                    int n14=6;
    int row15[] = {86, 84, 83, 82, 81, 80, 89, 98, 96, 95, 94}; int n15=11;
    int row16[] = {66, 76};                                    int n16=2;

    int *rows[]  = {row0,row1,row2,row3,row4,row5,row6,row7,row8,row9,row10,row11,row12,row13,row14,row15,row16};
    int  sizes[] = {n0,n1,n2,n3,n4,n5,n6,n7,n8,n9,n10,n11,n12,n13,n14,n15,n16};

    for (int i = 0; i < NUM_MEMBERS; i++){
        members[i].root = NULL;
        for (int j = 0; j < sizes[i]; j++)
            members[i].root = bins(members[i].root, rows[i][j]);
    }
}

// (b)
void Delete_Customer_for_Family_Member(int i, int p){
    if (i<0 || i>=NUM_MEMBERS) return;
    members[i].root = bdel(members[i].root, p);
}

// (c)
void Print_Customers_for_Family_Member(int i){
    if (i<0 || i>=NUM_MEMBERS) return;
    bprint_in(members[i].root);
    printf("\n");
}

int main(){
    createMembers();
    Print_Customers_for_Family_Member(2);            // demo
    Delete_Customer_for_Family_Member(2, 100);
    Print_Customers_for_Family_Member(2);
    return 0;
}
```

> **Tip:** If a lab variant says "**worst-case O(log n)**" instead of average, swap BST for AVL (Section 1.15). With the BST the average is O(log n) but the worst is O(n).

---

### 3.3 Supermarket — Linked-List of Linked-Lists, O(1) Max-Sold

**Problem recap.** Transactions are linked lists in a master linked list. Need O(1) **getMax** = item ID sold most.

**Insight:** A linked list of linked lists cannot give O(1) max directly. Build a **frequency array `cnt[1..100]`** *and* track a **running max ID + count** during representation.

**Pattern map:** Linked list of linked lists (1.4) + direct-address frequency (1.11.1) + maintain running max.

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct INode { int id; struct INode *next; } INode;        // item in transaction
typedef struct TNode { INode *items; struct TNode *next; } TNode;   // transaction

INode* mki(int x){ INode *n=malloc(sizeof(INode)); n->id=x; n->next=NULL; return n; }
TNode* mkt(INode *its){ TNode *n=malloc(sizeof(TNode)); n->items=its; n->next=NULL; return n; }

// (a) hard-coded creation
TNode* createData(){
    int data[][16] = {
        {1,5,7,100, -1},
        {74,65,62, -1},
        {64,94,100,35,1, -1},
        {67,87,94,100,45,67,23, -1},
        {89,46,73,85,90, -1},
        {83,74,82,2,5,94,10,32,25, -1},
        {67, -1},
        {68,56,93,92, -1},
        {94,89,72,40, -1},
        {98,94,68,94,100,57,48, -1},
        {97,89,94,56,72, -1},
        {100,99,98,97,6,5,94,76, -1},
        {87,94,92,98,90,99, -1},
        {64,28,47,95,10,75,38,36,100, -1},
        {73,49,48,20,19,17, -1},
        {18,17,16,15,15,94, -1},                      // note: keep same data as given
        {86,84,83,82,81,80,89,98,96,95,94, -1},
        {66,76, -1},
        {94, -1},
        {98,64,27, -1}
    };
    int rows = sizeof(data)/sizeof(data[0]);
    TNode *head = NULL, *tail = NULL;
    for (int i = 0; i < rows; i++){
        INode *ih = NULL, *it = NULL;
        for (int j = 0; data[i][j] != -1; j++){
            INode *n = mki(data[i][j]);
            if (!ih) ih = n; else it->next = n;
            it = n;
        }
        TNode *t = mkt(ih);
        if (!head) head = t; else tail->next = t;
        tail = t;
    }
    return head;
}

// (b) representData: build frequency table + remember running max in O(N) total
typedef struct { int cnt[101]; int max_id; int max_cnt; } Repr;

Repr* representData(TNode *txns){
    Repr *r = malloc(sizeof(Repr));
    for (int i=0;i<=100;i++) r->cnt[i] = 0;
    r->max_id = 0; r->max_cnt = 0;
    for (TNode *t = txns; t; t = t->next){
        for (INode *p = t->items; p; p = p->next){
            r->cnt[p->id]++;
            if (r->cnt[p->id] > r->max_cnt){
                r->max_cnt = r->cnt[p->id];
                r->max_id  = p->id;
            }
        }
    }
    return r;
}

// (c) O(1) query
int getMax(Repr *r){ return r->max_id; }

int main(){
    TNode *txns = createData();
    Repr *r = representData(txns);
    printf("Most sold item: %d (count=%d)\n", getMax(r), r->max_cnt);
    return 0;
}
```

---

### 3.4 Round Robin Scheduler — Linked + Array Deque

**Problem recap.** Use deque to simulate Round Robin: process enters from one end, scheduler removes from the other; if remaining_time > 0 it goes back from the entry end. The lab provides linkedlist.h, linked_deque.h, scheduler.c, etc.

**Pattern map:** Doubly linked list (1.4.8) → linked deque (1.7.1) → array deque (1.7.2) → simulation.

#### linkedlist.c (skeleton — you implement)
```c
#include "linkedlist.h"

llnode* create_node_for_process(process p){
    llnode *n = malloc(sizeof(llnode));
    n->p = p; n->prev = n->next = NULL;
    return n;
}

void insert_at_front(linkedlist *l, llnode *n){
    n->next = l->head; n->prev = NULL;
    if (l->head) l->head->prev = n; else l->tail = n;
    l->head = n; l->size++;
}
void insert_at_back(linkedlist *l, llnode *n){
    n->prev = l->tail; n->next = NULL;
    if (l->tail) l->tail->next = n; else l->head = n;
    l->tail = n; l->size++;
}
process remove_from_front(linkedlist *l){
    process p = l->head->p;
    llnode *t = l->head;
    l->head = t->next;
    if (l->head) l->head->prev = NULL; else l->tail = NULL;
    free(t); l->size--;
    return p;
}
process remove_from_back(linkedlist *l){
    process p = l->tail->p;
    llnode *t = l->tail;
    l->tail = t->prev;
    if (l->tail) l->tail->next = NULL; else l->head = NULL;
    free(t); l->size--;
    return p;
}
int size(linkedlist *l){ return l->size; }
```

#### linked_deque.c (one-liners as the sheet says)
```c
#include "linked_deque.h"

linked_deque* create_linked_process_deque(){
    linked_deque *d = malloc(sizeof(linked_deque));
    d->ll.head = d->ll.tail = NULL; d->ll.size = 0;
    return d;
}
void push_front_ld(linked_deque *d, process p){ insert_at_front(&d->ll, create_node_for_process(p)); }
void push_back_ld (linked_deque *d, process p){ insert_at_back (&d->ll, create_node_for_process(p)); }
process pop_front_ld(linked_deque *d){ return remove_from_front(&d->ll); }
process pop_back_ld (linked_deque *d){ return remove_from_back (&d->ll); }
int    is_empty_ld(linked_deque *d){ return d->ll.size == 0; }
int    size_ld    (linked_deque *d){ return d->ll.size; }
```

#### scheduler.c — visualize() (Round Robin core)

```c
#include "linked_deque.h"
#define TIME_QUANTUM 3

void print_stats(process p){
    printf("%s\t%d\t%d\t%d\t%d\n",
        p.name, p.arrival, p.cpu_burst, p.wait, p.turnaround);
}

void visualize(process processes[], int n){
    linked_deque *dq = create_linked_process_deque();
    int t = 0;            // current time
    int next_arrival = 0; // next process index to consider arriving

    // load any with arrival <= 0
    while (next_arrival < n && processes[next_arrival].arrival <= t){
        processes[next_arrival].remaining_time = processes[next_arrival].cpu_burst;
        push_back_ld(dq, processes[next_arrival]);
        next_arrival++;
    }

    printf("Number of processes: %d\n", n);
    printf("Process\tArrival Time\tBurst Time\tWaiting Time\tTurnaround Time\n");

    while (!is_empty_ld(dq) || next_arrival < n){
        if (is_empty_ld(dq)){
            t = processes[next_arrival].arrival;
            while (next_arrival < n && processes[next_arrival].arrival <= t){
                processes[next_arrival].remaining_time = processes[next_arrival].cpu_burst;
                push_back_ld(dq, processes[next_arrival]);
                next_arrival++;
            }
        }
        process cur = pop_front_ld(dq);
        int run = (cur.remaining_time < TIME_QUANTUM) ? cur.remaining_time : TIME_QUANTUM;

        // While running, add any new arrivals whose arrival_time in (t, t+run]
        for (int dt = 1; dt <= run; dt++){
            int now = t + dt;
            while (next_arrival < n && processes[next_arrival].arrival <= now){
                processes[next_arrival].remaining_time = processes[next_arrival].cpu_burst;
                push_back_ld(dq, processes[next_arrival]);
                next_arrival++;
            }
        }
        t += run;
        cur.remaining_time -= run;

        if (cur.remaining_time == 0){
            cur.turnaround = t - cur.arrival;
            cur.wait = cur.turnaround - cur.cpu_burst;
            print_stats(cur);
        } else {
            push_back_ld(dq, cur);              // back into deque
        }
    }
}
```

> **Subtle gotcha (lab note):** "If a process finishes at the same time another arrives, the new process goes in **first**, then the unfinished one is added after." Achieve this by: in the `for dt=1..run` loop, push arrivals as you encounter them; only push the current process back to the queue after that loop.

#### array_deque.c (resizable circular buffer — see 1.7.2)
Use the code in 1.7.2 verbatim, parameterised on `process` instead of `int`. Key rules to satisfy lab:
- `calloc` for both initial allocation and resize.
- Double on full, halve when `size < capacity/2` AND `capacity > INITIAL_SIZE_ARRAY_DEQUE`.
- Clear evicted slots to zero (memset to 0 the freed slot) so unfilled cells are 0 and no dangling pointers.

#### Q5 hypothesis answer
> **`array_deque` is faster.** Reason: contiguous memory → far better cache locality; doubly linked deque pays a heap allocation + pointer-chasing cost per push/pop. Even with rare O(n) resizes, amortized cost is constant and constant-factor smaller.

---

### 3.5 WordBuckets (file1.txt → 26 buckets) ★ heavy

**Problem recap.** Read words from file1.txt; bucket by first letter into 26 singly linked lists. Then:
1. `findmaxGap` over lex-sorted bucket headings.
2. `partitionLists` each bucket into [a..m] vs [n..z] by **third character**.
3. `printData`.
4. `mergeSortBuckets` — iterative merge sort each bucket.
5. main does (a)–(f).

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct wordsLLNode {
    char *word;
    struct wordsLLNode *next;
} wordsLLNode;

typedef struct wordsLLHeader {
    wordsLLNode *head;
    int count;
} wordsLLHeader;

typedef struct record {
    char letter;
    wordsLLHeader header;
} record;

// helpers
wordsLLNode* mknode(const char *w){
    wordsLLNode *n = malloc(sizeof(wordsLLNode));
    n->word = malloc(strlen(w)+1); strcpy(n->word, w);
    n->next = NULL;
    return n;
}

// 2. readData — O(n) total across reading
record* readData(const char *fname){
    record *wb = malloc(sizeof(record)*26);
    for (int i=0;i<26;i++){
        wb[i].letter = 'a' + i;
        wb[i].header.head = NULL;
        wb[i].header.count = 0;
    }
    FILE *fp = fopen(fname,"r"); if(!fp){perror("fopen"); exit(1);}
    char w[256];
    while (fscanf(fp,"%255s", w) == 1){
        if (w[0] < 'a' || w[0] > 'z') continue;
        int b = w[0] - 'a';
        wordsLLNode *n = mknode(w);
        n->next = wb[b].header.head;            // O(1) prepend
        wb[b].header.head = n;
        wb[b].header.count++;
    }
    fclose(fp);
    return wb;
}

// 3. findmaxGap — gap between adjacent letters whose buckets are non-empty
//    treat the first character of any word in the bucket — but since all words
//    in bucket i start with letter i, the comparison reduces to letter ASCII gap.
int findmaxGap(record *wb){
    int prev = -1, mx = 0;
    for (int i = 0; i < 26; i++){
        if (wb[i].header.count == 0) continue;
        if (prev != -1){
            int gap = i - prev;        // 'a'+i − ('a'+prev) = i − prev
            if (gap > mx) mx = gap;
        }
        prev = i;
    }
    return mx;
}

// 4. partitionLists — each bucket: stable split into left([a..m]) then right([n..z]) on word[2]
//    O(n) total.
void partitionLists(record *wb){
    for (int i = 0; i < 26; i++){
        wordsLLNode *left_h = NULL, *left_t = NULL;
        wordsLLNode *right_h = NULL, *right_t = NULL;
        wordsLLNode *c = wb[i].header.head;
        while (c){
            wordsLLNode *nxt = c->next; c->next = NULL;
            if (c->word[2] >= 'a' && c->word[2] <= 'm'){
                if (!left_h) left_h = c; else left_t->next = c;
                left_t = c;
            } else {
                if (!right_h) right_h = c; else right_t->next = c;
                right_t = c;
            }
            c = nxt;
        }
        if (left_t) left_t->next = right_h;
        wb[i].header.head = left_h ? left_h : right_h;
    }
}

// 5. printData
void printData(record *wb){
    for (int i = 0; i < 26; i++)
        for (wordsLLNode *c = wb[i].header.head; c; c = c->next)
            printf("%s\n", c->word);
}

// helpers for iterative merge sort of strings
static int wcmp(wordsLLNode *a, wordsLLNode *b){ return strcmp(a->word, b->word); }
wordsLLNode* merge_words(wordsLLNode *a, wordsLLNode *b){
    wordsLLNode dummy; dummy.next = NULL;
    wordsLLNode *t = &dummy;
    while (a && b){
        if (wcmp(a,b) <= 0){ t->next = a; a = a->next; }
        else                { t->next = b; b = b->next; }
        t = t->next;
    }
    t->next = a ? a : b;
    return dummy.next;
}
int wlen(wordsLLNode *h){ int n=0; while(h){n++; h=h->next;} return n; }
wordsLLNode* wsplit_k(wordsLLNode *h, int k){
    while (--k && h) h = h->next;
    if (!h) return NULL;
    wordsLLNode *rest = h->next; h->next = NULL; return rest;
}

// 6. mergeSortBuckets — iterative merge sort each bucket
void mergeSortBuckets(record *wb){
    for (int i = 0; i < 26; i++){
        wordsLLNode *head = wb[i].header.head;
        int n = wlen(head);
        if (n < 2) continue;
        wordsLLNode dummy; dummy.next = head;
        for (int sz = 1; sz < n; sz *= 2){
            wordsLLNode *tail = &dummy;
            wordsLLNode *cur  = dummy.next;
            while (cur){
                wordsLLNode *left  = cur;
                wordsLLNode *right = wsplit_k(left, sz);
                cur                = wsplit_k(right, sz);
                tail->next = merge_words(left, right);
                while (tail->next) tail = tail->next;
            }
        }
        wb[i].header.head = dummy.next;
    }
}

// 7. main
int main(int argc, char **argv){
    const char *fname = argc>1 ? argv[1] : "file1.txt";
    record *wb = readData(fname);
    printf("Maximum gap is: %d\n\n", findmaxGap(wb));

    partitionLists(wb);
    printf("Printing wordBuckets array after partitioning:\n");
    printData(wb);

    mergeSortBuckets(wb);
    printf("\nPrinting wordBuckets array after lexicographical ordering:\n");
    printData(wb);
    return 0;
}
```

> **Memory note:** `partitionLists` is in-place re-linking, NOT new allocation. `mergeSortBuckets` is iterative — auxiliary memory is just `O(1)` pointers per bucket.

---

### 3.6 PYQ Apr-2025 — Read Students + Insertion-Sort (ROLL/BRANCH) + Linear-Probing Hash

**This is THE most likely format for your exam.** Below is the consolidated, lab-ready answer.

#### student.h
```c
#ifndef STUDENT_H
#define STUDENT_H

typedef struct {
    char bits_id[16];
    char name[64];
    float cgpa;
} Student;

Student* read_students(const char *fname, int *out_n);

#endif
```

#### student.c — Task 1
```c
#include "student.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

Student* read_students(const char *fname, int *out_n){
    FILE *fp = fopen(fname, "r");
    if (!fp){ perror("fopen"); exit(1); }

    int cap = 50, n = 0;
    Student *arr = malloc(sizeof(Student) * cap);
    if (!arr){ fprintf(stderr,"alloc\n"); exit(1); }

    while (fscanf(fp, "%15s %63s %f", arr[n].bits_id, arr[n].name, &arr[n].cgpa) == 3){
        n++;
        if (n == cap){
            cap += 30;
            arr = realloc(arr, sizeof(Student)*cap);
            if (!arr){ fprintf(stderr,"realloc\n"); exit(1); }
        }
    }
    fclose(fp);
    *out_n = n;
    return arr;
}
```

#### sorting.h
```c
#ifndef SORTING_H
#define SORTING_H
#include "student.h"
void insertion_sort_by_branch(Student arr[], int n);
void insertion_sort_by_roll  (Student arr[], int n);
#endif
```

#### sorting_branch.c — Task 2 (BRANCH, chars 5..8)
```c
#include "sorting.h"
#include <string.h>

static void br(const Student *s, char *out){
    for (int i=0;i<4;i++) out[i] = s->bits_id[4+i];
    out[4] = '\0';
}
void insertion_sort_by_branch(Student arr[], int n){
    char kb[8], cb[8];
    for (int i = 1; i < n; i++){
        Student key = arr[i];
        br(&key, kb);
        int j = i - 1;
        while (j >= 0){
            br(&arr[j], cb);
            if (strcmp(cb, kb) <= 0) break;
            arr[j+1] = arr[j];
            j--;
        }
        arr[j+1] = key;
    }
}
```

#### sorting_roll.c — Task 2 (ROLL, chars 9..12 as int)
```c
#include "sorting.h"
#include <stdlib.h>

static int rol(const Student *s){
    char buf[8];
    for (int i=0;i<4;i++) buf[i] = s->bits_id[8+i];
    buf[4] = '\0';
    return atoi(buf);
}
void insertion_sort_by_roll(Student arr[], int n){
    for (int i = 1; i < n; i++){
        Student key = arr[i];
        int kr = rol(&key);
        int j = i - 1;
        while (j >= 0 && rol(&arr[j]) > kr){
            arr[j+1] = arr[j]; j--;
        }
        arr[j+1] = key;
    }
}
```

#### hashing.h
```c
#ifndef HASHING_H
#define HASHING_H
#include "student.h"
#define HASH_TABLE_SIZE 101

extern Student hash_table[HASH_TABLE_SIZE];
extern int     occupied[HASH_TABLE_SIZE];

int  hash_function(char BITS_ID[]);
void insert_into_hash_table(Student student);
#endif
```

#### hashing.c — Task 3
```c
#include "hashing.h"
#include <string.h>

Student hash_table[HASH_TABLE_SIZE];
int     occupied[HASH_TABLE_SIZE];

int hash_function(char BITS_ID[]){
    int sum = 0;
    for (int i = 0; i < 13; i++) sum += (unsigned char)BITS_ID[i];
    return sum % HASH_TABLE_SIZE;
}

void insert_into_hash_table(Student student){
    int idx = hash_function(student.bits_id);
    int start = idx;
    while (occupied[idx]){
        idx = (idx + 1) % HASH_TABLE_SIZE;
        if (idx == start) return;             // table full
    }
    hash_table[idx] = student;
    occupied[idx] = 1;
}
```

#### main.c (driver)
```c
#include <stdio.h>
#include <stdlib.h>
#include "student.h"
#include "sorting.h"
#include "hashing.h"

int main(){
    int n = 0;
    Student *arr = read_students("students.txt", &n);

    // Demonstrate sorting
    insertion_sort_by_roll(arr, n);
    // (or branch — separately as the question states)

    // Insert into hash table
    for (int i = 0; i < n; i++) insert_into_hash_table(arr[i]);

    free(arr);
    return 0;
}
```

> **Submission folder name:** `<YourFirstName>_<YourID>` containing all 7 files. Triple-check before zipping.

---


## SECTION 4 — PYQ + LAB PATTERN ANALYSIS

### What repeats across the lab sheets and PYQ
Every lab/PYQ uses the same skeleton:

1. **Read input** (file or hard-coded). Often dynamic-grow array.
2. **Bucket / index by some field** (first letter, family member ID, item ID, BITS_ID hash).
3. **Sort** that bucketed structure (insertion sort or merge sort, sometimes restricted — e.g. "from 2nd node").
4. **Query** (lookup, max, traverse, print).
5. **Driver** main() chaining the above.

### Most likely upcoming variants
| Variant | What changes | Code base |
|---|---|---|
| Read students with **GPA-based** insertion sort | Key extractor swaps to `cgpa` field | 1.10.4, 3.6 |
| Hash table with **chaining** instead of linear probing | Replace `insert_into_hash_table` with chained version | 1.11.2 |
| **Quadratic probing** variant | Replace probe step | 1.11.4 |
| Linked list of linked lists, but **find min** in O(1) | Maintain running min | 3.3 |
| BST of linked lists where **last** node is the key | Reverse the "first / second" sort logic | 3.1 |
| WordBuckets but **partition by 2nd character** | Change index `word[2]` → `word[1]` | 3.5 |
| Round Robin but **time quantum varies per process** | Replace TIME_QUANTUM constant with field | 3.4 |
| Read CSV instead of space-delimited | Use `strtok(line, ",")` | 1.19 |

### High-prob exam triggers
- **"Read from file with unknown number of records"** → Section 1.2.6 + 1.19
- **"Sort using insertion sort by FIELD X"** → Section 1.10.4 (just swap key extractor)
- **"Insert into hash table with linear probing"** → Section 1.11.3
- **"O(log n) lookup for value v"** → Section 1.14 (BST) or 1.9.2 (binary search on sorted array)
- **"O(1) max/min over a stream of small-int IDs"** → Section 1.11.1 (frequency array) + running max
- **"Partition / split linked list by some predicate"** → Section 3.5's `partitionLists` template
- **"Iterative merge sort on linked list"** → Section 1.4.7

---

## SECTION 5 — EDGE CASES + DEBUG PLAYBOOK

### Universal lab-exam debug checklist (run mentally for every program)
1. **Did you `fclose()` the file?** Missing close = data not flushed.
2. **Are you reading EOF correctly?** `fscanf == 3` for 3 fields, not `!= EOF`.
3. **`scanf("%s")` consumes whitespace** but stops at any whitespace — check buffer size!
4. **BITS_ID has 13 chars** + null terminator → buffer must be `≥ 14`. Use `[16]`.
5. **`atoi` on a buffer requires null terminator** — always `buf[len] = '\0'`.
6. **`realloc` may return NULL** — re-check pointer.
7. **Free what you malloc** (lab tests sometimes check this).
8. **Off-by-one in 1-indexed BITS_ID chars** — char "5" of "2021A7PS0101P" is `bits_id[4]`, not `[5]`.
9. **`strcmp` returns 0 for equal** — don't write `if (strcmp(a,b))` thinking it means equal.
10. **Hash table full = infinite loop** in linear probing — guard with `if (idx == start) break`.

### Per-data-structure pitfalls

**Linked Lists**
- Forgetting to set `n->next = NULL` after malloc → garbage pointer.
- Reverse: forgetting to save `next` before flipping pointer.
- Insertion sort: forgetting to detach a node before re-inserting (creates cycle).
- Free list: re-using freed pointer.
- "From the 2nd node onwards" → detach head, sort body, reattach.

**Trees / BST**
- Recursive insert: forgetting to return the (possibly new) root.
- Delete with two children: forgetting to delete the in-order-successor's node after copying its key.
- Iterative inorder: not advancing to `c->right` after popping.

**Hash Table**
- Off-by-one when computing modulus on negatives (use `((k%M)+M)%M`).
- For strings: forgetting to cast to `unsigned char` before adding to ASCII sum (signed char negative → wrong sum).
- Linear probing without modulo wrap.
- Tombstones: never free occupied & deleted slot from search loop incorrectly.

**Deque (array)**
- Computing back index: `(front + size - 1) % capacity` — easy off-by-one.
- Resize: forgetting to re-base `front = 0` after copying.
- Resize down: only when `size < capacity/2` AND `capacity > INITIAL`.
- Use `calloc` (zeroes memory).

**Graph**
- Forgetting to mark visited BEFORE pushing to queue (BFS) → repeat enqueues.
- DFS recursion stack overflow on large `V` — switch to iterative if V > 10⁵.
- Adjacency list: each edge appears **twice** in undirected graph.

**Sorting**
- Insertion sort on structs by complex key: don't recompute key inside the inner while-loop unnecessarily; cache it.
- Merge sort: forgetting to free auxiliary arrays.
- Merge two sorted lists: dummy node trick is the cleanest.

---

## SECTION 6 — EXAM EXECUTION SYSTEM

### Step-by-step in the exam (15-minute warm-up + 90 min coding)

**T+0 to T+5 min — READ EVERYTHING.**
Open every file (.h, .c, README). Identify what's already provided. Identify the function names and signatures the auto-grader will call. **Do not change function names.**

**T+5 to T+10 min — DESIGN PASS.**
Sketch on paper:
- Data structure layout
- Function call graph (which fn calls which)
- Memory ownership (who frees what)

**T+10 to T+15 min — TEMPLATE PASTE.**
Paste the relevant template(s) from Section 1 of this codebook (you've memorized them or you have access to your notes during open book).

**T+15 to T+75 min — WRITE THE SPECIFICS.**
- Always start with the read function — without input you can't test anything.
- Write print/debug helpers EARLY. Print after every step.
- Compile every 5–10 lines. **Don't write 200 lines and then compile.**
- After each compile, run on the sample input and `diff` the output.

**T+75 to T+90 min — POLISH + EDGE CASES.**
- Empty input
- Single record
- Duplicates
- All same key
- Boundary values (0, 100, etc.)

### Decision tree — "What data structure do I use?"

```
Lookup needed?
├─ "O(1)" → freq array (if small-int keys) or hash table
├─ "O(log n) average" → BST + binary search on sorted array
├─ "O(log n) worst" → AVL tree
├─ "Range query" → sorted array + binary search
└─ "Prefix lookup" → trie

Insert/delete frequent?
├─ Both ends → deque
├─ One end (stack-like) → stack
├─ FIFO → queue
├─ Min/max removal → heap / priority queue
└─ Anywhere → linked list

Need sorted output?
├─ "Stable" → merge sort or insertion sort
├─ "In place, fast" → quick sort
├─ "Already small" → insertion sort
├─ "Many small ints" → counting / radix sort
└─ "Linked list" → merge sort (recursive or iterative)

Working with strings?
├─ Frequency / 1st letter index → array of 26
├─ Prefix queries → trie
├─ Hashing → polynomial hash
└─ Substring search in pattern → suffix trie / KMP
```

### Boilerplate compile/run loop
```bash
gcc -Wall -Wextra -g main.c student.c sorting_branch.c sorting_roll.c hashing.c -o test && ./test
```

If multi-file: also try `gcc *.c -o test`.

---

## SECTION 7 — RAPID REVISION CODE SHEET (read this 30 min before exam)

### Triggers — see this, write that

| Trigger phrase | Snippet ID | Mental cue |
|---|---|---|
| "read records from file, dynamic alloc" | 1.2.6 + 1.19 | `cap=50, grow by 30` |
| "insertion sort by field" | 1.10.4 | Key extractor + standard insertion sort |
| "linear probing" | 1.11.3 | `(idx+1)%M`, guard with start |
| "BST insert" | 1.14 | recursive, return root |
| "BST delete" | 1.14 | 3 cases; succ = min of right |
| "AVL insert" | 1.15 | LL/RR/LR/RL on `bf>1` or `bf<-1` |
| "merge two sorted lists" | 1.4.6 | dummy node trick |
| "iterative merge sort LL" | 1.4.7 | `for sz=1; sz<n; sz*=2` |
| "deque ADT" | 1.7 | DLL or circular array |
| "BFS shortest path" | 1.18 | dist[]=-1; queue |
| "DFS topological" | 1.18 | post-order push to stack |
| "frequency array" | 1.11.1 | `cnt[k]++` |
| "balanced parens" | 1.5.3 | stack of chars |
| "binary search lower bound" | 1.9.3 | `[lo, hi)`, `<` not `<=` |
| "Floyd cycle detect" | 1.4.4 | slow/fast |
| "min heap" | 1.16 | sift-up insert, sift-down pop |

### Memorized one-liners (literal)

```c
// SAFE MID
int mid = lo + (hi - lo) / 2;

// MOD WITH NEGATIVES
int idx = ((k % M) + M) % M;

// SWAP
{ int t=a; a=b; b=t; }

// DUMMY MERGE NODE
Node dummy; dummy.next = NULL; Node *t = &dummy;

// LINKED LIST FREE
while (head){ Node *t = head; head = head->next; free(t); }

// FILE READ (3-field record)
while (fscanf(fp, "%15s %63s %f", a, b, &c) == 3) { ... }

// HASH (sum of ASCII)
int sum=0; for (int i=0;i<13;i++) sum += (unsigned char)id[i]; return sum % M;

// LINEAR PROBE INSERT
int idx = h(k), start = idx;
while (occupied[idx]) { idx = (idx+1)%M; if (idx==start) return; }

// BST INSERT
if (!r) return new(k);
if (k < r->key) r->left  = ins(r->left,  k);
else if (k > r->key) r->right = ins(r->right, k);
return r;

// AVL ROTATIONS (LL, LR, RR, RL)
b>1 && k<L.key  → rot_right
b<-1 && k>R.key → rot_left
b>1 && k>L.key  → L=rot_left(L); rot_right
b<-1 && k<R.key → R=rot_right(R); rot_left

// REVERSE LL
prev=NULL; cur=head;
while (cur){ nxt=cur->next; cur->next=prev; prev=cur; cur=nxt; }
return prev;
```

### "If I forget everything else, remember this"

1. **Always `(unsigned char)c`** when adding chars to integer (strings can be signed-negative).
2. **`fscanf` width specifier** (`%15s`) prevents buffer overflow.
3. **BITS_ID = 13 chars**: branch is `[4..7]`, roll is `[8..11]` (0-indexed in C).
4. **Linear probing** = `(idx+1) % M` and **must guard** against full table.
5. **Insertion sort outer i = 1**, not 0.
6. **Free everything you malloc** before exit.
7. **Compile after every function** — don't write 200 lines blind.
8. **Print intermediate state** to verify each phase before moving on.

---

## APPENDIX — FILE LAYOUT FOR PYQ-STYLE LABS

```
labtest_<YourID>/
├── student.h
├── student.c           ← read_students()
├── sorting.h
├── sorting_branch.c    ← insertion_sort_by_branch()
├── sorting_roll.c      ← insertion_sort_by_roll()
├── hashing.h
├── hashing.c           ← hash_function(), insert_into_hash_table()
└── main.c              ← driver
```

Compile:
```bash
gcc main.c student.c sorting_branch.c sorting_roll.c hashing.c -o test && ./test
```

Zip:
```bash
cd .. && zip -r <FirstName>_<ID>.zip labtest_<YourID>/
```

---

**END OF DOCUMENT — Good luck. You have everything you need.**
