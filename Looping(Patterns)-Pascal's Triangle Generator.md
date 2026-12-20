# 🔺 Looping (Patterns): Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal's Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal's Triangle.
6. End the program.

---

## 🧪 Program

```py
from math import factorial

n = int(input())

for i in range(n):
    # Print spaces to shape the triangle
    print(" " * (n - i - 1), end="")
    # Compute and print each value using C(i, j)
    for j in range(i + 1):
        print(factorial(i) // (factorial(j) * factorial(i - j)), end=" ")
    print()
```

## Sample Output

Input: `5`

```
    1 
   1 1 
  1 2 1 
 1 3 3 1 
1 4 6 4 1 
```

## Result

Successfully wrote a Python program that generates **Pascal's Triangle** for the number of rows entered by the user, computing each value with the formula C(n, k) = n! / (k!(n-k)!).
