
# Google DSA Patterns — Self-Contained Interview Prep

A pattern-based Data Structures & Algorithms reference built specifically for Google coding rounds. Every module contains **identification signals**, **core invariants**, **reusable C++ templates**, **Google-calibrated problem ladders**, and **follow-up variations**—without external platform detours.

---

## Pattern Progress Tracker

| # | Pattern | Core Signal in Problem Statement | Folder | Status |
| :--- | :--- | :--- | :--- | :---: |
| 01 | **Sliding Window** | Contiguous subarray/substring + optimize length, sum, or distinct count | [`01-sliding-window`](./01-sliding-window/README.md) | ⬜ |
| 02 | **Two Pointers** | Sorted array/string, pair/triplet sum, partitioning, or opposite-end convergence | [`02-two-pointers`](./02-two-pointers/README.md) | ⬜ |
| 03 | **Binary Search on Answer** | Monotonic feasibility ("minimize the maximum" / "maximize the minimum") | [`03-binary-search-on-answer`](./03-binary-search-on-answer/README.md) | ⬜ |
| 04 | **Graphs: BFS, DFS & Topo Sort** | Grid traversal, connected components, cycle detection, dependency ordering | [`04-graphs-bfs-dfs-topo`](./04-graphs-bfs-dfs-topo/README.md) | ⬜ |
| 05 | **Graphs: Shortest Path & Union-Find** | Weighted paths, dynamic connectivity, bottleneck edges, state-space graphs | [`05-graphs-shortest-path-uf`](./05-graphs-shortest-path-uf/README.md) | ⬜ |
| 06 | **Trees & Recursion** | Subtree aggregation, path sums, LCA, tree diameter, serialization | [`06-trees-and-recursion`](./06-trees-and-recursion/README.md) | ⬜ |
| 07 | **Heaps & Intervals** | Top-K elements, streaming median, merging/scheduling overlapping ranges | [`07-heaps-and-intervals`](./07-heaps-and-intervals/README.md) | ⬜ |
| 08 | **Backtracking & Pruning** | Generate all valid combinations/partitions under strict constraints ($N \le 20$) | [`08-backtracking`](./08-backtracking/README.md) | ⬜ |
| 09 | **Monotonic Stack & Queue** | Next greater/smaller element, histogram area, sliding window max/min | [`09-monotonic-stack-queue`](./09-monotonic-stack-queue/README.md) | ⬜ |
| 10 | **Dynamic Programming** | Overlapping subproblems, optimal substructure, state transitions, interval/tree DP | [`10-dynamic-programming`](./10-dynamic-programming/README.md) | ⬜ |

---

## Rapid Pattern Identification Cheat Sheet

Use this decision filter during the first 3 minutes of reading a problem:

1. **Is the input sorted, or can sorting unlock structure without breaking index rules?**
   - Search target / boundary $\rightarrow$ **Binary Search**
   - Pair / triplet / opposite ends $\rightarrow$ **Two Pointers**
   - Overlapping ranges / meeting rooms $\rightarrow$ **Intervals (Sort by start/end)**
2. **Does the problem ask for a contiguous subarray or substring?**
   - Fixed or variable window with monotonic condition $\rightarrow$ **Sliding Window**
   - Prefix sums + hash map (when negative numbers break window monotonicity) $\rightarrow$ **Prefix Sum + Hash Map**
3. **Are you optimizing a threshold ("at least K", "minimum capacity", "maximum distance")?**
   - Write `bool canAchieve(mid)`—if `true` implies all larger (or smaller) values are `true` $\rightarrow$ **Binary Search on Answer**
4. **Are items related through connections, prerequisites, grids, or state transformations?**
   - Unweighted shortest path / level-by-level $\rightarrow$ **Multi-source / Standard BFS**
   - Dependency ordering / DAG cycles $\rightarrow$ **Topological Sort (Kahn's)**
   - Dynamic grouping / redundant edges $\rightarrow$ **Union-Find (DSU)**
   - Weighted edges / cheapest path with $K$ stops $\rightarrow$ **Dijkstra / State-Space BFS**
5. **Do you need the nearest larger/smaller element to the left or right?**
   - Maintain increasing/decreasing candidates $\rightarrow$ **Monotonic Stack / Deque**
6. **Are you making sequential choices?**
   - Need *all* valid configurations $\rightarrow$ **Backtracking**
   - Need *count*, *min/max cost*, or *feasibility* across overlapping states $\rightarrow$ **Dynamic Programming**

---

## Google Round Execution Checklist

- **Clarify constraints first:** Input size ($N$), value bounds (overflow risk $\rightarrow$ `long long`), duplicates, negative numbers, disconnected components, empty inputs.
- **State brute force $\rightarrow$ bottleneck $\rightarrow$ optimal:** Explain *which repeated work* your chosen pattern eliminates.
- **Verify invariants before coding:** State clearly what your window, pointers, stack, or DP state represents.
- **Dry-run edge cases out loud:** Single element, all identical elements, skewed tree, disconnected graph, max constraints.
- 
