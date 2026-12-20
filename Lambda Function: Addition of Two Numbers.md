# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
# 1. Get two integer inputs from the user
num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

# 2. Define the lambda function 'f' that returns a + b
f = lambda a, b: a + b

# 3. Call the function with the user inputs and print the result
result = f(num1, num2)
print("Sum:", result)

OUTPUT
Enter first number: 12
Enter second number: 8
Sum: 20

## Output

## Result
