Section 5: Data Structures

Data structures in Python are used to store and organize collections of data. They provide efficient ways to manipulate and access the data. In this section, we will explore some commonly used data structures in Python: lists, tuples, and dictionaries.

5.1 Lists:

A list is an ordered collection of items, and it can contain elements of different data types. Lists are defined using square brackets `[]` and individual items are separated by commas.

Here's an example of a list:

```python
fruits = ["apple", "banana", "cherry"]
```

To access elements in a list, we use indexing. Indexing starts from 0 for the first element, 1 for the second element, and so on.

```python
print(fruits[0])  # Output: "apple"
print(fruits[1])  # Output: "banana"
```

Lists are mutable, which means we can modify elements by assigning new values to specific indices.

```python
fruits[2] = "orange"
print(fruits)  # Output: ["apple", "banana", "orange"]
```

There are many built-in functions and methods available for working with lists, such as `len()` to get the length of a list, `append()` to add elements to the end of a list, `remove()` to remove elements from a list, and more.

5.2 Tuples:

A tuple is an ordered, immutable collection of items. Tuples are defined using parentheses `()` and individual items are separated by commas.

Here's an example of a tuple:

```python
person = ("John", 25, "USA")
```

Tuples are similar to lists, but their elements cannot be modified once defined. However, we can access elements using indexing and perform operations on them.

```python
print(person[0])  # Output: "John"
print(person[1])  # Output: 25
```

Since tuples are immutable, they are useful for representing fixed collections of data, such as coordinates or database records.

5.3 Dictionaries:

A dictionary is an unordered collection of key-value pairs. Each key is unique and associated with a value. Dictionaries are defined using curly braces `{}` and key-value pairs are separated by commas.

Here's an example of a dictionary:

```python
student = {
    "name": "John",
    "age": 20,
    "grade": "A"
}
```

To access values in a dictionary, we use the corresponding keys.

```python
print(student["name"])   # Output: "John"
print(student["age"])    # Output: 20
```

Dictionaries are mutable, so we can add, modify, or remove key-value pairs.

```python
student["grade"] = "B"  # Update value
student["city"] = "New York"  # Add new key-value pair
del student["age"]  # Remove key-value pair
```

Dictionaries are commonly used for storing and retrieving data based on meaningful labels or keys.

In the next section, we will explore file handling, which allows us to read from and write to files.

[Continued in Section 6: File Handling...]