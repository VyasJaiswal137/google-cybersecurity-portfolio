# Activity 01: Practice Writing Python Code

## Objective
In this introductory Jupyter Notebook lab, I practiced navigating a notebook-based coding environment, distinguishing between Markdown and code cells, documenting code with Python comments (`#`), and displaying string outputs using the `print()` function.

---

## 1. Working with Markdown & Code Cells (Tasks 1–2)
Notebooks organize work into **Markdown cells** (for formatted documentation and notes) and **code cells** (for executable Python).

- **Markdown Cell:** I edited a Markdown cell to render formatted plain text (`Hello, This is a Markdown cell!`).
- **First Code Cell:** I ran a prewritten code cell containing a comment and a `print()` call:

```python
# This cell displays "Hello world!"
print("Hello world!")
```

**Output:**
```text
Hello world!
```

---

## 2. Writing Python Comments (Tasks 3–4)
Comments begin with `#` and are ignored by the Python interpreter. Analysts use them to explain technical decisions and make automation scripts readable for teammates.

- Running a cell containing **only comments** produced no output:

```python
# In Python, comments do not get displayed
# This code cell contains only comments
```

- Adding a descriptive comment above a `print()` statement documented the cell's purpose without affecting execution:

```python
# This cell displays "I am using Python."
print("I am using Python")
```

**Output:**
```text
I am using Python
```

---

## 3. Displaying Strings with `print()` (Tasks 5–6)
I wrote individual `print()` statements with inline comments to display security-related messages:

```python
# This cell displays "I am a security analyst."
print("I am a security analyst.")
```

```python
# This cell displays "Python is useful for security!"
print("Python is useful for security!")
```

---

## 4. Combining All Statements in One Cell (Task 7)
Finally, I combined all four `print()` statements into a single code cell to verify sequential line-by-line execution:

```python
# This cell displays all the statements printed so far !
print("Hello world!")
print("I am using Python")
print("I am a security analyst.")
print("Python is useful for security!")
```

**Output:**
```text
Hello world!
I am using Python
I am a security analyst.
Python is useful for security!
```

<p align="center">
  <img src="./All_print_statement.png" alt="Jupyter Notebook cell running four Python print statements and displaying their output" width="750">
</p>

Each `print()` call automatically outputs its string on a new line in top-to-bottom order, while the comment line is ignored at runtime.

---

## Takeaways
- **Notebooks for analysis:** Combining Markdown documentation and executable Python cells in one notebook makes it easy to explain investigation steps alongside live code.
- **Comments vs. execution:** `#` comments document intent for other analysts without producing output.
- **Sequential output:** Multiple `print()` statements execute in order, each printing on its own line.