---
layout: post
title: 'Daily DSA: Minimum Operations to Equalize Array via GCD Reduction (Medium)'
date: 2026-12-08 05:00:30 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Medium DSA problem: Minimum Operations
  to Equalize Array via GCD Reduction.'
cover_image: /assets/images/posts/daily-dsa-minimum-operations-to-equalize-array-via-gcd-reduction-2026-12-07-cover.png
cover_caption: ''
---

{% raw %}
# Minimum Operations to Equalize Array via GCD Reduction

## Problem Statement

You are given an array of positive integers `nums`. In one operation, you can choose any subarray and replace all its elements with the Greatest Common Divisor (GCD) of that subarray.

Return the minimum number of operations required to make all elements in the array equal. If it is impossible, return `-1`.

## Examples

### Example 1:
- **Input:** `nums = [2, 6, 9, 3]`
- **Output:** `3`
- **Explanation:** 
  1. Replace subarray `[6, 9, 3]` with their GCD (`gcd(6, 9, 3) = 3`). Array becomes `[2, 3, 3, 3]`.
  2. Replace subarray `[2, 3]` with their GCD (`gcd(2, 3) = 1`). Array becomes `[1, 3, 3, 3]`.
  3. Replace subarray `[3, 3, 3]` with their GCD (`gcd(3, 3, 3) = 3`). Array becomes `[1, 3, 3, 3]`... Wait, let's look at another path:
  Actually, if the overall GCD of the entire array is `g`, and `g` does not exist in the array, we can never reach it unless we can reduce elements. However, any reduction operation can at best yield the GCD of some subarray. A known property states that if the array contains the minimum possible GCD (which is the GCD of all elements), we can achieve equalization. Specifically, if the overall GCD is present in the array, the answer is `n - count(gcd)`. If not, it's impossible or requires one extra step depending on whether we can form it.

### Example 2:
- **Input:** `nums = [4, 2, 8, 16]`
- **Output:** `2`
- **Explanation:** The GCD of the whole array is `2`. The number `2` is present at index `1`. We can transform `4` to `2` using `gcd(4, 2) = 2`, and `[8, 16]` to `2` using their GCD reductions. Total operations = `2`.

### Example 3:
- **Input:** `nums = [3, 9, 15]`
- **Output:** `2`

## Constraints
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`

## Approach & Hints
1. **Find the Global GCD:** First, compute the Greatest Common Divisor of all elements in the array (`total_gcd`). If the target array elements are all to become equal, they must all be equal to some divisor of the original elements, and by properties of GCD reduction, the only reachable uniform value for the entire array is the GCD of the entire array.
2. **Check Feasibility:** If the overall GCD is not present in the array at least once, is it possible? Any operation can only decrease values. If the global GCD is not present, we can never create it unless it already exists as a GCD of some subset. Wait, if the global GCD is `g`, can we always form `g` if it's not present? Actually, if `g` is not in the array, we can first create `g` in one position if there's a subarray whose GCD is `g`, taking 1 extra operation. If `g` is already in the array, count how many elements are NOT equal to `g`, and we can convert each in 1 operation by including `g` in the subarray GCD operation.
3. **Detailed Logic:**
   - Compute `G = gcd(nums[0], nums[1], ..., nums[n-1])`.
   - Count how many elements equal `G`. Let this be `cnt`. If `cnt == n`, return `0` (already equal).
   - If `cnt > 0`, the minimum operations are `n - cnt` because we can fix all other elements by partnering them with an existing `G` in one operation each.
   - If `cnt == 0`, check if there exists *any* subarray whose GCD is `G`. By using a Sparse Table or Segment Tree (or optimized two pointers / hash map since GCDs drop logarithmically), we can find the shortest subarray with GCD equal to `G`. Once found, say of length `len`, we can reduce this subarray to `G` in 1 operation, making `G` appear in the array. Then we fall back to the previous case, adding `1` to the cost (`(n - 1) + 1 = n`). If no such subarray exists, return `-1`.

## C++ Solution

```cpp
#include <vector>
#include <numeric>
#include <algorithm>
#include <unordered_map>

using namespace std;

class Solution {
public:
    int minOperations(vector<int>& nums) {
        int n = nums.size();
        int total_gcd = nums[0];
        int count_g = 0;
        
        for (int x : nums) {
            total_gcd = std::gcd(total_gcd, x);
        }
        
        for (int x : nums) {
            if (x == total_gcd) {
                count_g++;
            }
        }
        
        if (count_g == n) return 0;
        if (count_g > 0) return n - count_g;
        
        // If total_gcd is not in nums, we need to find the shortest subarray with gcd == total_gcd
        // Since distinct GCD values starting from any index are at most log(10^9) ~ 30,
        // we can efficiently track them.
        int min_len = n + 1;
        unordered_map<int, int> prev_gmap;
        
        for (int i = 0; i < n; ++i) {
            unordered_map<int, int> curr_gmap;
            curr_gmap[nums[i]] = i;
            if (nums[i] == total_gcd) {
                min_len = min(min_len, 1);
            }
            for (auto& [g, idx] : prev_gmap) {
                int new_g = std::gcd(g, nums[i]);
                if (curr_gmap.find(new_g) == curr_gmap.end() || curr_gmap[new_g] < idx) {
                    curr_gmap[new_g] = idx;
                }
                if (new_g == total_gcd) {
                    min_len = min(min_len, i - curr_gmap[new_g] + 1);
                }
            }
            prev_gmap = move(curr_gmap);
        }
        
        if (min_len > n) return -1;
        
        // min_len - 1 operations to create total_gcd, then n - 1 operations to spread it.
        // Total operations = (min_len - 1) + (n - 1) = min_len + n - 2
        return min_len + n - 2;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $\mathcal{O}(n \log(\max(A)))$, where $n$ is the size of the array and $\max(A)$ is the maximum element in `nums`. For each element, there are at most $\log(\max(A))$ distinct GCD values as we extend subarrays.
- **Space Complexity:** $\mathcal{O}(\log(\max(A)))$ to store the distinct GCD values for the running subarrays.
{% endraw %}
