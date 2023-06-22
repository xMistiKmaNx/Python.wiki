Section 2: Python Basics

2.1 Structure of a Python Program:

A Python program is composed of lines of code that are executed sequentially. Let's take a look at the structure of a basic Python program:

```python
# This is a comment. It is ignored by the Python interpreter.
# Comments are used to provide explanations or add notes to the code.

# Importing modules
import module_name

# Define functions
def function_name(parameters):
    # Code block of the function

# Main program
def main():
    # Code block of the main program

# Call the main function to start the program
main()
```

In this structure, we start by importing any necessary modules using the `import` statement. Modules provide additional functionality and features that we can use in our program.

Next, we define functions using the `def` keyword. Functions are blocks of reusable code that perform specific tasks. They help in organizing code and promoting reusability.

After defining functions, we typically have a `main()` function that serves as the entry point of our program. The `main()` function contains the main code block of our program.

Finally, we call the `main()` function to start the execution of our program.

2.2 Printing Output:

To display output in Python, we use the `print()` function. The `print()` function takes one or more arguments and displays them on the screen.

Here's an example:

```python
print("Hello, world!")
```

In this example, the `print()` function displays the string "Hello, world!" on the screen. You can also pass multiple arguments to `print()` to display them in a single line:

```python
name = "John"
age = 25
print("My name is", name, "and I am", age, "years old.")
```

In this case, the output will be "My name is John and I am 25 years old."

2.3 Variables and Data Types:

Variables are used to store data in memory for later use. In Python, you can assign values to variables using the assignment operator (`=`).

Here's an example:

```python
name = "John"
age = 25
```

In this example, we assign the string "John" to the variable `name` and the integer 25 to the variable `age`.

Python supports various data types, including:

- Integer (`int`): Represents whole numbers, e.g., 5, -10, 100.

- Float (`float`): Represents decimal numbers, e.g., 3.14, -0.5, 2.0.

- String (`str`): Represents sequences of characters enclosed in quotes, e.g., "hello", 'world'.

- Boolean (`bool`): Represents either True or False, used for logical operations.

- List (`list`): Represents an ordered collection of items, enclosed in square brackets, e.g., [1, 2, 3].

- Tuple (`tuple`): Represents an ordered, immutable collection of items, enclosed in parentheses, e.g., (1, 2, 3).

- Dictionary (`dict`): Represents a collection of key-value pairs, enclosed in curly braces, e.g., {'name': 'John', 'age': 25}.

2.4 Basic Operations:

Python provides several basic operations that can be performed on variables and data types.

- Arithmetic Operators: Used for mathematical calculations. Examples include addition (`+`), subtraction (`-`), multiplication (`*`), division (`/`), and modulus (`%`).

- Comparison Operators: Used to compare values and return a Boolean result. Examples include equal to (`==`), not equal to (`!=`), greater than (`>`),

 less than (`<`), etc.

- String Operations: Strings can be concatenated using the `+` operator. For example, `name = "John"` and `greeting = "Hello, " + name` will result in `greeting` being "Hello, John".

These are just a few examples of the basic concepts in Python programming. In the next sections, we will explore control flow, functions, data structures, file handling, and more.

[Continued in Section 3: Control Flow...] 