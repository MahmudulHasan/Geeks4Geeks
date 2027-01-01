# Surface Area and Volume of Cuboid

## Idea

Apply the two cuboid formulas and return both in an array.

## How the code works

1. Surface area = `2 × (lb + bh + lh)`.
2. Volume = `l × b × h`.
3. Return `{area, vol}`.

Example: `l=2, b=3, h=5` → `[62, 30]`.

## Complexity

- **Time:** **O(1)**.
- **Space:** **O(1)**.

## What can be better

Nothing to improve. With sides up to 100, `int` cannot overflow.
