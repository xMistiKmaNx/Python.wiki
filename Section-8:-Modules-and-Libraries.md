Section 8: Modules and Libraries

Python provides a rich collection of modules and libraries that extend its capabilities. These modules contain pre-defined functions, classes, and variables that can be used to perform specific tasks. In this section, we will explore how to work with modules and libraries.

8.1 Importing Modules:

To use a module, we need to import it into our program using the `import` keyword. Here's an example:

```python
import math

result = math.sqrt(16)
print(result)  # Output: 4.0
```

In this example, we import the `math` module and use the `sqrt()` function to calculate the square root of a number.

8.2 Importing Specific Functions or Variables:

Instead of importing an entire module, we can import specific functions or variables from a module. This allows us to use them directly without specifying the module name.

```python
from math import sqrt

result = sqrt(25)
print(result)  # Output: 5.0
```

In this example, we import only the `sqrt()` function from the `math` module, so we can use it directly without prefixing `math.`.

8.3 Creating and Using Custom Modules:

We can also create our own custom modules to organize and reuse our code. A custom module is simply a Python file with functions, classes, or variables that we want to reuse in other programs.

For example, suppose we create a file called `my_module.py` with the following content:

```python
def greet(name):
    print("Hello,", name, "welcome to my module!")

def add_numbers(num1, num2):
    return num1 + num2
```

We can then use this module in another program as follows:

```python
import my_module

my_module.greet("John")  # Output: Hello, John welcome to my module!

result = my_module.add_numbers(5, 3)
print(result)  # Output: 8
```

In this example, we import our custom module `my_module` and use its functions `greet()` and `add_numbers()`.

8.4 Popular Libraries:

Python has a vast ecosystem of libraries that cater to various domains and tasks. Here are some popular libraries:

- NumPy: For numerical computations and working with arrays.
- Pandas: For data manipulation and analysis.
- Matplotlib: For data visualization and plotting.
- Requests: For making HTTP requests.
- Django: For web development.
- TensorFlow: For machine learning and deep learning.

To use these libraries, you need to install them using tools like `pip` and then import them into your program.

In the next section, we will put everything together and build a simple automation project.

[Continued in Section 9: Putting it all together: Building a Simple Automation Project...]