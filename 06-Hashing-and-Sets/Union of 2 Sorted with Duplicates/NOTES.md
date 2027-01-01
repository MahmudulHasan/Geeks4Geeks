# Union of 2 Sorted with Duplicates

## Idea

Put everything in a `Set` to remove duplicates, then sort.

## How the code works

1. `[...a, ...b]` joins the arrays.
2. `Set` keeps one copy of each value.
3. Turn it back into an array and sort.

Example: `[1,1,2]` and `[2,3]` → `[1,2,3]`.

## Complexity

- **Time: O((n + m) log(n + m))**, because the set is built in n+m steps, then sorting the distinct values is the slow part.
- **Space: O(n + m)**, because the joined array and set.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Both arrays are **already sorted**, so merge them with two pointers in **O(n + m)**:

```js
const result = [];
let i = 0, j = 0;
while (i < a.length || j < b.length) {
    let value;
    if (j >= b.length || (i < a.length && a[i] <= b[j])) value = a[i++];
    else value = b[j++];
    if (result[result.length - 1] !== value) result.push(value);
}
return result;
```
