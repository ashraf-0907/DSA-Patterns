# Google DSA Patterns — Complete 22-Pattern Interview Prep

A self-contained, pattern-based Data Structures & Algorithms sheet engineered for Google coding rounds. Every pattern folder includes **identification signals**, **core invariants**, **reusable C++ templates**, **Google-calibrated problem ladders**, and **follow-up variations**—without external platform detours.

---

## Complete 22-Pattern Progress Tracker

### Category A: Arrays, Strings & Pointers
| # | Pattern | Core Signal in Problem Statement | Folder | Status |
| :--- | :--- | :--- | :--- | :---: |
| 01 | **Sliding Window** | Contiguous subarray/substring + optimize length, sum, or distinct count | [`01-sliding-window`](./01-sliding-window/README.md) | ✅ |
| 02 | **Two Pointers** | Sorted input, pair/triplet sum, partitioning, or opposite-end convergence | [`02-two-pointers`](./02-two-pointers/README.md) | ⬜ |
| 03 | **Fast & Slow Pointers** | Cycle detection, middle of sequence, duplicate number in $O(1)$ space | [`03-fast-slow-pointers`](./03-fast-slow-pointers/README.md) | ⬜ |
| 04 | **Prefix Sum & Difference Array** | Subarray sum with negatives, range sum queries, range batch updates | [`04-prefix-sum`](./04-prefix-sum/README.md) | ⬜ |
| 05 | **Cyclic Sort** | Array containing numbers in fixed range $[1, N]$ or $[0, N]$; find missing/duplicate | [`05-cyclic-sort`](./05-cyclic-sort/README.md) | ⬜ |

### Category B: Intervals, Linked Lists & Monotonic Structures
| # | Pattern | Core Signal in Problem Statement | Folder | Status |
| :--- | :--- | :--- | :--- | :---: |
| 06 | **Merge Intervals & Sweep Line** | Overlapping ranges, meeting rooms, calendar booking, skyline/event boundaries | [`06-merge-intervals`](./06-merge-intervals/README.md) | ⬜ |
| 07 | **In-Place Linked List Manipulation** | Reverse list/sublist/k-group, reorder nodes, $O(1)$ auxiliary pointer rewiring | [`07-linked-list-reversal`](./07-linked-list-reversal/README.md) | ⬜ |
| 08 | **Monotonic Stack & Monotonic Queue** | Next greater/smaller element, histogram area, sliding window min/max | [`08-monotonic-stack-queue`](./08-monotonic-stack-queue/README.md) | ⬜ |

### Category C: Binary Search & Heaps
| # | Pattern | Core Signal in Problem Statement | Folder | Status |
| :--- | :--- | :--- | :--- | :---: |
| 09 | **Modified Binary Search** | Rotated/bitonic array, 2D matrix search, first/last occurrence boundary | [`09-modified-binary-search`](./09-modified-binary-search/README.md) | ⬜ |
| 10 | **Binary Search on Answer** | Monotonic feasibility ("minimize the maximum" / "maximize the minimum") | [`10-binary-search-on-answer`](./10-binary-search-on-answer/README.md) | ⬜ |
| 11 | **Top 'K' Elements** | K largest/smallest/most frequent items, closest points, custom comparator heap | [`11-top-k-elements`](./11-top-k-elements/README.md) | ⬜ |
| 12 | **Two Heaps & K-Way Merge** | Streaming median, sliding window median, merging $K$ sorted lists/arrays | [`12-two-heaps-k-way-merge`](./12-two-heaps-k-way-merge/README.md) | ⬜ |

