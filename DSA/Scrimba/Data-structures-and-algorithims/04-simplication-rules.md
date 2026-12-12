# Why Simplify Big O?

Big O classes help compare how algorithms’ time or space use grows. Simplification focuses on the overall growth rate, so constant factors and less impactful terms can be removed.

- O(log n) grows more slowly than O(n).
- Two rules: drop constant multipliers and drop non-dominant terms.

# Drop Constant Multipliers

A function that prints numbers from 1 to _n_, then prints their squares, runs two separate loops. Each takes O(n), so together they take O(n + n) = O(2n), which simplifies to **O(n)**.

- Sequential loops add their work.
- Constant multipliers do not change the growth class.
- O(2n) and O(n) both grow linearly.

# Drop Non-Dominant Terms

When an expression has terms with different growth rates, the fastest-growing term dominates as _n_ becomes large. For example, in O(n² + n + 1), the n² term dominates, so the expression simplifies to **O(n²)**.

- O(n²) grows faster than O(n).
- O(n) grows faster than O(1).
- Remove lower-growth terms when simplifying.

**Caption: Common growth rates, ordered from slower to faster**

```mermaid
graph LR
    A["O(1)"] --> B["O(log n)"] --> C["O(n)"] --> D["O(n log n)"] --> E["O(n²)"]
```
# Simplification Examples

Apply the two rules to simplify each expression.

|Expression|Simplified|
|---|---|
|O(3n)|O(n)|
|O(n² + 1)|O(n²)|
|O(2n² + n)|O(n²)|
|O(3n + log n)|O(n)|

- First remove constant multipliers.
- Then keep only the dominant term.
- Since n grows faster than log n, O(n + log n) simplifies to O(n).

# Recap

The lesson reviews Big O simplification and introduces arrays as the next topic.

- Big O simplification makes complexity expressions easier to compare.
- The two rules are to drop constant multipliers and non-dominant terms.
- Arrays are introduced as the next data structure.

# Key Points

- O(2n) simplifies to O(n).
- In a sum of terms, keep the one with the fastest growth.
- O(n² + n + 1) simplifies to O(n²).
- O(n + log n) simplifies to O(n).