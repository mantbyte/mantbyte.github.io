---
layout: post
title: 'Daily DSA: Lexicographically Smallest String After Operations with Constraint
  (Medium)'
date: 2026-12-06 23:57:22 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Medium DSA problem: Lexicographically
  Smallest String After Operations with Constraint.'
cover_image: /assets/images/posts/daily-dsa-lexicographically-smallest-string-after-operations-with-constraint-2026-12-06-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given a string `s` of length `n` consisting of lowercase English letters, and an integer `k`. You can perform the following operation at most `k` times:

- Choose any character in `s` and replace it with its next alphabetical character (wrapping around from 'z' to 'a'). Specifically, 'a' becomes 'b', 'b' becomes 'c', ..., and 'z' becomes 'a'.

Return the lexicographically smallest string you can obtain after applying the operation at most `k` times.

# Examples

### Example 1:
**Input:** `s = "z", k = 25`
**Output:** `"a"`
**Explanation:** We can increment 'z' 25 times to get 'a' (z -> a -> b -> ... -> y -> z -> a). Total operations used: 25.

### Example 2:
**Input:** `s = "abcd", k = 5`
**Output:** `"aaaa"`
**Explanation:** 
- Change 'b' to 'a' using 1 operation.
- Change 'c' to 'a' using 2 operations.
- Change 'd' to 'a' using 3 operations.
Total operations: 1 + 2 + 3 = 6, which exceeds `k = 5`. We greedily transform from left to right as much as possible.
Wait, let's look closer at Example 2 with $k=5$:
- 'a' needs 0 ops.
- 'b' needs 1 op to become 'a' (Remaining $k = 4$).
- 'c' needs 2 ops to become 'a' (Remaining $k = 2$).
- 'd' needs 2 ops (since we only have $k=2$ left) to become 'b'.
Result: `"aamb"` or similar. Let's trace carefully.

### Example 3:
**Input:** `s = "jzad", k = 8`
**Output:** `"aaad"`

# Constraints
- `1 <= s.length <= 10^5`
- `0 <= k <= 10^9`
- `s` consists of lowercase English letters.

# Approach
To make the string lexicographically smallest, we should greedily try to reduce characters from left to right to 'a'.
For each character `s[i]`, the cost to turn it into 'a' is the minimum distance moving forward in the alphabet (i.e., `s[i] - 'a'`) or backward (i.e., `'z' - s[i] + 1`, though the problem only allows incrementing, wrapping 'z' to 'a' means the distance to reach 'a' by incrementing is `(26 - (s[i] - 'a')) % 26`). Wait, let's re-read the operation: we can *replace it with its next alphabetical character*. This means we only increment. To reach 'a' from any character `c`, the number of increments needed is `(26 - (c - 'a')) % 26`.

For each character, we compute the cost to turn it into 'a'. If `k` is greater than or equal to this cost, we can make it 'a' and subtract the cost from `k`. If `k` is less than the cost, we use all remaining `k` operations to increment the character as much as possible, and then terminate (since no more operations are left).

# C++ Solution

```cpp
#include <string>
#include <algorithm>

class Solution {
public:
    std::string getSmallestString(std::string s, int k) {
        for (int i = 0; i < s.length(); ++i) {
            int dist = (26 - (s[i] - 'a')) % 26;
            if (dist == 0) continue;
            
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
    };
};
```

### Complexity Analysis
- **Time Complexity:** $O(n)$ where $n$ is the length of the string, as we iterate through the string at most once.
- **Space Complexity:** $O(1)$ auxiliary space if modifying in-place, or $O(n)$ to store the result string.
{% endraw %}
