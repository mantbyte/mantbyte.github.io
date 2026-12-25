---
layout: post
title: 'Daily DSA: Lexicographically Smallest Array After At Most K Adjacent Swaps
  (Hard)'
date: 2026-12-25 22:29:38 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Lexicographically
  Smallest Array After At Most K Adjacent Swaps.'
cover_image: /assets/images/posts/daily-dsa-lexicographically-smallest-array-after-at-most-k-adjacent-swaps-2026-12-25-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

Given an array of integers `nums` and an integer `k`, you are allowed to swap any two **adjacent** elements in the array at most `k` times in total.

Return the lexicographically smallest array you can obtain after performing at most `k` swaps.

# Examples

### Example 1:
- **Input:** `nums = [3, 5, 2, 1]`, `k = 3`
- **Output:** `[2, 3, 5, 1]`
- **Explanation:** 
  - Swap index 1 and 2 (`5` and `2`): `[3, 2, 5, 1]` (Cost: 1)
  - Swap index 0 and 1 (`3` and `2`): `[2, 3, 5, 1]` (Cost: 1)
  - Total cost = 2 <= 3. We cannot make any further improvements without exceeding `k` swaps.

### Example 2:
- **Input:** `nums = [7, 6, 9, 2, 1]`, `k = 5`
- **Output:** `[2, 7, 6, 9, 1]`
- **Explanation:** 
  - Move `2` to the front by swapping it 3 times: `[2, 7, 6, 9, 1]` (Cost: 3)
  - Remaining budget: 2. Cannot move `1` to the front since it requires 4 swaps from its current position.

# Constraints
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`
- `1 <= k <= 10^9`

# Approach / Hint

1. **Greedy Strategy:** To make the array lexicographically smallest, we want to place the smallest possible elements at the earliest possible positions (from left to right).
2. **Cost Calculation:** Moving an element currently at index `i` to target index `j` (where `j < i`) using adjacent swaps costs `i - j - (number of elements already moved from positions < i to indices < j)`. Alternatively, we can use a Fenwick Tree (Binary Indexed Tree) to track the current positions of elements dynamically.
3. **Efficient Selection:** For each position from `0` to `N-1`, we want to find the smallest element whose cost to move to the current position is less than or equal to the remaining `k`. Since there could be duplicate values or multiple candidates, we can store indices of each value in sorted order using `std::queue` or `std::vector` combined with a Fenwick tree to query active positions.

# C++ Solution

```cpp
#include <vector>
#include <queue>
#include <numeric>
#include <algorithm>

using namespace std;

class FenwickTree {
    int n;
    vector<int> tree;
public:
    FenwickTree(int n) : n(n), tree(n + 1, 0) {}
    
    void add(int i, int delta) {
        for (++i; i <= n; i += i & -i)
            tree[i] += delta;
    }
    
    int query(int i) {
        int sum = 0;
        for (++i; i > 0; i -= i & -i)
            sum += tree[i];
        return sum;
    }
    
    int query(int l, int r) {
        return query(r) - query(l - 1);
    }
};

class Solution {
public:
    vector<int> getLexicographicallySmallestArray(vector<int>& nums, long long k) {
        int n = nums.size();
        vector<pair<int, int>> sorted_nums(n);
        for (int i = 0; i < n; ++i) {
            sorted_nums[i] = {nums[i], i};
        }
        
        // Group indices by value using a sorted structure or map
        // Since we want smallest values first, sorting pairs works perfectly.
        sort(sorted_nums.begin(), sorted_nums.end());
        
        // We will maintain the actual current positions using a Fenwick tree.
        // Initially all elements are present.
        FenwickTree bit(n);
        for (int i = 0; i < n; ++i) bit.add(i, 1);
        
        vector<int> original_pos(n);
        for (int i = 0; i < n; ++i) original_pos[i] = i;
        
        // To efficiently find available occurrences, we can group indices by value
        // Or since sorted_nums gives us values in increasing order, we can iterate through sorted_nums.
        // Wait, multiple identical values can exist. We should pick the one with the minimum cost.
        
        vector<bool> used(n, false);
        vector<int> result(n);
        
        // We can pre-group indices for each unique value
        // Or use an index pointer for each distinct value using vector of queues.
        vector<vector<int>> pos(n);
        // Map values to compressed IDs to group indices
        vector<int> vals = nums;
        sort(vals.begin(), vals.end());
        vals.erase(unique(vals.begin(), vals.end()), vals.end());
        
        for (int i = 0; i < n; ++i) {
            int id = lower_bound(vals.begin(), vals.end(), nums[i]) - vals.begin();
            pos[id].push_back(i);
        }
        
        vector<int> ptr(vals.size(), 0);
        
        for (int i = 0; i < n; ++i) {
            // Try to find the smallest available value whose move cost <= k
            int best_val_id = -1;
            int best_orig_idx = -1;
            int best_cost = -1;
            
            for (int id = 0; id < vals.size(); ++id) {
                while (ptr[id] < pos[id].size() && used[pos[id][ptr[id]]]) {
                    ptr[id]++;
                }
                if (ptr[id] < pos[id].size()) {
                    int orig_idx = pos[id][ptr[id]];
                    // Cost to move orig_idx to current position i
                    // Number of elements currently between 0 and orig_idx that haven't been removed
                    int current_idx = bit.query(0, orig_idx);
                    int cost = current_idx - 1;
                    
                    if (cost <= k) {
                        best_val_id = id;
                        best_orig_idx = orig_idx;
                        best_cost = cost;
                        break; // Since vals is sorted, the first one found is the smallest value
                    }
                }
            }
            
            k -= best_cost;
            result[i] = vals[best_val_id];
            used[best_orig_idx] = true;
            bit.add(best_orig_idx, -1);
            ptr[best_val_id]++;
        }
        
        return result;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $\mathcal{O}(N \log N \cdot \text{Unique Elements})$, or optimized to $\mathcal{O}(N \log^2 N)$ by using a Segment Tree / Binary Search over available values. With careful queue management, each index is processed efficiently.
- **Space Complexity:** $\mathcal{O}(N)$ to store the Fenwick Tree, queues, and auxiliary mapping structures.
{% endraw %}
