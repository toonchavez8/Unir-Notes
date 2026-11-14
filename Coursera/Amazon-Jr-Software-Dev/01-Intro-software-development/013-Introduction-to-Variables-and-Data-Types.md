# Introduction to Variables and Data Types

## Overview

Programs work with different kinds of information. In Java, a **variable** is a named place to store a value so the program can use it later. Think of a variable as a labeled container: its name tells you what it holds, and its data type tells Java what kind of value it can contain.

## Declaring and Initializing Variables

**Declaring** a variable means specifying its data type and name. **Initializing** it means assigning its first value.

You can declare a variable first and assign its value later:

```java
int playerScore;
playerScore = 150;
```

Or declare and initialize it in one statement:

```java
int playerScore = 150;
```

A variable can be assigned a new value as the program runs, as long as the value matches its type:

```java
playerScore = 175;
```

## Common Java Data Types

| Type | What it stores | Example |
|---|---|---|
| `int` | Whole numbers | `int playerScore = 150;` |
| `double` | Numbers with decimal parts | `double priceInUsd = 34.25;` |
| `char` | A single character | `char answer = 'A';` |
| `String` | Text, such as a word, name, or sentence | `String name = "Margaret Hamilton";` |
| `boolean` | Either `true` or `false` | `boolean isAbsent = true;` |

A `char` value uses single quotation marks. A `String` value uses double quotation marks. Java's `String` type begins with a capital `S`.

## Why Use Variables?

- **Reuse:** Store a value once and refer to it by name wherever it is needed.
- **Flexibility:** Change a variable's value while the program runs.
- **Readability:** Descriptive names make code easier to understand and maintain.

For example, `playerScore` communicates more than a generic name such as `x`.

## Variable Naming Conventions

- Choose names that describe the value's purpose, such as `distanceInMeters` or `isGameOver`.
- Use **camelCase**: start the first word with a lowercase letter and capitalize the first letter of each following word, as in `totalAmount` or `numberOfItems`.
- Use letters, digits, and underscores. A name cannot start with a digit or contain spaces or other special characters.
- Java is case-sensitive, so `totalAmount` and `TotalAmount` are different identifiers.

Examples of valid names include `userAge`, `max_value`, and `item2`. Names such as `2ndPlace`, `user age`, and `max%Value` are invalid.

## Summary

Variables store named values, and a variable's data type determines what kind of value it can hold. In Java, you can declare and initialize a variable separately or in one statement. Use appropriate types such as `int`, `double`, `char`, `String`, and `boolean`, and choose descriptive camelCase names to keep code clear and maintainable.
