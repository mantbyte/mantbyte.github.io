---
layout: post
title: 'Daily DSA: Minimum Operations to Equalize Array via Median and Prefix Sums
  (Medium)'
date: 2026-12-22 01:09:08 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Medium DSA problem: Minimum Operations
  to Equalize Array via Median and Prefix Sums.'
cover_image: /assets/images/posts/daily-dsa-minimum-operations-to-equalize-array-via-median-and-prefix-sums-2026-12-21-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given an integer array `nums` of size $n$. In one operation, you can increment or decrement any element of `nums` by 1. 

However, you must maintain a special condition: the cost of changing an element $x$ to $y$ is $|x - y|$. You want to make all elements in the array equal to some value $target$ such that the total operation cost is minimized.

Furthermore, you have $q$ queries. Each query provides a range $[L, R]$, and you need to find the minimum cost to make all elements in the subarray `nums[L...R]` equal to the same value.

Since the answer can be large, return the array of answers for the queries modulo $10^9 + 7$.

# Examples

### Example 1:
**Input:**
`nums = [1, 2, 9]`
`queries = [[0, 2], [1, 2]]`

**Output:**
`[8, 7]`

**Explanation:**
- For query `[0, 2]` (subarray `[1, 2, 9]`), the optimal target value to minimize absolute deviations is the median, which is `2`. The cost is $|1-2| + |2-2| + |9-2| = 1 + 0 + 7 = 8$.
- For query `[1, 2]` (subarray `[2, 9]`), the median is `2` (or `9`, both give cost `7`). Cost is $|2-2| + |9-2| = 7$.

### Example 2:
**Input:**
`nums = [4, 1, 2, 3]`
`queries = [[0, 3], [1, 3]]`

**Output:**
`[4, 2]`

**Explanation:**
- For query `[0, 3]` (sorted subarray `[1, 2, 3, 4]`), median can be chosen as `2` or `3`. Choosing `2` gives cost $|1-2| + |2-2| + |3-2| + |4-2| = 1 + 0 + 1 + 2 = 4$.

# Constraints:
- $1 \le n \le 10^5$
- $1 \le q \le 10^5$
- $1 \le nums[i] \le 10^9$
- $0 \le L \le R < n$

# Approach

1. **Mathematical Property**: To minimize the sum of absolute differences $\sum |nums[i] - target|$, the optimal $target$ is always the **median** of the subarray.
2. **Sorting and Prefix Sums**: 
   - Since queries involve subarrays, we cannot simply sort the original array because we lose indices. However, if we process queries offline by sorting them based on their right endpoint $R$, or if we use persistent data structures / coordinate compression, we can handle it.
   - Alternatively, a standard approach for offline range queries on sorted elements involves sorting queries by $R$, maintaining a Fenwick tree of sorted elements, and computing prefix sums for absolute deviations.
3. **Alternative Online Approach (Simplified for Binary Search + Prefix Sums)**:
   - If the queries are independent, we can sort the subarray elements. Let the sorted subarray be $A$. The median is at index $mid = L + (R - L) / 2$.
   - The cost can be rewritten using prefix sums of the sorted subarray: Elements $\le median$ and elements $\ge median$ can be grouped separately using prefix sums to compute $\sum_{i=L}^{mid} (median - A[i]) + \sum_{i=mid+1}^{R} (A[i] - median)$ in $O(1)$ time after sorting.
   - To make it efficient per query, we can use a Fenwick Tree or Segment Tree to maintain counts and sums of sorted elements dynamically, or sort queries offline.

# C++ Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> minOperations(vector<int>& nums, vector<vector<int>>& queries) {
        int n = nums.size();
        int q = queries.size();
        
        // Store queries with their original indices
        vector<vector<int>> q_indexed(q);
        for (int i = 0; i < q; ++i) {
            q_indexed[i] = {queries[i][0], queries[i][1], i};
        }
        
        // Sort queries by R endpoint for offline processing
        sort(q_indexed.begin(), q_indexed.end(), [](const vector<int>& a, const vector<int>& b) {
            return a[1] < b[1];
        });
        
        // Coordinate compression for values
        vector<int> vals = nums;
        sort(vals.begin(), vals.end());
        vals.erase(unique(vals.begin(), vals.end()), vals.end());
        
        int m = vals.size();
        // Fenwick trees for count and sum of elements
        vector<long long> count_bit(m + 1, 0);
        vector<long long> sum_bit(m + 1, 0);
        
        auto add = [&](int idx, long long val, vector<long long>& bit) {
            for (++idx; idx <= m; idx += idx & -idx) {
                bit[idx] += val;
            }
        };
        
        auto query_bit = [&](int idx, const vector<long long>& bit) {
            long long sum = 0;
            for (++idx; idx > 0; idx -= idx & -idx) {
                sum += bit[idx];
            }
            return sum;
        };
        
        vector<int> ans(q);
        int current_R = -1;
        int MOD = 1e9 + 7;
        
        for (auto& qry : q_indexed) {
            int L = qry[0], R = qry[1], idx = qry[2];
            
            while (current_R < R) {
                current_R++;
                int val_idx = lower_bound(vals.begin(), vals.end(), nums[current_R]) - vals.begin();
                add(val_idx, 1, count_bit);
                add(val_idx, nums[current_R], sum_bit);
            }
            
            // Find median element in range [L, R]
            int total_elements = R - L + 1;
            int target_count = (total_elements + 1) / 2;
            
            // Binary search in BIT for the median value
            int low = 0, high = m - 1, median_val_idx = 0;
            while (low <= high) {
                int mid = low + (high - low) / 2;
                if (query_bit(mid, count_bit) >= target_count) {
                    median_val_idx = mid;
                    high = mid - 1;
                } else {
                    low = mid + 1;
                }
            }
            
            long long median = vals[median_val_idx];
            
            // Calculate cost using prefix sums
            long long left_count = query_bit(median_val_idx, count_bit);
            long long left_sum = query_bit(median_val_idx, sum_bit);
            
            long long right_count = query_bit(m - 1, count_bit) - left_count;
            long long right_sum = query_bit(m - 1, sum_bit) - left_sum;
            
            long long cost = (median * left_count - left_sum) + (right_sum - median * right_count);
            ans[idx] = cost % MOD;
        }
        
        return ans;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $O((N + Q) \log N + Q \log M)$ where $N$ is the array size, $Q$ is the number of queries, and $M$ is the number of unique elements. Sorting queries takes $O(Q \log Q)$, and Fenwick tree operations take $O((N + Q) \log M)$.
- **Space Complexity:** $O(N + M + Q)$ to store compressed values, Fenwick trees, and offline queries.
{% endraw %}
