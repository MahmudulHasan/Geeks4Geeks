# Sum of Digit is Palindrome or not

## Idea

Add the digits, then check whether that sum reads the same backwards.

## How the code works

1. Split into digits and add them with `reduce`.
2. Reverse the sum using `% 10` and `Math.floor`.
3. Compare the reversed value with the original sum.

Example: 56 → 11 → true. 98 → 17 → false.

## Complexity

- **Time: O(d)**, because splitting, adding and reversing each take one step per digit.
- **Space: O(d)**, because the digit array.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Correct. Naming `sum`, `num` and `rev` as `rest`, `digitSum` and `reversed` would read better.
