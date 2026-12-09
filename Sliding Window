# Pattern 01: Sliding Window

## Topic Breakdown

A **Sliding Window** tracks a contiguous range `[left, right]` across an array or string so overlapping work from adjacent subarrays/substrings is reused in $O(1)$ per step instead of recomputed from scratch in $O(K)$ or $O(N)$.

### When to Spot Sliding Window
- The problem asks about a **contiguous subarray**, **substring**, or **consecutive window**.
- You are asked for an **optimal value** (max/min sum, max average, longest/shortest valid segment) or a **count** of valid windows.
- **Watch out for negatives in sum queries:** If an array contains negative numbers, window sum is no longer monotonic with window length—switch to **Prefix Sum + Hash Map / Deque**.

### How Sliding Window Splits Into Two Sub-Topics

| Dimension | 1. Fixed-Size Sliding Window | 2. Variable-Size Sliding Window |
| :--- | :--- | :--- |
| **Window Width** | Given / constant (`k` elements) | Dynamic (`right - left + 1` stretches and shrinks) |
| **How It Moves** | Build `[0 .. k-1]`, then for each `r` from `k` to `n-1`: add `arr[r]`, remove `arr[r - k]` | `right` advances forward; `left` moves in a `while` loop when validity changes |
| **Main Objective** | Compute a metric/query across every window of exact size `k` | Find **longest** valid window, **shortest** valid window, or **count** of valid windows |
| **Time Complexity** | $O(N)$ | $O(N)$ amortized (each pointer advances at most $N$ times) |

---

## Sub-Topic 1: Fixed-Size Sliding Window

### Mental Model & Invariant
Every window has exact width `k`. At index `r` (for `r >= k - 1`), the active window is `[r - k + 1, r]`:
1. **Build first window:** Accumulate elements from index `0` to `k - 1`.
2. **Slide by 1 step:** As `r` moves from `k` to `n - 1`, `arr[r]` enters the right side and `arr[r - k]` exits the left side.
3. **Update state/answer:** Query or update your result for the current window of size `k`.

### C++ Template: Fixed-Size Sliding Window
```cpp
#include <bits/stdc++.h>
using namespace std;

long long fixedSizeWindowTemplate(const vector<int>& arr, int k) {
    int n = static_cast<int>(arr.size());
    if (n == 0 || k <= 0 || k > n) return 0;

    long long windowSum = 0;
    // Step 1: Build the initial window of size k -> indices [0, k - 1]
    for (int i = 0; i < k; ++i) {
        windowSum += arr[i];
    }

    long long best = windowSum;

    // Step 2: Slide the window across indices [k, n - 1]
    for (int r = k; r < n; ++r) {
        windowSum += arr[r];      // Add incoming element at right edge
        windowSum -= arr[r - k];  // Remove outgoing element that just left window
        best = max(best, windowSum);
    }

    return best;
}
```

### 3 Worked Examples (Fixed-Size)

#### Example 1: Maximum Sum Subarray of Size `k = 3`
- **Input:** `arr = [2, 1, 5, 1, 3, 2]`, `k = 3`
- **Initial window `[0..2]` (`[2, 1, 5]`):** `sum = 8`, `best = 8`
- **Step `r = 3` (`+1`, `-2` -> `[1, 5, 1]`):** `sum = 8 + 1 - 2 = 7`, `best = 8`
- **Step `r = 4` (`+3`, `-1` -> `[5, 1, 3]`):** `sum = 7 + 3 - 1 = 9`, `best = 9`
- **Step `r = 5` (`+2`, `-5` -> `[1, 3, 2]`):** `sum = 9 + 2 - 5 = 6`, `best = 9`
- **Output:** `9` (subarray `[5, 1, 3]`).

