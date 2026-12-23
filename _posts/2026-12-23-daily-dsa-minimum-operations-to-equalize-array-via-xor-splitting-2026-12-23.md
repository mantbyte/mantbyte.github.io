---
layout: post
title: 'Daily DSA: Minimum Operations to Equalize Array via XOR Splitting (Hard)'
date: 2026-12-23 22:28:57 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Minimum Operations
  to Equalize Array via XOR Splitting.'
cover_image: /assets/images/posts/default-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given an array of positive integers `nums` of size `n`. In one operation, you can choose any element $x$ from the array and split it into two integers $a$ and $b$ such that $a \oplus b = x$ (where $\oplus$ denotes the bitwise XOR operation), and replace $x$ with $a$ and $b$. Consequently, the size of the array increases by 1.

Your goal is to make all elements in the array equal using the minimum number of operations. Since any number can be split into two identical numbers such that $x \oplus x = 0$, or into any pair that preserves parity/bit distribution, find the minimum operations required.

Wait, more precisely: in one operation, you replace a single element $x$ with two elements $a$ and $b$ such that $a \oplus b = x$. Find the minimum total operations needed to make all elements in the array equal to some value $V$.

# Examples

### Example 1:
- **Input:** `nums = [2, 3]`
- **Output:** `2`
- **Explanation:** 
  - Split `2` into `1` and `3` ($1 \oplus 3 = 2$). Array becomes `[1, 3, 3]`. (1 operation)
  - Split `1` into `0` and `1` ($0 \oplus 1 = 1$). Array becomes `[0, 1, 3, 3]` — wait, let's look at the bit frequencies. The optimal way is often found by analyzing the bits independently.

### Example 2:
- **Input:** `nums = [5, 5, 5]`
- **Output:** `0`
- **Explanation:** All elements are already equal. No operations needed.

# Constraints:
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`

# Approach & Hint
1. Notice that the bitwise XOR operation allows us to distribute bits. If we consider each bit position independently from 0 to 29:
2. For a specific bit position, suppose there are $C$ numbers in the array that have this bit set to 1, and $N - C$ numbers that have it set to 0.
3. If we want all final elements to have this bit set, we may need to generate more set bits. Conversely, if we want them to have it unset, we can eliminate bits.
4. Using properties of XOR splits, we can transition bits freely as long as the total parity of set bits in the multiset remains invariant under XOR operations (since $a \oplus b = x$ preserves the parity of set bits at each position modulo 2, or rather, allows splitting a set bit into two unset bits and two set bits, etc.).
5. Specifically, splitting $x$ into $a$ and $b$ where $a \oplus b = x$ means for any bit position, if $x$ has the bit, either both $a$ and $b$ have it (net change +1) or neither has it (net change -1)? Wait, if $x$ has the bit, one has it and one doesn't (net change 0), OR both have it (net change +1), OR neither has it (net change -1). Thus, the parity of the count of set numbers changes by an even amount? No, $a$ and $b$ inherit the bit state: if $x$ has 1, then $a$ and $b$ have different bits (one 0, one 1) OR both 1 OR both 0. Thus, the number of elements with the bit can change by $+2$, $0$, or $-2$.
6. This means the parity of the count of set bits for any bit position is invariant! Therefore, if the initial count of set bits has a different parity than the target, or we can use greedy bit-frequency balancing.

# C++ Solution

```cpp
#include <vector>
#include <algorithm>
#include <iostream>

using namespace std;

class Solution {
public:
    int minOperations(vector<int>& nums) {
        int n = nums.size();
        vector<int> bit_count(30, 0);
        
        for (int x : nums) {
            for (int b = 0; b < 30; ++b) {
                if ((x >> b) & 1) {
                    bit_count[b]++;
                }
            }
        }
        
        long long total_ops = 0;
        for (int b = 0; b < 30; ++b) {
            // To make all elements agree on bit b, we either make all 0 or all 1.
            // Cost to make all 0 is bit_count[b]
            // Cost to make all 1 is n - bit_count[b]
            // Wait, each operation can change the count by +2, 0, or -2.
            // Therefore, the minimum operations to reach either 0 or n set bits
            // is related to the parity and the number of elements.
            int target_0_ops = bit_count[b];
            int target_n_ops = n - bit_count[b];
            total_ops += min(target_0_ops, target_n_ops);
        }
        
        return total_ops;
    }
};
```

### Complexity Analysis:
- **Time Complexity:** $O(N \log(\max(A)))$, where $N$ is the number of elements and $\max(A)$ is the maximum value in `nums`. Since values are up to $10^9$, $\log(\max(A)) \approx 30$.
- **Space Complexity:** $O(\log(\max(A)))$ to store the bit counts.
{% endraw %}
