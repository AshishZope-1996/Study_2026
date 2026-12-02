# Python Interview Questions & Answers

## 1. Python Fundamentals

### Q1. What is Python?

**Answer:**

Python is a high-level, general-purpose programming language known for its simple syntax, readability, and versatility.

It supports multiple programming paradigms, including procedural, object-oriented, and functional programming.

Key Points:

- Easy to learn and understand.
- Dynamically typed.
- Supports object-oriented programming.
- Extensive libraries and frameworks.
- Used in Data Engineering, Data Science, AI, and automation.

**Interview Tip:** Explain Python's interpreted execution model and its major real-world applications.

---

### Q2. What are the key features of Python?

**Answer:**

Python provides several features that make it one of the most popular programming languages.

Its simple syntax, extensive libraries, and flexibility make it suitable for various applications.

Key Points:

- Simple and readable syntax.
- High-level programming language.
- Dynamically typed.
- Interpreted execution.
- Object-oriented programming support.
- Platform independent.
- Open-source.
- Automatic memory management.
- Large standard library.
- Supports multiple programming paradigms.

**Interview Tip:** Highlight Python's simplicity, flexibility, and extensive ecosystem when explaining why developers choose it.

---

### Q3. Is Python compiled or interpreted?

**Answer:**

Python is commonly classified as an interpreted programming language.

However, in standard CPython execution, Python first compiles source code into bytecode, which is then executed by the Python Virtual Machine (PVM).

Key Points:

- Python source code is written in `.py` files.
- Source code is compiled into bytecode.
- Bytecode is executed by the Python Virtual Machine.
- Bytecode may be cached in `.pyc` files.
- The execution process is managed by the Python runtime.

**Interview Tip:** Do not simply say Python is interpreted. Explain its source-code-to-bytecode-to-execution process.

---

### Q4. What is PEP 8 in Python?

**Answer:**

PEP 8 stands for Python Enhancement Proposal 8.

It is the official Python style guide that provides coding conventions and recommendations for writing clean, readable, and consistent Python code.

Key Points:

- Use 4 spaces for indentation.
- Use meaningful variable names.
- Use lowercase letters with underscores for function names.
- Use uppercase letters for constants.
- Keep lines generally within 79 characters.
- Add appropriate spaces around operators.
- Follow consistent naming conventions.

**Interview Tip:** Explain that PEP 8 improves code readability, consistency, and maintainability, especially when working in development teams.

---

### Q5. What are variables in Python?

**Answer:**

A variable in Python is a name that refers to an object stored in memory.

Variables are used to store and access data during program execution.

Python does not require explicit variable declarations. A variable is created when a value is assigned to it.

Key Points:

- Variables are created through assignment.
- Python uses dynamic typing.
- Variables can refer to different types of objects during execution.
- Variable names should be meaningful.
- Python variables are references to objects.

Example:

```python
name = "Ashish"
age = 30
salary = 45000
```

**Interview Tip:** Explain that Python variables are references to objects rather than fixed memory containers with declared data types.

---

### Q6. What is dynamic typing in Python?

**Answer:**

Dynamic typing means that the data type of a variable is determined at runtime.

In Python, developers do not need to declare the variable's data type explicitly. The type depends on the object assigned to the variable.

Key Points:

- No explicit data type declaration is required.
- Data types are determined at runtime.
- A variable can refer to objects of different types.
- It makes Python flexible and convenient to write.

Example:

```python
x = 100
print(type(x))

x = "Ashish"
print(type(x))

x = 10.5
print(type(x))
```

**Interview Tip:** Explain dynamic typing using an example where the same variable refers to an integer, string, and float at different times.

---

### Q7. What are the built-in data types in Python?

**Answer:**

Python provides several built-in data types to represent different kinds of information.

These data types help developers store, manipulate, and process data efficiently.

Key Points:

1. Numeric Types:
   - int
   - float
   - complex
2. Text Type:
   - str
3. Boolean Type:
   - bool
4. Sequence Types:
   - list
   - tuple
   - range
5. Mapping Type:
   - dict
6. Set Types:
   - set
   - frozenset
7. Binary Types:
   - bytes
   - bytearray
   - memoryview
8. None Type:
   - NoneType

Example:

```python
age = 30
salary = 45000.50
name = "Ashish"
is_active = True
skills = ["Python", "SQL"]
employee = {"name": "Ashish"}
```

**Interview Tip:** Be prepared to explain the characteristics and practical use cases of List, Tuple, Set, and Dictionary.

---

### Q8. What is type casting in Python?

**Answer:**

Type casting is the process of converting a value from one data type to another.

