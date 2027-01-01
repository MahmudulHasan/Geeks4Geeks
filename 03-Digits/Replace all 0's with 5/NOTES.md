# Replace all 0's with 5

## Idea

Turn the number into text, split on `0` and join with `5`.

## How the code works

1. `toString()` makes a string.
2. `split("0")` cuts at every zero.
3. `join("5")` puts a 5 where each zero was.

Example: 1004 → `["1","","4"]` → `"1554"`.

## Complexity

- **Time:** **O(d)** for d digits.
- **Space:** **O(d)**.

## What can be better

The result is a string. If a number is expected, wrap it in `Number(...)`. `replaceAll('0', '5')` is shorter.
