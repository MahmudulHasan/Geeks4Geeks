# Prime Number

## Idea

A number is prime if nothing from 2 up to its square root divides it.

## How the code works

1. Numbers 1 or less are not prime.
2. Try each `i` up to √n. If it divides `n`, return `false`.
3. Otherwise return `true`.

Why √n is enough: if `n = a × b`, one of them is at most √n.

Example: 29 is not divisible by 2, 3, 4 or 5 → true.

## Complexity

- **Time: O(√n)**, because only numbers up to the square root are tried; for n near 1,000,000,000 that is about 31,600 steps.
- **Space: O(1)**, because only the loop variable.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Good already. You can check 2 separately and then try only odd numbers, which is about twice as fast.
