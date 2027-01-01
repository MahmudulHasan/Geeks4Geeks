# Game with nos

## Idea

Replace each element with itself XOR the next one. The last stays the same.

## How the code works

1. For each index, compute `arr[i] ^ arr[i+1]`.
2. At the last index `arr[i+1]` is `undefined`, which XOR treats as 0, so the value is unchanged.

Example: `[10,11,1,2,3]` → `[1,10,3,1,3]`.

## Complexity

- **Time: O(n)**, because one XOR per element.
- **Space: O(n)**, because a new array of the same size.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The problem expects **O(1)** extra space. Update the array in place; each step reads a value that has not changed yet:

```js
for (let i = 0; i < n - 1; i++) arr[i] ^= arr[i + 1];
return arr;
```
