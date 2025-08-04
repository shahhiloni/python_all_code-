## what is Python 
-- Python is a high-level, general-purpose programming language known for its simplicity, readability, and versatility

It is widely used in:
--Web development (using frameworks like Django, Flask)
--Data science and analytics
--Machine learning and AI
--Automation and scripting
--Desktop applications
--APIs and backend development
--Cybersecurity and ethical hacking
--GUI 

## IDE : integrated Development Environment

## Key Features of Python
-- Simple Syntax – Easy to read and write
-- Interpreted Language – Runs code line-by-line
-- Cross-Platform – Works on Windows, macOS, Linux.
--Huge Community – Tons of libraries and support.
-- Object-Oriented & Functional – Supports both paradigms.

## Why Should You Learn Python?
--Beginner-friendly
--High demand in job market (tech, finance, healthcare, etc.)
--Strong ecosystem (e.g., Pandas, NumPy, TensorFlow, Flask, FastAPI)
--Used by companies like Google, Netflix, NASA, etc.

## Variables in Python
--Variables are containers for storing data values.
--Python has no command for declaring a variable.
--A variable is created the moment you first assign a value to it.

## Variables Names rules in Python
-- A variable can have a short name (like x and y) or a more descriptive name (age, total_volume).

Rules for Python variables: 
-- A variable name must start with a letter or the underscore character
-- A variable name cannot start with a number
-- A variable name can only contain alphanumeric characters and underscores (A-z, 0-9, and _ )
-- Variable names are case-sensitive (age, Age and AGE are three different variables)
-- A variable name cannot be any of the Python keywords.

## DataTypes in Python
-- Variables can store data of different types, and different types can do different things.

1. String 
Note: string in python is immutable it means we can't change the value of given string

2. Numeric Types :int, double, float
Note: its mutable it means we can change value
3. Sequence Types: list, tuple, range
4. Mapping Types: dict
5. set Types: set, frozenset
6. Boolean Types: bool
7. Binary Types: bytes, bytearray, memory view
8. None Types: NoneType

Note: BODMAS Rule 
B - brackets
o - orders 
D - divide
M - multiply
A - Addition
S - subtract

## difference between append and insert
 - append means it will add something in the end
 - insert means it will add something in between

## Operators in python
1. Arithmetic Operator
2. Assignment Operator
3. Relational Operator or comparison operator
4. Logical Operator
5. Unary Operator
6. Bitwise operator

## IDLE Previous Command
-- IDLE (Integrated Development and Learning Environment) is the official Python IDE that comes pre-installed 
with Python. It allows you to write, run, and test Python code.

##Import Math Function in Python
-- In Python, the math module provides mathematical functions like square root, factorial, trigonometry,
logarithms, and more.

1. math.sqrt(x) - 	Square root	
2. math.pow(x, y) - x raised to the power y	
3. math.factorial(x) -	Factorial of x	
4. math.floor(x)-	Round down to nearest int	
5. math.ceil(x)- Round up to nearest int	
6. math.pi- Value of π 
7. math.sin(x)- Sine of x (in radians)	
8. math.log(x)- Natural logarithm (base e) 

## SWAP Variables in Python
-- Swapping means exchanging the values of two variables.

## User Input in Python
--we can take input from the user using the built-in input() function.
--input() always returns a string – even if the user types a number.

1. input() - Takes input as string
2. int(input()) - Converts input to integer
3. float(input()) -	Converts input to float
4. split() - Takes multiple inputs in one line
5. map() - Converts multiple inputs at once

## conditions in Python
1. if ...else 
2. else...
3. nested if...

## Loops in python
1. For Loop
2. For Loop
3. Break continue pass

## Patterns in Python
-- Pattern printing is a common exercise in Python for logic building, gaming platform, etc...

## what is NUMPY?
-- Dependency: pip install numpy

-- NumPy (Numerical Python) is a powerful open-source Python library used for scientific computing and data analysis.
Importance 
1. Fast and efficient array operations
2. Support for multidimensional arrays
3. Mathematical functions (like mean, median, matrix operations, etc.)
4. Basis for many libraries like Pandas, Matplotlib, TensorFlow

