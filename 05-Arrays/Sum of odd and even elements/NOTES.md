# Sum of odd and even elements

## Idea

Add the odd numbers and the even numbers from 1 to `n` separately.

## How the code works

1. Loop from 1 to `n`.
2. Add `i` to `oddSum` or `evenSum`.
3. Return both.

Example: `n = 5` → `[9, 6]`.

## Complexity

- **Time: O(n)**, because the loop runs from 1 to n.
- **Space: O(1)**, because two sums.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The problem expects **O(1)**. The sum of the first k odd numbers is k², and of the first m even numbers is m(m+1):

```js
const k = Math.ceil(n / 2), m = Math.floor(n / 2);
return [k * k, m * (m + 1)];
```

Also, `i == 1 ||` is not needed, since `1 % 2 != 0`.
