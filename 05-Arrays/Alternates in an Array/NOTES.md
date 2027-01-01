# Alternates in an Array

## Idea

Take the elements at even positions: 0, 2, 4, ...

## How the code works

1. Loop over the array.
2. Keep the element if its index is even.

Example: `[1,2,3,4]` → `[1,3]`.

## Complexity

- **Time:** **O(n)**.
- **Space:** **O(n)** for the result.

## What can be better

`i === 0` is already covered by `i % 2 === 0`. Stepping by two is simpler: `for (let i = 0; i < arr.length; i += 2) newArr.push(arr[i]);`
