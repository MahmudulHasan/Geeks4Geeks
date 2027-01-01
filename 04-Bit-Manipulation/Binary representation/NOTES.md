# Binary representation

## Idea

Convert to binary and pad with zeros to 30 characters.

## How the code works

1. `toString(2)` gives the binary form.
2. `padStart(30, '0')` adds zeros on the left.

Example: 2 → `000000000000000000000000000010`.

## Complexity

- **Time: O(1)**, because the input is at most 10⁹ and the output is always 30 characters. In general conversion takes O(log N).
- **Space: O(1)**, because a fixed 30-character string.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Nothing to improve.
