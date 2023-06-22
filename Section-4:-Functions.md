Section 4: Functions

Functions are blocks of reusable code that perform specific tasks. They help in organizing code, promoting reusability, and making programs more modular. In Python, we define functions using the `def` keyword.

4.1 Defining and Calling Functions:

Here's an example of a simple function:

```python
def greet():
    print("Hello, welcome to the Python tutorial!")
```

In this example, we define a function called `greet()` that prints a greeting message. To call the function and execute its code, we simply use its name followed by parentheses:

```python
greet()
```

This will output "Hello, welcome to the Python tutorial!".

Functions can also accept parameters, which are values passed into the function when it is called. Parameters allow functions to work with different data without having to rewrite the code.

Here's an example of a function with parameters:

```python
def greet(name):
    print("Hello,", name, "welcome to the Python tutorial!")
```

In this modified `greet()` function, we added a parameter called `name`. Now, when we call the function, we need to provide a value for the `name` parameter:

```python
greet("John")
```

This will output "Hello, John welcome to the Python tutorial!".

4.2 Parameters and Return Values:

Functions can have multiple parameters, allowing us to pass multiple values into the function.

```python
def add_numbers(num1, num2):
    sum = num1 + num2
    return sum
```

In this example, the `add_numbers()` function takes two parameters `num1` and `num2`, and returns their sum. We use the `return` keyword to specify the value that the function should return.

To use the returned value, we can assign it to a variable or use it directly:

```python
result = add_numbers(5, 3)
print("The sum is:", result)
```

This will output "The sum is: 8".

4.3 Scope and Variable Lifetime:

Variables defined inside a function have a local scope, which means they can only be accessed within that function. Variables defined outside of any function have a global scope and can be accessed throughout the program.

```python
def multiply_numbers(num1, num2):
    product = num1 * num2
    print("The product is:", product)

multiply_numbers(4, 6)
# print(product)  # This will give an error
```

In this example, the `product` variable is defined within the `multiply_numbers()` function and can only be accessed inside the function. If we try to access it outside the function, it will result in an error.

Understanding the scope of variables is important to avoid naming conflicts and maintain code clarity.

In the next section, we will explore data structures, which allow us to store and manipulate collections of data.

[Continued in Section 5: Data Structures...]