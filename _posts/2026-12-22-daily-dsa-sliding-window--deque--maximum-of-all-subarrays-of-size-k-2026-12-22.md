---
layout: post
title: 'Daily DSA: Sliding Window - Deque - Maximum of All Subarrays of Size K (Medium)'
date: 2026-12-22 22:51:23 +0530
categories: DSA
excerpt: 'Sharpen your coding skills with today''s Medium DSA problem: Sliding Window
  - Deque - Maximum of All Subarrays of Size K.'
cover_image: /assets/images/posts/daily-dsa-sliding-window--deque--maximum-of-all-subarrays-of-size-k-2026-12-22-cover.png
cover_caption: ''
---

{% raw %}
# Sliding Window Maximum

## Problem Statement
You are given an array of integers `nums`, there is a sliding window of size `k` which is moving from the very left of the array to the very right. You can only see the `k` numbers in the window. Each time the sliding window moves right by one position, return *the max element in each window*.

## Examples

### Example 1:
**Input:** `nums = [1,3,-1,-3,5,3,6,7]`, `k = 3`
**Output:** `[3,3,5,5,6,7]`
**Explanation:** 
Window position --------------- Max
[1  3  -1] -3  5  3  6  7       **3**
 1 [3  -1  -3] 5  3  6  7       **3**
 1  3 [-1  -3  5] 3  6  7      **5**
 1  3  -1 [-3  5  3] 6  7       **5**
 1  3  -1  -3 [5  3  6] 7       **6**
 1  3  -1  -3  5 [3  6  7]      **7**

### Example 2:
**Input:** `nums = [1]`, `k = 1`
**Output:** `[1]`

## Constraints
- `1 <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`
- `1 <= k <= nums.length`

## Approach / Hint
To solve this problem efficiently in $O(N)$ time, we can use a **Monotonic Decreasing Deque** (Double-ended queue). 
1. As we iterate through the array, we maintain indices in the deque such that the elements corresponding to these indices are in descending order.
2. Before adding a new element `nums[i]`, we pop from the back of the deque all elements that are smaller than `nums[i]` because they can never be the maximum in the current or any future windows.
3. We also remove elements from the front of the deque if their index is out of the current window range `[i - k + 1, i]`.
4. The front of the deque will always store the index of the maximum element for the current window.

## C++ Solution
```cpp
#include <vector>
#include <deque>

class Solution {
public:
    std::vector<int> maxSlidingWindow(std::vector<int>& nums, int k) {
        std::vector<int> result;
        std::deque<int> dq;

        for (int i = 0; i < nums.size(); ++i) {
            // Remove elements out of the current window
            if (!dq.empty() && dq.front() <= i - k) {
                dq.pop_front();
            }

            // Remove elements smaller than the current element from the back
            while (!dq.empty() && nums[dq.back()] <= nums[i]) {
                dq.pop_back();
            }

            // Insert current element index
            dq.push_back(i);

            // The window has reached size k, record the maximum
            if (i >= k - 1) {
                result.push_back(nums[dq.front()]);
            }
        }

        return result;
    }
};
```

### Complexity Analysis
- **Time Complexity:** $O(N)$, where $N$ is the number of elements in `nums`. Each element is pushed and popped from the deque at most once.
- **Space Complexity:** $O(K)$, as the deque stores at most $K$ indices at any given time.
{% endraw %}
