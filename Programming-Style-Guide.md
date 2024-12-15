# Programming Style Guide

## Black

**Black** is a code formatting tool for Python projects, designed to ensure your code adheres to a consistent and minimalistic style. It follows PEP 8 standards and applies a strict set of formatting rules to reduce stylistic debates and keep the codebase clean and easy to read.

### Purpose of Black

- **Code Formatting**: Black automatically reformats your code to follow established style conventions, making it more uniform and predictable.
- **Code Quality**: By enforcing a consistent style, Black helps maintain a clean codebase that is easier to understand, review, and maintain.

### When and Where to Use Black

**Where**:  
Black should be installed and run within your project's root directory. This directory typically contains your `manage.py` file (in the case of a Django project) or your main Python application entry point, as well as your `requirements.txt` file.

**When**:  
Use Black regularly as part of your development workflow. For example:
- **Before Committing Code Changes**: Run Black to ensure consistent formatting across the codebase and reduce formatting-related changes in pull requests.
- **Continuous Integration (CI)**: Incorporate Black into your CI pipeline to automatically enforce style rules. When using GitHub Actions or other CI tools, you can set up Black to run on specified branches or pull requests, ensuring code quality remains consistent over time.

### How to Install and Run Black

**Install**:  
Black can be installed via `pip` in your project's virtual environment. From your project's root directory, run:

```bash
pip install black
