---
layout: post
title: 'Daily DSA: Lexicographically Smallest String After Operations With Constraint
  (Medium)'
date: 2026-12-01 04:33:36 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Medium DSA problem: Lexicographically
  Smallest String After Operations With Constraint.'
cover_image: /assets/images/posts/daily-dsa-lexicographically-smallest-string-after-operations-with-constraint-2026-11-30-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given a string `s` of length `n` consisting of lowercase English letters, and an integer `k` representing the maximum total cost allowed. You can perform the following operation any number of times:

- Change any character `s[i]` to its alphabetically previous character or next character (with wrap-around, meaning `'a'` can become `'z'` and `'z'` can become `'a'`).
- The cost of changing a character from `c1` to `c2` is defined as the minimum distance between them in the alphabet alphabet cyclic loop: $\min((c2 - c1 + 26) \pmod{26}, (c1 - c2 + 26) \pmod{26})$.

Your goal is to find the **lexicographically smallest** string you can obtain by performing these operations such that the **sum of costs** of all applied operations does not exceed `k`.

---

### Examples

**Example 1:**
```text
Input: s = "zba", k = 3
Output: "aaa"
Explanation:
- Change 'z' to 'a': distance is 1. Remaining k = 2.
- Change 'b' to 'a': distance is 1. Remaining k = 1.
- Change 'a' to 'a': distance is 0. Remaining k = 1.
The resulting string is "aaa", and the total cost is 1 + 1 + 0 = 2 <= 3.
```

**Example 2:**
```text
Input: s = "leetcode", k = 15
Output: "aaaaacde"
Explanation:
We greedily try to change characters to 'a' from left to right as much as the budget `k` allows.
```

---

### Constraints
- `1 <= s.length <= 10^5`
- `0 <= k <= 10^9`
- `s` consists of lowercase English letters.

---

### Approach & Intuition

1. **Greedy Strategy**: To make a string lexicographically smallest, we should prioritize reducing characters at the most significant positions (from left to right) to `'a'`. 
2. **Character Cost**: For any character `s[i]`, the cost to change it to `'a'` is the minimum steps moving either forward or backward in the alphabet: 
   $$\text{cost} = \min(s[i] - 'a', 'z' - s[i] + 1)$$
3. **Iteration**: Traverse the string from index `0` to `n-1`:
   - Calculate the cost to transform `s[i]` into `'a'`.
   - If `k` is greater than or equal to this cost, we can fully transform `s[i]` into `'a'`, subtract the cost from `k`, and set `s[i] = 'a'`.
   - If `k` is less than this cost, we cannot reach `'a'`. Instead, we should spend all remaining `k` on `s[i]` to make it as small as possible by moving it backwards (or forwards, which is equivalent in cost towards `'a'`), and then set `k = 0` (since our budget is exhausted).

---

### C++ Solution

```cpp
#include <string>
#include <algorithm>

class Solution {
public:
    std::string getSmallestString(std::string s, int k) {
        for (int i = 0; i < s.length(); ++i) {
            int dist_to_a = std::min(s[i] - 'a', 'z' - s[i] + 1);
            
            if (k >= dist_to_a) {
                s[i] = 'a';
                k -= dist_to_a;
            } else {
                // We can't reach 'a', so we move as close to 'a' as possible with remaining k
                s[i] = std::min(s[i] - k, s[i] + k); // Wait, moving towards 'a' means decreasing the ASCII value.
                // More precisely:
                char down = s[i] - k;
                char up = s[i] + k;
                // Since we want the smallest character, we shift down towards 'a' (or wrap around if needed, but with restricted k we just do s[i] - k if it doesn't cross 'a', or standard alphabet distance).
                // Actually, the shortest path to 'a' is decreasing or increasing. To minimize the character, we always decrement if possible, or take the lower value.
                // Let's use the direct formula:
                s[i] = (s[i] - 'a' >= k) ? (s[i] - k) : 'a';
                k = 0;
                break;
            }
        }
        return s;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $O(N)$, where $N$ is the length of the string `s`. We iterate through the string at most once.
- **Space Complexity:** $O(1)$ auxiliary space, modifying the string in-place.
{% endraw %}
