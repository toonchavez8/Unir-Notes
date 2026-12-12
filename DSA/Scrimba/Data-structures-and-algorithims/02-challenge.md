## Challenge: Classify Each Function

The challenge asks you to classify four functions as **O(n)**, **O(n²)**, or **O(1)** by examining how their work changes with input size.

- Count how many times each loop runs.
- Check whether loop bounds depend on _n_.
- A fixed amount of work is O(1), even if it includes loops.

## `sum(n)`: O(n)

The function loops from 1 through _n_, adding each number to a running total. Since the loop runs in proportion to _n_, its time complexity is **O(n)**.

- One loop runs _n_ times.
- Each iteration does constant work.

## `printMultiplicationTable(n)`: O(n²)

The outer loop and inner loop each run from 0 through _n_. The inner loop runs for every outer-loop iteration, so the total work grows proportionally to _n²_.

- Two nested loops depend on _n_.
- The inclusive bounds mean each loop runs _n + 1_ times.
- Big O simplifies _(n + 1)²_ to **O(n²)**.

## `isPositive(n)`: O(1)

The function makes one comparison and returns its result. It performs the same amount of work regardless of the value of _n_.

- No loop depends on the input.
- The comparison takes constant time.

## `printTriangle()`: O(1)

Although the function has nested loops, the outer loop always runs exactly five times and the inner loop runs at most five times. Its total work is fixed, and the function has no input parameter, so its time complexity is **O(1)**.

- The loop bounds are fixed constants.
- The total number of inner-loop iterations is 1 + 2 + 3 + 4 + 5 = 15.
- Nested loops are not automatically O(n²); their bounds must grow with the input.

## Key points

- `sum(n)`: **O(n)**
- `printMultiplicationTable(n)`: **O(n²)**
- `isPositive(n)`: **O(1)**
- `printTriangle()`: **O(1)** because its work is fixed.