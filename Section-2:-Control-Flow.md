Section 2: Control Flow

2.1 Conditional Statements:

Conditional statements allow us to make decisions in our code based on certain conditions. The most common conditional statement in Python is the "if" statement.

The "if" statement checks whether a condition is true and executes a block of code if the condition is satisfied. Here's the basic syntax:

```python
if condition:
    # code to execute if the condition is true
```

The condition is an expression that evaluates to either True or False. If the condition is true, the indented block of code following the "if" statement will be executed. If the condition is false, the code block is skipped.

Let's look at an example:

```python
age = 20

if age >= 18:
    print("You are eligible to vote.")
```

In this example, the condition `age >= 18` is evaluated. If the age is greater than or equal to 18, the message "You are eligible to vote." will be printed.

We can also include an "else" statement to specify what should happen if the condition is false:

```python
age = 15

if age >= 18:
    print("You are eligible to vote.")
else:
    print("You are not eligible to vote yet.")
```

In this updated example, if the age is less than 18, the message "You are not eligible to vote yet." will be printed.

Additionally, we can use "elif" statements (short for "else if") to check multiple conditions:

```python
age = 65

if age < 18:
    print("You are a minor.")
elif age >= 18 and age < 65:
    print("You are an adult.")
else:
    print("You are a senior citizen.")
```

In this example, different messages will be printed based on the age range.

2.2 Loops:

Loops allow us to repeatedly execute a block of code. Python provides two types of loops: "for" loops and "while" loops.

A "for" loop is used when we know the number of times we want to iterate. It iterates over a sequence (such as a list, string, or range) and executes the code block for each item in the sequence.

Here's the basic syntax of a "for" loop:

```python
for item in sequence:
    # code to execute for each item
```

Let's see an example:

```python
fruits = ["apple", "banana", "orange"]

for fruit in fruits:
    print(fruit)
```

In this example, the loop iterates over the list of fruits and prints each fruit on a new line.

A "while" loop is used when we want to repeat a block of code as long as a certain condition is true. The condition is checked before each iteration.

Here's the basic syntax of a "while" loop:

```python
while condition:
    # code to execute while the condition is true
```

Let's look at an example that prints numbers from 1 to 5 using a "while" loop:

```python
num = 1

while num <= 5:
    print(num)
    num += 1
```

In this example, the loop continues as long as the condition `num <= 5` is true. The variable `num` is incremented by 1 in each iteration.

Loops are powerful constructs that allow us to automate repetitive tasks and process data efficiently. Understanding how to use conditional statements and loops is essential for writing dynamic and flexible programs.

[Continued in Section 3: Functions and Modules...] 