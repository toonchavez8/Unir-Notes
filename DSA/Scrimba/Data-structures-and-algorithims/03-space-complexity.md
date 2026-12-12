## Space Complexity

Space complexity measures how an algorithm’s memory use grows with its input. It includes memory for variables and data structures, as well as any extra memory needed internally during execution.

- Time and space are two key resources to consider when improving code.
- Memory use is analyzed in relation to the input size.

## `sumSquares(n)`: Original Space Use

The original approach stores each square in an array, then loops over the array to calculate the sum. Since the array grows with _n_, the algorithm uses **O(n)** space.

- The array holds _n_ values, requiring O(n) space.
- The loop variables and sum variable each require O(1) space.
- O(1) + O(n) simplifies to O(n), because _n_ dominates as it grows.

## Challenge: Reduce Memory Use

The challenge is to calculate the same sum of squares without storing all the intermediate squares in an array.

- Keep the result the same.
- Reduce the extra memory used.

## Improved Approach: O(1) Space

The array is unnecessary: add each square directly to the running sum as the first loop proceeds. This removes the array and the second loop, leaving only a fixed number of variables, so the algorithm uses **O(1)** space.

- Initialize the sum before the loop.
- Add each value’s square directly to the sum.
- Return the sum after the loop.

|Approach|Stores all squares?|Space complexity|
|---|---|---|
|Original|Yes, in an array|O(n)|
|Improved|No, accumulates as it loops|O(1)|

**Caption: The improved approach accumulates each square directly instead of storing an array**

````
```mermaid
flowchart LR
    A["For each number i"] --> B["Compute i × i"]
    B --> C["Add directly to sum"]
    C --> A
    C --> D["Return sum"]
```
````

## Recap

The lesson defines space complexity and shows how to reduce it by avoiding an unnecessary array.

- Space complexity describes memory use as input grows.
- An array that grows with _n_ uses O(n) space.
- Accumulating values as you go can reduce extra space to O(1).

## Key points

- Time complexity tracks how work grows; space complexity tracks how memory grows.
- The original sum-of-squares approach uses O(n) space for its array.
- The running-sum approach returns the same result using O(1) space.