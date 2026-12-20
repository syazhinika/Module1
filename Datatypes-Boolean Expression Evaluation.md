
# Ex 1:Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 💻 Program
```
a = True
b = False

# Boolean expressions
print("Boolean Expressions:")
print("True and False =", a and b)
print("True or False =", a or b)
print("Not True =", not a)

# Arithmetic expressions
print("\nArithmetic Expressions:")
print("True + False =", a + b)
print("True * False =", a * b)
print("True + True =", a + a)
print("False + False =", b + b)
```
## Output
```
Boolean Expressions:
True and False = False
True or False = True
Not True = False

Arithmetic Expressions:
True + False = 1
True * False = 0
True + True = 2
False + False = 0
```
## Result
The Python program was executed successfully, and the results of Boolean and arithmetic expressions involving True and False were displayed.
