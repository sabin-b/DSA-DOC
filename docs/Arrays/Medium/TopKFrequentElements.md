# Top K Frequent Elements

[Problem Link](https://leetcode.com/problems/top-k-frequent-elements/){:target="_blank" rel="noopener noreferrer"}

> **Pattern:** Hash Map / Bucket Sort | **Retrack Date:** 29/11/2026

### Description

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements.

You may return the answer in any order.

!!! example "Test Cases"

    **Example 1:**
    Input: nums = [1, 1, 1, 2, 2, 3], k = 2
    Output: [1, 2]

    **Example 2:**
    Input: nums = [1], k = 1
    Output: [1]

### Approach 1: Sort by Frequency (Brute Force)

- **Time Complexity:** O(n log n)
- **Space Complexity:** O(n)

Count the frequency of each number with a hash map, then build `[num, freq]` pairs and sort the pairs by frequency in descending order. The first `k` pairs are the answer.

```typescript
function topKFrequent(nums: number[], k: number): number[] {
    const counts: Record<number, number> = {};
    for (const num of nums) {
        counts[num] = (counts[num] || 0) + 1;
    }

    const pairs: number[][] = [];
    for (const num in counts) {
        pairs.push([Number(num), counts[num]]);
    }

    pairs.sort((a, b) => b[1] - a[1]);

    return pairs.slice(0, k).map((pair) => pair[0]);
}

console.log(topKFrequent([1, 1, 1, 2, 2, 3], 2)); // [1, 2]
console.log(topKFrequent([1], 1)); // [1]
```

### Approach 2: Bucket Sort (Optimized)

- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

Instead of sorting, use the frequency itself as the index. Create an array of buckets where `buckets[f]` holds every number that appears exactly `f` times. Since the maximum frequency of any number is `n`, `n + 1` buckets are enough. Walk the buckets from highest frequency to lowest and collect numbers until `k` elements are gathered.

```typescript
function topKFrequent(nums: number[], k: number): number[] {
    const counts = new Map<number, number>();

    // update counts
    for (const num of nums) {
        counts.set(num, (counts.get(num) ?? 0) + 1);
    }

    // buckets: index = frequency, value = numbers with that frequency
    const buckets: number[][] = Array.from({ length: nums.length + 1 }, () => []);

    for (const [num, freq] of counts) {
        buckets[freq].push(num);
    }

    // result: pick from the highest frequency bucket down
    const result: number[] = [];

    for (let freq = buckets.length - 1; freq > 0 && result.length < k; freq--) {
        for (const num of buckets[freq]) {
            result.push(num);
            if (result.length === k) return result;
        }
    }

    return result;
}

console.log(topKFrequent([1, 1, 1, 2, 2, 3], 2)); // [1, 2]
console.log(topKFrequent([1], 1)); // [1]
```

### Explanation

- The **Sort by Frequency** approach counts occurrences in O(n), then sorts the `[num, freq]` pairs. It is simple but the sort dominates the runtime at O(n log n).
- The **Bucket Sort** approach converts the problem into an indexing problem: frequency `f` becomes bucket index `f`, so no comparison sort is needed. Counting is O(n) and distributing/collecting is O(n), giving overall O(n) time.

| Approach | Time | Space |
|----------|------|-------|
| Sort by Frequency | O(n log n) | O(n) |
| Bucket Sort | O(n) | O(n) |
