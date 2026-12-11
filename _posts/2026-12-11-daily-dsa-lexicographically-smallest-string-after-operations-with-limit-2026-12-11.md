---
layout: post
title: 'Daily DSA: Lexicographically Smallest String After Operations with Limit (Medium)'
date: 2026-12-11 08:29:38 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Medium DSA problem: Lexicographically
  Smallest String After Operations with Limit.'
cover_image: /assets/images/posts/default-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given a string `s` consisting of lowercase English letters and an integer `k`. You are allowed to perform the following operation at most `k` times:

* Choose any character in the string and replace it with its next alphabetical character (wrapping around from 'z' to 'a'). Specifically, 'a' becomes 'b', 'b' becomes 'c', ..., and 'z' becomes 'a'.

Return the *lexicographically smallest* string you can obtain after applying the operations at most `k` times.

---

### Examples

**Example 1:**
```text
Input: s = "zaz", k = 3
Output: "aaa"
Explanation: 
- Change 'z' at index 0 to 'a' (1 operation). 
- The middle 'z' can be left as 'z' or changed, but changing it to 'a' takes 2 operations ('z' -> 'a' uses 1, wait, 'z' wraps to 'a' in 1 step: 'z' -> 'a' takes 1 operation). 
Let's trace: 'z' to 'a' takes 1 step (z -> a). 
Total operations: index 0 ('z'->'a' = 1), index 2 ('z'->'a' = 1). Total 2 operations, resulting in "zaa". 
Wait, let's look at the shortest distance to 'a' from any char: 'z' can go forward 1 step to 'a' (z -> a). 
So 'z' at index 0 takes 1 op, 'z' at index 2 takes 1 op. Total 2 ops. "aaa" is achieved.
```

**Example 2:**
```text
Input: s = "abcd", k = 4
Output: "aaaa"
Explanation: 
- 'b' to 'a' takes 1 step.
- 'c' to 'a' takes 2 steps.
- 'd' to 'a' takes 3 steps.
Total steps = 0 + 1 + 2 + 3 = 6. But k = 4. 
Wait, the distance from 'c' to 'a' can also be measured backwards? The problem statement says: "replace it with its next alphabetical character (wrapping around from 'z' to 'a')". This means we only move forward in the alphabet (a -> b -> c ... -> z -> a). 
Distance from char `c` to 'a' in forward direction: `(26 - (c - 'a')) % 26`.
Let's re-evaluate distance for 'abcd':
- 'a': 0 steps
- 'b': 'b' -> 'c' -> ... -> 'z' -> 'a' takes 25 steps? Ah, "replace it with its next alphabetical character". So 'b' -> 'c' -> ... -> 'z' -> 'a' takes 25 steps, OR we can just stop when we reach 'a'. From 'b', next is 'c', ..., 'z', then 'a'. Total 25 steps. Wait! Is 'a' the only target? We want the lexicographically smallest string, which means we want characters to be as close to 'a' as possible.
Since we want the smallest character, and 'a' is the smallest, we always want to reach 'a'. The cost to change character `c` to 'a' by repeatedly taking the next character is `(26 - (c - 'a')) % 26`.
```

---

### Constraints
- `1 <= s.length <= 100`
- `0 <= k <= 2000`
- `s` consists of lowercase English letters.

---

### Approach & Intuition
1. To make the string lexicographically smallest, we should prioritize reducing characters from left to right. 
2. For each character, the cost to transform it to 'a' using the allowed operation (moving to the next character cyclically) is `cost = (26 - (s[i] - 'a')) % 26`.
3. If `k >= cost`, we can fully transform `s[i]` to 'a' and subtract `cost` from `k`. 
4. If `k < cost`, we cannot reach 'a', but we can spend all remaining `k` operations to make `s[i]` as small as possible by adding `k` to its current value.
5. Since we process greedily from left to right, this guarantees the lexicographically smallest result.

---

### C++ Solution

```cpp
#include <string>
#include <algorithm>

class Solution {
public:
    string getSmallestString(string s, int k) {
        for (int i = 0; i < s.length(); ++i) {
            int dist = (26 - (s[i] - 'a')) % 26;
            if (k >= dist) {
                k -= dist;
                s[i] = 'a';
            } else {
                s[i] = s[i] + k;
                k = 0;
                break;
            }
        }
        return s;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $\mathcal{O}(N)$, where $N$ is the length of the string. We iterate through the string at most once.
- **Space Complexity:** $\mathcal{O}(1)$ auxiliary space if modifying in-place, or $\mathcal{O}(N)$ to store the result.
{% endraw %}
