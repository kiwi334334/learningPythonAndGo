# Python Basics Quiz

Test your understanding of Python fundamentals! Try to answer these questions before checking the answers at the bottom.

## Section 1: Variables and Data Types

**Question 1:** What will be the output of this code?
```python
x = "5"
y = 3
print(x + str(y))
```
a) 8  
b) "53"  
c) "5" + "3"  
d) Error

**Question 2:** Which of these is NOT a valid Python variable name?
a) `my_variable`  
b) `_private`  
c) `2nd_place`  
d) `camelCase`

**Question 3:** What type will `result` be?
```python
result = 10 / 3
```
a) int  
b) float  
c) str  
d) decimal

## Section 2: Control Structures

**Question 4:** What will this code print?
```python
for i in range(3):
    if i == 1:
        continue
    print(i)
```
a) 0 1 2  
b) 0 2  
c) 1 2  
d) 0 1

**Question 5:** How many times will "Hello" be printed?
```python
count = 0
while count < 3:
    print("Hello")
    count += 2
```
a) 0  
b) 1  
c) 2  
d) 3

## Section 3: Functions

**Question 6:** What will this function return?
```python
def mystery(a, b=5):
    return a * b

result = mystery(3)
```
a) 3  
b) 5  
c) 15  
d) Error

**Question 7:** What's the output?
```python
def modify_list(lst):
    lst.append(4)
    return lst

original = [1, 2, 3]
new_list = modify_list(original)
print(len(original))
```
a) 3  
b) 4  
c) Error  
d) None

## Section 4: Data Structures

**Question 8:** What will be in `result`?
```python
numbers = [1, 2, 3, 4, 5]
result = [x for x in numbers if x % 2 == 0]
```
a) [1, 3, 5]  
b) [2, 4]  
c) [0, 2, 4]  
d) [False, True, False, True, False]

**Question 9:** What happens with this dictionary operation?
```python
student = {"name": "Alice", "age": 20}
print(student.get("grade", "Not assigned"))
```
a) Error - key doesn't exist  
b) None  
c) "Not assigned"  
d) ""

**Question 10:** What will `unique_items` contain?
```python
items = [1, 2, 2, 3, 3, 3, 4]
unique_items = list(set(items))
```
a) [1, 2, 3, 4]  
b) [1, 2, 2, 3, 3, 3, 4]  
c) [4, 3, 2, 1]  
d) The order is unpredictable, but contains [1, 2, 3, 4]

## Section 5: Classes and Objects

**Question 11:** What will this print?
```python
class Counter:
    count = 0
    
    def __init__(self):
        Counter.count += 1

c1 = Counter()
c2 = Counter()
print(Counter.count)
```
a) 0  
b) 1  
c) 2  
d) Error

**Question 12:** What's the output?
```python
class Animal:
    def speak(self):
        return "Some sound"

class Dog(Animal):
    def speak(self):
        return "Woof!"

my_dog = Dog()
print(my_dog.speak())
```
a) "Some sound"  
b) "Woof!"  
c) Both messages  
d) Error

## Section 6: Error Handling

**Question 13:** What will happen?
```python
try:
    result = int("abc")
except ValueError:
    print("Invalid conversion")
except Exception:
    print("General error")
else:
    print("Success")
finally:
    print("Done")
```
a) Only "Done"  
b) "Invalid conversion" and "Done"  
c) "General error" and "Done"  
d) "Success" and "Done"

**Question 14:** Which exception will be caught first?
```python
try:
    my_list = [1, 2, 3]
    print(my_list[10])
except Exception:
    print("General exception")
except IndexError:
    print("Index error")
```
a) IndexError  
b) Exception  
c) Both will be caught  
d) Neither will be caught

## Section 7: Built-in Functions

**Question 15:** What's the result?
```python
numbers = [3, 1, 4, 1, 5]
result = sorted(numbers)
print(numbers)
```
a) [1, 1, 3, 4, 5]  
b) [3, 1, 4, 1, 5]  
c) [5, 4, 3, 1, 1]  
d) Error

**Question 16:** What will this produce?
```python
names = ["Alice", "Bob"]
ages = [25, 30, 35]
pairs = list(zip(names, ages))
print(len(pairs))
```
a) 2  
b) 3  
c) 5  
d) Error

## Coding Challenges

**Challenge 1:** Write a function that takes a list of numbers and returns only the even numbers, squared.

**Challenge 2:** Create a class `BankAccount` with methods to deposit, withdraw, and check balance. Include error handling for insufficient funds.

**Challenge 3:** Write a function that reads a text file and counts the frequency of each word (case-insensitive).

---

## Answers

### Section 1: Variables and Data Types
1. **b) "53"** - String concatenation occurs
2. **c) `2nd_place`** - Variable names cannot start with a number
3. **b) float** - Division always returns a float in Python 3

### Section 2: Control Structures
4. **b) 0 2** - `continue` skips the rest of the loop body when i=1
5. **c) 2** - Loop runs when count=0 (prints, count=2), then count=2 (prints, count=4), then stops

### Section 3: Functions
6. **c) 15** - `a=3`, `b=5` (default), so `3 * 5 = 15`
7. **b) 4** - Lists are mutable; the original list is modified

### Section 4: Data Structures
8. **b) [2, 4]** - List comprehension filters even numbers
9. **c) "Not assigned"** - `.get()` returns the default value when key doesn't exist
10. **d) The order is unpredictable, but contains [1, 2, 3, 4]** - Sets are unordered

### Section 5: Classes and Objects
11. **c) 2** - Class variable is shared and incremented by each instance
12. **b) "Woof!"** - Method overriding in inheritance

### Section 6: Error Handling
13. **b) "Invalid conversion" and "Done"** - ValueError is caught, finally always executes
14. **b) Exception** - More general exceptions should come after specific ones

### Section 7: Built-in Functions
15. **b) [3, 1, 4, 1, 5]** - `sorted()` returns a new list; original is unchanged
16. **a) 2** - `zip()` stops at the shortest iterable

### Coding Challenge Solutions

**Challenge 1:**
```python
def even_squares(numbers):
    return [x**2 for x in numbers if x % 2 == 0]

# Alternative using filter and map
def even_squares_alt(numbers):
    evens = filter(lambda x: x % 2 == 0, numbers)
    return list(map(lambda x: x**2, evens))
```

**Challenge 2:**
```python
class BankAccount:
    def __init__(self, initial_balance=0):
        self.balance = initial_balance
    
    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit amount must be positive")
        self.balance += amount
        return self.balance
    
    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Withdrawal amount must be positive")
        if amount > self.balance:
            raise ValueError("Insufficient funds")
        self.balance -= amount
        return self.balance
    
    def get_balance(self):
        return self.balance
```

**Challenge 3:**
```python
def count_words(filename):
    word_count = {}
    try:
        with open(filename, 'r') as file:
            for line in file:
                words = line.lower().split()
                for word in words:
                    # Remove punctuation
                    word = word.strip('.,!?";')
                    if word:
                        word_count[word] = word_count.get(word, 0) + 1
    except FileNotFoundError:
        print(f"File {filename} not found")
        return {}
    return word_count
```

## Scoring
- **13-16 correct:** Excellent! You have a strong grasp of Python basics
- **10-12 correct:** Good! Review the topics you missed
- **7-9 correct:** Fair. Spend more time with the concepts you struggled with
- **Below 7:** Keep practicing! Review the README and try the exercises

Ready for more challenges? Check out the exercises in the `../exercises/` directory!