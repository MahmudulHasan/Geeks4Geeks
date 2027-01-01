# Sum Of Digits

## Idea

Add up all the digits.

## How the code works

1. Turn the number into a string and split it.
2. Add each digit after `parseInt`.

Example: 23 → 5.

## Complexity

- **Time: O(d)**, because one step per digit.
- **Space: O(d)**, because the string and array of digits.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Arithmetic needs **O(1)** space:

```js
let sum = 0;
for (; n > 0; n = Math.floor(n / 10)) sum += n % 10;
return sum;
```
