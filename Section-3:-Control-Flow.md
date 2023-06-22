Section 3: Control Flow

Control flow allows us to make decisions and repeat tasks based on specific conditions. In Python, we use conditional statements and loops to control the flow of execution in our programs.

3.1 Conditional Statements (if, else, elif):

Conditional statements are used to execute different blocks of code based on certain conditions. The main conditional statement in Python is the `if` statement, which allows us to check if a condition is true and execute a block of code accordingly.

Here's an example:

```python
age = 18

if age >= 18:
    print("You are an adult.")
else:
    print("You are not an adult.")
```

In this example, the code checks if the variable `age` is greater than or equal to 18. If it is, the first block of code is executed, which prints "You are an adult." If the condition is false, the second block of code is executed, which prints "You are not an adult."

We can also use the `elif` statement (short for "else if") to check additional conditions:

```python
score = 80

if score >= 90:
    print("You got an A.")
elif score >= 80:
    print("You got a B.")
elif score >= 70:
    print("You got a C.")
else:
    print("You need to improve your score.")
```

In this example, the code checks the value of the variable `score` and prints a corresponding message based on the score range.

3.2 Loops (for, while):

Loops allow us to repeat a block of code multiple times. In Python, we have two types of loops: `for` loops and `while` loops.

A `for` loop is used to iterate over a sequence (such as a list or a string) or any object that is iterable. It executes the block of code for each item in the sequence.

Here's an example of a `for` loop:

```python
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(fruit)
```

This loop iterates over the `fruits` list and prints each fruit on a separate line.

A `while` loop is used to repeat a block of code as long as a condition is true. It keeps executing the block of code until the condition becomes false.

Here's an example of a `while` loop:

```python
count = 1

while count <= 5:
    print("Count:", count)
    count += 1
```

In this example, the loop prints the value of `count` and increments it by 1 in each iteration until `count` reaches 6.

Loops provide a powerful mechanism for automating repetitive tasks and processing large amounts of data.

In the next section, we will explore functions, which allow us to create reusable blocks of code.

[Continued in Section 4: Functions...]