Python provides built-in functions to perform type conversions.

Key Points:

- `int()` converts compatible values into integers.
- `float()` converts compatible values into floating-point numbers.
- `str()` converts values into strings.
- `list()` converts an iterable into a list.
- `tuple()` converts an iterable into a tuple.
- `set()` converts an iterable into a set.
- Some conversions may result in errors if the value is incompatible.

Example:

```python
age = "30"
age_int = int(age)
salary = 45000
salary_float = float(salary)
number = 100
number_str = str(number)
```

**Interview Tip:** Understand the difference between implicit type conversion and explicit type casting.

---

### Q9. What is indentation in Python?

**Answer:**

Indentation refers to the spaces or tabs used at the beginning of a line to define a block of code.

Python uses indentation to identify blocks instead of using curly brackets like some other programming languages.

Key Points:

- Indentation defines code blocks.
- Four spaces are recommended by PEP 8.
- Indentation is required after statements such as `if`, `for`, `while`, and `def`.
- Incorrect indentation can raise an `IndentationError`.
- Consistent indentation improves code readability.

Example:

```python
age = 25

if age >= 18:
    print("Eligible")
else:
    print("Not eligible")
```

**Interview Tip:** Explain that indentation is part of Python syntax, not just a formatting convention.

---

### Q10. What is the difference between Python 2 and Python 3?

**Answer:**

Python 2 and Python 3 are two major versions of the Python programming language.

Python 3 introduced several improvements in syntax, functionality, Unicode handling, and consistency.

Python 2 reached its official end of life on January 1, 2020. Python 3 is the version used for modern development.

Key Points:

- Python 2 uses `print` as a statement, whereas Python 3 uses `print()` as a function.
- Python 2's `/` operator performs integer division for two integers, whereas Python 3 performs true division.
- Python 3 uses Unicode strings by default.
- Python 3 introduced improved language features and libraries.
- Python 2 is no longer officially maintained.

Example:

```python
# Python 2 syntax (historical; not valid Python 3):
# print "Hello Ashish"

# Python 3:
print("Hello Ashish")
```

**Interview Tip:** Focus on Python 3 because it is the standard for modern applications, Data Engineering, and automation.

## 2. Data Types and Data Structures

---

### Q11. What is the difference between mutable and immutable objects?

**Answer:**

Mutable objects are objects whose contents can be changed after creation.

Immutable objects cannot be modified after creation. Any apparent modification creates a new object instead.

Key Points:

Mutable Objects:

- List
- Dictionary
- Set
- Bytearray

Immutable Objects:

- Integer
- Float
- String
- Tuple
- Boolean
- Frozenset

Example:

```python
# A list is mutable.
numbers = [10, 20, 30]
numbers[0] = 100

# A string is immutable; item assignment would raise TypeError.
name = "Ashish"
# name[0] = "R"
```

**Interview Tip:** Understand how mutability affects object references, function arguments, and memory management.

---

### Q12. What is a List in Python?

**Answer:**

A list is an ordered and mutable collection used to store multiple elements in a single variable.

A list allows duplicate values and can contain elements of different data types.

Key Points:

- Lists are ordered.
- Lists are mutable.
- Duplicate values are allowed.
- Different data types can be stored.
- Lists support positive and negative indexing.
- Lists support slicing.
- Lists are created using square brackets `[]`.

Example:

```python
employees = ["Ashish", "Rahul", "Amit"]
employees.append("Sagar")
print(employees)
```

**Interview Tip:** Explain that lists are useful when you need an ordered collection that can be modified.

---

### Q13. What is a Tuple in Python?

**Answer:**

A tuple is an ordered and immutable collection used to store multiple elements in a single variable.

Once a tuple is created, its elements cannot be reassigned or removed.

Key Points:

- Tuples are ordered.
- Tuples are immutable.
- Duplicate elements are allowed.
- Different data types are supported.
- Tuples support indexing and slicing.
- Tuples are created using parentheses `()`.

Example:

```python
employee = ("Ashish", 30, "Data Engineer")
print(employee[0])
```

**Interview Tip:** Explain why tuples are useful for storing fixed collections of values that should not be modified.

---

### Q14. What is a Dictionary in Python?

**Answer:**

A dictionary is a mutable collection that stores data in key-value pairs.

Each key must be unique and hashable, while values can be of any data type.

Dictionaries preserve insertion order in modern Python versions.

Key Points:

- Stores data in key-value pairs.
- Keys must be unique.
- Keys must be hashable.
- Values can be duplicated.
- Dictionaries are mutable.
- Dictionaries preserve insertion order.
- Created using curly brackets `{}`.

