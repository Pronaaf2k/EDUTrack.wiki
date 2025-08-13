# Coding Standards

### 1. Consistency
- Ensure a uniform coding style throughout the entire codebase to improve readability and maintainability.
- Use consistent naming conventions, indentation, and formatting throughout the codebase.

### 2. Naming Conventions

#### 2.1 Variables
- Use snake_case for variable names (all lowercase with underscores).
- Choose descriptive and meaningful names that convey the variable’s purpose.
- Avoid single-letter or ambiguous names unless used in small scopes (e.g., loop counters).
- Leading underscore can indicate internal or “private” variables.

Example:
```python
my_variable = 10
````

#### 2.2 Constants

* Define constants at the module level.
* Use UPPERCASE\_SNAKE\_CASE for constants to indicate immutability by convention.
* Python does not enforce immutability but follow this convention for clarity.

Example:

```python
PI = 3.14159
```

#### 2.3 Functions

* Use snake\_case for function names.
* Function names should be action-oriented and descriptive, representing what the function does.

Example:

```python
def calculate_area(radius):
    return PI * (radius ** 2)
```

#### 2.4 Classes

* Use CamelCase for class names.
* Class names should start with an uppercase letter and be nouns or noun phrases.

Example:

```python
class Circle:
    pass
```

#### 2.5 Packages & Modules

* Use short, all-lowercase names for packages and modules.
* Avoid underscores in package names to maintain compatibility across OSs.
* Module names may use underscores if necessary for readability.

Example:

```python
import my_module
```

### 3. Comments & Documentation

* Use docstrings (""" ... """) to describe modules, classes, methods, and functions.
* Docstrings should clearly explain the purpose, arguments, and return values.
* Use inline comments sparingly, only when the code’s intent is not obvious.
* Avoid obvious comments that repeat what the code does.

Example:

```python
def calculate_area(radius):
    """
    Calculate the area of a circle given its radius.
    
    Arguments:
    radius -- The radius of the circle.
    
    Returns:
    Area of the circle.
    """
    return PI * (radius ** 2)
```

### 4. Formatting & Indentation

* Use 4 spaces per indentation level; no tabs.
* Limit lines to 79 characters to improve readability (PEP 8).
* Use blank lines to separate logical sections of code:

  * Two blank lines before top-level functions and classes.
  * One blank line between methods inside a class.

Example:

```python
class Circle:
    
    def __init__(self, radius):
        self.radius = radius

    def calculate_area(self):
        return PI * (self.radius ** 2)
```

### 5. Error Handling

* Use try-except blocks to gracefully handle exceptions.
* Prefer specific exceptions over broad ones (except `ValueError` rather than except `Exception`).
* Optionally, raise meaningful exceptions with informative messages.

Example:

```python
try:
    value = int(user_input)
except ValueError:
    print("Invalid input, please enter a valid integer.")
```

### 6. Import Formatting

* Write one import statement per line.
* Organize imports in this order with a blank line between groups:

  1. Standard library imports
  2. Third-party imports
  3. Local application imports
* Use absolute imports rather than relative imports for clarity.

Example:

```python
import os
import sys

import requests

from my_module import my_function
```

### 7. URL Formatting

* In web applications or APIs, use lowercase letters in URLs.
* Separate words with hyphens (-) or underscores (\_) to improve readability.
* Keep URLs concise and meaningful.

Example:

```text
https://example.com/user-profile
```

### 8. Template Style (HTML)

* Use consistent and readable indentation in templates (usually 2 or 4 spaces).
* Write clean, semantic HTML markup to improve accessibility and maintenance.

Example:

```html
<div class="profile">
    <h1>User Profile</h1>
</div>
```

### 9. Code Readability & Reusability

* Break complex tasks into smaller, reusable functions or methods.
* Use meaningful variable and function names; avoid cryptic abbreviations.
* Encapsulate reusable logic inside functions, classes, or modules to avoid duplication.

Example:

```python
def calculate_area(radius):
    return PI * (radius ** 2)
```

### 10. Code Reusability

* Encapsulate reusable code into functions, classes, or modules to avoid duplication.

Example:

```python
def calculate_area(radius):
    return PI * (radius ** 2)
```

### 11. Testing and Quality Assurance

* Write unit tests to ensure code correctness and prevent regressions.
* Use Python testing frameworks like `unittest` or `pytest`.
* Structure tests clearly with descriptive test method names.

Example:

```python
def test_calculate_area():
    assert calculate_area(3) == 28.27433
```

### 12. Security

* Always sanitize and validate user inputs to prevent injection and other vulnerabilities.
* Follow best practices for secure coding, especially in web and API development.

Example:

```python
user_input = sanitize_input(user_input)
```

### 13. References & Resources

1. [[PEP 8 – Python Style Guide](https://peps.python.org/pep-0008/)](https://peps.python.org/pep-0008/)
2. [[Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)](https://google.github.io/styleguide/pyguide.html)
3. [[CKAN Python Contribution Guide](https://docs.ckan.org/en/2.9/contributing/python.html)](https://docs.ckan.org/en/2.9/contributing/python.html)
4. [[Python Coding Standards by Zenesys](https://www.zenesys.com/python-coding-standards-best-practices)](https://www.zenesys.com/python-coding-standards-best-practices)
5. [JU SWE Wiki – Updated Coding Standard (JU\_CSE-27)](https://github.com/JU-CSE-27/swewiki/blob/master/resources/Updated_coding-standard.pdf)
