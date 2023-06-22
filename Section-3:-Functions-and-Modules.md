Section 3: Functions and Modules

3.1 Functions:

Functions are blocks of reusable code that perform specific tasks. They help in organizing code and promoting reusability. In Python, you can define your own functions using the `def` keyword.

Here's the basic syntax of a function definition:

```python
def function_name(parameters):
    # code to be executed
    # return statement (optional)
```

Let's define a simple function called `greet()` that takes a name as a parameter and prints a greeting message:

```python
def greet(name):
    print("Hello, " + name + "!")

# Calling the function
greet("John")
```

In this example, the function `greet()` takes a parameter `name` and prints a greeting message. The function is then called with the argument "John", resulting in the output "Hello, John!".

Functions can also return values using the `return` statement. Here's an example:

```python
def add_numbers(a, b):
    return a + b

# Calling the function and storing the result in a variable
result = add_numbers(5, 3)
print(result)  # Output: 8
```

In this example, the function `add_numbers()` takes two parameters `a` and `b`, and returns their sum. The returned value is stored in the variable `result` and printed.

Functions can have multiple parameters, perform complex operations, and be as short or as long as needed. They provide a way to break down tasks into smaller, manageable chunks of code.

3.2 Modules:

Modules are files containing Python code that can be imported and used in other programs. They help in organizing code and reusing functionality across different projects.

Python comes with a standard library of modules that provide a wide range of functionality. Additionally, there are many third-party modules available that can be installed and used in your projects.

To use a module, you need to import it into your code using the `import` statement. Here's an example:

```python
import math

radius = 5
area = math.pi * math.pow(radius, 2)
print(area)  # Output: 78.53981633974483
```

In this example, we import the `math` module, which provides mathematical functions and constants. We use the `math.pi` constant and `math.pow()` function to calculate the area of a circle.

You can also import specific functions or constants from a module using the `from` keyword. For example:

```python
from math import sqrt

result = sqrt(25)
print(result)  # Output: 5.0
```

In this case, we only import the `sqrt()` function from the `math` module, allowing us to use it directly without specifying the module name.

Using modules allows you to leverage existing code and save time by not reinventing the wheel. It's important to explore the available modules and their documentation to find the ones that suit your needs.

[Continued in Section 4: Building a Simple Automation Project...]