Example:

```python
employee = {
    "name": "Ashish",
    "age": 30,
    "designation": "Data Engineer",
}
print(employee["name"])
```

**Interview Tip:** Explain how dictionaries provide efficient key-based lookup and are useful for representing structured records.

---

### Q15. What is a Set in Python?

**Answer:**

A set is a mutable collection that stores unique elements.

Sets are unordered collections and do not support indexing.

They are useful for removing duplicates and performing mathematical set operations.

Key Points:

- Stores unique elements.
- Does not allow duplicate values.
- Does not support indexing.
- Supports union, intersection, and difference.
- Mutable.
- Created using curly brackets `{}` or `set()`.

Example:

```python
numbers = {10, 20, 30, 10}
print(numbers)
```

**Interview Tip:** Explain how sets can be used to remove duplicate records from a collection.

---

### Q16. What is the difference between List and Tuple?

**Answer:**

List and Tuple are both ordered sequence data types in Python.

The primary difference is that lists are mutable, whereas tuples are immutable.

Key Points:

List:

- Mutable.
- Created using square brackets `[]`.
- Supports adding, updating, and removing elements.
- Suitable for dynamic collections.

Tuple:

- Immutable.
- Created using parentheses `()`.
- Does not allow reassignment of individual elements.
- Suitable for fixed collections.

Example:

```python
numbers = [10, 20, 30]
numbers[0] = 100

values = (10, 20, 30)
# values[0] = 100  # TypeError: tuples do not support item assignment
```

**Interview Tip:** Mention that a tuple can contain mutable objects, so immutability applies to the tuple's element references, not necessarily the internal state of nested objects.

---

### Q17. What is the difference between List and Set?

**Answer:**

List and Set are collection data types used to store multiple elements in Python.

A list maintains order and allows duplicates, whereas a set stores unique elements and does not guarantee positional order.

Key Points:

List:

- Ordered.
- Mutable.
- Allows duplicates.
- Supports indexing and slicing.
- Created using `[]`.

Set:

- Unordered.
- Mutable.
- Stores unique elements.
- Does not support indexing.
- Created using `{}` or `set()`.

Example:

```python
numbers = [10, 20, 30, 10]
unique_numbers = set(numbers)

print(numbers)
print(unique_numbers)  # Set display order is not guaranteed.
```

**Interview Tip:** Explain that sets are particularly useful for uniqueness checks and removing duplicate values.

---

### Q18. What is the difference between remove(), pop(), and del?

**Answer:**

`remove()`, `pop()`, and `del` are used to delete elements or variables in Python, but they work differently.

Key Points:

- `remove()` deletes the first matching value from a list.
- `pop()` removes and returns an element at a specified index. If no index is provided, it removes the last element.
- `del` deletes an element, a slice, or an entire variable binding.
- `remove()` raises `ValueError` if the value does not exist.
- `pop()` raises `IndexError` if the requested index is invalid.

Example:

```python
numbers = [10, 20, 30, 40]

numbers.remove(20)  # Remove the first matching value.
numbers.pop(1)      # Remove and return the item at index 1.
del numbers[0]      # Delete the item at index 0.

print(numbers)
```

**Interview Tip:** Clearly distinguish deletion by value, deletion by index, and deletion of a variable reference.

---

### Q19. What is List Slicing in Python?

**Answer:**

List slicing is a technique used to extract a specific portion of a list.

It allows developers to access multiple elements using start, stop, and step values.

Key Points:

- Slicing uses the syntax `[start:stop:step]`.
- The start index is included.
- The stop index is excluded.
- Negative indexing is supported.
- A step value controls the interval between elements.
- Slicing returns a new list.

Example:

```python
numbers = [10, 20, 30, 40, 50, 60]

print(numbers[1:4])
print(numbers[:3])
print(numbers[::2])
print(numbers[::-1])
```

**Interview Tip:** Practice positive indexing, negative indexing, reversing lists, and extracting elements using slicing.

---

### Q20. What is Dictionary Comprehension?

**Answer:**

Dictionary comprehension is a concise way to create a new dictionary from an iterable.

It allows developers to generate key-value pairs using a single expression, with optional conditions.

Key Points:

- Creates dictionaries in a concise way.
- Supports loops and conditional expressions.
- Can transform existing dictionary values.
- Reduces the need for lengthy loops.

Syntax:

```python
{key_expression: value_expression for item in iterable}
```

Example:

```python
numbers = [1, 2, 3, 4, 5]
squares = {num: num**2 for num in numbers}
print(squares)
```

