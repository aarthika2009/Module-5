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

class Calculation1:

    def Summation(self, a, b):
    
        return a + b


class Calculation2:

    def Subtraction(self, a, b):
    
        return a - b


class Derived(Calculation1, Calculation2):

    def Division(self, a, b):
    
        return a / b


num1 = float(input("Enter first number: "))

num2 = float(input("Enter second number: "))

calc = Derived()

print("Addition:", calc.Summation(num1, num2))

print("Subtraction:", calc.Subtraction(num1, num2))

print("Division:", calc.Division(num1, num2))

## Output Example

<img width="251" height="226" alt="Screenshot 2026-12-20 212303" src="https://github.com/user-attachments/assets/1234fa66-ee4f-4735-bf51-63b19fe35c73" /><img width="255" height="212" alt="Screenshot 2026-12-20 212309" src="https://github.com/user-attachments/assets/5c0ddfd7-3468-416e-916c-371dff38f672" />


