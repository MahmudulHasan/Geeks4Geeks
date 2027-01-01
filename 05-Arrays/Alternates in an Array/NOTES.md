# Alternates in an Array

## Idea

Take the elements at even positions: 0, 2, 4, ...

## How the code works

1. Loop over the array.
2. Keep the element if its index is even.

Example: `[1,2,3,4]` → `[1,3]`.

## Complexity

- **Time: O(n)**, because every index is checked.
- **Space: O(n)**, because about n/2 elements are copied, and n/2 still grows like n.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

`i === 0` is already covered by `i % 2 === 0`. Stepping by two is simpler: `for (let i = 0; i < arr.length; i += 2) newArr.push(arr[i]);`
