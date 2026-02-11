# Commands to View Installed Libraries in Python Environment

## Activating the Virtual Environment

Before running any commands, make sure your virtual environment is activated. Based on your project structure, you have a virtual environment in `langsmith-masterclass/myenv/`.

To activate the virtual environment:

```bash
# On macOS/Linux
source langsmith-masterclass/myenv/bin/activate

# On Windows
# langsmith-masterclass\myenv\Scripts\activate
```

When activated, you should see `(myenv)` at the beginning of your command prompt.

## Basic Commands to View Installed Libraries

### 1. Using `pip list`

This command displays all installed packages in a tabular format with their versions:

```bash
pip list
```

Example output:
```
Package         Version
--------------- -------
langchain       0.1.0
langsmith       0.0.69
numpy           1.26.0
...
```

### 2. Using `pip freeze`

This command outputs installed packages in requirements format (package==version), which is useful for creating requirements.txt files:

```bash
pip freeze
```

Example output:
```
langchain==0.1.0
langsmith==0.0.69
numpy==1.26.0
...
```

## Differences Between Commands

- `pip list`: Provides a more readable, tabular format with package names and versions
- `pip freeze`: Outputs in a format suitable for requirements.txt files, making it easy to replicate the environment

Both commands show all installed packages in your current environment.