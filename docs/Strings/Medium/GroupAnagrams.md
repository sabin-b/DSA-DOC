# Group Anagrams

[Problem Link](https://leetcode.com/problems/group-anagrams/){:target="_blank" rel="noopener noreferrer"}

### Description

Given an array of strings `strs`, group the anagrams together. You can return the answer in any order.

An **Anagram** is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

Constraints:
- `1 <= strs.length <= 10^4`
- `0 <= strs[i].length <= 100`
- `strs[i]` consists of lowercase English letters.

!!! example "Test Cases"

    **Example 1:**
    Input: strs = ["eat","tea","tan","ate","nat","bat"]
    Output: [["bat"],["nat","tan"],["ate","eat","tea"]]

    **Example 2:**
    Input: strs = [""]
    Output: [[""]]

    **Example 3:**
    Input: strs = ["a"]
    Output: [["a"]]

Throughout the explanations:
- `n` = number of strings in `strs`
- `k` = maximum length of a single string in `strs`

### Approach 1: Brute Force (Pairwise Comparison)

- **Time Complexity:** O(n² · k log k)
- **Space Complexity:** O(n · k) (excluding output)

Compare every pair of strings. For each unvisited string, scan the rest of the array and collect all strings that are anagrams of it. Two strings are anagrams if their sorted versions are identical, costing `O(k log k)` per comparison, and there are `O(n²)` pairs.

```typescript
function groupAnagramsAp1(strs: string[]): string[][] {
  const isAnagram = (a: string, b: string): boolean => {
    if (a.length !== b.length) return false;
    return a.split("").sort().join("") === b.split("").sort().join("");
  };

  const visited = new Array(strs.length).fill(false);
  const result: string[][] = [];

  for (let i = 0; i < strs.length; i++) {
    if (visited[i]) continue;

    const group: string[] = [strs[i]];
    visited[i] = true;

    for (let j = i + 1; j < strs.length; j++) {
      if (visited[j]) continue;
      if (isAnagram(strs[i], strs[j])) {
        group.push(strs[j]);
        visited[j] = true;
      }
    }
    result.push(group);
  }

  return result;
}

console.log(groupAnagramsAp1(["eat", "tea", "tan", "ate", "nat", "bat"]));
// [["bat"],["nat","tan"],["ate","eat","tea"]]
console.log(groupAnagramsAp1([""])); // [[""]]
```

### Approach 2: Sorted String as Key

- **Time Complexity:** O(n · k log k)
- **Space Complexity:** O(n · k) — the map stores every character of every string

Sort each string and use the sorted result as the map key. All anagrams sort to the same key, so they land in the same bucket. Sorting the key costs `O(k log k)` and happens for all `n` strings; the remaining map operations are `O(k)` per string (building/joining the key), which is dominated by the sort.

Space: the keys alone hold up to `n` strings of length `k`, and the values hold references to all input strings, so the map takes `O(n · k)` in total. Note this is **not** O(1) like Valid Anagram — the fixed 26-letter bound only limits the key's *alphabet*, not the number of stored strings.

```typescript
function groupAnagramsAp2(strs: string[]): string[][] {
  const strMap = new Map<string, string[]>();

  for (let i = 0; i < strs.length; i++) {
    const sortedStr = strs[i].split("").sort().join("");

    if (strMap.has(sortedStr)) {
      const arr = strMap.get(sortedStr)!;
      arr.push(strs[i]);
      strMap.set(sortedStr, arr);
    } else {
      strMap.set(sortedStr, [strs[i]]);
    }
  }

  return Array.from(strMap.values());
}

console.log(groupAnagramsAp2(["eat", "tea", "tan", "ate", "nat", "bat"]));
// [["bat"],["nat","tan"],["ate","eat","tea"]]
console.log(groupAnagramsAp2(["a"])); // [["a"]]
```

### Approach 3: Character Count as Key

- **Time Complexity:** O(n · k)
- **Space Complexity:** O(n · k) — same as Approach 2, keys are fixed at 26 characters but there are up to `n` of them

Instead of sorting, build the key from the character frequencies: a fixed-length count signature such as `"1#0#0#..."` (26 counts joined by a separator). Counting a string costs `O(k)` instead of `O(k log k)`, which removes the sort and drops the time to linear in the total input size.

The key itself is always 26 counts, but the map still stores references to all `n` strings, so the overall space stays `O(n · k)`.

```typescript
function groupAnagramsAp3(strs: string[]): string[][] {
  const strMap = new Map<string, string[]>();

  for (const str of strs) {
    const counts = new Array(26).fill(0);
    for (const ch of str) {
      counts[ch.charCodeAt(0) - 97]++;
    }

    // fixed 26-length signature, e.g. "1#0#1#..."
    const key = counts.join("#");

    if (strMap.has(key)) {
      strMap.get(key)!.push(str);
    } else {
      strMap.set(key, [str]);
    }
  }

  return Array.from(strMap.values());
}

console.log(groupAnagramsAp3(["eat", "tea", "tan", "ate", "nat", "bat"]));
// [["bat"],["nat","tan"],["ate","eat","tea"]]
console.log(groupAnagramsAp3([""])); // [[""]]
```

### Explanation

- The **Brute Force** approach checks every pair, so it is too slow for `n = 10^4` (`O(n²)` comparisons).
- The **Sorted String as Key** approach groups in one pass with `O(n · k log k)` time — simple and fast enough for the constraints.
- The **Character Count as Key** approach replaces sorting with a frequency count, achieving optimal `O(n · k)` time (the input itself has `n · k` characters, so no algorithm can do better).

| Approach | Time | Space |
|----------|------|-------|
| Brute Force (Pairwise) | O(n² · k log k) | O(n · k) |
| Sorted String as Key | O(n · k log k) | O(n · k) |
| Character Count as Key | O(n · k) | O(n · k) |