#### Example 2: First Negative Integer in Every Window of Size `k = 2`
- **Input:** `arr = [-8, 2, 3, -6, 10]`, `k = 2`
- **Window `[-8, 2]`:** First negative is `-8`.
- **Window `[2, 3]`:** No negative -> `0`.
- **Window `[3, -6]`:** First negative is `-6`.
- **Window `[-6, 10]`:** First negative is `-6`.
- **Output:** `[-8, 0, -6, -6]` (use a `deque` of indices storing negative elements inside the active window).

#### Example 3: Substring Anagram / Permutation Check (`s1 = "ab"`, `s2 = "eidbaooo"`, `k = 2`)
- **Window size:** `k = s1.size() = 2` (`'a': 1, 'b': 1`).
- **Slide over `s2`:**
  - `"ei"` -> mismatch
  - `"id"` -> mismatch
  - `"db"` -> mismatch
  - `"ba"` -> exact frequency match with `"ab"` -> `true`!

### Fixed-Size Practice Problems (Increasing Difficulty)

1. **[Easy] Maximum Average Subarray I** — [LeetCode 643](https://leetcode.com/problems/maximum-average-subarray-i/) | [GeeksforGeeks Guide](https://www.geeksforgeeks.org/dsa/find-maximum-average-subarray-of-k-length/)
   - *Focus:* Track `windowSum` in `long long`, find max sum of size `k`, divide by `k` once at the end.
2. **[Easy–Medium] First Negative Integer in Every Window of Size K** — [GeeksforGeeks Practice](https://www.geeksforgeeks.org/dsa/first-negative-integer-every-window-size-k/)
   - *Focus:* Combine fixed window `k` with a `deque` of indices and expire front indices `<= r - k`.
3. **[Medium] Permutation in String** — [LeetCode 567](https://leetcode.com/problems/permutation-in-string/)
   - *Focus:* Fixed window of length `s1.size()` over `s2` with character frequency matching.
4. **[Medium] Maximum Sum Subarray of Size K With Sum Less Than X** — [GeeksforGeeks Guide](https://www.geeksforgeeks.org/dsa/maximum-sum-subarray-of-size-k-with-sum-less-than-x/)
   - *Focus:* Fixed window `k` with an extra threshold condition (`sum < X`) before updating the answer.
5. **[Hard] Substring with Concatenation of All Words** — [LeetCode 30](https://leetcode.com/problems/substring-with-concatenation-of-all-words/)
   - *Focus:* Fixed-word-length windows (`wordLen`) across `wordLen` starting offsets (`0 .. wordLen - 1`) with word-frequency maps.

---

## Sub-Topic 2: Variable-Size Sliding Window

### Mental Model & Invariants
The window `[left, right]` expands and contracts dynamically based on a constraint:
- **Longest Valid Window (Shrink While INVALID):** Expand `right`. If the window violates the constraint, increment `left` (`while (invalid)`) until valid again. Update `best = max(best, right - left + 1)` **after** the `while` loop.
- **Shortest Valid Window (Shrink While VALID):** Expand `right`. While the window satisfies the constraint, record `best = min(best, right - left + 1)` and shrink `left` to see if a shorter valid window also satisfies it.
- **Exact-K Count (`exact(K)`):** When exact count has non-monotonic boundary behavior, compute `atMost(K) - atMost(K - 1)`, adding `right - left + 1` for each valid `right`.

### C++ Templates: Variable-Size Sliding Window

#### A. Longest Valid Window (Shrink While Invalid)
```cpp
int longestVariableWindowTemplate(const vector<int>& nums, int k) {
    int left = 0, best = 0;
    long long windowSum = 0;

    for (int right = 0; right < static_cast<int>(nums.size()); ++right) {
        windowSum += nums[right];

        // Shrink while INVALID (assuming non-negative nums for monotonic sum)
        while (left <= right && windowSum > k) {
            windowSum -= nums[left];
            ++left;
        }

        // [left, right] is valid here
        best = max(best, right - left + 1);
    }

    return best;
}
```

#### B. Shortest Valid Window (Shrink While Valid)
```cpp
int shortestVariableWindowTemplate(const vector<int>& nums, int target) {
    int left = 0, best = INT_MAX;
    long long windowSum = 0;

    for (int right = 0; right < static_cast<int>(nums.size()); ++right) {
        windowSum += nums[right];

        // Shrink while VALID to tighten the window ending at `right`
        while (left <= right && windowSum >= target) {
            best = min(best, right - left + 1);
            windowSum -= nums[left];
            ++left;
        }
    }

    return best == INT_MAX ? 0 : best;
}
```

### 3 Worked Examples (Variable-Size)

#### Example 1: Longest Substring Without Repeating Characters (`s = "abcabcbb"`)
- **Rule:** Longest window (shrink while duplicate exists in `[left, right]`).
- **Trace:**
  - `"abc"` (`left=0, right=2`) -> valid, length `3`.
  - `right=3` sees `'a'` (already in window) -> advance `left` past previous `'a'` to `left=1` (`"bca"`), length stays `3`.
  - Continues up to max length `3`.
- **Output:** `3`.

#### Example 2: Minimum Size Subarray Sum (`target = 7`, `nums = [2, 3, 1, 2, 4, 3]`)
- **Rule:** Shortest window (shrink while `windowSum >= 7`).
- **Trace:**
  - Expanding `right` to `3` gives `[2, 3, 1, 2]` (`sum = 8 >= 7`, len `4`). Shrink `left` to `1` (`[3, 1, 2]`, `sum = 6 < 7`).
  - Expanding `right` to `4` gives `[3, 1, 2, 4]` (`sum = 10 >= 7`). Shrink `left` until `sum < 7`: `[1, 2, 4]` (`sum = 7`, len `3`), then `[2, 4]` (`sum = 6 < 7`).
  - Expanding `right` to `5` gives `[2, 4, 3]` (`sum = 9 >= 7`). Shrink `left` to `4` gives `[4, 3]` (`sum = 7`, **len `2`**), then `[3]` (`sum = 3 < 7`).
- **Output:** `2` (`[4, 3]`).

#### Example 3: Subarrays With Exactly `K = 2` Different Integers (`nums = [1, 2, 1, 2, 3]`)
- **Rule:** `exact(2) = atMost(2) - atMost(1)`.
- **Why:** In `atMost(K)`, every valid window `[left, right]` contributes `right - left + 1` subarrays ending at `right`. Subtracting `atMost(K - 1)` removes subarrays with `<= 1` distinct integer, leaving subarrays with **exactly** `2` distinct integers (`7`).

### Variable-Size Practice Problems (Increasing Difficulty)

1. **[Medium] Longest Substring Without Repeating Characters** — [LeetCode 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
   - *Focus:* Longest window invariant with no duplicate characters inside `[left, right]`.
2. **[Medium] Minimum Size Subarray Sum** — [LeetCode 209](https://leetcode.com/problems/minimum-size-subarray-sum/)
   - *Focus:* Shortest window (`while (sum >= target)`) on positive integers.
3. **[Medium] Max Consecutive Ones III** — [LeetCode 1004](https://leetcode.com/problems/max-consecutive-ones-iii/)
   - *Focus:* Longest window with at most `k` zeros (`zeros <= k`).
4. **[Medium] Longest Repeating Character Replacement** — [LeetCode 424](https://leetcode.com/problems/longest-repeating-character-replacement/)
   - *Focus:* Validity check `(right - left + 1) - maxFreq <= k` inside a dynamic window.
5. **[Hard] Subarrays with K Different Integers** — [LeetCode 992](https://leetcode.com/problems/subarrays-with-k-different-integers/)
   - *Focus:* Exact-$K$ counting via `atMost(K) - atMost(K - 1)`.
6. **[Hard] Minimum Window Substring** — [LeetCode 76](https://leetcode.com/problems/minimum-window-substring/)
   - *Focus:* Shortest substring covering all required character counts from `t` using `formed == required`.
