# Insertion Sort

### Description

Given an array of numbers `arr`, sort the array in ascending order using the insertion sort algorithm and return the sorted array.

Insertion sort builds the sorted portion one element at a time. It takes the current element and shifts larger elements in the sorted portion to the right until it finds the correct position to insert the current element.

!!! example "Test Cases"

    **Example 1:**
    Input: arr = [5, 4, 3, 2, 1]
    Output: [1, 2, 3, 4, 5]
    Explanation: Each element is inserted into its correct position by shifting larger elements to the right.

    **Example 2:**
    Input: arr = [1, 2, 3, 4, 5]
    Output: [1, 2, 3, 4, 5]
    Explanation: The array is already sorted, so each element is already in its correct position.

    **Example 3:**
    Input: arr = []
    Output: []
    Explanation: An empty array has nothing to sort.

### Approach 1: Insertion Sort

- **Time Complexity:** O(n^2) in the worst case, O(n) in the best case when the array is already sorted.
- **Space Complexity:** O(1) because sorting is done in place.

This approach iterates from the second element onward. For each element, it compares backward through the sorted portion and shifts greater elements one position to the right, then inserts the current element at the open position.

```typescript
function insertionSort(arr: number[]): number[] {
  // Return the input when it is not an array or has nothing to sort.
  if (!Array.isArray(arr) || arr.length === 0 || arr.length === 1) return arr;

  for (let index = 1; index < arr.length; index++) {
    // Store the current value to insert into the sorted portion.
    const curr = arr[index];
    let prev = index - 1;

    // Shift larger values to the right until the correct spot is found.
    while (arr[prev] > curr && prev >= 0) {
      arr[prev + 1] = arr[prev];
      prev--;
    }

    // Place the current value at its correct position.
    arr[prev + 1] = curr;
  }

  return arr;
}

console.log(insertionSort([5, 4, 3, 2, 1])); // [1, 2, 3, 4, 5]
```
