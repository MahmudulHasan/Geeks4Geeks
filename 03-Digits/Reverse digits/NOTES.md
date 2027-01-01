# Reverse digits

## Idea

Reverse the digits and drop any leading zeros.

## How the code works

1. Split the number into digit characters.
2. Push them into `newArr` from last to first.
3. Remove zeros from the front.
4. Join and convert back with `parseInt`.

Example: 200 → `"002"` → 2.

## Complexity

- **Time: O(d²)**, because copying is d steps, but each `shift()` moves the remaining items, up to d times.
- **Space: O(d)**, because the digit arrays.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

`parseInt` already ignores leading zeros, so the `while` loop is not needed. With arithmetic it is **O(d)** time and O(1) space:

```js
let reversed = 0;
while (n > 0) {
    reversed = reversed * 10 + (n % 10);
    n = Math.floor(n / 10);
}
return reversed;
```
