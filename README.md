# Python-Programs
Python program to display all files and folders in a directory using the os module and os.listdir() function.
# Print Contents of a Directory Using Python

## Description
This Python program prints all the files and folders available in a directory using the Python OS module.

## Module Used
- os

## Function Used
- `os.listdir()` – Returns the list of files and folders in a directory.

## Program
```python
import os

directory_path = '.'

try:
    contents = os.listdir(directory_path)

    print(f"Contents of '{directory_path}':")
    for item in contents:
        print(item)

except FileNotFoundError:
    print("The specified directory does not exist.")

except PermissionError:
    print("You do not have permission to access this directory.")
```

## Output
Displays all files and folders present in the current directory.

## Concepts Used
- Python OS Module
- Directory Handling
- Exception Handling
- For Loop

## Author
Python Programming Practice
