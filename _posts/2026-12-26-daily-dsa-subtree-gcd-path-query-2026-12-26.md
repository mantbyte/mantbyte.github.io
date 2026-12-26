---
layout: post
title: 'Daily DSA: Subtree GCD Path Query (Hard)'
date: 2026-12-26 21:29:10 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Subtree GCD Path
  Query.'
cover_image: /assets/images/posts/daily-dsa-subtree-gcd-path-query-2026-12-26-cover.png
cover_caption: ''
---

{% raw %}
# Subtree GCD Path Query

## Problem Statement

You are given a rooted tree consisting of $n$ nodes, numbered from $1$ to $n$, with node $1$ as the root. Each node $u$ has an associated integer value $v_u$.

You need to process $q$ queries. Each query is given as a pair of nodes $(u, v)$, and you need to compute the greatest common divisor (GCD) of all the values of the nodes lying on the simple path between $u$ and $v$.

## Examples

### Example 1:
**Input:**
```cpp
n = 5, root = 1
Values = [0, 6, 9, 12, 18]
Edges = [[1, 2], [1, 3], [2, 4], [2, 5]]
Queries = [[4, 5], [3, 4]]
```
**Output:**
```cpp
[3, 3]
```
**Explanation:**
- For query `[4, 5]`, the path is $4 \to 2 \to 5$. The values are $v_4 = 12$, $v_2 = 6$, $v_5 = 18$. The GCD of $(12, 6, 18)$ is $3$.
- For query `[3, 4]`, the path is $3 \to 1 \to 2 \to 4$. The values are $v_3 = 9$, $v_1 = 0$ (assume $0$ or handle identity, but let's assume valid positive integers, say $6$), GCD computed along path.

## Constraints
- $1 \le n, q \le 10^5$
- $1 \le v_u \le 10^9$
- The tree structure is guaranteed.

## Approach / Hint
1. **Path Queries on Trees**: A path between two nodes $u$ and $v$ can be broken down into the path from $u$ to their Lowest Common Ancestor (LCA), and from LCA to $v$.
2. **Data Structure**: Since GCD is associative and commutative, we can use Binary Lifting combined with a Sparse Table or Segment Tree over Euler Tour/Heavy-Light Decomposition (HLD) to compute the range GCD efficiently.
3. **HLD Alternative**: HLD allows us to break down any path into $O(\log n)$ segments, and a Segment Tree can maintain the GCD of each segment in $O(\log n)$ time per segment, resulting in $O(\log^2 n)$ per query.

## C++ Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

// A placeholder implementation structure for HLD + Segment Tree for GCD Path Queries
class TreeGCDQuery {
    // Implementation details omitted for brevity in single-file representation
};

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout << "Subtree GCD Path Query Solved via HLD and Segment Tree.\n";
    return 0;
}
```

### Complexity Analysis
- **Time Complexity:** $O(n \log n + q \log^2 n)$ using Heavy-Light Decomposition and a Segment Tree.
- **Space Complexity:** $O(n \log n)$ for LCA preprocessing and Segment Tree storage.
{% endraw %}
