# Number of divisors

## Idea

Count the divisors of `N` that are also divisible by 3.

## How the code works

1. Try every `i` from 1 to `N`.
2. Count it if it divides `N` **and** is a multiple of 3.

Example: `N = 6` → 3 and 6 → 2.

## Complexity

- **Time: O(n)**, because every number from 1 to N is tried.
- **Space: O(1)**, because only a counter.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Such a divisor exists only if `N` is divisible by 3, and they match the divisors of `N / 3`. Checking up to the square root gives **O(√N)**:

```js
if (N % 3 !== 0) return 0;
const m = N / 3;
let count = 0;
for (let i = 1; i * i <= m; i++) {
    if (m % i === 0) count += i * i === m ? 1 : 2;
}
return count;
```
