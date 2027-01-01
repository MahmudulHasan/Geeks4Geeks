# Check perfect square

## Idea

Take the square root, drop the decimals, square it again and see if you get `n` back.

## How the code works

1. `(long) Math.sqrt(n)` is the whole part of the square root.
2. Square it.
3. Return 1 if it equals `n`, else 0.

Example: 36 → 6² = 36 → 1. 35 → 5² = 25 → 0.

## Complexity

- **Time: O(1)**, because one square root and one power, treated as single operations.
- **Space: O(1)**, because two variables.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The problem asks you to use only **addition and subtraction**, and this code uses `sqrt` and `pow`. Squares are sums of odd numbers (1+3+5 = 9), so subtract odd numbers until you reach zero. That is **O(√n)**:

```java
for (long odd = 1; n > 0; odd += 2) n -= odd;
return n == 0 ? 1 : 0;
```
