# Arrays

An array is an ordered list of items. Each item has an index, which lets you refer to its position.

- JavaScript indexes start at 0.
- An array with five items has indexes 0 through 4.

# Index-Based Access

Accessing an array item by index is **O(1)**: the computer can locate the item directly, without searching through the earlier items.

- The index identifies the item’s position.
- Index-based access takes constant time.

**Caption: An index identifies an item’s position in an array**

```mermaid
flowchart LR
    A["Index 0"] --- B["Index 1"] --- C["Index 2"] --- D["Index 3"] --- E["Index 4"]
```

# Simplified Memory Model

In a simplified model, an array’s items occupy a continuous segment of memory. The computer uses the first item’s address and the requested index to calculate where the target item is stored.

- The first item is at index 0.
- The computer calculates the target address from the starting address and index.
- This direct calculation is why indexed access is O(1).

# Static and Dynamic Arrays

A static array has a fixed length set when it is created. A dynamic array can grow or shrink as needed; JavaScript arrays are dynamic.

|Array type|Length|
|---|---|
|Static|Fixed when created|
|Dynamic|Can change as items are added or removed|

- Static arrays require the length upfront.
- Dynamic arrays are flexible.

# Basic JavaScript Operations

The transcript reviews creating an array, reading an item, checking its length, adding or removing items at the end, and iterating over its contents.

- Use `nums[0]` to access the first item.
- Use `.length` to get the number of items.
- Use `push` and `pop` to add or remove the last item.
- A `for…of` loop visits items without providing their indexes.

## Example Based on the Operations Described

```Python
const nums = [1, 2, 3];

console.log(nums[0]);
console.log(nums.length);

nums.push(4);
nums.pop();

for (let i = 0; i < nums.length; i++) {
    console.log(nums[i]);
}

for (const num of nums) {
    console.log(num);
}
```

## Annotated Version

```Python
const nums = [1, 2, 3]; // Create an array with three items.

console.log(nums[0]);    // Read the item at index 0.
console.log(nums.length); // Get the number of items.

nums.push(4); // Add 4 to the end.
nums.pop();   // Remove the last item.

for (let i = 0; i < nums.length; i++) {
    console.log(nums[i]); // Access each item by its index.
}

for (const num of nums) {
    console.log(num); // Visit each item when the index is not needed.
}
```

1. Create the array with its initial items.
2. Read an item by index or get the array’s length.
3. `push` adds an item to the end; `pop` removes the last item.
4. Use an indexed loop when you need the index, or `for…of` when you only need each item.

# Recap

Arrays are a fundamental data structure and a building block for other structures. This introduction covers indexes, constant-time indexed access, array types, and common JavaScript operations.

- Arrays store ordered items.
- Index-based access is O(1).
- JavaScript arrays are dynamic.
- Arrays support several ways to add, remove, access, and iterate over items.

# Key Points

- Array indexes in JavaScript start at 0.
- Accessing an item by index takes O(1) time.
- Static arrays have a fixed length; dynamic arrays can change length.
- Use `for…of` when you do not need the item’s index.