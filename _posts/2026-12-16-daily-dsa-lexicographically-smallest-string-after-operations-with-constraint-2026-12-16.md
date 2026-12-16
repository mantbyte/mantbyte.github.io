---
layout: post
title: 'Daily DSA: Lexicographically Smallest String After Operations with Constraint
  (Medium)'
date: 2026-12-16 10:08:25 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Medium DSA problem: Lexicographically
  Smallest String After Operations with Constraint.'
cover_image: /assets/images/posts/daily-dsa-lexicographically-smallest-string-after-operations-with-constraint-2026-12-16-cover.png
cover_caption: ''
---

{% raw %}
### Problem Statement

You are given a string `s` of length `n` consisting of lowercase English letters, and an integer `k`. You can perform the following operation at most `k` times:

- Choose any index `i` (0-indexed) and replace the character `s[i]` with the next character in the alphabet cyclically (i.e., 'a' becomes 'b', 'b' becomes 'c', ..., 'z' becomes 'a').

Your goal is to find the **lexicographically smallest** string you can obtain after performing the operations at most `k` times.

### Examples

**Example 1:**
```
Input: s = "zbbz", k = 3
Output: "abbz"
Explanation:
- Change 'z' at index 0 to 'a' (costs 3 operations: z -> a).
- The string becomes "abbz". Total operations used: 3.
- This is the lexicographically smallest string possible.
```

**Example 2:**
```
Input: s = "leet", k = 4
Output: "heee"
Explanation:
- Change 'l' to 'h' (costs 4 operations: l -> k -> j -> i -> h).
- The string becomes "heee". Total operations used: 4.
```

### Constraints
- `1 <= s.length <= 10^5`
- `s` consists of lowercase English letters.
- `0 <= k <= 10^9`

### Approach & Hints
1. **Greedy Choice**: To make the string lexicographically smallest, we should prioritize changing characters that appear earlier in the string (smaller indices) and transforming them into 'a'.
2. **Cost Calculation**: For any character `s[i]`, transforming it to 'a' can be done in two directions in the alphabet cycle:
   - Forward: `s[i] -> 'a'` requires `(26 - (s[i] - 'a')) % 26` operations. Wait, forward means incrementing: `'a' - s[i]` modulo 26, which is `(26 - (s[i] - 'a')) % 26`.
   - Backward: Decrementing: `s[i] - 'a'` operations.
   - The minimum cost to turn `s[i]` into 'a' is `min(s[i] - 'a', 26 - (s[i] - 'a'))`.
3. **Iteration**: Iterate through the string from left to right. For each character, compute the minimum cost to reach 'a'. If `k` is greater than or equal to this cost, subtract the cost from `k` and set `s[i] = 'a'`. Otherwise, use all remaining `k` operations to decrease `s[i]` as much as possible, and then terminate.

### C++ Solution

```cpp
#include <string>
#include <algorithm>
#include <iostream>

class Solution {
public:
    std::string getSmallestString(std::string s, int k) {
        int n = s.length();
        for (int i = 0; i < n && k > 0; ++i) {
            int dist_backward = s[i] - 'a';
            int dist_forward = 26 - dist_backward;
            int min_cost = std::min(dist_backward, dist_forward);
            
            if (k >= min_cost) {
                k -= min_cost;
                s[i] = 'a';
            } else {
                // Use all remaining k operations to decrease s[i]
                s[i] = s[i] - k;
                k = 0;
            }
        }
        return s;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $\mathcal{O}(N)$, where $N$ is the length of the string. We iterate through the string at most once.
- **Space Complexity:** $\mathcal{O}(1)$ auxiliary space if we modify the string in-place (or $\mathcal{O}(N)$ to store the result string).
{% endraw %}
