## Krishna Prasath P (26017238)

# 1. Built-in Functions: Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program
```py
a = 16
print(bin(a))
```

## Output
```
0b10000
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that converts the number **16** into its binary representation using the built-in `bin()` function.


# 2. Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
```py
def result(a, b):
    print(a % b)


x = int(input())
y = int(input())
result(x, y)
```

## Output
Sample run:
```
17
5
2
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that defines a function `result()` to compute the **modulo** of two numbers using the `%` operator.


# 3. Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
```py
a = int(input())
b = int(input())

f = lambda a, b: a + b

print(f(a, b))
```

## Output
Sample run:
```
10
20
30
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that uses a **lambda function** to add two numbers.


# 4. Looping (Patterns): Pascal's Triangle Generator in Python

## 🎯 Aim
To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

## 🧠 Algorithm
1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula C(n, k) = n! / (k! (n-k)!).
5. Print all rows of Pascal's Triangle.
6. End the program.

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
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that generates **Pascal's Triangle** for the number of rows entered by the user.


# 5. Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```py
num = int(input())
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("The number is a palindrome")
else:
    print("The number is not a palindrome")
```

## Output
Sample run 1:
```
121
The number is a palindrome
```

Sample run 2:
```
123
The number is not a palindrome
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that uses a `while` loop to reverse the digits of a number and checks whether it is a **palindrome**.
