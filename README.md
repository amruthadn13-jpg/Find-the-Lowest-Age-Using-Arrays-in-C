# Find the Lowest Age Using Arrays in C

## Overview

This project demonstrates how to find the smallest value in an array using a loop and conditional statements in C.

The program stores multiple ages in an array and searches for the lowest age by comparing each element.

---

## Concepts Covered

* Arrays
* Array traversal using loops
* `for` loop
* Conditional statements (`if`)
* Finding minimum values
* Memory calculation using `sizeof()`

---

## Project Description

The program contains an array of ages:

```text id="1m4kq8"
{20, 22, 18, 35, 48, 26, 87, 70}
```

It calculates the total number of elements in the array and then iterates through each value.

The first element is assumed to be the lowest age initially. During iteration, each element is compared with the current lowest value.

If a smaller value is found, it becomes the new lowest age.

---

## Algorithm

1. Store ages in an array.
2. Calculate the array length using `sizeof()`.
3. Assign the first element as the initial lowest age.
4. Traverse the array using a `for` loop.
5. Compare each element with the current lowest value.
6. Update the lowest value when a smaller element is found.
7. Display the final lowest age.

---

## Sample Input

```text id="n2z4fr"
Ages = {20, 22, 18, 35, 48, 26, 87, 70}
```

## Sample Output

```text id="uv8z6m"
Lowest Age = 18
```

---

## Key Concepts Used

### Array Declaration

```text id="6d1i5j"
int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};
```

Stores multiple age values in a single variable.

### Array Length Calculation

```text id="6v5iut"
int length = sizeof(ages) / sizeof(ages[0]);
```

Calculates the number of elements in the array.

### Minimum Value Logic

```text id="w9a3fx"
if (lowestAge > ages[i])
```

Checks whether the current element is smaller than the stored minimum value.

---

## Learning Outcomes

* Understanding arrays in C
* Traversing arrays using loops
* Finding minimum values efficiently
* Using `sizeof()` for array length calculation

---

## Real-World Applications

This concept is commonly used in:

* Student record management systems
* Data analysis applications
* Sensor data processing
* Statistical calculations
* Embedded systems programming

---

## Author

Amrutha D N
