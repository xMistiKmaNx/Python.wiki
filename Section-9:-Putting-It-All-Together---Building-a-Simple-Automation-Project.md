Section 9: Putting it all together: Building a Simple Automation Project

In this section, we will apply the concepts we have learned so far to build a simple automation project. Our project will involve automating the renaming of files in a directory.

9.1 Project Description:

The goal of our project is to create a Python script that renames all the files in a specified directory. We will provide a prefix and the script will add that prefix to the beginning of each file name.

9.2 Project Implementation:

Here's an outline of the steps we will follow to build the project:

1. Import the necessary modules.
2. Get the directory path and prefix from the user.
3. Validate the directory path and check if it exists.
4. Retrieve the list of files in the directory.
5. Iterate over each file and rename it with the prefix.
6. Display a message indicating the completion of the renaming process.

Let's implement the project:

```python
import os

# Get directory path and prefix from user
directory = input("Enter the directory path: ")
prefix = input("Enter the prefix: ")

# Validate directory path
if not os.path.isdir(directory):
    print("Invalid directory path.")
    exit()

# Retrieve list of files in the directory
file_list = os.listdir(directory)

# Rename files with the prefix
for file_name in file_list:
    new_name = prefix + file_name
    old_path = os.path.join(directory, file_name)
    new_path = os.path.join(directory, new_name)
    os.rename(old_path, new_path)

# Display completion message
print("File renaming completed.")
```

9.3 Running the Project:

To run the project, follow these steps:

1. Open a text editor and paste the above code.
2. Save the file with a `.py` extension, such as `file_renamer.py`.
3. Open a command prompt or terminal and navigate to the directory where you saved the file.
4. Run the script by typing `python file_renamer.py` and press Enter.
5. Enter the directory path when prompted.
6. Enter the prefix you want to add to the file names.
7. The script will rename the files in the specified directory and display a completion message.

Make sure to test the script on a directory containing files that you don't mind renaming.

Congratulations! You have successfully built a simple automation project using Python. This project demonstrates the practical application of the concepts we have learned, such as working with files, user input, validation, and using modules.

In the next section, we will conclude the tutorial and provide some next steps for further learning.

[Continued in Section 10: Conclusion and Next Steps...]