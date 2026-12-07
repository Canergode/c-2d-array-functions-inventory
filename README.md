# C – 2D Arrays and Functions

## 📌 Project Overview

This project contains C programming exercises focused on using two-dimensional arrays together with functions.

The main objective is to understand how to pass a 2D array to a function, process its elements using nested loops, and return calculated results to the `main()` function.

## 🎯 Learning Objectives

- Understanding two-dimensional arrays.
- Passing 2D arrays to functions.
- Using function parameters effectively.
- Returning values from functions.
- Traversing arrays with nested `for` loops.
- Using conditional statements to analyze array elements.
- Counting elements that satisfy a specific condition.

## 🧠 Topics Covered

| Topic | Description |
|---|---|
| 2D Arrays | Working with rows and columns |
| Functions | Creating and calling functions |
| Array Parameters | Passing 2D arrays to functions |
| Nested Loops | Traversing rows and columns |
| If Statements | Checking array elements |
| Return Values | Returning calculated results |

## 🏭 Exercise 1 – Warehouse Inventory

A warehouse inventory system stores product quantities in a 3x4 two-dimensional array.

The program checks the inventory and counts how many product slots have a quantity of zero.

### Example Inventory

```c
int inventory[3][4] = {
    {12, 5, 0, 8},
    {3, 0, 7, 2},
    {0, 9, 4, 0}
};
```

### Function

`countEmptyProducts()`

The function receives the inventory array and the number of rows as parameters. It traverses the array using nested loops and returns the total number of empty product slots.

### Expected Output

```text
Empty product slots: 4
```

## 🔍 Exercise 2 – Output Prediction

A separate exercise focuses on predicting the output of a function that processes a two-dimensional array.

The function adds all elements greater than 5 and returns their sum.

### Example Array

```c
int values[2][3] = {
    {2, 7, 4},
    {8, 3, 6}
};
```

### Expected Output

```text
Result: 21
```

## 💡 Key Takeaways

This practice session helped reinforce the relationship between two-dimensional arrays and functions.

It also provided experience with:
- Passing arrays as function arguments.
- Processing multiple rows and columns.
- Maintaining counters and accumulators.
- Understanding how function return values are used in `main()`.

## 🛠️ Technologies

- Programming Language: C
- IDE: Code::Blocks
- Standard Library: stdio.h

---

**Part of my daily C programming practice.**
