# Python File Handling

## Introduction

Python provides built-in functions for creating, reading, writing, and managing files.

## Opening a File

Use the `open()` function to open a file.

```python
file = open("example.txt", "r")
```

Common file modes:

- `r`: Read a file.
- `w`: Write to a file, replacing existing content.
- `a`: Append content to a file.
- `x`: Create a new file.

## Reading a File

```python
with open("example.txt", "r") as file:
    content = file.read()
    print(content)
```

The `with` statement automatically closes the file.

## Writing to a File

```python
with open("notes.txt", "w") as file:
    file.write("Learning Python file handling.")
```

## Appending Content

```python
with open("notes.txt", "a") as file:
    file.write("\nAnother line of notes.")
```

## Reading Lines

```python
with open("example.txt", "r") as file:
    for line in file:
        print(line.strip())
```

## Handling Errors

Use `try` and `except` to handle errors such as missing files.

```python
try:
    with open("missing.txt", "r") as file:
        print(file.read())
except FileNotFoundError:
    print("The file was not found.")
```

## Best Practices

- Prefer `with open()` for file operations.
- Handle possible file errors.
- Use clear and descriptive filenames.
- Choose the correct file mode.
- Avoid overwriting important files accidentally.

## Summary

File handling allows Python programs to store and retrieve information from files.
