Section 4: Building a Simple Automation Project

In this section, we will guide you through building a simple automation project using Python. The project we'll create is a script that renames multiple files in a directory.

4.1 Project Overview:

The goal of this project is to automate the task of renaming files in a directory. We will write a Python script that takes a directory path and a new name as inputs. The script will then rename all files in the directory to the new name, appending a number to each file to maintain uniqueness.

Here are the steps we'll follow to build this project:

1. Accept the directory path and new name as user inputs.
2. Retrieve the list of files in the directory.
3. Iterate over each file and rename it using the new name and a number.
4. Display a success message indicating the renaming process is complete.

Let's dive into the implementation details.

4.2 Project Implementation:

Step 1: Accept User Inputs:

```python
import os

# Accept user inputs
directory = input("Enter the directory path: ")
new_name = input("Enter the new name: ")
```

In this step, we use the `input()` function to accept the directory path and new name from the user. The `os` module is imported to handle file-related operations.

Step 2: Retrieve File List:

```python
# Retrieve the list of files in the directory
files = os.listdir(directory)
```

We use the `os.listdir()` function to retrieve the list of files in the specified directory. The list of files is stored in the `files` variable.

Step 3: Rename Files:

```python
# Iterate over each file and rename it
for i, file in enumerate(files):
    # Generate the new file name
    new_file_name = new_name + "_" + str(i+1)

    # Construct the full file paths
    old_file_path = os.path.join(directory, file)
    new_file_path = os.path.join(directory, new_file_name)

    # Rename the file
    os.rename(old_file_path, new_file_path)
```

In this step, we use a `for` loop to iterate over each file in the `files` list. For each file, we generate a new file name by appending the number to the new name. We then use the `os.rename()` function to rename the file.

Step 4: Display Success Message:

```python
# Display success message
print("File renaming complete!")
```

Finally, we display a success message indicating that the file renaming process is complete.

4.3 Putting it All Together:

Here's the complete script:

```python
import os

# Accept user inputs
directory = input("Enter the directory path: ")
new_name = input("Enter the new name: ")

# Retrieve the list of files in the directory
files = os.listdir(directory)

# Iterate over each file and rename it
for i, file in enumerate(files):
    # Generate the new file name
    new_file_name = new_name + "_" + str(i+1)

    # Construct the full file paths
    old_file_path = os.path.join(directory, file)
    new_file_path = os.path.join(directory, new_file_name)

    # Rename the file
    os.rename(old_file_path, new_file_path)

# Display success message
print("File renaming complete!")
```

Save this script with a `.py` extension, for example, `rename_files.py`. Run the script and follow the prompts to enter the directory path and new name. The script will then rename the files in the specified directory.

Note: Exercise caution when renaming files, as it can modify or move important files. Always test the script on a test directory with dummy

 files before using it on sensitive data.

Congratulations! You have successfully built a simple automation project using Python. This project serves as a starting point for more complex automation tasks you may encounter in your programming journey.

[Continued in Section 5: Conclusion...] 