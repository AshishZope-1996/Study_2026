


<h1 align="center">🐍 Python Interview Questions and Answers</h1>

### Q1. What is Python?

**Answer:**

Python is a high-level, interpreted, general-purpose programming language known for its simple syntax, readability, and versatility.

It supports multiple programming paradigms, including procedural, object-oriented, and functional programming.

Python is widely used in:

- Data Engineering
- Data Science
- Machine Learning
- Artificial Intelligence
- Web Development
- Automation and Scripting


----

### Q2. What are the main features of Python?

**Answer:**

The main features of Python are:

1. Easy to learn and understand.
2. Interpreted programming language.
3. Dynamically typed language.
4. Object-oriented programming support.
5. Platform independent.
6. Open-source programming language.
7. Large standard library.
8. Supports multiple programming paradigms.
9. Automatic memory management.
10. Extensive community support.


----

### Q3. Is Python a compiled or interpreted language?

**Answer:**

Python is commonly classified as an interpreted language.

However, internally, Python first compiles source code into bytecode, which is then executed by the Python Virtual Machine (PVM).

The execution process is:

1. Write Python source code.
2. Python compiles the source code into bytecode.
3. The Python Virtual Machine executes the bytecode.


----

### Q4. What is PEP 8 in Python?

**Answer:**

PEP 8 stands for Python Enhancement Proposal 8.

It is the official style guide for writing clean, readable, and consistent Python code.

Some important PEP 8 guidelines are:

- Use 4 spaces for indentation.
- Use meaningful variable names.
- Keep lines generally within 79 characters.
- Use lowercase letters with underscores for function names.
- Use uppercase letters for constants.


----

### Q5. What is an interpreted language?

**Answer:**

An interpreted language is a programming language in which instructions are executed through an interpreter or runtime environment.

Python uses an interpreter to execute compiled bytecode.


----

### Q6. What is dynamically typed language in Python?

**Answer:**

Python is dynamically typed because we do not need to declare the data type of a variable explicitly.

The type is determined at runtime based on the assigned value.

**Example:**

```python
x = 100
x = "Ashish"
x = 10.5
```

Here, the same variable can reference values of different data types.


----

### Q7. What is the difference between Python and Java?

**Answer:**

Python and Java are both high-level programming languages.

Python is known for its simple syntax and rapid development, whereas Java is known for its strongly structured programming model and extensive enterprise application ecosystem.

Python uses dynamic typing, while Java primarily uses static typing.


----

### Q8. What are variables in Python?

**Answer:**

A variable is a name that refers to an object stored in memory.

Variables are used to store and access data during program execution.

**Example:**

```python
name = "Ashish"
age = 30
salary = 45000
```


----

### Q9. What are the different data types in Python?

**Answer:**

Python provides several built-in data types.

1. Numeric: `int`, `float`, `complex`
2. String: `str`
3. Boolean: `bool`
4. Sequence: `list`, `tuple`, `range`
5. Mapping: `dict`
6. Set: `set`, `frozenset`
7. Binary: `bytes`, `bytearray`, `memoryview`
8. None: `NoneType`


----

### Q10. What is the difference between mutable and immutable data types?

**Answer:**

Mutable objects can be modified after creation, whereas immutable objects cannot be modified after creation.

Examples:

- Mutable: List, Dictionary, Set, Bytearray.
- Immutable: Integer, Float, String, Tuple, Boolean, Frozenset.

**Example:**

```python
# Mutable
numbers = [10, 20, 30]
numbers[0] = 100

# Immutable
name = "Ashish"
# name[0] = "R"  # TypeError
```

## Section 2: Python Data Structures


----

### Q11. What is a List in Python?

**Answer:**

A list is an ordered, mutable collection that allows duplicate elements and supports storing different data types.

**Example:**

```python
numbers = [10, 20, 30, 40]
```


----

### Q12. What is a Tuple in Python?

**Answer:**

A tuple is an ordered and immutable collection that allows duplicate elements.

**Example:**

```python
numbers = (10, 20, 30, 40)
```


----

### Q13. What is a Dictionary in Python?

**Answer:**

A dictionary is a mutable collection that stores data in key-value pairs.

Dictionary keys must be hashable and unique.

**Example:**

```python
employee = {
    "name": "Ashish",
    "age": 30,
    "salary": 45000
}
```


----

### Q14. What is a Set in Python?

**Answer:**

A set is an unordered collection of unique elements. It does not allow duplicate values.

**Example:**

```python
numbers = {10, 20, 30, 10}
print(numbers)
# {10, 20, 30}
```


----

### Q15. What is the difference between List, Tuple, Set, and Dictionary?

**Answer:**

