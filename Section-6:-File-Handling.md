Section 6: File Handling

File handling in Python allows us to work with files, read data from files, and write data to files. It is useful for tasks such as reading input from a file, writing output to a file, or manipulating existing files.

6.1 Opening and Closing Files:

To open a file, we use the `open()` function and specify the file name and the mode in which we want to open the file. The modes can be:

- `'r'`: Read mode (default). Opens the file for reading.
- `'w'`: Write mode. Opens the file for writing. Creates a new file if it doesn't exist or overwrites the existing file.
- `'a'`: Append mode. Opens the file for appending. Data is written at the end of the file.
- `'x'`: Exclusive creation mode. Creates a new file but raises an error if the file already exists.

Here's an example of opening a file in write mode:

```python
file = open("example.txt", "w")
```

After performing the necessary operations on the file, it is important to close the file using the `close()` method:

```python
file.close()
```

Closing the file is essential to release system resources and ensure that the data is saved properly.

6.2 Writing to a File:

To write data to a file, we use the `write()` method. It allows us to write strings or text to the file.

Here's an example:

```python
file = open("example.txt", "w")
file.write("Hello, world!\n")
file.write("This is a sample text.")
file.close()
```

In this example, we write the string "Hello, world!" followed by a newline character (`\n`), and then we write the second line of text. The data is written to the file `example.txt`.

6.3 Reading from a File:

To read data from a file, we can use the `read()` method or the `readlines()` method.

The `read()` method reads the entire content of the file as a single string:

```python
file = open("example.txt", "r")
content = file.read()
file.close()

print(content)
```

The `readlines()` method reads the file and returns a list of lines:

```python
file = open("example.txt", "r")
lines = file.readlines()
file.close()

for line in lines:
    print(line)
```

Both methods allow us to read data from the file and process it as needed.

6.4 Exception Handling:

When working with files, it is important to handle exceptions that may occur, such as file not found errors or permission issues. We can use `try` and `except` blocks to handle these exceptions gracefully.

Here's an example:

```python
try:
    file = open("example.txt", "r")
    content = file.read()
    file.close()
    print(content)
except FileNotFoundError:
    print("File not found!")
except PermissionError:
    print("Permission denied!")
```

In this example, we attempt to open the file and read its content. If a `FileNotFoundError` occurs, it means that the file doesn't exist. If a `PermissionError` occurs, it means that we don't have the necessary permissions to access the file. In both cases, an appropriate error message is displayed.

By using exception handling, we can handle potential errors and ensure that our program doesn't crash unexpectedly.

Congratulations! You have completed the Python tutorial for beginners. You have learned the basics of Python programming, control flow, functions, data structures, and file handling. These concepts provide a solid foundation for further exploration and development in Python.

Keep practicing, exploring, and building projects 