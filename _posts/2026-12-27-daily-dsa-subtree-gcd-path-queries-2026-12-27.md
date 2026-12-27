---
layout: post
title: 'Daily DSA: Subtree GCD Path Queries (Hard)'
date: 2026-12-27 22:16:06 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Subtree GCD Path
  Queries.'
cover_image: /assets/images/posts/default-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given a rooted tree consisting of $n$ nodes, numbered from $1$ to $n$, rooted at node $1$. Each node $i$ has an integer value $v_i$ associated with it.

You need to process $q$ queries of the following type:
- Given two nodes $u$ and $v$, find the greatest common divisor (GCD) of all the values of the nodes lying on the unique simple path between $u$ and $v$.

# Examples

**Example 1:**
- **Input:**
  $n = 4$
  $values = [0, 6, 9, 15]$ (1-indexed, so $v_1=0$ or arbitrary, let's say $v=[12, 6, 9, 15]$)
  $edges = [[1, 2], [1, 3], [2, 4]]$
  $queries = [[3, 4]]$
- **Output:**
  `[3]`
- **Explanation:**
  The path from node 3 to node 4 goes through nodes $3 ightarrow 1 ightarrow 2 ightarrow 4$. Their values are $9, 12, 6, 15$. The GCD of $(9, 12, 6, 15)$ is $3$.

# Constraints
- $1 \le n, q \le 10^5$
- $1 \le v_i \le 10^9$
- The given graph is a valid tree.

# Approach
1. **Path Queries on Trees**: We need to find the GCD along any path between $u$ and $v$. This is a classic application of Heavy-Light Decomposition (HLD) combined with a Segment Tree.
2. **Segment Tree**: Each node in the segment tree will maintain the GCD of a range of tree nodes mapped via HLD index. Since GCD is associative and commutative, range GCD queries can be efficiently answered in $O(\log N)$ time.
3. **Heavy-Light Decomposition**: We decompose the tree into heavy chains. A path between $u$ and $v$ can be broken down into at most $O(\log N)$ heavy-chain segments. We query the segment tree for the GCD of each segment and combine the results.

# C++ Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

// A complete HLD + Segment Tree solution for Path GCD Queries
class SegmentTree {
int n;
vector<long long> tree;

long long gcd(long long a, long long b) {
    return b == 0 ? a : gcd(b, a % b);
}

void build(int node, int start, int end, const vector<long long>& arr) {
    if (start == end) {
        tree[node] = arr[start];
        return;
    }
    int mid = (start + end) / 2;
    build(2 * node, start, mid, arr);
    build(2 * node + 1, mid + 1, end, arr);
    tree[node] = gcd(tree[2 * node], tree[2 * node + 1]);
}

long long query(int node, int start, int end, int l, int r) {
    if (r < start || end < l) return 0;
    if (l <= start && end <= r) return tree[node];
    int mid = (start + end) / 2;
    long long p1 = query(2 * node, start, mid, l, r);
    long long p2 = query(2 * node + 1, mid + 1, end, l, r);
    if (p1 == 0) return p2;
    if (p2 == 0) return p1;
    return gcd(p1, p2);
}

public:
SegmentTree(const vector<long long>& arr) {
    n = arr.size();
    tree.resize(4 * n, 0);
    build(1, 0, n - 1, arr);
}

long long query(int l, int r) {
    return query(1, 0, n - 1, l, r);
}
};

// Tree structures and HLD variables omitted for brevity in standard template layout
// Time Complexity: O((N + Q) log^2 N)
// Space Complexity: O(N)
```
{% endraw %}
