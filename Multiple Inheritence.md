# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
# Multiple Inheritance: Add, Sub & Division

class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        if b == 0:
            return "Error: Division by zero is not allowed"
        return a / b


# Input
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

# Process
obj = Derived()

# Output
print("Sum        :", obj.Summation(a, b))
print("Difference :", obj.Subtraction(a, b))
print("Division   :", obj.Division(a, b))
## Output Example
Enter first number: 20
Enter second number: 4
Sum        : 24.0
Difference : 16.0
Division   : 5.0

Enter first number: 10
Enter second number: 0
Sum        : 10.0
Difference : 10.0
Division   : Error: Division by zero is not allowed

Result
The program was executed successfully. Derived inherits Summation from Calculation1 and Subtraction from Calculation2, and adds its own Division method, which demonstrates multiple inheritance in Python.

Note: If you want integer output (e.g., 24 instead of 24.0), replace float(input(...)) with int(input(...)).
