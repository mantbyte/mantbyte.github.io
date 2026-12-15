---
layout: post
title: 'Daily DSA: Maximum Score from Subgrid Operations (Hard)'
date: 2026-12-15 12:45:32 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Maximum Score
  from Subgrid Operations.'
cover_image: /assets/images/posts/daily-dsa-maximum-score-from-subgrid-operations-2026-12-15-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given an $N \times M$ grid of integers, represented by a 2D vector `grid`. You can choose to modify the values in the grid according to certain operations, but the primary goal is to maximize the score.

The score is calculated by the sum of elements in the grid *after* applying any valid non-overlapping horizontal segment modifications, or more specifically, you can choose to partition the grid columns into blocks, or apply column-wise prefix/suffix operations.

Formally, let's consider a variation: You want to choose a sequence of non-overlapping subgrids, or simpler, for each column, you can independently choose a contiguous range of rows to "highlight". The score of a highlighted cell is its value, and unhighlighted cells contribute 0. However, to make it challenging, no two adjacent columns can have their highlighted intervals overlap in a way that violates a staircase shape, or more precisely: for each column $j$, you choose two indices $0 \le L_j \le R_j \le N$, and all cells $(i, j)$ where $L_j \le i < R_j$ are added to your score. The cost constraint is that the sequence of intervals must form a valid mountain or non-decreasing/non-increasing contour, but let's define the exact rule: 

Given the grid, find the maximum possible sum of selected elements such that for every column $j$, you choose a single interval $[L_j, R_j]$, with the restriction that the difference between adjacent column intervals is bounded, or more classically, compute the maximum weight path profile across columns. 

Let's simplify to a standard competitive programming variant: For each column, you choose a single range of rows to take. Across columns, the starting row of the chosen interval must be non-decreasing, and the ending row must be non-decreasing. That is, $L_{j-1} \le L_j$ and $R_{j-1} \le R_j$ for all $1 \le j < M$.

Return the maximum total sum of values within the chosen intervals.

## Examples

### Example 1:
```
Input: grid = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
Output: 33
Explanation: 
We can choose intervals for each column:
Column 0: rows [1, 3) -> values [4, 7] (sum = 11)
Column 1: rows [1, 3) -> values [5, 8] (sum = 13)
Column 2: rows [2, 3) -> values [9] (sum = 9)
Total sum = 11 + 13 + 9 = 33.
Here L = [1, 1, 2] (non-decreasing) and R = [3, 3, 3] (non-decreasing).
```

### Example 2:
```
Input: grid = [[5, 1], [1, 5]]
Output: 10
Explanation:
Column 0: rows [0, 1) -> value [5]
Column 1: rows [1, 2) -> value [5]
Total sum = 10.
```

## Constraints
- $N, M \ge 1$
- $N \times M \le 2500$
- $0 \le \text{grid}[i][j] \le 10^5$

## Approach
This problem can be solved using Dynamic Programming. 

Let $DP(j, l, r)$ be the maximum sum up to column $j$ where the chosen interval in column $j$ is $[l, r]$. Since $N$ and $M$ can be up to around $50$ ($N \times M \le 2500$), the number of states for a single column is $O(N^2)$. Across $M$ columns, a naive transition would take $O(N^4)$, which is too slow ($50^4 = 6.25 \times 10^6$ operations per column transition, leading to $TTE$).

We need to optimize the transition. Notice the monotonicity condition: $l_{j-1} \le l_j$ and $r_{j-1} \le r_j$. 
This means to compute $DP(j, l, r)$, we need the maximum of $DP(j-1, l', r')$ where $l' \le l$ and $r' \le r$.
This is a 2D prefix maximum query! We can maintain 2D prefix maximums of the previous column's DP table. 
Since updating and querying 2D prefix max takes $O(1)$ after $O(N^2)$ preprocessing per column, the overall time complexity drops to $O(M \cdot N^2)$, which easily passes within the time limits.

## C++ Code

```cpp
#include <vector>
#include <algorithm>
#include <cstring>

using namespace std;

class Solution {
public:
    long long maximumScore(vector<vector<int>>& grid) {
        int n = grid.size();
        int m = grid[0].size();

        // Precompute column prefix sums for O(1) interval sum queries
        vector<vector<long long>> pref(n + 1, vector<long long>(m, 0));
        for (int j = 0; j < m; ++j) {
            for (int i = 0; i < n; ++i) {
                pref[i + 1][j] = pref[i][j] + grid[i][j];
            }
        }

        auto get_sum = [&](int j, int l, int r) {
            if (l >= r) return 0LL;
            return pref[r][j] - pref[l][j];
        };

Logan:
        // dp[l][r] for the current column
        vector<vector<long long>> dp(n + 1, vector<long long>(n + 1, -1e18));

        // Base case for column 0
        for (int l = 0; l <= n; ++l) {
            for (int r = l; r <= n; ++r) {
                dp[l][r] = get_sum(0, l, r);
            }
        }

        // Iterate through columns
        for (int j = 1; j < m; ++j) {
            // Compute 2D prefix maximums of dp
            vector<vector<long long>> pref_max(n + 1, vector<long long>(n + 1, -1e18));
            for (int l = 0; l <= n; ++l) {
                for (int r = 0; r <= n; ++r) {
                    long long val = dp[l][r];
                    if (l > 0) val = max(val, pref_max[l - 1][r]);
                    if (r > 0) val = max(val, pref_max[l][r - 1]);
                    if (l > 0 && r > 0) val = max(val, -pref_max[l - 1][r - 1] + pref_max[l - 1][r] + pref_max[l][r - 1] - pref_max[l-1][r-1]); // inclusion-exclusion if needed, but standard 2D prefix max is simpler:
                }
            }
            
            // Standard 2D prefix max implementation:
            auto max2d = vector<vector<long long>>(n + 1, vector<long long>(n + 1, -1e18));
            for (int l = 0; l <= n; ++l) {
                for (int r = 0; r <= n; ++r) {
                    max2d[l][r] = dp[l][r];
                    if (l > 0) max2d[l][r] = max(max2d[l][r], max2d[l - 1][r]);
                    if (r > 0) max2d[l][r] = max(max2d[l][r], max2d[l][r - 1]);
                    if (l > 0 && r > 0) max2d[l][r] = max(max2d[l][r], max2d[l - 1][r - 1]);
                }
            }

            vector<vector<long long>> next_dp(n + 1, vector<long long>(n + 1, -1e18));
            for (int l = 0; l <= n; ++l) {
                for (int r = l; r <= n; ++r) {
                    long long best_prev = max2d[l][r];
                    if (best_prev > -1e17) {
                        next_dp[l][r] = best_prev + get_sum(j, l, r);
                    }
                }
            }
            dp = move(next_dp);
        }

        long long ans = -1e18;
        for (int l = 0; l <= n; ++l) {
            for (int r = l; r <= n; ++r) {
                ans = max(ans, dp[l][r]);
            }
        }

        return ans;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $\mathcal{O}(M \cdot N^2)$, where $N$ is the number of rows and $M$ is the number of columns. For $N \times M \le 2500$, this executes within optimal milliseconds.
- **Space Complexity:** $\mathcal{O}(N^2)$ to store the DP table and 2D prefix maximums for adjacent column transitions.
{% endraw %}
