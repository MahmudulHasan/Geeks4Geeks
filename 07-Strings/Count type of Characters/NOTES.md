# Count type of Characters

## Idea

Sort each character into uppercase, lowercase, digit or special.

## How the code works

1. Keep four counters.
2. Compare each character with the ranges `A-Z`, `a-z` and `0-9`. Anything else is special.
3. Print the four counts.

Example: `"#GeeKs01fOr@gEEks07"` → 5, 8, 4, 2.

The older attempt inside `/* ... */` is not run.

## Complexity

- **Time: O(n)**, because each character is tested once.
- **Space: O(1)**, because four counters.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The problem asks you to **return an array** of the four counts, but this code prints them and returns nothing. End with:

```js
return [upperCaseCount, lowerCaseCount, digitCount, specialCharCount];
```

Delete the commented-out code too.
