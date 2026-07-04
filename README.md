# 🐍 Python Full Language

A complete Python programming repository for beginners to advanced learners. This repository covers Python syntax, data types, operators, control flow, functions, object-oriented programming, file handling, exception handling, modules, advanced concepts, projects, interview questions, and much more.

---

# 📚 Table of Contents

- Introduction
- Python Installation
- Python Syntax
- Variables
- Data Types
- Type Casting
- Operators
- Input & Output
- Strings
- Lists
- Tuples
- Sets
- Dictionaries
- Conditional Statements
- Loops
- Functions
- Lambda Functions
- Recursion
- Modules & Packages
- File Handling
- Exception Handling
- Object-Oriented Programming
- Iterators
- Generators
- Decorators
- Regular Expressions
- Date & Time
- JSON
- Virtual Environment
- Database Connectivity
- Multithreading
- Multiprocessing
- API Requests
- NumPy
- Pandas
- Matplotlib
- Projects
- Interview Questions
- Cheat Sheet

---

# 🐍 Python Syntax

Python syntax refers to the set of rules that define how Python programs are written and interpreted. One of Python's biggest advantages is its clean, readable syntax, making it one of the easiest programming languages to learn.

---

## Key Syntax Rules and Components

### 1. Indentation

Python uses **indentation (spaces or tabs)** to define blocks of code instead of braces `{}`.

Incorrect indentation raises an **IndentationError**.

### Example

```python
if 10 > 5:
    print("10 is greater")
    print("Inside if block")

print("Outside block")
```

❌ Wrong

```python
if 10 > 5:
print("Hello")
```

---

### 2. Keywords

Keywords are reserved words with predefined meanings. They cannot be used as variable names.

Examples:

- if
- else
- for
- while
- break
- continue
- def
- class
- return
- import
- try
- except
- True
- False
- None

Example

```python
age = 20

if age >= 18:
    print("Adult")
```

❌ Invalid

```python
if = 10
```

---

### 3. Variables

Variables are created automatically when you assign a value.

Python is **dynamically typed**, meaning you don't need to specify the data type.

Example

```python
name = "John"
age = 21
height = 5.9
is_student = True
```

Variable Naming Rules

✅ Valid

```python
student_name
_age
marks123
```

❌ Invalid

```python
1name
student-name
class
```

---

### 4. Comments

Comments help explain the code.

Single-line comment

```python
# This is a comment
print("Hello")
```

Multi-line comment

```python
"""
This is
a multi-line
comment.
"""
```

---

### 5. Statements

Each Python statement usually ends with a new line.

```python
x = 10
y = 20
print(x + y)
```

Line continuation using backslash

```python
total = 10 + \
20 + \
30
```

Implicit continuation

```python
numbers = [
    10,
    20,
    30,
    40
]
```

---

### 6. Case Sensitivity

Python is case-sensitive.

```python
name = "John"

print(name)
```

❌ Wrong

```python
Print(name)
```

Example

```python
age = 20
Age = 30

print(age)
print(Age)
```

Output

```
20
30
```

---

## Printing Output

```python
print("Hello World")
```

Multiple values

```python
name = "Alice"
age = 20

print(name, age)
```

Formatted String

```python
name = "Alice"
age = 20

print(f"My name is {name} and I am {age} years old.")
```

---

## Taking User Input

```python
name = input("Enter your name: ")

print(name)
```

Number Input

```python
age = int(input("Enter age: "))
```

---

## Multiple Assignment

```python
x, y, z = 10, 20, 30
```

Same value

```python
a = b = c = 100
```

---

## Swapping Variables

```python
a = 10
b = 20

a, b = b, a

print(a, b)
```

Output

```
20 10
```

---

## Multiple Statements on One Line

```python
x = 10; y = 20; print(x + y)
```

---

## Using Pass Statement

```python
if True:
    pass
```

---

## Using Ellipsis

```python
def future_function():
    ...
```

---

## Docstrings

```python
def greet():
    """This function prints Hello"""
    print("Hello")
```

---

## Escape Characters

```python
print("Hello\nWorld")
```

Output

```
Hello
World
```

Other escape characters

| Escape | Meaning |
|---------|---------|
| \n | New Line |
| \t | Tab |
| \\ | Backslash |
| \' | Single Quote |
| \" | Double Quote |

---

## Python Style Guide (PEP 8)

Follow these best practices:

- Use 4 spaces for indentation.
- Use meaningful variable names.
- Keep line length below 79 characters.
- Add spaces around operators.
- Write comments where necessary.
- Use lowercase variable names.
- Use UPPERCASE for constants.
- Separate functions with blank lines.

Example

```python
MAX_AGE = 100

def calculate_sum(a, b):
    return a + b
```

---

# Example Program

```python
# Python Syntax Example

name = input("Enter your name: ")
age = int(input("Enter your age: "))

if age >= 18:
    print(f"Hello {name}, You are eligible to vote.")
else:
    print(f"Hello {name}, You are not eligible to vote.")
```

---

# Summary

Python syntax is designed to be simple, readable, and easy to learn.

Important concepts include:

- Indentation
- Keywords
- Variables
- Comments
- Statements
- Case Sensitivity
- Input & Output
- Multiple Assignment
- Escape Characters
- PEP 8 Coding Style

Mastering Python syntax is the first step toward becoming a Python developer.

---

## Next Topic

➡️ Variables
