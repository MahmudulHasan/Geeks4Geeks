# Count Digits

## Idea

Count the digits of `n` that divide `n` with no remainder. Zeros are skipped.

## How the code works

There is **no solution file** in this folder yet. A solution looks like this:

```js
class Solution {
    evenlyDivides(n) {
        let count = 0;
        for (let rest = n; rest > 0; rest = Math.floor(rest / 10)) {
            const digit = rest % 10;
            if (digit !== 0 && n % digit === 0) count++;
        }
        return count;
    }
}
```

Example: 2446 → only 2 divides it → 1.

## Complexity

- **Time: O(d)**, because one step per digit (a number n has about log₁₀ n digits).
- **Space: O(1)**, because a few variables.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Add the solution file to this folder. Check the function name against the GeeksforGeeks template.
