Section 7: Error Handling

Error handling is an essential part of programming. It allows us to anticipate and handle unexpected errors or exceptions that may occur during the execution of our code. In Python, we use the `try` and `except` statements to implement error handling.

7.1 Handling Exceptions:

Here's an example of how to handle exceptions:

```python
try:
    # Code that may raise an exception
    result = 10 / 0  # Division by zero
except ZeroDivisionError:
    # Code to handle the specific exception
    print("Error: Division by zero!")
```

In this example, the code inside the `try` block attempts to divide 10 by zero, which raises a `ZeroDivisionError`. The `except` block catches the exception and executes the code inside it, printing an error message.

7.2 Multiple Except Blocks:

We can handle different types of exceptions by using multiple `except` blocks:

```python
try:
    # Code that may raise an exception
    result = 10 / 0  # Division by zero
except ZeroDivisionError:
    print("Error: Division by zero!")
except TypeError:
    print("Error: Invalid data type!")
```

In this example, if a `ZeroDivisionError` occurs, the first `except` block is executed. If a `TypeError` occurs, the second `except` block is executed.

7.3 Handling Multiple Exceptions:

We can also handle multiple exceptions in a single `except` block:

```python
try:
    # Code that may raise an exception
    result = 10 / 0  # Division by zero
except (ZeroDivisionError, TypeError):
    print("Error: Division by zero or invalid data type!")
```

In this example, if either a `ZeroDivisionError` or a `TypeError` occurs, the same code inside the `except` block is executed.

7.4 The `else` and `finally` Clauses:

The `else` clause is used to specify code that should be executed if no exceptions are raised:

```python
try:
    # Code that may raise an exception
    result = 10 / 2
except ZeroDivisionError:
    print("Error: Division by zero!")
else:
    print("The result is:", result)
```

In this example, since no exception occurs, the code inside the `else` block is executed.

The `finally` clause is used to specify code that should be executed regardless of whether an exception occurs or not:

```python
try:
    # Code that may raise an exception
    result = 10 / 0
except ZeroDivisionError:
    print("Error: Division by zero!")
finally:
    print("Execution complete.")
```

In this example, the code inside the `finally` block is always executed, providing a way to perform cleanup actions or close resources.

In the next section, we will explore modules and libraries, which allow us to extend Python's capabilities.

[Continued in Section 8: Modules and Libraries...] 