### Category D: Trees, Tries & Graphs
| # | Pattern | Core Signal in Problem Statement | Folder | Status |
| :--- | :--- | :--- | :--- | :---: |
| 13 | **Tree BFS & Level-Order** | Level-by-level traversal, zigzag, right-side view, minimum depth | [`13-tree-bfs`](./13-tree-bfs/README.md) | ⬜ |
| 14 | **Tree DFS, Paths & LCA** | Subtree aggregation, diameter, max path sum, Lowest Common Ancestor, BST properties | [`14-tree-dfs-lca`](./14-tree-dfs-lca/README.md) | ⬜ |
| 15 | **Trie (Prefix Tree)** | Prefix matching, autocomplete, word search on grid, bitwise max XOR trie | [`15-trie`](./15-trie/README.md) | ⬜ |
| 16 | **Matrix Traversal & Multi-Source BFS** | Grid islands, flood fill, shortest time to spread/rot, 0-1 BFS | [`16-matrix-and-multi-source-bfs`](./16-matrix-and-multi-source-bfs/README.md) | ⬜ |
| 17 | **Topological Sort & Cycle Detection** | Course prerequisites, build dependencies, alien dictionary, DAG ordering | [`17-topological-sort`](./17-topological-sort/README.md) | ⬜ |
| 18 | **Shortest Path & Union-Find (DSU)** | Weighted graphs (Dijkstra), dynamic connectivity, redundant connections, MST | [`18-shortest-path-and-dsu`](./18-shortest-path-and-dsu/README.md) | ⬜ |

### Category E: Recursion, DP, Greedy & Bit Manipulation
| # | Pattern | Core Signal in Problem Statement | Folder | Status |
| :--- | :--- | :--- | :--- | :---: |
| 19 | **Subsets & Backtracking** | Generate all permutations/combinations/partitions, constraint search ($N \le 20$) | [`19-backtracking`](./19-backtracking/README.md) | ⬜ |
| 20 | **Dynamic Programming (1D, Grid, Knapsack)** | Count ways, min/max cost, choice at each step, target sum partitioning | [`20-dp-linear-and-knapsack`](./20-dp-linear-and-knapsack/README.md) | ⬜ |
| 21 | **Dynamic Programming (Strings, Intervals, Trees)** | LCS/LIS, edit distance, palindromes, burst balloons, tree DP | [`21-dp-strings-intervals-trees`](./21-dp-strings-intervals-trees/README.md) | ⬜ |
| 22 | **Greedy & Bitwise XOR / Bitmasks** | Local optimal choice, jump/gas/task scheduling, single non-duplicate, state masks | [`22-greedy-and-bits`](./22-greedy-and-bits/README.md) | ⬜ |

---

## Rapid Signal-to-Pattern Decision Tree

1. **Contiguous subarray / substring?**
   - Positive numbers / monotonic window condition $\rightarrow$ **01. Sliding Window**
   - Negative numbers or exact target sum / range query $\rightarrow$ **04. Prefix Sum**
   - Need max/min inside every window of size $K$ $\rightarrow$ **08. Monotonic Queue**
2. **Sorted array or range $[1..N]$?**
   - Pair / triplet / opposite ends $\rightarrow$ **02. Two Pointers**
   - Rotated / peak / boundary search $\rightarrow$ **09. Modified Binary Search**
   - Numbers in $[1..N]$ with missing/duplicates in $O(1)$ space $\rightarrow$ **05. Cyclic Sort**
3. **Optimizing a threshold ("minimize the max" / "at least K")?**
   - Monotonic `canAchieve(mid)` predicate $\rightarrow$ **10. Binary Search on Answer**
4. **String dictionary, prefix queries, or maximum XOR of two numbers?**
   - Character-by-character or bit-by-bit tree $\rightarrow$ **15. Trie (Prefix Tree)**
5. **Dependencies, grids, or weighted connections?**
   - Simultaneous spread / unweighted shortest path $\rightarrow$ **16. Multi-Source BFS**
   - Prerequisites / ordering $\rightarrow$ **17. Topological Sort**
   - Dynamic component merging / weighted shortest path $\rightarrow$ **18. Shortest Path & DSU**
6. **Sequential decisions?**
   - Output *all* valid configurations $\rightarrow$ **19. Backtracking**
   - Output *count* or *optimal value* with overlapping states $\rightarrow$ **20 / 21. Dynamic Programming**
   - Local choice provably never blocks global optimum $\rightarrow$ **22. Greedy**
   - 