- List: Ordered, mutable, allows duplicates.
- Tuple: Ordered, immutable, allows duplicates.
- Set: Unordered, mutable, stores unique elements.
- Dictionary: Stores unique keys with associated values and preserves insertion order.


----

### Q16. What is indexing in Python?

**Answer:**

Indexing is used to access individual elements from a sequence using their positions.

Python supports positive and negative indexing.

**Example:**

```python
name = "Ashish"
print(name[0])   # A
print(name[-1])  # h
```


----

### Q17. What is slicing in Python?

**Answer:**

Slicing is used to extract a portion of a sequence such as a string, list, or tuple.

Syntax:

```python
sequence[start:stop:step]
```

**Example:**

```python
numbers = [10, 20, 30, 40, 50]
print(numbers[1:4])
# [20, 30, 40]
```


----

### Q18. What is the difference between append() and extend()?

**Answer:**

- `append()` adds one element to the end of a list.
- `extend()` adds multiple elements from an iterable to the list.

**Example:**

```python
numbers = [10, 20]
numbers.append([30, 40])
# [10, 20, [30, 40]]

numbers = [10, 20]
numbers.extend([30, 40])
# [10, 20, 30, 40]
```


----

### Q19. What is the difference between remove(), pop(), and del?

**Answer:**

- `remove()` deletes an element based on its value.
- `pop()` removes an element based on its index and returns it.
- `del` deletes an element, slice, or entire variable.


----

### Q20. What is a nested list in Python?

**Answer:**

A nested list is a list that contains another list as an element.

**Example:**

```python
numbers = [
    [10, 20],
    [30, 40],
    [50, 60]
]
print(numbers[0][1])
# 20
```

## Section 3: Functions in Python


----

### Q21. What is a function in Python?

**Answer:**

A function is a reusable block of code designed to perform a specific task.

Functions help improve code reusability, readability, and maintainability.

**Example:**

```python
def greet():
    print("Hello Ashish")

greet()
```


----

### Q22. What is the difference between built-in and user-defined functions?

**Answer:**

- Built-in functions are already provided by Python.
- User-defined functions are created by programmers using the `def` keyword.

Examples:

```python
# Built-in
print("Hello")
len("Ashish")

# User-defined
def add(a, b):
    return a + b
```


----

### Q23. What are function arguments in Python?

**Answer:**

Function arguments are values passed to a function when it is called.

Python supports different types of arguments:

1. Positional arguments.
2. Keyword arguments.
3. Default arguments.
4. Variable-length positional arguments (`args`).
5. Variable-length keyword arguments (`kwargs`).

\\Q24. What is the difference between \args and kwargs?

**Answer:**

`args` allows a function to accept a variable number of positional arguments.

`kwargs` allows a function to accept a variable number of keyword arguments.

**Example:**

```python
def display(*args):
    print(args)

def employee(**kwargs):
    print(kwargs)

display(10, 20, 30)
employee(name="Ashish", age=30)
```


----

### Q25. What is a Lambda function in Python?

**Answer:**

A lambda function is a small anonymous function defined using the `lambda` keyword.

It can contain only one expression.

**Example:**

```python
square = lambda x: x * x
print(square(5))
# 25
```


----

### Q26. What is recursion in Python?

**Answer:**

Recursion is a programming technique in which a function calls itself to solve a problem.

A recursive function must have a base condition to stop the recursive calls.


----

### Q27. What is the difference between return and print?

**Answer:**

- `print()` displays output on the screen.
- `return` sends a value back to the calling function and terminates its execution.


----

### Q28. What is a generator in Python?

**Answer:**

A generator is a special type of iterator that produces values one at a time instead of storing all values in memory.

Generators are created using the `yield` keyword.

They are useful when processing large datasets because they can improve memory efficiency.


----

### Q29. What is the difference between yield and return?

**Answer:**

- `return` terminates the function and returns a value.
- `yield` pauses the function and produces a value, allowing execution to resume later.


----

### Q30. What is a decorator in Python?

**Answer:**

A decorator is a function that modifies or extends the behavior of another function without directly changing its original code.

Decorators are commonly used for logging, authentication, timing, and access control.

## Section 4: Object-Oriented Programming (OOP)


----

### Q31. What is Object-Oriented Programming in Python?

**Answer:**

Object-Oriented Programming (OOP) is a programming approach based on classes and objects.

It helps organize code into reusable and manageable structures.

Python supports OOP concepts such as:

1. Class.
2. Object.
3. Inheritance.
4. Polymorphism.
5. Encapsulation.
6. Abstraction.


----

### Q32. What is a Class in Python?

**Answer:**

A class is a blueprint or template used to create objects.

