# Palindromic Array

## Idea

Every number in the array must read the same backwards.

## How the code works

1. Turn each number into a string and reverse it.
2. If both match, set `bool = true` and continue.
3. If not, set `false` and stop.

Example: `[111,222,333]` → true. `[121,131,20]` → false.

## Complexity

- **Time: O(n × d)**, because each of n numbers (d digits) is converted and reversed.
- **Space: O(d)**, because only the strings of the current number.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

`every` does the same without the flag:

```js
return arr.every(num => {
    const s = String(num);
    return s === s.split('').reverse().join('');
});
```
