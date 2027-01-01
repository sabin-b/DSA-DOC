# Valid Palindrome

[Problem Link](https://leetcode.com/problems/valid-palindrome/){:target="_blank" rel="noopener noreferrer"}

### Description

A phrase is a **palindrome** if, after converting all uppercase letters to lowercase and removing all non-alphanumeric characters, it reads the same forwards and backwards. Alphanumeric characters include letters (A-Z, a-z) and digits (0-9).

Given a string `s`, return `true` if it is a **palindrome**, or `false` otherwise.

!!! example "Test Cases"

    **Example 1:**
    Input: s = "A man, a plan, a canal: Panama"
    Output: true
    Explanation: "amanaplanacanalpanama" is a palindrome.

    **Example 2:**
    Input: s = "race a car"
    Output: false
    Explanation: "raceacar" is not a palindrome.

    **Example 3:**
    Input: s = " "
    Output: true
    Explanation: After removing non-alphanumeric characters, s is an empty string `""`, which reads the same forwards and backwards.

### Approach 1: Normalize and Two Pointers

- **Time Complexity:** O(n)
- **Space Complexity:** O(n), because `toLowerCase().replace(...)` creates a normalized string of up to `n` characters. The two pointers and the returned boolean are O(1), but space complexity measures peak memory during execution, not only what is returned at the end.

Normalize the string by converting it to lowercase and removing non-alphanumeric characters. Then use two pointers, one from each end, and move them inward while the characters match. If any pair differs, the string is not a palindrome.

```typescript
function isPalindrome(s: string): boolean {
  // Guard against non-string input.
  if (typeof s !== "string") return false;

  // Normalize: lowercase and keep only letters and digits.
  s = s.toLowerCase().replace(/[^a-z0-9]/g, "");

  let leftIndex = 0;
  let rightIndex = s.length - 1;

  // Compare characters from both ends moving inward.
  while (leftIndex < rightIndex) {
    if (s[leftIndex] !== s[rightIndex]) {
      return false;
    }
    leftIndex++;
    rightIndex--;
  }

  return true;
}

console.log(isPalindrome("A man, a plan, a canal: Panama")); // true
console.log(isPalindrome("race a car")); // false
console.log(isPalindrome(" ")); // true
```

### Approach 2: In-Place Two Pointers

- **Time Complexity:** O(n)
- **Space Complexity:** O(1) because no normalized string is created; only the two pointers and per-character checks are used.

Use two pointers directly on the original string. Whenever a pointer lands on a non-alphanumeric character, skip it. Once both pointers are on alphanumeric characters, compare them ignoring case and move inward. This avoids creating a cleaned copy of the string.

```typescript
function isPalindrome(s: string): boolean {
  // Guard against non-string input.
  if (typeof s !== "string") return false;

  const isAlphaNumeric = (ch: string): boolean => /[a-z0-9]/i.test(ch);

  let left = 0;
  let right = s.length - 1;

  while (left < right) {
    // Skip non-alphanumeric characters from the left.
    while (left < right && !isAlphaNumeric(s[left])) {
      left++;
    }

    // Skip non-alphanumeric characters from the right.
    while (left < right && !isAlphaNumeric(s[right])) {
      right--;
    }

    // Compare characters ignoring case.
    if (s[left].toLowerCase() !== s[right].toLowerCase()) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}

console.log(isPalindrome("A man, a plan, a canal: Panama")); // true
console.log(isPalindrome("race a car")); // false
console.log(isPalindrome(" ")); // true
```
