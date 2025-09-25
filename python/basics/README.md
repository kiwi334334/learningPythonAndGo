# Python Basics

## Table of Contents
1. [Variables and Data Types](#variables-and-data-types)
2. [Control Structures](#control-structures)
3. [Functions](#functions)
4. [Data Structures](#data-structures)
5. [Classes and Objects](#classes-and-objects)
6. [File I/O](#file-io)
7. [Error Handling](#error-handling)

## Variables and Data Types

Python is dynamically typed, meaning you don't need to declare variable types explicitly.

```python
# Basic data types
name = "Alice"          # String
age = 25               # Integer
height = 5.6           # Float
is_student = True      # Boolean
nothing = None         # NoneType

# Type checking
print(type(name))      # <class 'str'>
print(isinstance(age, int))  # True
```

### String Operations
```python
text = "Hello World"
print(text.upper())         # HELLO WORLD
print(text.lower())         # hello world
print(text.split())         # ['Hello', 'World']
print(f"Name: {name}")      # f-string formatting
```

## Control Structures

### Conditional Statements
```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(f"Grade: {grade}")
```

### Loops
```python
# For loop
fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(fruit)

# While loop
count = 0
while count < 5:
    print(f"Count: {count}")
    count += 1

# Range function
for i in range(1, 6):  # 1 to 5
    print(i)
```

## Functions

```python
# Basic function
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

# Function with multiple return values
def calculate(a, b):
    return a + b, a - b, a * b, a / b

# Lambda functions
square = lambda x: x ** 2
print(square(5))  # 25

# Example usage
message = greet("Alice")
print(message)  # Hello, Alice!

add, sub, mul, div = calculate(10, 3)
print(f"Results: {add}, {sub}, {mul}, {div}")
```

## Data Structures

### Lists
```python
# Creating and manipulating lists
numbers = [1, 2, 3, 4, 5]
numbers.append(6)           # Add to end
numbers.insert(0, 0)        # Insert at index
numbers.remove(3)           # Remove first occurrence
popped = numbers.pop()      # Remove and return last

# List comprehensions
squares = [x**2 for x in range(1, 6)]  # [1, 4, 9, 16, 25]
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

### Dictionaries
```python
# Creating dictionaries
student = {
    "name": "Alice",
    "age": 20,
    "courses": ["Math", "Physics"]
}

# Accessing and modifying
print(student["name"])          # Alice
student["grade"] = "A"          # Add new key
student.update({"age": 21})     # Update existing

# Dictionary methods
print(student.keys())           # dict_keys(['name', 'age', 'courses', 'grade'])
print(student.values())         # dict_values(['Alice', 21, ['Math', 'Physics'], 'A'])
```

### Tuples and Sets
```python
# Tuples (immutable)
coordinates = (10, 20)
x, y = coordinates  # Unpacking

# Sets (unique elements)
unique_numbers = {1, 2, 3, 3, 4}  # {1, 2, 3, 4}
unique_numbers.add(5)
unique_numbers.discard(2)
```

## Classes and Objects

```python
class Student:
    # Class variable
    school = "Python University"
    
    def __init__(self, name, age):
        # Instance variables
        self.name = name
        self.age = age
        self.courses = []
    
    def add_course(self, course):
        self.courses.append(course)
    
    def get_info(self):
        return f"{self.name} ({self.age}) - Courses: {', '.join(self.courses)}"
    
    def __str__(self):
        return f"Student: {self.name}"

# Usage
alice = Student("Alice", 20)
alice.add_course("Python Programming")
alice.add_course("Data Structures")
print(alice.get_info())
```

### Inheritance
```python
class GraduateStudent(Student):
    def __init__(self, name, age, thesis_topic):
        super().__init__(name, age)
        self.thesis_topic = thesis_topic
    
    def get_info(self):
        base_info = super().get_info()
        return f"{base_info} - Thesis: {self.thesis_topic}"

# Usage
bob = GraduateStudent("Bob", 24, "Machine Learning")
print(bob.get_info())
```

## File I/O

```python
# Writing to a file
with open("example.txt", "w") as file:
    file.write("Hello, World!\n")
    file.write("This is a test file.")

# Reading from a file
with open("example.txt", "r") as file:
    content = file.read()
    print(content)

# Reading line by line
with open("example.txt", "r") as file:
    for line in file:
        print(line.strip())

# Working with JSON
import json

data = {"name": "Alice", "age": 25}
with open("data.json", "w") as file:
    json.dump(data, file)

with open("data.json", "r") as file:
    loaded_data = json.load(file)
    print(loaded_data)
```

## Error Handling

```python
# Basic try-except
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero!")

# Multiple exceptions
try:
    number = int(input("Enter a number: "))
    result = 10 / number
except ValueError:
    print("Invalid input! Please enter a number.")
except ZeroDivisionError:
    print("Cannot divide by zero!")
except Exception as e:
    print(f"An unexpected error occurred: {e}")
else:
    print(f"Result: {result}")
finally:
    print("This always executes")

# Raising custom exceptions
def validate_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    if age > 150:
        raise ValueError("Age seems unrealistic")
    return True

try:
    validate_age(-5)
except ValueError as e:
    print(f"Validation error: {e}")
```

## Common Built-in Functions

```python
# Useful built-in functions
numbers = [1, 2, 3, 4, 5]

print(len(numbers))         # 5
print(sum(numbers))         # 15
print(max(numbers))         # 5
print(min(numbers))         # 1
print(sorted(numbers, reverse=True))  # [5, 4, 3, 2, 1]

# Enumerate and zip
fruits = ["apple", "banana", "orange"]
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]
for name, age in zip(names, ages):
    print(f"{name} is {age} years old")
```

## Next Steps

After mastering these basics, explore:
- **Modules and Packages**: Organizing code into reusable components
- **Decorators**: Advanced function modification techniques
- **Generators**: Memory-efficient iteration
- **Context Managers**: Resource management with `with` statements
- **Regular Expressions**: Pattern matching in strings
- **Popular Libraries**: requests, pandas, numpy, matplotlib

Practice these concepts by working through the exercises in the `../exercises/` directory!