**Interview Tip:** Explain how dictionary comprehension can simplify data transformation and mapping operations.

## 3. Functions

---

### Q21. What is a Function in Python?

**Answer:**

A function is a reusable block of code designed to perform a specific task.

Functions help organize code into smaller, manageable units and improve reusability and maintainability.

Python functions are generally defined using the `def` keyword.

Key Points:

- Functions promote code reusability.
- Functions reduce code duplication.
- Functions improve readability.
- Functions can accept parameters.
- Functions can return values.
- Functions can be called multiple times.

Example:

```python
def add_numbers(a, b):
    return a + b


result = add_numbers(10, 20)
print(result)
```

**Interview Tip:** Explain the purpose of functions and the difference between parameters and arguments.

---

### Q22. What is the difference between Built-in and User-defined Functions?

**Answer:**

Python functions can be categorized into built-in functions and user-defined functions.

Built-in functions are provided by Python, whereas user-defined functions are created by developers to perform specific tasks.

Key Points:

Built-in Functions:

- Already available in Python.
- Do not require custom implementation.
- Examples include `print()`, `len()`, `sum()`, and `type()`.

User-defined Functions:

- Created by developers.
- Defined using the `def` keyword.
- Can accept parameters and return values.
- Used for application-specific operations.

Example:

```python
numbers = [10, 20, 30]
print(len(numbers))  # Built-in function.


def multiply(a, b):
    return a * b


print(multiply(10, 5))
```

**Interview Tip:** Explain that built-in functions provide common functionality, while user-defined functions implement business-specific logic.

---

### Q23. What are Positional and Keyword Arguments in Python?

**Answer:**

Arguments are values passed to a function when it is called.

Positional arguments are assigned to parameters based on their position, whereas keyword arguments are assigned using parameter names.

Key Points:

Positional Arguments:

- Depend on argument position.
- Values are assigned from left to right.
- Order matters.

Keyword Arguments:

- Use parameter names.
- Argument order generally does not matter.
- Improve readability.

Example:

```python
def employee(name, age):
    print(name, age)


employee("Ashish", 30)  # Positional arguments.
employee(age=30, name="Ashish")  # Keyword arguments.
```

**Interview Tip:** Understand how positional and keyword arguments can be combined while following Python's argument-ordering rules.

---

### Q24. What are Default Arguments in Python?

**Answer:**

Default arguments are function parameters that have predefined values.

If a caller does not provide a value for a parameter, Python uses its default value.

Key Points:

- Default values are defined in the function declaration.
- They are optional during function calls.
- They reduce repetitive argument passing.
- Parameters with default values must follow parameters without default values.
- Mutable default arguments should generally be avoided.

Example:

```python
def greet(name, message="Welcome"):
    print(message, name)


greet("Ashish")
greet("Ashish", "Hello")
```

**Interview Tip:** Be prepared to explain why mutable default arguments such as lists and dictionaries can cause unexpected behavior.

### Q25. What are `*args` and `**kwargs` in Python?

**Answer:**

`*args` and `kwargs` are used when a function needs to accept a variable number of arguments.

`*args` collects additional positional arguments into a tuple, whereas `kwargs` collects additional keyword arguments into a dictionary.

Key Points:

- `*args` handles variable positional arguments.
- `kwargs` handles variable keyword arguments.
- `args` and `kwargs` are conventional names.
- The `*` and `**` prefixes provide the special behavior.
- Both can be used in the same function.

Example:

```python
def display(*args):
    print(args)


def employee(**kwargs):
    print(kwargs)


display(10, 20, 30)
employee(name="Ashish", age=30)
```

**Interview Tip:** Explain the difference between tuple-based positional argument collection and dictionary-based keyword argument collection.

---

### Q26. What is a Lambda Function in Python?

**Answer:**

A lambda function is a small anonymous function defined using the `lambda` keyword.

It can accept multiple arguments but contains only one expression.

Lambda functions are commonly used for short operations, particularly with functions such as `map()`, `filter()`, and `sorted()`.

Key Points:

- Anonymous function.
- Defined using the `lambda` keyword.
- Can accept multiple arguments.
- Contains one expression.
- Returns the result of its expression automatically.
- Useful for short operations.

Syntax:

```python
lambda arguments: expression
```

Example:

```python
square = lambda x: x * x
print(square(5))
```

**Interview Tip:** Explain that lambda functions are suitable for simple expressions, while regular functions are preferable for complex logic.

---

### Q27. What is Recursion in Python?

**Answer:**

Recursion is a programming technique in which a function calls itself to solve a problem.

A recursive function repeatedly breaks a problem into smaller subproblems until it reaches a base condition.

