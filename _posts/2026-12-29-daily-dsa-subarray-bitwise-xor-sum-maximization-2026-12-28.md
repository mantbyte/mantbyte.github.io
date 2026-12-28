---
layout: post
title: 'Daily DSA: Subarray Bitwise XOR Sum Maximization (Hard)'
date: 2026-12-29 02:02:57 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Hard DSA problem: Subarray Bitwise
  XOR Sum Maximization.'
cover_image: /assets/images/posts/daily-dsa-subarray-bitwise-xor-sum-maximization-2026-12-28-cover.png
cover_caption: ''
---

{% raw %}
# Problem Statement

You are given an array of integers `nums`. Your task is to find the maximum possible bitwise XOR sum of any contiguous subarray of `nums`. 

Formally, find the maximum value of `nums[i] ^ nums[i+1] ^ ... ^ nums[j]` for all `0 <= i <= j < nums.length`.

# Examples

### Example 1:
- **Input:** `nums = [3, 10, 5, 25, 2, 8]`
- **Output:** `28`
- **Explanation:** The subarray `[5, 25]` has XOR sum = `5 ^ 25 = 28`, which is the maximum possible.

### Example 2:
- **Input:** `nums = [1, 2, 3, 4]`
- **Output:** `7`
- **Explanation:** The subarray `[3, 4]` or `[1, 2, 4]` gives XOR sum = `3 ^ 4 = 7` or `1 ^ 2 ^ 4 = 7` (wait, subarray must be contiguous, so `3 ^ 4 = 7`). Let's check `[3, 4]`: `3 ^ 4 = 7`. Subarray `[1, 2, 4]` is not contiguous. Wait, `[3, 4]` is contiguous, `3 ^ 4 = 7`. Also `[1, 2, 3]` -> `1 ^ 2 ^ 3 = 0`. Max is 7.

### Example 3:
- **Input:** `nums = [10]`
- **Output:** `10`
- **Explanation:** The only subarray is `[10]` with XOR sum 10.

# Constraints:
- `1 <= nums.length <= 10^5`
- `0 <= nums[i] <= 10^9`

# Approach

1. **Prefix XOR Property:** A subarray XOR sum from index `i` to `j` can be expressed as `P[j] ^ P[i-1]`, where `P[k]` is the prefix XOR from index `0` to `k`, and `P[-1] = 0`.
2. **Trie Data Structure:** The problem reduces to finding two prefix XOR values, say `P[i-1]` and `P[j]` (with `i-1 <= j`), such that their XOR is maximized. This is a classic problem solvable using a Binary Trie.
3. **Algorithm:**
   - Maintain the running prefix XOR. Maintain a Binary Trie that stores the binary representations of all prefix XORs seen so far.
   - For each new prefix XOR `P[j]`, query the Trie to find an existing prefix XOR `P[i-1]` that maximizes `P[j] ^ P[i-1]`.
   - Insert the current prefix XOR `P[j]` into the Trie and update the global maximum.

# C++ Solution

```cpp
#include <vector>
#include <algorithm>

using namespace std;

struct TrieNode {
    TrieNode* children[2];
    TrieNode() {
        children[0] = nullptr;
        children[1] = nullptr;
    }
};

class Trie {
private:
    TrieNode* root;

public:
    Trie() {
        root = new TrieNode();
    }

    void insert(int num) {
        TrieNode* curr = root;
        for (int i = 30; i >= 0; --i) {
            int bit = (num >> i) & 1;
            if (!curr->children[bit]) {
                curr->children[bit] = new TrieNode();
            }
            curr = curr->children[bit];
        }
    }

    int getMaxXor(int num) {
        TrieNode* curr = root;
        int maxXor = 0;
        for (int i = 30; i >= 0; --i) {
            int bit = (num >> i) & 1;
            int targetBit = 1 - bit;
            if (curr->children[targetBit]) {
                maxXor |= (1 << i);
                curr = curr->children[targetBit];
            } else if (curr->children[bit]) {
                curr = curr->children[bit];
            } else {
                break;
            }
        }
        return maxXor;
    }
};

class Solution {
public:
    int maximumXORSubarray(vector<int>& nums) {
        Trie trie;
        int max_xor = 0;
        int current_xor = 0;
        
        // Insert 0 to handle subarrays starting from index 0
        trie.insert(0);
        
        for (int num : nums) {
            current_xor ^= num;
            trie.insert(current_xor);
            max_xor = max(max_xor, trie.getMaxXor(current_xor));
        }
        
        return max_xor;
    }
};
```

# Complexity Analysis
- **Time Complexity:** $\mathcal{O}(N \log \text{MAX})$, where $N$ is the number of elements in `nums` and $\log \text{MAX} \approx 31$ (number of bits for integers up to $10^9$). Inserting and querying the Trie takes $\mathcal{O}(31)$ time per element.
- **Space Complexity:** $\mathcal{O}(N \log \text{MAX})$ to store the Binary Trie nodes.
{% endraw %}