It defines attributes and methods that its objects can use.


----

### Q33. What is an Object in Python?

**Answer:**

An object is an instance of a class.

It contains data (attributes) and behavior (methods) defined by its class.


----

### Q34. What is the init() method?

**Answer:**

The `__init__()` method is a special method that initializes an object's attributes when an object is created.

It is commonly called a constructor in Python interview discussions.


----

### Q35. What is self in Python?

**Answer:**

`self` represents the current instance of a class.

It is used to access instance variables and methods within the class.


----

### Q36. What is inheritance in Python?

**Answer:**

Inheritance is an OOP concept in which one class acquires the properties and methods of another class.

It promotes code reusability and reduces code duplication.


----

### Q37. What are the different types of inheritance in Python?

**Answer:**

Python supports the following types:

1. Single inheritance.
2. Multiple inheritance.
3. Multilevel inheritance.
4. Hierarchical inheritance.
5. Hybrid inheritance.


----

### Q38. What is polymorphism in Python?

**Answer:**

Polymorphism means one interface can be used with different types of objects.

It allows the same method or operation to behave differently depending on the object.


----

### Q39. What is encapsulation in Python?

**Answer:**

Encapsulation is the concept of combining data and methods within a class and controlling access to internal data.

Python uses naming conventions and properties to support encapsulation.


----

### Q40. What is abstraction in Python?

**Answer:**

Abstraction means hiding implementation details and exposing only the essential functionality to the user.

Python supports abstraction through abstract classes and abstract methods using the `abc` module.

## Section 5: Advanced Python Concepts


----

### Q41. What is exception handling in Python?

**Answer:**

Exception handling is a mechanism used to handle runtime errors without abruptly terminating program execution.

Python uses:

- `try`
- `except`
- `else`
- `finally`
- `raise`


----

### Q42. What is the difference between an error and an exception?

**Answer:**

An error is a broader term for a problem in a program.

An exception is an event that occurs during program execution and can often be handled using exception-handling mechanisms.


----

### Q43. What is the difference between is and == in Python?

**Answer:**

- `==` checks whether two objects have equal values.
- `is` checks whether two references point to the same object.


----

### Q44. What is the difference between shallow copy and deep copy?

**Answer:**

A shallow copy creates a new outer object but keeps references to nested objects.

A deep copy creates a new outer object and recursively copies nested objects.

Python provides the `copy` module to perform both operations.


----

### Q45. What is an iterator in Python?

**Answer:**

An iterator is an object that allows sequential access to elements of a collection.

It implements two methods:

- `__iter__()`
- `__next__()`


----

### Q46. What is the difference between iterable and iterator?

**Answer:**

An iterable is an object that can return an iterator using `iter()`.

An iterator is an object that produces values one at a time using `next()`.


----

### Q47. What is list comprehension in Python?

**Answer:**

List comprehension is a concise way to create a new list from an iterable using a single expression.


----

### Q48. What is the Global Interpreter Lock (GIL)?

**Answer:**

The Global Interpreter Lock (GIL) is a mechanism in traditional CPython builds that allows only one thread at a time to execute Python bytecode within a process.

It affects CPU-bound multithreaded programs.


----

### Q49. What is memory management in Python?

**Answer:**

Python manages memory automatically.

It uses techniques such as:

1. Reference counting.
2. Garbage collection.
3. Memory allocation through its memory manager.

These mechanisms help allocate and release memory during program execution.


----

### Q50. What is the difference between multithreading and multiprocessing?

**Answer:**

- Multithreading uses multiple threads within the same process. Threads share process memory and are useful for I/O-bound tasks.
- Multiprocessing uses multiple independent processes. It can execute CPU-bound tasks in parallel across multiple CPU cores.

## Recommended Python Interview Preparation Order

For interview preparation, I recommend studying Python in the following sequence:

**1. Python Fundamentals**
- Variables, data types, operators, type casting and memory management.
  
**2. Python Data Structures**
- List, Tuple, Set, Dictionary, indexing and slicing.

**3. Functions**
- Arguments, lambda, recursion, generators and decorators.

**4. Object-Oriented Programming**
- Class, object, inheritance, polymorphism, encapsulation and abstraction.

**5. Advanced Python**
- Iterators, exception handling, GIL, memory management and multithreading.

**6. Python Coding Interview Questions**
- Strings, lists, dictionaries, patterns, sorting and problem-solving.

**7. Python for Data Engineering**
- File handling, JSON, APIs, Pandas, NumPy, database connectivity and PySpark.

> **My recommendation**
> - First complete these 50 theoretical questions. T
> - Then practice Python coding questions and move towards Python concepts specifically required for Data Engineering interviews.