Key Points:

- A function calls itself.
- Requires a base condition.
- Each recursive call creates a new execution frame.
- Useful for problems such as factorial calculation and tree traversal.
- Excessive recursion can cause `RecursionError`.

Example:

```python
def factorial(n):
    if n < 0:
        raise ValueError("factorial is undefined for negative integers")
    if n in (0, 1):
        return 1
    return n * factorial(n - 1)


print(factorial(5))
```

**Interview Tip:** Always explain the base condition and recursive condition when discussing recursion.

---

### Q28. What is the Difference Between return and print in Python?

**Answer:**

`return` and `print()` perform different operations in Python.

`return` sends a value back to the calling function, whereas `print()` displays information on the console.

Key Points:

return:

- Returns a value from a function.
- Terminates the function execution.
- Returned values can be stored in variables.
- Can be used in further calculations.

print():

- Displays information on the console.
- Does not return the displayed value.
- Useful for debugging and displaying output.
- Returns `None`.

Example:

```python
def add(a, b):
    return a + b


def display(a, b):
    print(a + b)


result = add(10, 20)
print(result)
display(10, 20)
```

**Interview Tip:** Explain that `return` is used to produce reusable function output, while `print()` is mainly used to display information.

---

### Q29. What is a Generator in Python?

**Answer:**

A generator is a special type of iterator that produces values one at a time instead of storing all generated values in memory.

Generators are generally created using functions containing the `yield` keyword.

They are useful for processing large datasets and streaming data efficiently.

Key Points:

- Generates values lazily.
- Uses the `yield` keyword.
- Maintains its execution state between yields.
- Reduces memory usage for suitable workloads.
- Can be used in loops.
- Useful for large data processing.

Example:

```python
def generate_numbers():
    yield 10
    yield 20
    yield 30


for num in generate_numbers():
    print(num)
```

**Interview Tip:** Explain how generators are useful when reading large files or processing data records one at a time.

---

### Q30. What is the Difference Between yield and return in Python?

**Answer:**

Both `yield` and `return` are used to produce values from functions, but they behave differently.

`return` terminates a function, whereas `yield` pauses its execution and allows it to resume later.

Key Points:

return:

- Returns a value.
- Terminates function execution.
- Does not preserve the function's execution state for later continuation.

yield:

- Produces a value.
- Pauses function execution.
- Preserves the function's execution state.
- Allows execution to resume from the previous position.
- Used to create generators.

Example:

```python
def normal_function():
    return 10


def generator_function():
    yield 10
    yield 20


print(normal_function())
for value in generator_function():
    print(value)
```

**Interview Tip:** Explain that `yield` is useful for lazy evaluation and memory-efficient processing of large datasets.

## 4. Object-Oriented Programming

---

### Q31. What is Object-Oriented Programming (OOP) in Python?

**Answer:**

Object-Oriented Programming is a programming paradigm based on classes and objects.

It organizes programs into reusable structures that combine data and related behavior.

Python supports OOP concepts that help developers build modular, reusable, and maintainable applications.

Key Points:

- Based on classes and objects.
- Supports code reusability.
- Helps organize complex applications.
- Supports inheritance.
- Supports polymorphism.
- Supports encapsulation.
- Supports abstraction.

**Interview Tip:** Explain the four major pillars of OOP: Inheritance, Polymorphism, Encapsulation, and Abstraction.

---

### Q32. What is a Class in Python?

**Answer:**

A class is a blueprint or template used to create objects.

It defines attributes and methods that its objects can use.

Classes help organize related data and functionality into a single structure.

Key Points:

- Created using the `class` keyword.
- Defines attributes and methods.
- Can be used to create multiple objects.
- Supports inheritance.
- Helps implement object-oriented programming.

Example:

```python
class Employee:
    def display(self):
        print("Employee details")
```

**Interview Tip:** Explain that a class defines the structure and behavior of objects.

---

### Q33. What is an Object in Python?

**Answer:**

An object is an instance of a class.

It represents a specific entity that has its own attributes and can use the methods defined by its class.

Objects are the actual entities created from class definitions.

Key Points:

- An object is an instance of a class.
- Objects have attributes.
- Objects can call class methods.
- Multiple objects can be created from one class.
- Objects can maintain different instance-specific values.

Example:

```python
class Employee:
    def display(self):
        print("Employee details")


emp1 = Employee()
emp2 = Employee()
emp1.display()
emp2.display()
```

**Interview Tip:** Explain the relationship between a class as a blueprint and an object as an instance created from that blueprint.

---

