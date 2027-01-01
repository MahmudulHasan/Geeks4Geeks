# Sum of GP

## Idea

A geometric progression is `a, a·r, a·r², ...`. Add the first `n` terms.

## How the code works

There is **no solution file** in this folder yet. A solution looks like this:

```js
class Solution {
    sum_of_gp(n, a, r) {
        let term = a, total = 0;
        for (let i = 0; i < n; i++) {
            total += term;
            term *= r;
        }
        return total;
    }
}
```

Example: `n=3, a=3, r=2` → 3 + 6 + 12 = 21.

## Complexity

- **Time: O(n)**, because one step per term.
- **Space: O(1)**, because the current term and the total.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Add the solution file to this folder, checking the function name against the GeeksforGeeks template. The formula `a × (rⁿ − 1) / (r − 1)` avoids the loop (use `n × a` when `r = 1`).
