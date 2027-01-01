# Longest Common Prefix of Strings

## Idea

Start with the first word as the prefix and shorten it until every word starts with it.

## How the code works

1. `prefix = arr[0]`.
2. While a word does not start with `prefix`, cut off its last letter.
3. If nothing is left, return `''`.

Example: `["flower","flow","flight"]` → `fl`.

## Complexity

- **Time:** About **O(S + L²)** typically (S = total characters, L = first word length). It can be worse, because `indexOf` searches the whole word.
- **Space:** **O(L)**.

## What can be better

Compare column by column, which is **O(S)** and stops at the first difference:

```js
for (let i = 0; i < arr[0].length; i++) {
    for (const word of arr) {
        if (word[i] !== arr[0][i]) return arr[0].slice(0, i);
    }
}
return arr[0];
```
