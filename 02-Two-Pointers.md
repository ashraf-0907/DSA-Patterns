# Pattern 02: Two Pointers

## Topic Breakdown

**Two Pointers** uses two index/iterator variables to scan sequences, pairs, or partitions in $O(N)$ time (or $O(N \log N)$ when sorting is allowed) without allocating extra structures or scanning nested loops.

### When to Spot Two Pointers
- The input is **sorted** (or can be sorted because element order does not affect the answer) and you need **pairs, triplets, or counts** matching a sum/difference/condition.
- You are comparing or merging **two sequences** (two arrays, strings, or linked lists).
- You are **rearranging, deduplicating, or partitioning** elements in-place.
- You are evaluating **opposite-end boundaries** (`left` and `right`) where moving inward changes a metric predictably.

### Sub-Topics in Two Pointers
1. **Opposite-Ends Converging Pointers (`left = 0, right = n - 1`)** — Sorted pair/triplet sums, palindrome checks, container/trapping boundaries.
2. **Same-Direction Read/Write Pointers (`slow` & `fast`)** — In-place deduplication, element removal, partition/Dutch National Flag (`0s, 1s, 2s`).
3. **Dual-Sequence / Merge Pointers (`i` on A, `j` on B)** — Merging sorted arrays, comparing version/typed strings, intersection/closest pair across two arrays.

---

## Sub-Topic 1: Opposite-Ends Converging Pointers

### Mental Model & Invariant
Place `left` at the start and `right` at the end of a sorted or boundary-driven structure. At each step, evaluate the current pair or boundary state and discard whichever end **cannot** be part of a better/valid solution:
- In a sorted array for target sum: if `arr[left] + arr[right] > target`, any element paired with `arr[right]` is also too large, so decrement `right`. If `< target`, increment `left`.

### C++ Template: Opposite-Ends Two Pointers

```cpp
#include <bits/stdc++.h>
using namespace std;

pair<int, int> twoSumSortedTemplate(const vector<int>& nums, int target) {
    int left = 0;
    int right = static_cast<int>(nums.size()) - 1;

    while (left < right) {
        long long sum = static_cast<long long>(nums[left]) + nums[right];
        if (sum == target) {
            return {left, right};
        } else if (sum < target) {
            ++left;   // Need a larger value -> move left pointer right
        } else {
            --right;  // Need a smaller value -> move right pointer left
        }
    }

    return {-1, -1};
}
```

### Worked Examples (Opposite-Ends)

#### Example 1: Sorted Two Sum (`nums = [2, 7, 11, 15]`, `target = 9`)
- `left = 0 (2), right = 3 (15)` -> `sum = 17 > 9` -> `--right` (`right = 2`).
- `left = 0 (2), right = 2 (11)` -> `sum = 13 > 9` -> `--right` (`right = 1`).
- `left = 0 (2), right = 1 (7)` -> `sum = 9 == 9` -> found indices `(0, 1)`.

#### Example 2: 3Sum Without Duplicate Triplets (`nums = [-1, 0, 1, 2, -1, -4]`, `target = 0`)
- Sort first: `[-4, -1, -1, 0, 1, 2]`.
- Fix `i` as anchor (`nums[i]`). Run two pointers `lo = i + 1, hi = n - 1` for `-nums[i]`.
- Skip duplicate anchors (`if (i > 0 && nums[i] == nums[i - 1]) continue;`) and skip duplicate `lo`/`hi` values after recording a valid triplet.

#### Example 3: Container With Most Water (`height = [1, 8, 6, 2, 5, 4, 8, 3, 7]`)
- Area is `min(height[left], height[right]) * (right - left)`.
- Move the pointer at the **shorter** line inward: moving the taller line inward can never increase `min(h[left], h[right])` while width strictly decreases.

#### Example 4: Valid Palindrome With Non-Alphanumeric Filtering (`s = "A man, a plan, a canal: Panama"`)
- Advance `left` until `isalnum(s[left])`; retreat `right` until `isalnum(s[right])`.
- Compare `tolower(s[left])` and `tolower(s[right])`; if unequal, return `false`.

### Failure Modes & When to Rethink (Opposite-Ends)
- **Unsorted array when original indices are required:** Sorting scrambles indices. If you must return original indices (like classic Two Sum), switch to **Hash Map** in $O(N)$.
- **Non-monotonic movement rule:** Opposite-end pointers require that moving `left` or `right` predictably increases or decreases the objective. If moving either pointer could make the objective go either way (e.g., arbitrary 2D/general pairs without monotonicity), rethink using **Hash Map**, **Binary Search per element**, or **Sorting + Sweep**.
- **Duplicate explosion in count/triplet problems:** Forgetting duplicate-skipping logic produces repeated answers; conversely, deduplicating early can break count-of-pairs problems where distinct indices matter.