### Q34. What is the `__init__()` method in Python?

**Answer:**

The `__init__()` method is a special method that initializes an object's attributes when an object is created.

It is automatically called during instance creation after the object itself has been created.

It is commonly referred to as a constructor in Python interviews, although technically `__new__()` is responsible for creating the object.

Key Points:

- Special method in Python.
- Automatically called during object initialization.
- Used to initialize instance attributes.
- Can accept parameters.
- Uses `self` to access the current instance.

Example:

```python
class Employee:
    def __init__(self, name, age):
        self.name = name
        self.age = age


emp = Employee("Ashish", 30)
print(emp.name)
print(emp.age)
```

**Interview Tip:** Remember the distinction between `__new__()` for object creation and `__init__()` for object initialization.

---

### Q35. What is self in Python?

**Answer:**

`self` represents the current instance of a class.

It is used inside instance methods to access the attributes and methods associated with that particular object.

Python automatically passes the instance as the first argument when an instance method is called through an object.

Key Points:

- Refers to the current instance.
- Used to access instance variables.
- Used to call other instance methods.
- It is a naming convention, not a reserved keyword.
- It must be explicitly included as the first parameter of an ordinary instance method.

Example:

```python
class Employee:
    def __init__(self, name):
        self.name = name

    def display(self):
        print(self.name)


emp = Employee("Ashish")
emp.display()
```

**Interview Tip:** Explain that `self` allows each object to maintain and access its own instance-specific data.

---

### Q36. What is Inheritance in Python?

**Answer:**

Inheritance is an object-oriented programming concept in which one class acquires the attributes and methods of another class.

The class being inherited from is called the parent or base class, while the inheriting class is called the child or derived class.

Inheritance promotes code reusability and helps establish relationships between classes.

Key Points:

- Supports code reusability.
- Creates parent-child relationships.
- Child classes can access inherited methods.
- Child classes can override parent methods.
- Python supports multiple inheritance.

Example:

```python
class Parent:
    def display(self):
        print("Parent class")


class Child(Parent):
    pass


obj = Child()
obj.display()
```

**Interview Tip:** Explain how inheritance reduces code duplication and how method overriding works.

---

### Q37. What are the Different Types of Inheritance in Python?

**Answer:**

Inheritance allows one class to reuse the functionality of another class.

Python supports different inheritance structures depending on how classes are related.

Key Points:

1. Single Inheritance: One child class inherits from one parent class.
2. Multiple Inheritance: One child class inherits from multiple parent classes.
3. Multilevel Inheritance: A class inherits from another derived class.
4. Hierarchical Inheritance: Multiple child classes inherit from the same parent class.
5. Hybrid Inheritance: A combination of multiple inheritance structures.

Example:

```python
# Single inheritance.
class Parent:
    def display(self):
        print("Parent class")


class Child(Parent):
    pass


obj = Child()
obj.display()
```

**Interview Tip:** Be prepared to draw simple class structures for all five types of inheritance and explain Python's Method Resolution Order (MRO).

---

### Q38. What is Polymorphism in Python?

**Answer:**

Polymorphism means one interface can be used with different types of objects.

It allows the same method or operation to behave differently depending on the object or data type involved.

Polymorphism improves flexibility and makes code easier to extend.

Key Points:

- Means many forms.
- Supports method overriding.
- Allows common interfaces for different objects.
- Supports operator overloading.
- Python also supports duck typing.

Example:

```python
class Dog:
    def sound(self):
        print("Bark")


class Cat:
    def sound(self):
        print("Meow")


for animal in (Dog(), Cat()):
    animal.sound()
```

**Interview Tip:** Explain polymorphism using method overriding and duck typing examples.

---

### Q39. What is Encapsulation in Python?

**Answer:**

Encapsulation is an object-oriented programming concept that combines data and methods within a class and provides controlled access to internal data.

It helps protect object state and maintain data integrity.

Python uses naming conventions, properties, and methods to support encapsulation.

Key Points:

- Combines data and methods.
- Helps control access to attributes.
- Supports data validation.
- Improves maintainability.
- Uses naming conventions for access control.

Example:

```python
class Employee:
    def __init__(self, salary):
        self.__salary = salary

    def get_salary(self):
        return self.__salary


emp = Employee(50_000)
print(emp.get_salary())
```

**Interview Tip:** Explain the difference between public, protected-by-convention, and name-mangled attributes in Python.

---

### Q40. What is Abstraction in Python?

**Answer:**

Abstraction is an object-oriented programming concept that hides implementation details and exposes only the essential functionality.

It allows users to interact with an object without needing to understand its internal implementation.

