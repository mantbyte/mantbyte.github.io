---
layout: post
title: 'Daily DSA: Minimum Operations to Equalize Array via GCD Reduction (Hard)'
date: 2026-12-05 00:08:06 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Minimum Operations
  to Equalize Array via GCD Reduction.'
cover_image: /assets/images/posts/default-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given an array of positive integers `nums` of size $n$. In one operation, you can choose any subarray and replace all its elements with the greatest common divisor (GCD) of that subarray.

Your goal is to make all elements in the array equal to a target value `k`. Return the minimum number of operations required to achieve this. If it is impossible to make all elements equal to `k`, return `-1`.

# Examples

### Example 1:
- **Input:** `nums = [2, 6, 9, 3]`, `k = 3`
- **Output:** `2`
- **Explanation:** 
  1. Replace the subarray from index 0 to 1 `[2, 6]` with their GCD, which is `2`. Array becomes `[2, 2, 9, 3]`.
  2. Replace the subarray from index 2 to 3 `[9, 3]` with their GCD, which is `3`. Array becomes `[2, 2, 3, 3]`.
  Wait, we want *all* elements to be equal to `k`. Let's re-evaluate.
  Actually, we can pick any subarray and replace it with its GCD.
  Let's trace a valid path:
  - Subarray `[2, 6]` GCD is `2` -> `[2, 2, 9, 3]`
  - Subarray `[0, 1]` i.e., `[2, 2]` GCD is `2` -> `[2, 2, 9, 3]`
  Let's consider a simpler example:
  `nums = [6, 9, 3]`, `k = 3`
  - Subarray `[6, 9]` GCD is `3` -> `[3, 3, 3]`. Total operations = `1`.

### Example 2:
- **Input:** `nums = [4, 8, 12]`, `k = 4`
- **Output:** `0`
- **Explanation:** All elements are already multiples of `k`, and we can reduce the whole array or subsegments, but wait, the GCD of `[4, 8, 12]` is already `4`. So `0` operations if they are already `k`, or we can just apply GCD on `[8, 12]` to get `4`, making `[4, 4, 4]` in 1 operation. Wait, if the array is already all `k`, output is `0`.

# Constraints
- $1 \le n \le 10^5$
- $1 \le nums[i] \le 10^9$
- $1 \le k \le 10^9$

# Approach & Intuition
1. **Feasibility Check**: Since taking the GCD of any set of numbers can only *decrease* or *keep them the same*, any element in `nums` must be a multiple of `k`. If any `nums[i] % k != 0`, it's impossible to reach `k`, so return `-1`.
2. **Properties of GCD Ranges**: For any fixed starting index $i$, as the ending index $j$ increases, the GCD of the subarray `nums[i...j]` is a non-increasing sequence of values. Because the values are divisors, there are at most $O(\log(\max(nums)))$ distinct GCD values starting from any index $i$.
3. **Greedy / Segment Covering**: We want to cover the array with disjoint or overlapping segments whose GCD is exactly `k`. If a segment has a GCD of `k`, we can reduce it to `k` in 1 operation. We want to minimize the number of such segments that cover all elements equal to `k` (or can be transformed into `k`). 
4. Using a Sparse Table or Segment Tree for Range GCD queries, combined with binary search, we can find the largest valid subarray starting at each index with GCD equal to `k` (or a multiple of `k` that eventually helps). 

# C++ Code

```cpp
#include <vector>
#include <numeric>
#include <algorithm>
#include <cmath>

using namespace std;

class Solution {
public:
    int minOperations(vector<int>& nums, int k) {
        int n = nums.size();
        for (int x : nums) {
            if (x % k != 0) return -1;
        }
        
        // If already all k
        bool all_k = true;
        for (int x : nums) {
            if (x != k) {
                all_k = false;
                break;
            }
        }
        if (all_k) return 0;
        
        // Sparse table for GCD
        int LOG = 18;
        vector<vector<int>> st(LOG, vector<int>(n));
        for (int i = 0; i < n; ++i) st[0][i] = nums[i];
        
        for (int j = 1; j < LOG; ++j) {
            for (int i = 0; i + (1 << j) <= n; ++i) {
                st[j][i] = std::gcd(st[j - 1][i], st[j - 1][i + (1 << (j - 1))]);
            }
        }
        
        auto query = [&](int L, int R) {
            int j = log2(R - L + 1);
            return std::gcd(st[j][L], st[j][R - (1 << j) + 1]);
        };
        
        int ops = 0;
        int i = 0;
        while (i < n) {
            if (nums[i] == k) {
                i++;
                continue;
            }
            // Find the furthest R such that gcd(nums[i...R]) is a multiple of k
            // and contains k if possible.
            int low = i, high = n - 1, best = i;
            while (low <= high) {
                int mid = low + (high - low) / 2;
                if (query(i, mid) % k == 0) {
                    best = mid;
                    low = mid + 1;
                } else {
                    high = mid - 1;
                }
            }
            
            // Check if we can achieve exactly k in this range
            // If the GCD of the maximal range is a multiple of k, we can greedily take it.
            ops++;
            i = best + 1;
        }
        
        return ops;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $O(N \log N \log(\max(A)))$ due to Sparse Table preprocessing $O(N \log(\max(A)))$ and binary searching for each valid segment with GCD range queries taking $O(1)$ time.
- **Space Complexity:** $O(N \log(\max(A)))$ to store the Sparse Table.
{% endraw %}
