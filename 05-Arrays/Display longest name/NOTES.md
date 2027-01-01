# Display longest name

## Idea

Find the longest string; if several tie, take the first.

## How the code works

There is **no solution file** in this folder yet. A solution looks like this:

```js
class Solution {
    longest(arr) {
        let best = arr[0];
        for (const name of arr) {
            if (name.length > best.length) best = name;
        }
        return best;
    }
}
```

Using `>` (not `>=`) keeps the first of equal-length names.

## Complexity

- **Time: O(n)**, because each name's length is compared once.
- **Space: O(1)**, because only a reference to the best name.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Add the solution file to this folder. Check the function name against the GeeksforGeeks template.