### Practice Problems (Opposite-Ends, Increasing Difficulty)
1. **[Easy] Valid Palindrome** — [LeetCode 125](https://leetcode.com/problems/valid-palindrome/)
   - *Variation:* Character filtering + case-insensitive inward scan.
2. **[Medium] Two Sum II - Input Array Is Sorted** — [LeetCode 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
   - *Variation:* Classic sorted opposite-end sum with 1-based indexing and `long long` safety.
3. **[Medium] Container With Most Water** — [LeetCode 11](https://leetcode.com/problems/container-with-most-water/)
   - *Variation:* Boundary-shrinking greedy invariant governed by the shorter height.
4. **[Medium] 3Sum** — [LeetCode 15](https://leetcode.com/problems/3sum/)
   - *Variation:* Anchor + two-pointer sweep with duplicate elimination on both outer and inner pointers.
5. **[Medium] 3Sum Closest** — [LeetCode 16](https://leetcode.com/problems/3sum-closest/)
   - *Variation:* Minimizing `abs(currentSum - target)` instead of exact equality.
6. **[Medium] Boats to Save People** — [LeetCode 881](https://leetcode.com/problems/boats-to-save-people/)
   - *Variation:* Pairing heaviest + lightest under a capacity ceiling (`<= limit`).

---

## Sub-Topic 2: Same-Direction Read/Write Pointers

### Mental Model & Invariant
Use a `write` (or `slow`) pointer to track the end of the **confirmed/compacted valid prefix**, and a `read` (or `fast`) scanner to inspect every element once:
- Everything in `[0, write)` satisfies the required invariant.
- Every element from `write` to `read - 1` has been processed or discarded.

### C++ Template: Same-Direction Read/Write & 3-Way Partition

```cpp
// Compact in-place: keep elements matching `keep(x)`
int compactInPlaceTemplate(vector<int>& nums) {
    int write = 0;
    for (int read = 0; read < static_cast<int>(nums.size()); ++read) {
        if (nums[read] != 0) { // Example predicate: remove zeros
            nums[write++] = nums[read];
        }
    }
    // Optional: fill remaining tail [write, n - 1] with 0
    for (int i = write; i < static_cast<int>(nums.size()); ++i) {
        nums[i] = 0;
    }
    return write;
}

// Dutch National Flag: 3-way partition into < pivot, == pivot, > pivot
void sortColorsTemplate(vector<int>& nums) {
    int low = 0, mid = 0;
    int high = static_cast<int>(nums.size()) - 1;

    while (mid <= high) {
        if (nums[mid] == 0) {
            swap(nums[low++], nums[mid++]);
        } else if (nums[mid] == 1) {
            ++mid;
        } else {
            swap(nums[mid], nums[high--]);
        }
    }
    // Note: do NOT increment `mid` after swapping with `high`,
    // because the incoming `nums[high]` is uninspected.
}
```

### Worked Examples (Same-Direction)

#### Example 1: Remove Duplicates From Sorted Array (`nums = [0, 0, 1, 1, 1, 2, 2, 3]`)
- `write = 1` (since index `0` is always kept if non-empty).
- Scan `read` from `1` to `n - 1`: whenever `nums[read] != nums[write - 1]`, set `nums[write++] = nums[read]`.
- Result prefix length is `write = 4` (`[0, 1, 2, 3, ...]`).

#### Example 2: Move Zeroes While Preserving Relative Order (`nums = [0, 1, 0, 3, 12]`)
- Compact non-zeros to `0..write-1` (`[1, 3, 12]`), then set `nums[write..n-1] = 0` (`[1, 3, 12, 0, 0]`).
- Preserves stability (relative order of non-zero elements) in $O(N)$ time and $O(1)$ space.

#### Example 3: Sort Colors / 3-Way Partition (`nums = [2, 0, 2, 1, 1, 0]`)
- Maintain three regions: `[0, low)` all `0`s, `[low, mid)` all `1`s, `(high, n - 1]` all `2`s, with `[mid, high]` unknown.
- Swapping with `high` brings an unknown value to `mid`, so keep `mid` fixed on that iteration.

### Failure Modes & When to Rethink (Same-Direction)
- **Order-sensitive grouping where elements are not adjacent:** Removing duplicates or compacting with `write` works cleanly on sorted arrays or filter predicates, not when grouping arbitrary scattered keys—use a **Hash Map / Frequency Count** instead.
- **Advancing `mid` after swapping with `high` in 3-way partition:** That leaves an unexamined element in the middle and causes wrong colors/values. Always verify which region is already inspected before moving a pointer.
- **Finding shortest/longest contiguous subarray under a sum constraint:** Use **Sliding Window** (Pattern 01) or **Prefix Sum** (Pattern 04) instead of read/write pointers.

### Practice Problems (Same-Direction, Increasing Difficulty)
1. **[Easy] Remove Duplicates from Sorted Array** — [LeetCode 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)
   - *Variation:* Sorted array deduplication tracking last kept element.
2. **[Easy] Move Zeroes** — [LeetCode 283](https://leetcode.com/problems/move-zeroes/)
   - *Variation:* Stable compaction + tail zero-fill in $O(1)$ space.
3. **[Medium] Remove Duplicates from Sorted Array II** — [LeetCode 80](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)
   - *Variation:* Allow **at most two** occurrences by comparing `nums[read]` against `nums[write - 2]`.
4. **[Medium] Sort Colors** — [LeetCode 75](https://leetcode.com/problems/sort-colors/)
   - *Variation:* Three-pointer Dutch National Flag partition (`low`, `mid`, `high`).
5. **[Medium] Partition Array According to Given Pivot** — [LeetCode 2161](https://leetcode.com/problems/partition-array-according-to-given-pivot/)
   - *Variation:* Order-preserving 3-way split (`< pivot`, `== pivot`, `> pivot`).

---

## Sub-Topic 3: Dual-Sequence / Merge Pointers

### Mental Model & Invariant
Maintain one pointer per input sequence (`i` on first, `j` on second) and advance whichever pointer currently lags behind or needs to catch up to satisfy the target condition.

### C++ Template: Dual-Sequence Pointers

```cpp
vector<int> mergeSortedArraysTemplate(const vector<int>& a, const vector<int>& b) {
    int i = 0, j = 0;
    int m = static_cast<int>(a.size()), n = static_cast<int>(b.size());
    vector<int> merged;
    merged.reserve(m + n);

    while (i < m && j < n) {
        if (a[i] <= b[j]) {
            merged.push_back(a[i++]);
        } else {
            merged.push_back(b[j++]);
        }
    }
    while (i < m) merged.push_back(a[i++]);
    while (j < n) merged.push_back(b[j++]);

    return merged;
}
```

### Worked Examples (Dual-Sequence)

#### Example 1: Is Subsequence (`s = "abc"`, `t = "ahbgdc"`)
- Advance `j` across `t`; whenever `s[i] == t[j]`, advance `i` too.
- Returns `true` iff `i == static_cast<int>(s.size())` at the end.

#### Example 2: Backspace String Compare (`s = "ab#c"`, `t = "ad#c"`)
- Walk backward from the end of both strings using `i` and `j`, skipping characters covered by pending `'#'` counts before comparing visible characters in $O(1)$ space.

#### Example 3: Merge Sorted Array In-Place (`nums1` with trailing zeros, `nums2`)
- Fill from the **back** (`write = m + n - 1`, `p1 = m - 1`, `p2 = n - 1`) so writing to `nums1` never overwrites unread elements of `nums1`.

### Failure Modes & When to Rethink (Dual-Sequence)
- **Merging forward into an in-place buffer:** Writing from index `0` overwrites unvisited elements in `nums1`; always merge **backward** when writing in-place at the end.
- **Unsorted inputs in set/intersection/closest-difference queries:** Two-pointer sweeps across two sequences rely on sorted or structured order; if unsorted and order does not matter, use a **Hash Set / Frequency Map** instead.
- **Many repeated range/prefix queries between two arrays:** Switch to **Binary Search (`lower_bound` / `upper_bound`)** or **Prefix Sums**.

### Practice Problems (Dual-Sequence, Increasing Difficulty)
1. **[Easy] Merge Sorted Array** — [LeetCode 88](https://leetcode.com/problems/merge-sorted-array/)
   - *Variation:* Reverse two-pointer merge into a pre-sized buffer without extra space.
2. **[Easy] Is Subsequence** — [LeetCode 392](https://leetcode.com/problems/is-subsequence/)
   - *Variation:* Forward pointer matching across two strings; note the follow-up (many queries on fixed `t` -> binary search on indexed positions).
3. **[Easy] Backspace String Compare** — [LeetCode 844](https://leetcode.com/problems/backspace-string-compare/)
   - *Variation:* Backward pointer scan with skip counters for $O(1)$ space.
4. **[Medium] Intersection of Two Arrays II** — [LeetCode 350](https://leetcode.com/problems/intersection-of-two-arrays-ii/)
   - *Variation:* Sorted two-pointer walk vs. hash map frequency table (when unsorted or disk/stream-sized).
5. **[Medium] Compare Version Numbers** — [LeetCode 165](https://leetcode.com/problems/compare-version-numbers/)
   - *Variation:* Parse dot-separated numeric segments across two strings with unequal lengths.