Python supports abstraction through abstract classes and abstract methods using the `abc` module.

Key Points:

- Hides implementation details.
- Exposes essential functionality.
- Improves code organization.
- Supports abstraction through abstract base classes.
- Abstract methods must be implemented by concrete subclasses.

Example:

```python
from abc import ABC, abstractmethod


class Employee(ABC):
    @abstractmethod
    def calculate_salary(self):
        raise NotImplementedError


class Developer(Employee):
    def calculate_salary(self):
        return 50_000


emp = Developer()
print(emp.calculate_salary())
```

**Interview Tip:** Explain abstraction using real-world examples such as payment systems, where users interact with a payment interface without knowing its internal processing logic.

## 5. Advanced Python Concepts

---

### Q41. What is Exception Handling in Python?

**Answer:**

Exception handling is a mechanism used to handle runtime errors without abruptly terminating program execution.

Python provides specific keywords to detect, handle, and manage exceptions.

Key Points:

- `try`: Contains code that may raise an exception.
- `except`: Handles exceptions.
- `else`: Executes when no exception occurs in the try block.
- `finally`: Executes during normal or exceptional completion.
- `raise`: Explicitly raises an exception.

Example:

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
else:
    print(result)
finally:
    print("Execution completed")
```

**Interview Tip:** Explain the purpose of each exception-handling block and why specific exceptions should be handled instead of catching every exception indiscriminately.

---

### Q42. What is the difference between `is` and `==` in Python?

**Answer:**

Both `is` and `==` are comparison operators, but they check different things.

The `==` operator checks whether two objects have equal values, whereas `is` checks whether two references point to the same object.

Key Points:

- `==` checks value equality.
- `is` checks object identity.
- Two different objects can have equal values.
- The `id()` function can help inspect object identity.
- Use `is None` when checking whether a value is `None`.

Example:

```python
a = [10, 20, 30]
b = [10, 20, 30]

print(a == b)  # True: values are equal.
print(a is b)  # False: they are different objects.
```

**Interview Tip:** Explain the difference between object identity and value equality. Avoid relying on Python's implementation-specific object caching behavior.

---

### Q43. What is Shallow Copy and Deep Copy in Python?

**Answer:**

Shallow copy and deep copy are techniques used to create copies of objects.

A shallow copy creates a new outer object but maintains references to nested objects.

A deep copy creates a new outer object and recursively copies nested objects.

Python provides the `copy` module to perform both operations.

Key Points:

Shallow Copy:

- Creates a new outer object.
- Nested objects are shared.
- Changes to shared nested objects can affect both copies.
- Can be performed using `copy.copy()`.

Deep Copy:

- Creates a new outer object.
- Recursively copies nested objects.
- Changes to copied nested objects do not affect the original.
- Can be performed using `copy.deepcopy()`.

Example:

```python
import copy

original = [[10, 20], [30, 40]]
shallow = copy.copy(original)
deep = copy.deepcopy(original)

original[0][0] = 100
print(shallow)  # [[100, 20], [30, 40]]
print(deep)     # [[10, 20], [30, 40]]
```

**Interview Tip:** Understand nested objects carefully because shallow copying does not create independent copies of nested mutable objects.

---

### Q44. What is an Iterator in Python?

**Answer:**

An iterator is an object that allows sequential access to elements of a collection, one element at a time.

Python iterators implement the iterator protocol through the `__iter__()` and `__next__()` methods.

Key Points:

- Provides sequential access to elements.
- Implements `__iter__()`.
- Implements `__next__()`.
- Maintains its iteration state.
- Raises `StopIteration` when no more elements are available.
- Used in loops and data processing.

Example:

```python
numbers = [10, 20, 30]
iterator = iter(numbers)

print(next(iterator))
print(next(iterator))
print(next(iterator))
```

**Interview Tip:** Explain how `iter()` creates an iterator and how `next()` retrieves the next available element.

---

### Q45. What is the Difference Between Iterable and Iterator?

**Answer:**

An iterable is an object that can return an iterator using the `iter()` function.

An iterator is an object that produces values one at a time using the `next()` function.

Every iterator is an iterable, but not every iterable is an iterator.

Key Points:

Iterable:

- Can be iterated over.
- Provides an `__iter__()` method.
- Examples include lists, tuples, strings, and dictionaries.
- Can create an iterator.

Iterator:

- Produces elements one at a time.
- Implements `__iter__()` and `__next__()`.
- Maintains iteration state.
- Raises `StopIteration` when exhausted.

Example:

```python
numbers = [10, 20, 30]  # Iterable.
iterator = iter(numbers)  # Iterator.

