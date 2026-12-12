---
layout: post
title: 'Daily DSA: Minimum Operations to Equalize Array via GCD Reduction (Hard)'
date: 2026-12-12 08:30:05 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Minimum Operations
  to Equalize Array via GCD Reduction.'
cover_image: /assets/images/posts/default-cover.png
cover_caption: ''
---

{% raw %}
# Minimum Operations to Equalize Array via GCD Reduction

## Problem Statement

You are given an array of positive integers `nums` of size `n`. In one operation, you can choose any two indices `i` and `j` ($0 \le i < j < n$) and replace `nums[i]` and `nums[j]` with their greatest common divisor $\gcd(nums[i], nums[j])$.

Your goal is to make all elements in the array equal to the same value using the minimum number of operations. If it is impossible to make all elements equal, return `-1`.

## Examples

### Example 1:
- **Input:** `nums = [2, 6, 8, 12]`
- **Output:** `3`
- **Explanation:** 
  1. Choose indices `2` and `3` (values 8 and 12), replace them with $\gcd(8, 12) = 4$. Array becomes `[2, 6, 4, 12]`.
  2. Choose indices `1` and `2` (values 6 and 4), replace them with $\gcd(6, 4) = 2$. Array becomes `[2, 2, 4, 12]`.
  3. Choose indices `2` and `3` (values 4 and 12), replace them with $\gcd(4, 12) = 4$ -> wait, we want all elements to be $\gcd$ of the entire array if possible. 
  Let's trace carefully: The overall GCD of `[2, 6, 8, 12]` is `2`. We need to reach `2` everywhere. 
  Instead of full reduction, let's look at the optimal steps to propagate the overall array GCD (`g`) to all elements.

### Example 2:
- **Input:** `nums = [2, 3, 5]`
- **Output:** `-1`
- **Explanation:** The overall GCD is 1, but we can only reduce values. However, if the overall GCD is 1, we can actually transform all elements to 1. Wait, let's analyze carefully: if the overall GCD is 1, can we always do it? Yes, but the number of operations depends on subarrays with $\gcd = 1$.

## Constraints
- `1 <= n <= 300`
- `1 <= nums[i] <= 10^9`

## Approach & Hints
1. **Feasibility Check:** First, find the greatest common divisor of the entire array, let's call it `G`. If `G` is not present in the array, can we create it? Wait, any operation replaces numbers with their GCD, which is a divisor of the original numbers. Thus, the overall array GCD can never change! If the initial overall GCD is greater than 1, and it's not already in the array, we can never reach it (unless it appears, but wait, taking GCD of elements can only yield divisors or equal values, it can never *create* a value not dividing the set, but actually the overall GCD of the whole set *divides* every element. Can we reach the overall GCD? Yes, by repeatedly taking GCDs, the minimum possible value we can generate across the array is the GCD of the entire array). 
   - Wait! If the overall GCD is greater than 1 and does not appear in the array at all, it's impossible to make all elements equal to that GCD because we can never create a value smaller than the existing elements unless we include a 1 or a smaller divisor. Specifically, if the overall GCD > 1 and 1 is not present, we can't reduce anything below the minimum element unless that minimum element is already a multiple or we can form the GCD. Actually, a known property: if the overall GCD of the array is `G`, we can make all elements equal to `G` if and only if `G` exists in the array, OR if we can form 1. If the overall GCD is > 1 and does not appear in the array, it's impossible? Wait, if `G` is the GCD of the whole array, can we always reach `G`? No, if no element is equal to `G`, we can't reduce any element below the minimum element that has a GCD partner equal to `G` unless `G` itself is present. Wait, if `G > 1` and `G` is not in the array, can we create `G`? No, because all elements are multiples of `G`, so any GCD operation between two multiples of `G` will also be a multiple of `G`. Therefore, no element can ever become smaller than `G` unless `G` is already present. Thus, if `G > 1` and `G` is not in the array, it's `-1`.
2. **Counting Operations:** 
   - If `1` is present in the array, say there are `cnt` ones, we can propagate `1` to all other elements in `n - cnt` operations.
   - If `1` is not present, we want to find the shortest subarray whose GCD is equal to the overall GCD `G`. Let this shortest subarray length be `len`. Then we can reduce this subarray to `G` in `len - 1` operations, and then propagate `G` to the rest of the array in `n - 1` operations. Total operations = `(len - 1) + (n - 1)`.

## C++ Solution

```cpp
class Solution {
public:
    int minOperations(vector<int>& nums) {
        int n = nums.size();
        int g = nums[0];
        int ones = 0;
        
        for (int x : nums) {
            g = std::gcd(g, x);
            if (x == 1) ones++;
        }
        
        // If the overall GCD is not 1 and doesn't exist in the array, it's impossible.
        // (Unless 1 is present, in which case we can form 1 everywhere, and GCD of 1 and anything is 1).
        if (ones == 0) {
            bool found = false;
            for (int x : nums) {
                if (x == g) {
                    found = true;
                    break;
                }
            }
            if (!found) return -1;
        }
        
        if (ones > 0) {
            return n - ones;
        }
        
        // Find the shortest subarray with GCD equal to g
        int min_len = n + 1;
        for (int i = 0; i < n; ++i) {
            int current_gcd = nums[i];
            for (int j = i; j < n; ++j) {
                current_gcd = std::gcd(current_gcd, nums[j]);
                if (current_gcd == g) {
                    min_len = std::min(min_len, j - i + 1);
                    break;
                }
            }
        }
        
        return (min_len - 1) + (n - 1);
    }
};
```

### Complexity Analysis
- **Time Complexity:** $O(n^2 \log(\max(nums)))$, where $n$ is the size of the array. Finding subarrays and computing GCD takes $O(n^2 \log(\max(nums)))$ time, which easily passes for $n \le 300$.
- **Space Complexity:** $O(1)$ auxiliary space.
{% endraw %}
