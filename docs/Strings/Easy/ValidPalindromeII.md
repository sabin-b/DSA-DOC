# Valid Palindrome II

[Problem Link](https://leetcode.com/problems/valid-palindrome-ii/){:target="_blank" rel="noopener noreferrer"}

### Description

Given a string `s`, return `true` if the string can become a **palindrome** after deleting **at most one** character from it, or `false` otherwise.

A string is a palindrome if it reads the same forwards and backwards.

!!! example "Test Cases"

    **Example 1:**
    Input: s = "aba"
    Output: true
    Explanation: The string is already a palindrome, so no deletion is needed.

    **Example 2:**
    Input: s = "abca"
    Output: true
    Explanation: You can delete the 'c' to get "aba", which is a palindrome.

    **Example 3:**
    Input: s = "abc"
    Output: false
    Explanation: Deleting any single character leaves a string that is not a palindrome.

### Approach 1: Two Pointers with One Skip

- **Time Complexity:** O(n) — the helper may scan the remaining substring at most twice.
- **Space Complexity:** O(1) — only pointers and the helper closure are used.

Start with two pointers at both ends of the string and move them inward while the characters match. At the first mismatch, one of these two characters must be deleted. Check if the remaining substring is a palindrome by skipping the left character (`leftIndex + 1`) or skipping the right character (`rightIndex - 1`). If either check succeeds, return `true`; otherwise return `false`.

```typescript
function validPalindrome(s: string): boolean {
  // Check whether the substring between leftIndex and rightIndex is a palindrome.
  const isPalindrome = (leftIndex: number, rightIndex: number): boolean => {
    while (leftIndex < rightIndex) {
      if (s[leftIndex] !== s[rightIndex]) {
        return false;
      }
      leftIndex++;
      rightIndex--;
    }
    return true;
  };

  let leftIndex = 0;
  let rightIndex = s.length - 1;

  while (leftIndex < rightIndex) {
    // At the first mismatch, try deleting either one of the two characters.
    if (s[leftIndex] !== s[rightIndex]) {
      return (
        isPalindrome(leftIndex + 1, rightIndex) ||
        isPalindrome(leftIndex, rightIndex - 1)
      );
    }
    leftIndex++;
    rightIndex--;
  }

  return true;
}

console.log(validPalindrome("aba")); // true
console.log(validPalindrome("abca")); // true
console.log(validPalindrome("abc")); // false
```
