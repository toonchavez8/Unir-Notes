## Challenge: Find the Age Range

Given a non-empty array of dinosaur ages, calculate the age range with this formula:

**Age range = maximum age − minimum age**

For example, the ages `[8, 51, 3, 64, 1, 75, 9, 100]` have a range of `100 − 1 = 99`.

- The array contains at least one age.
- Find both the maximum and minimum values.

## Find the Maximum

Start by treating the first age as the maximum. Scan the remaining ages and update the maximum whenever you find a larger value.

- Initialize from `ages[0]`.
- Begin scanning at index `1`.
- Keep the largest value seen so far.

## Find the Minimum

Use the same approach to find the smallest age: start with the first item and update the minimum whenever a smaller value appears.

- Initialize from `ages[0]`.
- Scan the remaining array.
- Keep the smallest value seen so far.

## Calculate the Range

Once you have the maximum and minimum, subtract the minimum from the maximum and return the result.

- Calculate `maxAge - minAge`.
- Example: `[8, 2, 5, 12, 3]` gives `12 − 2 = 10`.

## JavaScript Implementation

The transcript’s approach uses one pass to find the maximum and another to find the minimum.

```
function getAgeRange(ages) {
    let maxAge = ages[0];

    for (let i = 1; i < ages.length; i++) {
        if (ages[i] > maxAge) {
            maxAge = ages[i];
        }
    }

    let minAge = ages[0];

    for (let i = 1; i < ages.length; i++) {
        if (ages[i] < minAge) {
            minAge = ages[i];
        }
    }

    const ageRange = maxAge - minAge;
    return ageRange;
}
```

### Annotated version

```
function getAgeRange(ages) {
    let maxAge = ages[0]; // Use the first age as the initial maximum.

    // Check the rest of the array for a larger age.
    for (let i = 1; i < ages.length; i++) {
        if (ages[i] > maxAge) {
            maxAge = ages[i]; // Update the maximum when a larger age is found.
        }
    }

    let minAge = ages[0]; // Use the first age as the initial minimum.

    // Check the rest of the array for a smaller age.
    for (let i = 1; i < ages.length; i++) {
        if (ages[i] < minAge) {
            minAge = ages[i]; // Update the minimum when a smaller age is found.
        }
    }

    const ageRange = maxAge - minAge; // Subtract the minimum from the maximum.
    return ageRange;
}
```

1. Initialize the maximum to the first age.
2. Scan the array and update the maximum when a larger age appears.
3. Initialize the minimum to the first age.
4. Scan again and update the minimum when a smaller age appears.
5. Subtract the minimum from the maximum and return the range.

## Complexity

The algorithm scans the array twice. Each scan is O(n), so the total time simplifies from O(n + n) to **O(n)**. It uses only a fixed number of variables, so its space complexity is **O(1)**.

- Time: **O(n)**
- Space: **O(1)**

## Key points

- Initialize minimum and maximum from the first item; the input is guaranteed non-empty.
- Update each value while scanning the array.
- Subtract the minimum from the maximum to get the range.
- Two passes over the array still result in O(n) time.
  
  
  
