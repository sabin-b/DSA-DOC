# Maximum Subarray

[Problem Link](https://leetcode.com/problems/maximum-subarray/){:target="_blank" rel="noopener noreferrer"}

> **Pattern:** Kadane's Algorithm / Dynamic Programming | **Retrack Date:** 29/11/2026

### Description

Given an integer array `nums`, find the subarray with the largest sum, and return its sum.

A subarray is a contiguous non-empty sequence of elements within an array.

!!! example "Test Cases"

    **Example 1:**
    Input: nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
    Output: 6
    Explanation: The subarray [4, -1, 2, 1] has the largest sum 6.

    **Example 2:**
    Input: nums = [1]
    Output: 1

    **Example 3:**
    Input: nums = [5, 4, -1, 7, 8]
    Output: 23

### Approach 1: Brute Force (All Subarrays)

- **Time Complexity:** O(n²)
- **Space Complexity:** O(n)

Try every possible starting index `i`, extend the ending index `j` from `i` to the end, and keep a running sum for each start. Track the maximum sum seen along with the start and end indices so the subarray itself can be returned.

```typescript
function maxSubArray(
  nums: number[]
): Readonly<{ sum: number; subArray: number[] }> {
  let max = -Infinity;
  let startIndex = 0;
  let endIndex = 0;
  for (let i = 0; i < nums.length; i++) {
    let currentSum = 0;
    for (let j = i; j < nums.length; j++) {
      currentSum += nums[j];
      if (currentSum > max) {
        max = currentSum;
        startIndex = i;
        endIndex = j;
      }
    }
  }
  return { sum: max, subArray: nums.slice(startIndex, endIndex + 1) };
}

console.log(maxSubArray([-2, 1, -3, 4, -1, 2, 1, -5, 4]));
// { sum: 6, subArray: [4, -1, 2, 1] }
```

### Approach 2: Kadane's Algorithm (Optimized)

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

Scan the array once while keeping a running `sum`. Add the current element, and record a new maximum whenever `sum` exceeds it. If `sum` drops below zero, it cannot contribute to any future subarray, so reset `sum` to `0` and move the temporary start pointer past the current element.

```typescript
function maxSub(nums: number[]) {
  if (nums.length === 0) {
    return { maxSum: 0, start: -1, end: -1 };
  }

  let sum = 0;
  let maxSum = -Infinity;

  let start = 0;
  let end = 0;
  let tempStart = 0;

  for (let i = 0; i < nums.length; i++) {
    sum += nums[i];

    if (sum > maxSum) {
      maxSum = sum;
      start = tempStart;
      end = i;
    }

    if (sum < 0) {
      sum = 0;
      tempStart = i + 1;
    }
  }

  return { maxSum, start, end };
}

console.log(maxSub([-2, 1, -3, 4, -1, 2, 1, -5, 4]));
// { maxSum: 6, start: 3, end: 5 }
```

### Explanation

- The **Brute Force** approach evaluates every subarray with a nested loop. It is easy to reason about but re-computes sums from scratch, making it O(n²) and too slow for large inputs.
- **Kadane's Algorithm** is the optimized form of the same idea: instead of restarting from each `i`, it discards a negative running sum because a negative prefix can never improve a future subarray. One pass with constant extra space is enough, and tracking `tempStart`/`start`/`end` also recovers the actual subarray.

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(n²) | O(n) |
| Kadane's Algorithm | O(n) | O(1) |