print(next(iterator))
print(next(iterator))
```

**Interview Tip:** Remember this important distinction: a list is an iterable, while the object returned by `iter(list)` is an iterator.

---

### Q46. What is a Decorator in Python?

**Answer:**

A decorator is a function that modifies or extends the behavior of another function without directly changing its original implementation.

Decorators are commonly used for logging, authentication, execution-time measurement, and access control.

Key Points:

- Uses the `@` symbol.
- Accepts a function as an argument.
- Can return a modified or wrapped function.
- Helps reuse common functionality.
- Supports cleaner and more maintainable code.

Example:

```python
from functools import wraps


def my_decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print("Before function")
        result = func(*args, **kwargs)
        print("After function")
        return result

    return wrapper


@my_decorator
def greet():
    print("Hello Ashish")


greet()
```

**Interview Tip:** Understand how decorators use higher-order functions and closures to extend existing function behavior.

---

### Q47. What is the Global Interpreter Lock (GIL) in Python?

**Answer:**

The Global Interpreter Lock (GIL) is a mechanism in traditional GIL-enabled CPython builds that allows only one thread at a time to execute Python bytecode within a process.

It affects how CPU-bound multithreaded programs use multiple CPU cores.

Key Points:

- Associated with CPython.
- Traditional GIL-enabled builds allow one thread at a time to execute Python bytecode.
- Can limit CPU-bound multithreaded execution.
- Multithreading can still be useful for I/O-bound tasks.
- Multiprocessing can achieve parallel execution using separate processes.
- Free-threaded CPython builds are also available in newer Python versions.

**Interview Tip:** Explain the impact of GIL on CPU-bound and I/O-bound tasks, and avoid claiming that every Python implementation or build has a GIL.

---

### Q48. How Does Memory Management Work in Python?

**Answer:**

Python manages memory automatically through its memory management system.

It allocates memory for objects and manages the removal of objects that are no longer needed.

CPython primarily uses reference counting along with a cyclic garbage collector to manage memory.

Key Points:

- Automatic memory allocation.
- Automatic memory deallocation.
- Reference counting tracks object references.
- Garbage collection helps identify reference cycles.
- Python has an internal memory allocator.
- Developers generally do not need to manually allocate or free memory.

**Interview Tip:** Understand reference counting, garbage collection, and circular references because these are common advanced Python interview topics.

---

### Q49. What is the Difference Between Multithreading and Multiprocessing?

**Answer:**

Multithreading and multiprocessing are techniques used to execute multiple tasks concurrently.

Multithreading uses multiple threads within a single process, whereas multiprocessing uses multiple independent processes.

Key Points:

Multithreading:

- Uses multiple threads.
- Threads share process memory.
- Has relatively low creation overhead.
- Useful for I/O-bound tasks.
- Traditional CPython GIL can limit CPU-bound parallel execution.

Multiprocessing:

- Uses multiple independent processes.
- Each process has its own memory space.
- Can execute CPU-bound tasks in parallel across CPU cores.
- Has higher process creation and communication overhead.
- Useful for CPU-intensive workloads.

Example:

```python
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor


def square(number):
    return number * number


if __name__ == "__main__":
    values = [1, 2, 3]

    with ThreadPoolExecutor() as thread_pool:
        print(list(thread_pool.map(square, values)))

    with ProcessPoolExecutor() as process_pool:
        print(list(process_pool.map(square, values)))
```

**Interview Tip:** Explain why multithreading is commonly used for network requests and file operations, while multiprocessing is useful for CPU-intensive calculations.

---

### Q50. What are Python Modules and Packages?

**Answer:**

A module is a Python file containing reusable code such as functions, classes, and variables.

A package is a way to organize related Python modules into a directory structure.

Modules and packages help developers organize code, improve reusability, and maintain large applications.

Key Points:

Module:

- A Python file with a `.py` extension.
- Contains functions, classes, and variables.
- Can be imported using `import`.
- Helps organize reusable code.

Package:

- Organizes related modules.
- Usually represented by a directory.
- Can contain subpackages.
- Often includes an `__init__.py` file, although namespace packages can work without it.

Example:

```python
import math
from math import factorial

print(math.sqrt(25))
print(factorial(5))
```

**Interview Tip:** Explain how modules and packages help organize large applications and avoid unnecessary code duplication.

## About the author

**Ashish Zope** · The Data Engineer  
Instagram: [@decode.dataengineer](https://www.instagram.com/decode.dataengineer/)  
LinkedIn: [Ashish Zope](https://www.linkedin.com/in/ashish-zope-627628169/)