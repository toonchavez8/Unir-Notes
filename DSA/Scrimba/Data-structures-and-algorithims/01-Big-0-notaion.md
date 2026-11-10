# Big O and Linear Time

Big O describes how an algorithm’s running time grows as its input grows. A loop that runs once for each value from 1 through _n_ performs about _n_ operations, so its time complexity is **O(n)**.

- One loop runs _n_ times.
- Doubling _n_ roughly doubles the work.
- Big O focuses on growth, not exact runtime.

# Nested Loops

A pair-printing algorithm uses one loop inside another. Each of the _n_ outer-loop iterations runs the inner loop _n_ times, producing _n²_ pairs and giving the algorithm **O(n²)** time.

- Nested loops can multiply the amount of work.
- For _n_ = 3, the algorithm prints 9 pairs.
- For _n_ = 100, it prints 10,000 pairs.

# Comparing Growth

When each operation takes one second, **O(n)** requires about _n_ seconds, while **O(n²)** requires about _n²_ seconds. The quadratic algorithm therefore becomes much slower as _n_ grows.

|_n_|O(n) operations|O(n²) operations|
|---|---|---|
|10|10|100|
|100|100|10,000|
|1,000|1,000|1,000,000|
|1,000,000|1,000,000|1,000,000,000,000|

- At _n_ = 1, both have one operation.
- As _n_ increases, O(n²) grows much faster than O(n).
- Big O helps compare how algorithms scale.

# Constant Time

A function that prints one message takes the same number of steps regardless of _n_. With no input-dependent loop, its time complexity is **O(1)**, or constant time.

- The work does not grow with _n_.
- Changing _n_ changes the message’s value, not the number of operations.
- O(1) is highly efficient as input grows.

# Complexity Classes

The graph compares common growth rates. O(log n) and O(√n) grow slowly; O(n log n) grows faster than O(n); O(2ⁿ) and O(n!) grow very rapidly.

|Complexity|General growth|
|---|---|
|O(1)|Constant|
|O(log n)|Logarithmic|
|O(√n)|Sublinear|
|O(n)|Linear|
|O(n log n)|Linearithmic|
|O(n²)|Quadratic|
|O(2ⁿ)|Exponential|
|O(n!)|Factorial|

- Lower growth rates usually scale better for large inputs.
- O(2ⁿ) and O(n!) can become impractical quickly.
- Actual runtime also depends on implementation and hardware.

**Caption: Typical growth rates from slower to faster**


```mermaid
graph LR
    A["O(1)"] --> B["O(log n)"] --> C["O(√n)"] --> D["O(n)"] --> E["O(n log n)"] --> F["O(n²)"] --> G["O(2ⁿ)"] --> H["O(n!)"]
```


# Recap

The examples introduced constant, linear, and quadratic time, then placed them among other common complexity classes.

- O(1): constant work.
- O(n): work grows with input size.
- O(n²): nested loops can produce quadratic growth.
- Big O describes growth as input increases.

# Key Points

- Big O notation describes how an algorithm’s work scales with input size.
- A single loop over _n_ items is typically O(n).
- Two nested loops over _n_ items are typically O(n²).
- A fixed amount of work is O(1).
- Complexity classes with faster growth can become costly for large inputs.