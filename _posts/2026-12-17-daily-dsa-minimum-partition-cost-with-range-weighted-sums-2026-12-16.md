---
layout: post
title: 'Daily DSA: Minimum Partition Cost with Range Weighted Sums (Hard)'
date: 2026-12-17 01:16:19 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Minimum Partition
  Cost with Range Weighted Sums.'
cover_image: /assets/images/posts/daily-dsa-minimum-partition-cost-with-range-weighted-sums-2026-12-16-cover.png
cover_caption: ''
---

{% raw %}
### Problem Description

You are given an array of positive integers `nums` of length $N$ and an integer $K$. You need to partition `nums` into exactly $K$ non-empty contiguous subarrays.

The **cost** of a contiguous subarray `nums[l..r]` (1-indexed, $1 \le l \le r \le N$) is defined as:
$$\text{Cost}(l, r) = (r - l + 1) \times \sum_{i=l}^r \text{nums}[i]$$

The total cost of a partition is the sum of costs of all $K$ subarrays. Return the **minimum possible total cost** to partition `nums` into $K$ contiguous subarrays.

---

### Examples

#### Example 1:
**Input:** `nums = [2, 3, 1, 4]`, `k = 2`  
**Output:** `20`  
**Explanation:**  
One optimal way to partition the array into 2 subarrays is:  
- Subarray 1: `[2, 3]` (length = 2, sum = 5) $\rightarrow$ cost = $2 \times 5 = 10$.  
- Subarray 2: `[1, 4]` (length = 2, sum = 5) $\rightarrow$ cost = $2 \times 5 = 10$.  
Total cost = $10 + 10 = 20$.

#### Example 2:
**Input:** `nums = [5, 1, 2]`, `k = 3`  
**Output:** `8`  
**Explanation:**  
Since $K = N$, each subarray consists of a single element:  
- Subarray 1: `[5]` $\rightarrow$ cost = $1 \times 5 = 5$.  
- Subarray 2: `[1]` $\rightarrow$ cost = $1 \times 1 = 1$.  
- Subarray 3: `[2]` $\rightarrow$ cost = $1 \times 2 = 2$.  
Total cost = $5 + 1 + 2 = 8$.

---

### Constraints

- $1 \le K \le N \le 3000$
- $1 \le \text{nums}[i] \le 10^5$

---

### Approach & Intuition

#### 1. Naive Dynamic Programming State
Let $dp[g][j]$ be the minimum cost to partition the first $j$ elements into $g$ subarrays.  
The state transition is:
$$dp[g][j] = \min_{0 \le m < j} \{ dp[g-1][m] + \text{Cost}(m + 1, j) \}$$
where $\text{Cost}(l, r) = (r - l + 1) \times (\text{pref}[r] - \text{pref}[l - 1])$, and $\text{pref}$ is the prefix sum array.

A straightforward 2D DP computation requires $O(K \cdot N^2)$ time complexity, which will TLE for $N, K \le 3000$.

#### 2. Monge Property & Quadrangle Inequality
Let $C(i, j) = \text{Cost}(i + 1, j)$. The cost function satisfies the **Quadrangle Inequality** (Monge property):
$$C(a, c) + C(b, d) \le C(a, d) + C(b, c) \quad \text{for all } a \le b \le c \le d$$

Because of this property, the optimal split point $opt[g][j]$ (the index $m$ that minimizes $dp[g][j]$) is monotonic with respect to $j$:
$$opt[g][j - 1] \le opt[g][j] \le opt[g][j + 1]$$

#### 3. Divide and Conquer Optimization
Since the decision boundary $opt[g][j]$ moves monotonically, we can compute all values for a fixed layer $g$ using **Divide and Conquer Optimization**:
1. To compute $dp[g][mid]$ for a range $[L, R]$, search for the optimal decision point $best\_opt$ in the range $[opt\_L, opt\_R]$.
2. Recursively solve for the left half $[L, mid - 1]$ with optimal decision upper bound $best\_opt$.
3. Recursively solve for the right half $[mid + 1, R]$ with optimal decision lower bound $best\_opt$.

For each group $g$, the recursion tree has depth $O(\log N)$, and at each level of the tree, the ranges of candidate choices total $O(N)$. Thus, each DP layer takes $O(N \log N)$ time.

Total time complexity is reduced from $O(K \cdot N^2)$ to $O(K \cdot N \log N)$.

---

### C++ Implementation

```cpp
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
private:
    using long64 = long long;
    static const long64 INF = 1e18;

    long64 get_cost(int l, int r, const vector<long64>& pref) {
        long64 len = r - l + 1;
        long64 sum = pref[r] - pref[l - 1];
        return len * sum;
    }

    void solve(int l, int r, int opt_l, int opt_r, 
               const vector<long64>& prev_dp, 
               vector<long64>& curr_dp, 
               const vector<long64>& pref) {
        if (l > r) return;

        int mid = l + (r - l) / 2;
        int best_opt = -1;
        long64 min_val = INF;

        int upper_bound = min(mid - 1, opt_r);
        for (int k = opt_l; k <= upper_bound; ++k) {
            if (prev_dp[k] == INF) continue;
            long64 cost = prev_dp[k] + get_cost(k + 1, mid, pref);
            if (cost < min_val) {
                min_val = cost;
                best_opt = k;
            }
        }

        curr_dp[mid] = min_val;

        if (best_opt != -1) {
            solve(l, mid - 1, opt_l, best_opt, prev_dp, curr_dp, pref);
            solve(mid + 1, r, best_opt, opt_r, prev_dp, curr_dp, pref);
        } else {
            solve(l, mid - 1, opt_l, opt_r, prev_dp, curr_dp, pref);
            solve(mid + 1, r, opt_l, opt_r, prev_dp, curr_dp, pref);
        }
    }

public:
    long long minPartitionCost(vector<int>& nums, int k) {
        int n = nums.size();
        vector<long64> pref(n + 1, 0);
        for (int i = 0; i < n; ++i) {
            pref[i + 1] = pref[i] + nums[i];
        }

        vector<long64> prev_dp(n + 1, INF);
        prev_dp[0] = 0; // Base case: 0 elements partitioned into 0 groups

        for (int g = 1; g <= k; ++g) {
            vector<long64> curr_dp(n + 1, INF);
            solve(g, n, g - 1, n - 1, prev_dp, curr_dp, pref);
            prev_dp = move(curr_dp);
        }

        return prev_dp[n];
    }
};
```

---

### Complexity Analysis

- **Time Complexity:** $\mathcal{O}(K \cdot N \log N)$. For each of the $K$ layers, the divide and conquer framework processes each level of the recursion tree in $O(N)$ time across all nodes at that level. The depth of the recursion tree is $O(\log N)$.
- **Space Complexity:** $\mathcal{O}(N)$. We maintain two DP layers (`prev_dp` and `curr_dp`) of size $N + 1$ alongside the prefix sum array.
{% endraw %}
