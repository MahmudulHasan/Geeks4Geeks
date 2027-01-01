# Floyd's triangle

## Idea

Print rows of increasing length, filled with consecutive numbers.

## How the code works

1. `count` is the next number to print, starting at 1.
2. The outer loop makes `n` rows.
3. Row `r` prints `r + 1` numbers, increasing `count` each time.
4. `println()` ends the row.

Example: `n = 3` →
```
1
2 3
4 5 6
```

## Complexity

- **Time: O(n²)**, because row r prints r numbers, so the total is 1+2+...+n = n(n+1)/2.
- **Space: O(1)**, because only loop variables and `count`.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The complexity cannot improve. For large `n`, collecting each row in a `StringBuilder` and printing once is faster than many `print` calls.
