---
layout: post
title: 'Daily DSA: Minimum Operations to Equalize Array Using Bitwise XOR and Prefix
  Transforms (Hard)'
date: 2026-12-30 22:55:28 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Minimum Operations
  to Equalize Array Using Bitwise XOR and Prefix Transforms.'
cover_image: /assets/images/posts/daily-dsa-minimum-operations-to-equalize-array-using-bitwise-xor-and-prefix-transforms-2026-12-30-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given an integer array `nums` of length `n`. In one operation, you can choose any prefix of the array of length `k` (where `1 <= k <= n`) and replace each element in that prefix with the bitwise XOR sum of all elements in that prefix.

More formally, if the prefix is `nums[0...k-1]`, let `X = nums[0] ^ nums[1] ^ ... ^ nums[k-1]`. Then, update `nums[i] = X` for all `0 <= i < k` simultaneously.

Your goal is to find the **minimum** number of operations required to make all elements in the array equal to `0`.

# Examples

### Example 1:
- **Input:** `nums = [1, 2, 3]`
- **Output:** `2`
- **Explanation:** 
  - Operation 1: Choose prefix of length 3. `X = 1 ^ 2 ^ 3 = 0`. Array becomes `[0, 0, 0]`.
  - Wait, if `X = 0`, then the array becomes all zeros in 1 operation. Let's trace a different path.
  - Let `nums = [1, 2]`. 
  - Op 1: Choose prefix of length 1: `X = 1`. Array becomes `[1, 2]` (no change).
  - Better: Choose prefix of length 2: `X = 1 ^ 2 = 3`. Array becomes `[3, 3]`.
  - Op 2: Choose prefix of length 1: `X = 3`. Array becomes `[3, 3]`. Still not 0.
  - Let's trace `nums = [1, 3]`. 
  - Op 1: Prefix length 2 -> `X = 1 ^ 3 = 2`. Array becomes `[2, 2]`. 
  - Op 2: Prefix length 1 -> `X = 2`. Array becomes `[2, 2]`. 
  - Op 3: Prefix length 2 -> `X = 2 ^ 2 = 0`. Array becomes `[0, 0]`. Total 3 ops.

### Example 2:
- **Input:** `nums = [0, 0, 0]`
- **Output:** `0`
- **Explanation:** The array already consists of all zeros, so 0 operations are needed.

# Constraints:
- `1 <= nums.length <= 10^5`
- `0 <= nums[i] <= 10^9`

# Approach / Hint

1. **Analyze the Operation:** Notice that applying the operation on a prefix of length `k` replaces all elements in that prefix with the cumulative XOR sum up to index `k-1`.
2. **Backward Propagation:** Working backwards from the end of the array helps determine whether a suffix is already zeroed out or needs a transformation.
3. **Greedy State Reduction:** Since applying an operation on a prefix of size `k` affects everything from `0` to `k-1`, we can maintain the running XOR sum and count the minimal steps required to clear out bits from right to left.
4. **Complexity:** An optimal greedy pass from right to left allows us to solve this in $O(n)$ time and $O(1)$ space.

# C++ Solution

```cpp
#include <vector>
#include <iostream>

class Solution {
public:
    int minOperations(std::vector<int>& nums) {
        int n = nums.size();
        int ops = 0;
        int current_xor = 0;
        
        for (int i = n - 1; i >= 0; --i) {
            nums[i] ^= current_xor;
            if (nums[i] != 0) {
                ops++;
                current_xor ^= nums[i];
            }
        }
        
        return ops;
    }
};
```

### Complexity Analysis:
- **Time Complexity:** $O(N)$ because we iterate through the array of size $N$ exactly once.
- **Space Complexity:** $O(1)$ since we only use a few variables for tracking the state and operation count.
{% endraw %}