## Working with matrix using python
-- Working with matrices in Python is simple and efficient, especially using libraries like NumPy.

## Functions in Python
-- Functions in Python allow you to group code into reusable blocks. 
-- They improve readability, reduce redundancy, and make debugging easier.

## Function Arguments in Python
-- When you call a function, the values you give are called arguments.

## Types of Arguments in Python
1. Positional - Passed in order Ex: a, b	
2. Default - Used if not provided	Ex: b=2	
3. Arbitrary Positional	- Collects extra positional args into a tuple Ex: *args	
4. Arbitrary Keyword-Collects extra keyword args into a dictionary Ex: **kwargs

## what is Global Keyword in Python?
-- The global keyword is used to access and modify a variable outside a function (global scope) from inside a function.
-- Without global You can’t modify global variable inside function

## Why Use global?
-- When you want to update a global variable inside a function.
-- Useful in counters, flags, configurations, etc.

## Pass List to a Function in python
-- In Python, you can easily pass a list to a function just like any other variable.
 
## Fibonacci Sequence in Python
-- The Fibonacci series is a list of numbers where:
-- The first two numbers are always: 0 and 1
-- Every number after that is the sum of the previous two numbers

## Factorial in Python
Multiply all whole numbers from that number down to 1.
Ex: 5! = 5 × 4 × 3 × 2 × 1 = 120

## what is Recursion?
-- This is what recursion does — it keeps calling itself until a final condition is met (called the base case). 
-- Note - Without a base case, it runs forever or infinite 
-- Recursive call - When function calls itself

### Recursion is used in:
1. Math problems (like factorial, Fibonacci)
2. Data structures (trees, graphs)
3. Divide and conquer algorithms (like merge sort)

## what is lambda and how its work on python
-- In Python, a lambda is a short and simple way to write a function.
-- You can think of it as a one-line mini function — also called an anonymous function (because it doesn’t have a name).

## OOPs in Python
-- OOP (Object-Oriented Programming) is a programming paradigm based on the concept of "objects", 
which can contain data (attributes) and code (methods).

-- 4.Main OOP Concepts in Python
1. Class: Blueprint for creating objects
2. object: Instance of a class
3. Inheritance: One class can inherit properties from another class
4. Polymorphism: Same method behaves differently depending on context
5. Encapsulation: Hiding internal state; only exposing what’s necessary
6. Abstraction: Hiding implementation details, only showing functionality

## -------------------------------------  The Django Framework -----------------------------------------

1. What is Django Framework in Python
-- django is the free and open-source web framework
-- Django is a back-end server side web framework.

2. what is Framework 
--framework is the combination of the components and packages
--framework used for build a complex web application and handle or manage huge data

3. why we have to learn Django framework in python
--Django is a high-level web framework in Python that helps you build web applications quickly and efficiently.

-- Built for Speed and Simplicity

For Example: 
--- Login/logout
---Admin panel
---URL routing
---Database models
---Forms, Validation

** -- Secure: Django automatically handles many security issues:

For Example: SQL injection,
XSS (Cross-site scripting)
CSRF (Cross-site request forgery)
Password hashing

## How does Django Work?
-- Django follows the MVT design pattern (Model View Template).

1.Model - The data you want to present, usually data from a database.
2.View - A request handler that returns the relevant template and content - based on the request from the user.
3.Template - A text file (like an HTML file) containing the layout of the web page, with logic on how to display the data.

## --- Model 
-- The model provides data from the database.
-- In Django, the data is delivered as an Object Relational Mapping (ORM), which is a technique 
designed to make it easier to work with databases.
-- The most common way to extract data from a database is SQL. One problem with SQL is that you have to have a pretty 
good understanding of the database structure to be able to work with it.
-- Django, with ORM, makes it easier to communicate with the database, without having to write complex SQL statements.
-- The models are usually located in a file called models.py

## --- View
-- A view is a function or method that takes http requests as arguments, imports the relevant model(s),
and finds out what data to send to the template, and returns the final result.
-- The views are usually located in a file called views.py.

## --- Template
-- A template is a file where you describe how the result should be represented.

## URLs 
-- 

