---
layout: post
title: 'Daily DSA: Lexicographically Smallest String After Operations With Constraint
  (Medium)'
date: 2026-11-29 23:57:12 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Medium DSA problem: Lexicographically
  Smallest String After Operations With Constraint.'
cover_image: /assets/images/posts/daily-dsa-lexicographically-smallest-string-after-operations-with-constraint-2026-11-29-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given a string `s` of lowercase English letters and an integer `k`. You are allowed to perform at most `k` operations. In one operation, you can choose any character of the string and change it to its adjacent character in the alphabet (circularly, so 'z' can become 'a' and 'a' can become 'z'). More formally, the distance between two characters `c1` and `c2` is the minimum number of operations to transform `c1` into `c2` using the alphabet cycle.

Your task is to return the **lexicographically smallest** string you can obtain after applying at most `k` operations.

## Examples

### Example 1:
- **Input:** `s = "zsa"`, `k = 3`
- **Output:** "asa"
- **Explanation:** 
  - Change 'z' to 'a' using 1 operation (distance 25, but we can go backwards: 'z' -> 'y' -> 'x' -> ... wait, the distance between 'z' and 'a' is min(25, 1) = 1 by wrapping around 'z' -> 'a'). So 1 operation to change 'z' to 'a'.
  - 's' can be changed to 'a' using min(18, 8) = 8 operations. Since `k` is remaining, we might not have enough. Let's trace carefully: Distance from 's' to 'a' is min(18, 8) = 8. If we have remaining operations, we can reduce 's' towards 'a'.

### Example 2:
- **Input:** `s = "abcd"`, `k = 5`
- **Output:** "aaaa"
- **Explanation:** 
  - 'b' to 'a' takes 1 operation.
  - 'c' to 'a' takes 2 operations.
  - 'd' to 'a' takes 3 operations.
  - Total operations = 1 + 2 + 3 = 6, which is > 5. We spend operations greedily from left to right.

## Constraints
- `1 <= s.length <= 10^5`
- `0 <= k <= 10^9`
- `s` consists of lowercase English letters.

## Approach / Hint
1. **Greedy Choice:** To make the string lexicographically smallest, we should prioritize reducing characters from left to right. A character at the beginning has a higher weight on the final string's lexicographical value than characters at the end.
2. **Distance Calculation:** For any character `c`, the minimum number of steps to transform it to `'a'` is `min(c - 'a', 'z' - c + 1)`.
3. **Greedy Allocation:** Iterate through the string from left to right. For each character, compute the cost to reach `'a'`. If `k` is greater than or equal to this cost, we can reduce the character completely to `'a'` and subtract the cost from `k`. If `k` is less than the cost, we spend all remaining `k` operations to reduce the character as much as possible towards `'a'`, and then terminate since `k` becomes 0.

## C++ Solution

```cpp
#include <string>
#include <algorithm>

class Solution {
public:
    string getSmallestString(string s, int k) {
        for (int i = 0; i < s.length(); ++i) {
            int dist_from_a = s[i] - 'a';
            int dist_to_a_wrap = 'z' - s[i] + 1;
            int min_cost = std::min(dist_from_a, dist_to_a_wrap);
            
            if (k >= min_cost) {
                s[i] = 'a';
                k -= min_cost;
            } else {
                // Reduce as much as possible with remaining k
                // We always want to move downwards alphabetically towards 'a'
                char candidate1 = s[i] - k;
                char candidate2 = (s[i] - 'a' - k + 26) % 26 + 'a';
                s[i] = std::min(candidate1, candidate2);
                k = 0;
                break;
            }
        }
        return s;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $O(N)$ where $N$ is the length of the string `s`. We iterate through the string at most once.
- **Space Complexity:** $O(1)$ auxiliary space if modifying in-place, or $O(N)$ to return the resulting string.
{% endraw %}
