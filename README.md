# Python OS Module

## Introduction

The Python `os` module provides functions to interact with the operating system. It allows us to work with files, directories, paths, and system-related operations.

Using the `os` module, we can create, delete, rename, and access directories and files. We can also check whether a file or directory exists.

### Import OS Module

```python
import os
```

## 1. os.getcwd()

**Purpose:** Returns the current working directory.

**Syntax:**
```python
os.getcwd()
```

**Example:**
```python
import os

print(os.getcwd())
```

**Output:**
```text
D:\Python\9. OS Module
```

## 2. os.chdir()

**Purpose:** Changes the current working directory to the specified path.

**Syntax:**
```python
os.chdir(path)
```

**Example:**
```python
os.chdir(r"D:\Python\8. File Handling")

print(os.getcwd())
```

**Note:** After changing the directory, relative file and folder paths will be accessed from the new working directory.

## 3. os.popen()

**Purpose:** Opens a pipe to execute a system command and read its output.

**Syntax:**
```python
os.popen(command)
```

**Example:**
```python
import os

result = os.popen("dir")
print(result.read())
```

**Note:** `os.popen()` returns a file-like object. Use `.read()` to access the command output.

## 4. os.mkdir()

**Purpose:** Creates a single directory.

**Syntax:**
```python
os.mkdir(directory_name)
```

**Example:**
```python
import os

try:
    os.mkdir("Good")
    print("Directory created successfully")

except FileExistsError:
    print("Directory already exists")
```

**Note:** It creates only one directory at a time. The parent directory must already exist.

## 5. os.listdir()

**Purpose:** Returns a list containing the names of files and directories inside a specified path.

**Syntax:**
```python
os.listdir(path)
```

**Example:**
```python
import os

# List items in current directory
print(os.listdir())

# List items from a specific directory
print(os.listdir(r"D:\Python\7. Qspider"))
```

**Note:** If no path is provided, it returns the contents of the current working directory.

## 6. os.rmdir()

**Purpose:** Removes an empty directory.

**Syntax:**
```python
os.rmdir(directory_name)
```

**Example:**
```python
import os

os.rmdir("Afternoon")
```

**Note:** It removes only empty directories. If the directory contains files or subdirectories, it raises an `OSError`.

## 7. os.remove()

**Purpose:** Deletes a file from the specified location.

**Syntax:**
```python
os.remove(file_path)
```

**Example:**
```python
import os

os.remove("Resume Making Prompt.txt")
```

**Note:** `os.remove()` is used to delete files, not directories.

## 8. os.path.exists()

**Purpose:** Checks whether a specified file or directory exists.

**Syntax:**
```python
os.path.exists(path)
```

**Example:**
```python
import os

path = "GoodNight"

if os.path.exists(path):
    print("Path exists")
else:
    print("Path does not exist")
```

**Return Value:**
- `True` – If the path exists.
- `False` – If the path does not exist.

## 9. os.rename()

**Purpose:** Renames a file or directory.

**Syntax:**
```python
os.rename(source, destination)
```

**Example:**

Rename a directory:
```python
import os

os.rename("Good", "GoodNight")
```

Rename a file:
```python
os.rename("os.ipynb", "OperatingSystem.ipynb")
```

**Note:** The source must exist. The destination should not already exist when renaming to a new path on Windows.

## 10. os.makedirs()

**Purpose:** Creates multiple nested directories, including parent directories that do not exist.

**Syntax:**
```python
os.makedirs(path)
```

**Example:**
```python
import os

os.makedirs("Python/Program/Testing")
```

This creates the following directory structure:

```text
Python/
    Program/
        Testing/
```

**Note:** Unlike `os.mkdir()`, it can create multiple levels of directories.

## 11. os.removedirs()

**Purpose:** Removes nested empty directories from the bottom up.

**Syntax:**
```python
os.removedirs(path)
```

**Example:**
```python
import os

os.removedirs(r"D:\Python\9. OS Module\GoodMorning")
```

**Note:** It removes the specified directory and attempts to remove its empty parent directories as well. It stops when it encounters a non-empty directory.

## 12. os.path.isfile()

**Purpose:** Checks whether the specified path points to an existing file.

**Syntax:**
```python
os.path.isfile(path)
```

**Example:**
```python
import os

print(os.path.isfile(r"D:\Python\9. OS Module\os.ipynb"))
```

**Return Value:**
- `True` – If the path is an existing file.
- `False` – Otherwise.

## 13. os.path.isdir()

**Purpose:** Checks whether the specified path points to an existing directory.

**Syntax:**
```python
os.path.isdir(path)
```

**Example:**
```python
import os

print(os.path.isdir(r"D:\Python\9. OS Module\Python"))
```

**Return Value:**
- `True` – If the path is an existing directory.
- `False` – Otherwise.

## 14. os.path.getsize()

**Purpose:** Returns the size of a file or directory in bytes.

**Syntax:**
```python
os.path.getsize(path)
```

**Example:**
```python
import os

size = os.path.getsize(r"D:\Python\9. OS Module\os.ipynb")

print("File Size:", size, "Bytes")
```

**Note:** For directories, the returned value is the size of the directory entry, not the total size of all files inside it.

---

## Quick Revision Table

| Method | Purpose |
|---|---|
| `os.getcwd()` | Get current working directory |
| `os.chdir()` | Change current working directory |
| `os.popen()` | Execute a system command through a pipe |
| `os.mkdir()` | Create a single directory |
| `os.listdir()` | List files and directories |
| `os.rmdir()` | Remove an empty directory |
| `os.remove()` | Delete a file |
| `os.path.exists()` | Check whether a path exists |
| `os.rename()` | Rename a file or directory |
| `os.makedirs()` | Create nested directories |
| `os.removedirs()` | Remove nested empty directories |
| `os.path.isfile()` | Check whether a path is a file |
| `os.path.isdir()` | Check whether a path is a directory |
| `os.path.getsize()` | Get file or directory entry size in bytes |

## Important Differences

### 1. os.mkdir() vs os.makedirs()

| os.mkdir() | os.makedirs() |
|---|---|
| Creates a single directory. | Creates nested directories. |
| Parent directory must exist. | Can create missing parent directories. |
| Cannot create multiple directory levels in one call. | Can create multiple directory levels. |

### 2. os.rmdir() vs os.removedirs()

| os.rmdir() | os.removedirs() |
|---|---|
| Removes one empty directory. | Removes nested empty directories. |
| Does not remove parent directories. | Attempts to remove empty parent directories. |

### 3. os.remove() vs os.rmdir()

| os.remove() | os.rmdir() |
|---|---|
| Deletes files. | Deletes empty directories. |
| Cannot delete directories. | Cannot delete files. |

### 4. os.path.isfile() vs os.path.isdir()

| os.path.isfile() | os.path.isdir() |
|---|---|
| Checks whether a path is a file. | Checks whether a path is a directory. |
| Returns `True` for an existing file. | Returns `True` for an existing directory. |

## Exception Handling

While working with files and directories, some common errors may occur.

| Exception | Reason |
|---|---|
| `FileNotFoundError` | Specified file or directory does not exist. |
| `FileExistsError` | Directory or file already exists at the destination. |
| `PermissionError` | Insufficient permission to perform an operation. |
| `NotADirectoryError` | A directory was expected, but the given path is not a directory. |
| `OSError` | General operating system-related error. |

## Conclusion

The Python `os` module is useful for managing files and directories programmatically. It helps automate common file system operations such as creating folders, deleting files, renaming directories, checking paths, and changing the working directory.

These methods are useful in Python scripting, file handling, automation, and data analysis projects.
