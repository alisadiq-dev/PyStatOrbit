#  6-Month Complete Python for Data Science Roadmap

## Core Assumptions

- **Starting Knowledge:** 10% programming knowledge, basic statistical theory
- **Daily Commitment:** 120 minutes (1–2 hours) consistently
- **Primary Tool:** Python 3.11+ + VS Code + Jupyter Notebook
- **Background:** BS Statistics student — your stats knowledge is a **massive advantage**
- **End Goal:** Become a confident Data Scientist using Python for analysis, modeling, simulation, and real-world projects — with a portfolio-ready GitHub repository

---

## 6-Month Overview

| Month | Theme | Milestone |
|-------|-------|-----------|
| 1 | Python Programming Foundations | Data Manipulation Mini Project |
| 2 | Functions & Programming Logic | Small Statistical Calculator |
| 3 | Data Handling & Visualization | Exploratory Data Analysis Report |
| 4 | Probability & Distributions in Python | Simulation-Based Analysis |
| 5 | Statistical Inference & Regression | Complete Inference Case Study |
| 6 | Applied Data Science Projects | Portfolio-Ready Capstone Project |

---

# MONTH 1: Python Programming Foundations

**Monthly Objective:** Build strong foundations in Python syntax, data types, data structures, and thinking like a programmer. By the end of Month 1, you'll confidently create variables, work with lists, dictionaries, DataFrames (basic), and write basic control flow logic.

---

## Week 1: Introduction to Python & Setup

### **Day 1: What is Python & Why Data Scientists Use It**

**Prerequisites:** Basic computer literacy, interest in statistics

**Where to Learn:**
1. [Python for Everybody – Coursera (University of Michigan)](https://www.coursera.org/specializations/python) — Chapter 1
2. [FreeCodeCamp: Python Full Course (YouTube)](https://www.youtube.com/watch?v=rfscVS0vtbw) — First 15 minutes
3. [Real Python: What Can I Do With Python?](https://realpython.com/what-can-i-do-with-python/)

**120-Minute Breakdown:**
- 0–20m: Read about Python — what it is, why data scientists worldwide use it, Python vs R vs Excel
- 20–40m: Learn about Python's history (created by Guido van Rossum), its philosophy (`import this`)
- 40–70m: Understand PyPI (Python Package Index), the packages ecosystem (NumPy, Pandas, Scikit-learn)
- 70–100m: Read about Python's role in data science and statistics careers
- 100–120m: Write a summary of why Python matters for your career as a data scientist

**Daily Exercise:**
Create `month01/week01/day01/` folder. Write `why_python.txt` that:
1. Lists 5 reasons why Python is important for data scientists
2. Compares Python with R and Excel
3. Lists 3 career paths that use Python (data scientist, ML engineer, research analyst)

**Deliverable:**
- Summary document explaining Python's importance
- Understanding of Python ecosystem
- README updated with Day 1 notes

**Why It Matters:**
Python is the most popular language for data science, machine learning, and AI. It is the preferred language in industry for building data pipelines, models, and applications. Understanding why you're learning Python keeps you motivated.

**If Behind:**
Just write 3 sentences about why Python is useful for statistics students.

---

### **Day 2: Installing Python & VS Code**

**Prerequisites:** Day 1 complete

**Where to Learn:**
1. [Python Official Download](https://www.python.org/downloads/) — Choose your OS
2. [VS Code Download](https://code.visualstudio.com/) — Free
3. [Corey Schafer: VS Code Setup for Python (YouTube)](https://www.youtube.com/watch?v=-nh9rCzPJ20)

**120-Minute Breakdown:**
- 0–30m: Download and install Python 3.11+ (tick "Add to PATH")
- 30–60m: Download and install VS Code, install Python extension
- 60–90m: Explore VS Code interface — Explorer, Terminal, Extensions, Settings
- 90–110m: Test Python by typing `python --version` in terminal, run `print("Hello Python!")`
- 110–120m: Install Jupyter extension in VS Code, create first `.py` file

**Daily Exercise:**
Create `month01/week01/day02/first_script.py`:
1. Print your name using `print()`
2. Calculate `10 + 20`, `100 / 7`, `2**10`
3. Use f-string to display a formatted message
4. Save and run the script

**Deliverable:**
- Python installed and working
- VS Code configured with Python extension
- First `.py` script saved and running
- Git commit: "Day 2: Python & VS Code installed"

**Why It Matters:**
VS Code is the most popular IDE for Python development used in industry. Getting comfortable with it now saves time later.

**If Behind:**
Just install Python and VS Code. Type `print("Hello")` in terminal to confirm it works.

---

### **Day 3: Basic Arithmetic & Variables**

**Prerequisites:** Day 2 complete

**Where to Learn:**
1. [FreeCodeCamp: Python Full Course (YouTube)](https://www.youtube.com/watch?v=rfscVS0vtbw) — 15 min to 45 min mark
2. [W3Schools: Python Variables](https://www.w3schools.com/python/python_variables.asp)
3. [Automate the Boring Stuff (Free Book)](https://automatetheboringstuff.com/) — Chapter 1

**120-Minute Breakdown:**
- 0–25m: Learn arithmetic operators: `+`, `-`, `*`, `/`, `**` (power), `%` (modulo), `//` (floor division)
- 25–50m: Learn variable assignment using `=`, naming conventions (snake_case)
- 50–80m: Practice: create variables for student data (name, age, marks, percentage)
- 80–100m: Learn `type()` to check data types
- 100–120m: Write comments using `#`, document your code

**Daily Exercise:**
Create `month01/week01/day03/arithmetic_variables.py`:
1. Perform all arithmetic operations on two numbers
2. Create variables: `student_name`, `total_marks`, `obtained_marks`
3. Calculate `percentage = (obtained_marks / total_marks) * 100`
4. Print results using f-strings with descriptive messages
5. Check the type of each variable using `type()`

**Deliverable:**
- Script with arithmetic operations
- Variables created with meaningful names
- Percentage calculation working
- All code commented

**Why It Matters:**
Variables store data for statistical calculations. You'll constantly calculate means, variances, and percentages — all starting with basic arithmetic.

**If Behind:**
Just create 3 variables (`x`, `y`, `z`) and perform addition and multiplication.

---

### **Day 4: Data Types in Python**

**Prerequisites:** Day 3 complete

**Where to Learn:**
1. [Programming with Mosh: Python for Beginners (YouTube)](https://www.youtube.com/watch?v=kqtD5dpn9C8) — Data Types section
2. [W3Schools: Python Data Types](https://www.w3schools.com/python/python_datatypes.asp)
3. [Real Python: Basic Data Types](https://realpython.com/python-data-types/)

**120-Minute Breakdown:**
- 0–30m: Learn `int`, `float`, `str`, `bool` data types
- 30–55m: Understand type conversion: `int()`, `float()`, `str()`, `bool()`
- 55–85m: Practice checking types with `isinstance()` and `type()`
- 85–110m: Explore special values: `None`, `True`, `False`, `float('inf')`, `float('nan')`
- 110–120m: Document all data types in a reference comment block

**Daily Exercise:**
Create `month01/week01/day04/data_types.py`:
1. Create one variable of each type: int (`78`), float (`78.5`), str (`"Statistics"`), bool (`True`)
2. Use `type()` on each to verify
3. Convert string `"100"` to int, int `0` to bool
4. Test `None` comparisons with `is None`
5. Create a mini reference: comment block listing all Python data types

**Deliverable:**
- Script demonstrating all Python data types
- Type conversion examples
- Special values explored
- Reference comments in code

**Why It Matters:**
Statistical data comes in different types — exam scores are numeric, student names are strings, pass/fail is boolean. Understanding data types is essential for proper data science work.

**If Behind:**
Just create one int and one str variable. Check their type.

---

### **Day 5: Lists — Python's Core Data Structure**

**Prerequisites:** Day 4 complete

**Where to Learn:**
1. [Corey Schafer: Lists, Tuples, Sets (YouTube)](https://www.youtube.com/watch?v=W8KRzm-HUcc)
2. [FreeCodeCamp: Python Full Course (YouTube)](https://www.youtube.com/watch?v=rfscVS0vtbw) — Lists section
3. [W3Schools: Python Lists](https://www.w3schools.com/python/python_lists.asp)

**120-Minute Breakdown:**
- 0–25m: Learn list creation with `[]`, `list()`, mixed types allowed
- 25–50m: Understand list operations (indexing, slicing, negative indexing)
- 50–80m: Practice list methods: `.append()`, `.extend()`, `.insert()`, `.remove()`, `.sort()`, `.reverse()`
- 80–105m: Learn built-in functions with lists: `len()`, `sum()`, `max()`, `min()`, `sorted()`
- 105–120m: Apply to statistical example — student marks analysis

**Daily Exercise:**
Create `month01/week01/day05/lists.py`:
1. Create a list of 10 student marks: `marks = [78, 85, 92, 67, 73, 88, 95, 60, 82, 71]`
2. Calculate: mean using `sum()/len()`, find `max()`, `min()`
3. Extract marks above 80 using list comprehension: `[m for m in marks if m > 80]`
4. Sort marks in ascending and descending order
5. Create a sequence using `list(range(1, 100, 5))`

**Deliverable:**
- List operations script
- Statistical calculations on marks data
- List comprehension demonstrated
- Summary report as comments

**Why It Matters:**
Lists are Python's most versatile data structure — nearly all data processing starts with lists. Understanding list operations prepares you for NumPy arrays and Pandas Series.

**If Behind:**
Just create a list of 5 numbers and calculate `sum()` and `len()`.

---

### **Day 6: Tuples & Basic String Operations**

**Prerequisites:** Day 5 complete

**Where to Learn:**
1. [Corey Schafer: Strings (YouTube)](https://www.youtube.com/watch?v=k9TUPpGqYTo)
2. [W3Schools: Python Tuples](https://www.w3schools.com/python/python_tuples.asp)
3. [W3Schools: Python Strings](https://www.w3schools.com/python/python_strings.asp)

**120-Minute Breakdown:**
- 0–25m: Learn tuples — creation, immutability, unpacking
- 25–50m: Practice tuple operations, when to use tuple vs list
- 50–80m: String methods: `.upper()`, `.lower()`, `.strip()`, `.split()`, `.join()`, `.replace()`
- 80–105m: f-strings and `.format()` for string formatting
- 105–120m: Build a simple profile card formatter

**Daily Exercise:**
Create `month01/week01/day06/tuples_strings.py`:
1. Create a tuple: `student = ("Ali", 101, 85.5, True)`
2. Unpack tuple: `name, roll, marks, passed = student`
3. String slicing and method practice
4. Build a formatted student profile card using f-strings
5. Word counter: count words, characters in a sentence

**Deliverable:**
- Tuple creation and unpacking
- String method demonstrations
- Formatted output examples
- Well-commented code

**Why It Matters:**
Tuples are used for function returns and immutable data. String manipulation is critical for data cleaning — you'll use `.strip()`, `.split()`, `.replace()` daily in data science.

**If Behind:**
Just create one tuple with 3 elements and unpack. Learn `.split()` and `.join()`.

---

### **Day 7: Week 1 Review & Mini Practice**

**Prerequisites:** Days 1–6 complete

**Where to Learn:**
- Review all Week 1 materials
- [HackerRank: Python Basics](https://www.hackerrank.com/domains/python)

**120-Minute Breakdown:**
- 0–30m: Review all concepts from Days 1–6
- 30–60m: Solve 10 practice problems combining variables, data types, and lists
- 60–100m: Build a simple student performance analysis script
- 100–120m: Update README, commit all work to GitHub

**Daily Exercise:**
Create `month01/week01/day07/week1_review.py`:
1. Create lists for 15 students: names, urdu_marks, english_marks, stats_marks
2. Calculate total marks and percentage for each student using loops
3. Find the topper and the student with lowest marks
4. Count how many students passed (marks >= 50 in all subjects)
5. Calculate class average for each subject
6. Display summary using formatted print

**Deliverable:**
- Comprehensive review script
- All Week 1 concepts applied
- GitHub repository updated
- README with Week 1 summary

**Weekly Deliverables Checklist (Week 1):**
- ✅ Python and VS Code installed and configured
- ✅ Basic arithmetic and variables mastered
- ✅ All data types understood
- ✅ Lists — creation, operations, comprehension
- ✅ Tuples and string operations
- ✅ Statistical calculations on list data
- ✅ GitHub repository with organized folders

**Why It Matters:**
Reviewing and combining concepts builds fluency. Real data science requires using multiple concepts together — just like solving problems in your Statistical Methods exams.

**If Behind:**
Just review lists and create one script that uses `sum()`, `max()`, and list comprehension.

---

## Week 2: Dictionaries, Sets & Control Flow

### **Day 8: Dictionaries — Key-Value Data**

**Prerequisites:** Week 1 complete

**Where to Learn:**
1. [Corey Schafer: Dictionaries (YouTube)](https://www.youtube.com/watch?v=daefaLgNkw0)
2. [W3Schools: Python Dictionaries](https://www.w3schools.com/python/python_dictionaries.asp)
3. [Real Python: Dictionaries](https://realpython.com/python-dicts/)

**120-Minute Breakdown:**
- 0–30m: Learn dictionary creation with `{}`, `dict()`, accessing values with keys
- 30–55m: Dictionary methods: `.keys()`, `.values()`, `.items()`, `.get()`, `.update()`
- 55–85m: Add, modify, delete entries; nested dictionaries
- 85–110m: Loop through dictionaries using `for key, value in dict.items()`
- 110–120m: Build a student record using dictionary

**Daily Exercise:**
Create `month01/week02/day08/dictionaries.py`:
1. Create a student dictionary: `{"name": "Ali", "roll": 101, "marks": {"urdu": 78, "english": 85, "stats": 92}}`
2. Access nested values, calculate total and percentage
3. Add a new subject, update an existing mark
4. Loop through and display all key-value pairs
5. Create a list of 5 student dictionaries

**Deliverable:**
- Dictionary CRUD operations
- Nested dictionary access
- Student records system
- All code commented

**Why It Matters:**
Dictionaries map directly to JSON data format — the standard for APIs and data exchange. DataFrames are essentially collections of dictionaries.

**If Behind:**
Create one dictionary with 3 keys. Access and print each value.

---

### **Day 9: Sets & Boolean Logic**

**Prerequisites:** Day 8 complete

**Where to Learn:**
1. [Corey Schafer: Sets (YouTube)](https://www.youtube.com/watch?v=W8KRzm-HUcc)
2. [W3Schools: Python Sets](https://www.w3schools.com/python/python_sets.asp)
3. [W3Schools: Python Booleans](https://www.w3schools.com/python/python_booleans.asp)

**120-Minute Breakdown:**
- 0–25m: Learn sets — creation, uniqueness, unordered nature
- 25–50m: Set operations: union `|`, intersection `&`, difference `-`, symmetric difference `^`
- 50–75m: Boolean operators: `and`, `or`, `not`; comparison operators: `==`, `!=`, `>`, `<`, `>=`, `<=`
- 75–100m: Truthiness in Python — what evaluates to `True` and `False`
- 100–120m: Combine sets and booleans for data filtering logic

**Daily Exercise:**
Create `month01/week02/day09/sets_booleans.py`:
1. Create two sets: `passed_urdu = {1, 2, 3, 5, 7}` and `passed_english = {2, 3, 4, 6, 7}`
2. Find students who passed both subjects (intersection)
3. Find students who passed at least one (union)
4. Find students who passed only urdu (difference)
5. Use boolean expressions to check conditions on student data

**Deliverable:**
- Set operations demonstrated
- Boolean logic applied
- Statistical set theory connection shown
- Well-documented code

**Why It Matters:**
Sets relate directly to probability theory (unions, intersections). Boolean logic is the foundation of all data filtering and conditional operations.

**If Behind:**
Create two sets and find their intersection and union.

---

### **Day 10: If-Elif-Else — Decision Making**

**Prerequisites:** Day 9 complete

**Where to Learn:**
1. [FreeCodeCamp: Python Full Course (YouTube)](https://www.youtube.com/watch?v=rfscVS0vtbw) — Conditionals section
2. [W3Schools: Python If...Else](https://www.w3schools.com/python/python_conditions.asp)
3. [Automate the Boring Stuff](https://automatetheboringstuff.com/) — Chapter 2

**120-Minute Breakdown:**
- 0–30m: Learn `if`, `elif`, `else` syntax and indentation rules
- 30–55m: Practice nested conditions and compound conditions with `and`, `or`
- 55–85m: Build a grade assignment system (A, B, C, D, F based on marks)
- 85–110m: Ternary operator: `result = "Pass" if marks >= 50 else "Fail"`
- 110–120m: Edge cases and defensive programming

**Daily Exercise:**
Create `month01/week02/day10/conditionals.py`:
1. Build a grading system: A (90+), B (80-89), C (70-79), D (60-69), F (<60)
2. Check if a number is even/odd, positive/negative/zero
3. Determine if a student qualifies for scholarship (marks > 85 AND attendance > 90%)
4. Nested conditions: check pass/fail for multiple subjects
5. Use ternary operator for quick pass/fail assignment

**Deliverable:**
- Complete grading system
- Multiple conditional examples
- Nested and compound conditions
- Code handles edge cases

**Why It Matters:**
Conditional logic is used everywhere — data cleaning (handle missing values), feature engineering (categorize data), and model evaluation (classify predictions).

**If Behind:**
Just write an if-else that checks if a number is positive or negative.

---

### **Day 11: For Loops — Iteration Basics**

**Prerequisites:** Day 10 complete

**Where to Learn:**
1. [Corey Schafer: Loops (YouTube)](https://www.youtube.com/watch?v=6iF8Xb7Z3wQ)
2. [W3Schools: Python For Loops](https://www.w3schools.com/python/python_for_loops.asp)
3. [Real Python: For Loops](https://realpython.com/python-for-loop/)

**120-Minute Breakdown:**
- 0–25m: Learn `for` loop syntax, `range()` function
- 25–50m: Loop through lists, tuples, dictionaries, strings
- 50–80m: `enumerate()` for index tracking, `zip()` for parallel iteration
- 80–105m: Nested loops — multiplication table, matrix operations
- 105–120m: `break`, `continue`, `else` with loops

**Daily Exercise:**
Create `month01/week02/day11/for_loops.py`:
1. Print multiplication table (1-10) using nested loops
2. Loop through student marks list, assign grades using if-elif
3. Use `enumerate()` to print rank and student name
4. Use `zip()` to combine names and marks lists
5. Find all prime numbers between 1 and 100

**Deliverable:**
- For loop variations demonstrated
- `enumerate()` and `zip()` used
- Nested loops working
- Statistical calculations using loops

**Why It Matters:**
Loops process data iteratively — calculating running totals, applying transformations, and processing each row of a dataset. Essential for understanding how Pandas `.apply()` works internally.

**If Behind:**
Just loop through a list of 5 numbers and print each one with its index.

---

### **Day 12: While Loops & Loop Patterns**

**Prerequisites:** Day 11 complete

**Where to Learn:**
1. [FreeCodeCamp: Python Full Course (YouTube)](https://www.youtube.com/watch?v=rfscVS0vtbw) — While Loops section
2. [W3Schools: Python While Loops](https://www.w3schools.com/python/python_while_loops.asp)
3. [Real Python: While Loops](https://realpython.com/python-while-loop/)

**120-Minute Breakdown:**
- 0–25m: Learn `while` loop syntax, when to use while vs for
- 25–50m: Counter patterns, accumulator patterns, sentinel patterns
- 50–80m: Input validation using while loops
- 80–105m: Infinite loops, `break` to exit, safety mechanisms
- 105–120m: Combine while loops with data collection

**Daily Exercise:**
Create `month01/week02/day12/while_loops.py`:
1. Count down from 10 to 1 using while loop
2. Calculate factorial using while loop
3. Input validation: keep asking for marks until valid (0-100) entry
4. Guess the number game
5. Accumulator: calculate running sum of user-entered numbers until -1

**Deliverable:**
- While loop variations
- Input validation pattern
- Accumulator pattern demonstrated
- Interactive programs

**Why It Matters:**
While loops handle scenarios where you don't know the iteration count in advance — like reading data until end-of-file, or iterating until convergence in optimization algorithms.

**If Behind:**
Just write a while loop that counts from 1 to 10.

---

### **Day 13: List Comprehensions & Nested Structures**

**Prerequisites:** Day 12 complete

**Where to Learn:**
1. [Corey Schafer: Comprehensions (YouTube)](https://www.youtube.com/watch?v=3dt4OGnU5sM)
2. [Real Python: List Comprehensions](https://realpython.com/list-comprehension-python/)
3. [W3Schools: Python List Comprehension](https://www.w3schools.com/python/python_lists_comprehension.asp)

**120-Minute Breakdown:**
- 0–25m: List comprehension syntax: `[expression for item in iterable]`
- 25–50m: Filtered comprehensions: `[x for x in list if condition]`
- 50–75m: Dictionary comprehensions: `{key: value for item in iterable}`
- 75–100m: Nested comprehensions for 2D data
- 100–120m: Performance comparison: comprehension vs loop

**Daily Exercise:**
Create `month01/week02/day13/comprehensions.py`:
1. Create squares of 1-20 using list comprehension
2. Filter even numbers from a list
3. Create dictionary from two lists using `zip()` and dict comprehension
4. Flatten a 2D list (list of lists) using nested comprehension
5. Convert all student names to uppercase using comprehension

**Deliverable:**
- List comprehension examples
- Dictionary comprehension
- Nested comprehensions
- Performance notes as comments

**Why It Matters:**
Comprehensions are Pythonic and faster than loops. Data scientists use them constantly for data transformation and filtering — they're the gateway to Pandas vectorized operations.

**If Behind:**
Just create a list of squares using `[x**2 for x in range(10)]`.

---

### **Day 14: Week 2 Review & Combined Practice**

**Prerequisites:** Days 8–13 complete

**Where to Learn:**
- Review all Week 2 materials
- [HackerRank: Python Challenges](https://www.hackerrank.com/domains/python)

**120-Minute Breakdown:**
- 0–30m: Review dictionaries, sets, conditionals, loops, comprehensions
- 30–60m: Solve 10 combined practice problems
- 60–100m: Build a student management system (add, search, update, delete students)
- 100–120m: Update README, commit to GitHub

**Daily Exercise:**
Create `month01/week02/day14/week2_review.py`:
1. Create a student database using list of dictionaries
2. Add functionality: add student, search by name, update marks, delete student
3. Calculate class statistics: average, highest, lowest for each subject
4. Generate grade distribution using loops and conditionals
5. Display formatted report card for each student
6. Use comprehensions wherever possible

**Deliverable:**
- Complete student management system
- All Week 2 concepts integrated
- Clean, well-documented code
- GitHub updated

**Weekly Deliverables Checklist (Week 2):**
- ✅ Dictionaries — creation, nesting, iteration
- ✅ Sets — operations connected to probability theory
- ✅ If-elif-else mastered with grading system
- ✅ For loops with enumerate and zip
- ✅ While loops with input validation
- ✅ List and dictionary comprehensions
- ✅ Student management mini-project

**Why It Matters:**
Combining data structures with control flow is the core of programming. Every data science script uses these concepts together.

**If Behind:**
Just build a simple grade calculator that takes marks and returns a grade.

---

## Week 3: File Handling & Error Management

### **Day 15: Reading & Writing Text Files**

**Prerequisites:** Week 2 complete

**Where to Learn:**
1. [Corey Schafer: File Objects (YouTube)](https://www.youtube.com/watch?v=Uh2ebFW8OYM)
2. [W3Schools: Python File Handling](https://www.w3schools.com/python/python_file_handling.asp)
3. [Real Python: Reading and Writing Files](https://realpython.com/read-write-files-python/)

**120-Minute Breakdown:**
- 0–30m: Learn `open()`, modes: `'r'`, `'w'`, `'a'`, `'r+'`
- 30–55m: Reading files: `.read()`, `.readline()`, `.readlines()`
- 55–85m: Writing files: `.write()`, `.writelines()`
- 85–110m: Context managers: `with open() as f:` — best practice
- 110–120m: File path handling basics

**Daily Exercise:**
Create `month01/week03/day15/file_handling.py`:
1. Write student data (names, marks) to a text file
2. Read the file back and display contents
3. Append new student data to existing file
4. Count lines, words, and characters in a file
5. Read a file line by line and process each line

**Deliverable:**
- File read/write operations
- Context manager usage
- Data persistence demonstrated

**Why It Matters:**
Data science involves reading data from files (CSV, text, JSON). File handling is the foundation for all data import/export operations.

**If Behind:**
Just write 3 lines to a file and read them back.

---

### **Day 16: Working with CSV Files**

**Prerequisites:** Day 15 complete

**Where to Learn:**
1. [Real Python: Reading and Writing CSV Files](https://realpython.com/python-csv/)
2. [W3Schools: Python CSV](https://www.w3schools.com/python/python_file_handling.asp)
3. [Python Docs: csv module](https://docs.python.org/3/library/csv.html)

**120-Minute Breakdown:**
- 0–30m: Learn `csv` module — `csv.reader()`, `csv.writer()`
- 30–55m: `csv.DictReader()` and `csv.DictWriter()` for named columns
- 55–85m: Create and read CSV files with student data
- 85–110m: Handle CSV edge cases — commas in data, headers, encoding
- 110–120m: Preview of Pandas `read_csv()` (coming in Week 4)

**Daily Exercise:**
Create `month01/week03/day16/csv_files.py`:
1. Create a CSV file with 20 students: name, roll, urdu, english, stats, percentage
2. Read the CSV and calculate class average for each subject
3. Find the topper from CSV data
4. Filter and write only passed students to a new CSV
5. Add a new column (grade) and write updated CSV

**Deliverable:**
- CSV file creation and reading
- Data processing from CSV
- Filtered data export

**Why It Matters:**
CSV is the most common data format in data science. Understanding CSV handling prepares you for Pandas DataFrames.

**If Behind:**
Just create a CSV with 5 rows and read it back.

---

### **Day 17: Error Handling — Try/Except**

**Prerequisites:** Day 16 complete

**Where to Learn:**
1. [Corey Schafer: try/except (YouTube)](https://www.youtube.com/watch?v=NIWwJbo-9_8)
2. [W3Schools: Python Try Except](https://www.w3schools.com/python/python_try_except.asp)
3. [Real Python: Exceptions](https://realpython.com/python-exceptions/)

**120-Minute Breakdown:**
- 0–25m: Common errors: `TypeError`, `ValueError`, `FileNotFoundError`, `ZeroDivisionError`
- 25–50m: `try`, `except`, `else`, `finally` blocks
- 50–80m: Catching specific exceptions, multiple except blocks
- 80–105m: Raising exceptions with `raise`
- 105–120m: Build robust code that handles edge cases

**Daily Exercise:**
Create `month01/week03/day17/error_handling.py`:
1. Handle division by zero in percentage calculation
2. Handle `FileNotFoundError` when reading a file
3. Handle `ValueError` for invalid input conversion
4. Create a robust marks entry system with full error handling
5. Use `finally` to ensure file cleanup

**Deliverable:**
- All common exception types handled
- Robust input validation
- Clean error messages for users

**Why It Matters:**
Real-world data is messy — missing values, wrong types, corrupted files. Error handling prevents your scripts from crashing during data processing.

**If Behind:**
Just wrap a division operation in try/except to handle ZeroDivisionError.

---

### **Day 18: String Formatting & Regular Expressions Basics**

**Prerequisites:** Day 17 complete

**Where to Learn:**
1. [Corey Schafer: String Formatting (YouTube)](https://www.youtube.com/watch?v=vTX3IwquFkc)
2. [Real Python: Regular Expressions](https://realpython.com/regex-python/)
3. [W3Schools: Python RegEx](https://www.w3schools.com/python/python_regex.asp)

**120-Minute Breakdown:**
- 0–30m: Advanced f-strings: padding, alignment, number formatting, date formatting
- 30–55m: Introduction to `re` module — `re.search()`, `re.match()`, `re.findall()`
- 55–85m: Basic patterns: `\d`, `\w`, `\s`, `.`, `*`, `+`, `?`
- 85–110m: Extract patterns from text data (emails, phone numbers, dates)
- 110–120m: Apply regex to clean messy data strings

**Daily Exercise:**
Create `month01/week03/day18/formatting_regex.py`:
1. Format numbers as currency: `f"${amount:,.2f}"`
2. Format percentages with fixed decimal places
3. Use regex to validate email addresses
4. Extract all numbers from a mixed text string
5. Clean messy student names (remove extra spaces, special characters)

**Deliverable:**
- Advanced formatting examples
- Regex pattern matching
- Data cleaning demonstrations

**Why It Matters:**
String formatting creates readable reports. Regex is essential for text data cleaning — extracting patterns, validating inputs, and preprocessing text data in NLP.

**If Behind:**
Just practice f-string formatting with numbers and alignment.

---

### **Day 19: Introduction to Modules & pip**

**Prerequisites:** Day 18 complete

**Where to Learn:**
1. [Corey Schafer: pip (YouTube)](https://www.youtube.com/watch?v=U2ZN104hIcc)
2. [Real Python: Python Modules and Packages](https://realpython.com/python-modules-packages/)
3. [W3Schools: Python Modules](https://www.w3schools.com/python/python_modules.asp)

**120-Minute Breakdown:**
- 0–25m: Built-in modules: `math`, `random`, `datetime`, `os`, `sys`
- 25–50m: `import`, `from...import`, `import...as` syntax
- 50–75m: Using `pip install` to install external packages
- 75–100m: Virtual environments with `venv`
- 100–120m: Install NumPy and Pandas using pip

**Daily Exercise:**
Create `month01/week03/day19/modules_practice.py`:
1. Use `math` module: `sqrt()`, `ceil()`, `floor()`, `pi`, `factorial()`
2. Use `random` module: `random()`, `randint()`, `choice()`, `shuffle()`, `sample()`
3. Use `datetime` module: get current date, format dates, calculate age
4. Use `os` module: list files in directory, check if file exists
5. Install NumPy and Pandas, verify with `import numpy; print(numpy.__version__)`

**Deliverable:**
- Built-in modules demonstrated
- External packages installed
- Virtual environment understanding

**Why It Matters:**
Python's power comes from its ecosystem. NumPy, Pandas, Matplotlib, Scikit-learn — all are external packages installed via pip. Understanding modules is essential.

**If Behind:**
Just use `math` and `random` modules. Install NumPy successfully.

---

### **Day 20: Working with JSON Data**

**Prerequisites:** Day 19 complete

**Where to Learn:**
1. [Real Python: Working With JSON Data](https://realpython.com/python-json/)
2. [W3Schools: Python JSON](https://www.w3schools.com/python/python_json.asp)
3. [Corey Schafer: Working with JSON (YouTube)](https://www.youtube.com/watch?v=9N6a-VLBa2I)

**120-Minute Breakdown:**
- 0–30m: JSON format — structure, syntax, comparison with Python dictionaries
- 30–55m: `json.loads()`, `json.dumps()` — converting between JSON strings and Python objects
- 55–85m: `json.load()`, `json.dump()` — reading/writing JSON files
- 85–110m: Nested JSON parsing and API response handling
- 110–120m: Build a JSON-based student database

**Daily Exercise:**
Create `month01/week03/day20/json_practice.py`:
1. Create a student records dictionary and save as JSON file
2. Read JSON file back and display formatted data
3. Parse nested JSON (e.g., student → subjects → marks)
4. Convert CSV data to JSON format
5. Pretty-print JSON with indentation

**Deliverable:**
- JSON read/write operations
- Nested JSON handling
- CSV to JSON conversion

**Why It Matters:**
JSON is the standard data format for web APIs. When you fetch data from APIs (weather, stocks, social media), it comes as JSON.

**If Behind:**
Just create a simple dictionary and save/load it as JSON.

---

### **Day 21: Week 3 Review & Data Processing Project**

**Prerequisites:** Days 15–20 complete

**120-Minute Breakdown:**
- 0–30m: Review all Week 3 concepts
- 30–90m: Build a complete data processing pipeline
- 90–120m: Document, test, and commit

**Daily Exercise:**
Create `month01/week03/day21/week3_project.py`:
1. Read student data from a CSV file
2. Clean the data (handle missing values, fix formatting)
3. Calculate statistics: mean, median (manual), mode, range
4. Categorize students into grade groups
5. Export results as JSON and formatted text report
6. Handle all possible errors gracefully

**Deliverable:**
- Complete data processing pipeline
- CSV → Processing → JSON + Report
- Error handling throughout
- GitHub updated

**Weekly Deliverables Checklist (Week 3):**
- ✅ File reading and writing mastered
- ✅ CSV file handling
- ✅ Error handling with try/except
- ✅ String formatting and basic regex
- ✅ Module system and pip understood
- ✅ JSON data handling
- ✅ Data processing mini-pipeline

**If Behind:**
Read a CSV, calculate averages, and write results to a text file.

---

## Week 4: Introduction to NumPy & Pandas

### **Day 22: NumPy Basics — Arrays & Operations**

**Prerequisites:** Week 3 complete

**Where to Learn:**
1. [FreeCodeCamp: NumPy Tutorial (YouTube)](https://www.youtube.com/watch?v=QUT1VHiLmmI)
2. [W3Schools: NumPy Tutorial](https://www.w3schools.com/python/numpy/)
3. [NumPy Official: Quickstart](https://numpy.org/doc/stable/user/quickstart.html)

**120-Minute Breakdown:**
- 0–30m: NumPy arrays vs Python lists — speed and efficiency
- 30–55m: Creating arrays: `np.array()`, `np.zeros()`, `np.ones()`, `np.arange()`, `np.linspace()`
- 55–85m: Array operations: element-wise arithmetic, broadcasting
- 85–110m: Array indexing, slicing, reshaping
- 110–120m: Statistical functions: `np.mean()`, `np.std()`, `np.var()`, `np.median()`

**Daily Exercise:**
Create `month01/week04/day22/numpy_basics.py`:
1. Create arrays from student marks data
2. Calculate mean, standard deviation, variance using NumPy
3. Perform element-wise operations (normalize marks to 0-1 scale)
4. Use boolean indexing to filter marks above average
5. Create a 2D array (matrix) of marks — rows=students, columns=subjects

**Deliverable:**
- NumPy array operations
- Statistical calculations
- Boolean indexing
- 2D array manipulation

**Why It Matters:**
NumPy is the foundation of all scientific computing in Python. Pandas, Matplotlib, Scikit-learn — all are built on NumPy. Understanding arrays is essential.

**If Behind:**
Just create a NumPy array and calculate `np.mean()` and `np.std()`.

---

### **Day 23: NumPy for Statistics**

**Prerequisites:** Day 22 complete

**Where to Learn:**
1. [Keith Galli: NumPy Tutorial (YouTube)](https://www.youtube.com/watch?v=GB9ByFAIAH4)
2. [Real Python: NumPy Tutorial](https://realpython.com/numpy-tutorial/)
3. [NumPy Official: Statistics](https://numpy.org/doc/stable/reference/routines.statistics.html)

**120-Minute Breakdown:**
- 0–30m: Statistical functions: `np.percentile()`, `np.corrcoef()`, `np.histogram()`
- 30–55m: Random number generation: `np.random.normal()`, `np.random.uniform()`, `np.random.binomial()`
- 55–85m: Matrix operations: `np.dot()`, transpose, inverse
- 85–110m: Sorting, searching: `np.sort()`, `np.where()`, `np.argmax()`
- 110–120m: Connect to statistics concepts you know

**Daily Exercise:**
Create `month01/week04/day23/numpy_stats.py`:
1. Generate 1000 random marks from normal distribution (mean=70, std=10)
2. Calculate percentiles (25th, 50th, 75th) — connect to quartiles
3. Compute correlation between two subjects' marks
4. Create histogram data using `np.histogram()`
5. Find z-scores for each student: `(x - mean) / std`

**Deliverable:**
- Statistical analysis with NumPy
- Random data generation
- Correlation and percentiles calculated

**Why It Matters:**
As a statistics student, NumPy brings your theoretical knowledge to life. You can now compute everything you learned in class — programmatically.

**If Behind:**
Generate random data with `np.random.normal()` and calculate mean and std.

---

### **Day 24: Pandas Basics — Series & DataFrames**

**Prerequisites:** Day 23 complete

**Where to Learn:**
1. [Corey Schafer: Pandas Tutorial (YouTube)](https://www.youtube.com/watch?v=ZyhVh-qRZPA)
2. [Kaggle: Pandas Course (Free)](https://www.kaggle.com/learn/pandas)
3. [W3Schools: Pandas Tutorial](https://www.w3schools.com/python/pandas/)

**120-Minute Breakdown:**
- 0–30m: Pandas Series — creation, indexing, operations
- 30–60m: DataFrame creation — from dict, list of dicts, CSV
- 60–90m: Accessing data: `.loc[]`, `.iloc[]`, column access
- 90–110m: Basic DataFrame info: `.shape`, `.dtypes`, `.describe()`, `.info()`
- 110–120m: First look at real data with Pandas

**Daily Exercise:**
Create `month01/week04/day24/pandas_basics.py`:
1. Create a Series from student marks list
2. Create a DataFrame with columns: name, roll, urdu, english, stats
3. Access specific columns, rows, and cells
4. Use `.describe()` to get statistical summary
5. Add new columns: total, percentage, grade

**Deliverable:**
- Pandas Series and DataFrame created
- Data access methods demonstrated
- Statistical summary generated

**Why It Matters:**
Pandas is THE library for data manipulation in Python. It's used in every data science project for loading, cleaning, transforming, and analyzing data.

**If Behind:**
Just create a DataFrame from a dictionary and use `.describe()`.

---

### **Day 25: Pandas Data Loading & Basic Operations**

**Prerequisites:** Day 24 complete

**Where to Learn:**
1. [Corey Schafer: Pandas Tutorial Part 2 (YouTube)](https://www.youtube.com/watch?v=PfVxFV1ZPnk)
2. [Real Python: Pandas DataFrames](https://realpython.com/pandas-dataframe/)
3. [Pandas Official: 10 Minutes to Pandas](https://pandas.pydata.org/docs/user_guide/10min.html)

**120-Minute Breakdown:**
- 0–25m: `pd.read_csv()` — loading CSV files into DataFrame
- 25–50m: `.head()`, `.tail()`, `.sample()`, `.columns`, `.index`
- 50–80m: Filtering data: boolean indexing, `.query()` method
- 80–105m: Sorting: `.sort_values()`, `.sort_index()`
- 105–120m: Basic column operations and creating new columns

**Daily Exercise:**
Create `month01/week04/day25/pandas_operations.py`:
1. Load the student CSV from Week 3 using `pd.read_csv()`
2. Display first 5 rows, last 5 rows, random 3 rows
3. Filter students with percentage > 80
4. Sort by percentage (descending)
5. Add a "rank" column based on percentage

**Deliverable:**
- CSV loading with Pandas
- Data filtering and sorting
- Column creation

**Why It Matters:**
Loading and basic manipulation of data is the first step of every data science workflow. These operations become second nature.

**If Behind:**
Just load a CSV with `pd.read_csv()` and use `.head()` and `.describe()`.

---

### **Day 26: Pandas GroupBy & Aggregation**

**Prerequisites:** Day 25 complete

**Where to Learn:**
1. [Corey Schafer: Pandas GroupBy (YouTube)](https://www.youtube.com/watch?v=txMdrV1Ut64)
2. [Real Python: Pandas GroupBy](https://realpython.com/pandas-groupby/)
3. [Pandas Docs: GroupBy](https://pandas.pydata.org/docs/user_guide/groupby.html)

**120-Minute Breakdown:**
- 0–30m: `.groupby()` — grouping data by categories
- 30–55m: Aggregation functions: `.mean()`, `.sum()`, `.count()`, `.min()`, `.max()`
- 55–80m: Multiple aggregations with `.agg()`
- 80–105m: Pivot tables with `pd.pivot_table()`
- 105–120m: Apply groupby to student grade analysis

**Daily Exercise:**
Create `month01/week04/day26/pandas_groupby.py`:
1. Add a "grade" column to student DataFrame
2. Group by grade and calculate average marks per grade
3. Count students in each grade category
4. Use `.agg()` to get multiple statistics per group
5. Create a pivot table: grades vs subjects with mean marks

**Deliverable:**
- GroupBy operations mastered
- Aggregation functions applied
- Pivot table created

**Why It Matters:**
GroupBy is the SQL equivalent of GROUP BY — essential for summarizing data by categories. You'll use it constantly for exploratory data analysis.

**If Behind:**
Just group a DataFrame by one column and calculate `.mean()`.

---

### **Day 27: Pandas Missing Data & Data Cleaning**

**Prerequisites:** Day 26 complete

**Where to Learn:**
1. [Corey Schafer: Cleaning Data (YouTube)](https://www.youtube.com/watch?v=KdmPHEnPJPs)
2. [Kaggle: Data Cleaning Course](https://www.kaggle.com/learn/data-cleaning)
3. [Real Python: Pandas Tricks](https://realpython.com/python-pandas-tricks/)

**120-Minute Breakdown:**
- 0–25m: Detecting missing data: `.isnull()`, `.notnull()`, `.isna()`
- 25–50m: Handling missing data: `.fillna()`, `.dropna()`, interpolation
- 50–80m: Data type conversions: `.astype()`, `pd.to_numeric()`, `pd.to_datetime()`
- 80–105m: Removing duplicates: `.duplicated()`, `.drop_duplicates()`
- 105–120m: Renaming columns, resetting index

**Daily Exercise:**
Create `month01/week04/day27/data_cleaning.py`:
1. Create a DataFrame with intentional missing values (NaN)
2. Detect and count missing values per column
3. Fill missing marks with column mean
4. Drop rows where all marks are missing
5. Fix data types, remove duplicates, standardize column names

**Deliverable:**
- Missing data detection and handling
- Data type conversion
- Clean dataset ready for analysis

**Why It Matters:**
80% of a data scientist's time is spent cleaning data. Missing values, wrong types, duplicates — handling these is a critical skill.

**If Behind:**
Just detect NaN values and fill them with `.fillna(0)`.

---

### **Day 28: Month 1 Capstone — Data Manipulation Mini Project**

**Prerequisites:** Days 22–27 complete

**120-Minute Breakdown:**
- 0–20m: Plan the project structure
- 20–80m: Build the complete project
- 80–100m: Test and fix bugs
- 100–120m: Document, create README, commit

**Daily Exercise:**
Create `month01/week04/day28/month1_capstone/`:
1. Load a real dataset (create one with 50+ students, 5 subjects)
2. Clean the data — handle missing values, fix types, remove duplicates
3. Calculate comprehensive statistics per student and per subject
4. Assign grades, find toppers, identify at-risk students
5. Group by grade and generate summary statistics
6. Export cleaned data as CSV and summary report as text file
7. Create a README.md documenting the project

**Deliverable:**
- Complete data manipulation project
- Cleaned and analyzed dataset
- Summary report generated
- Project documented with README

**Monthly Deliverables Checklist (Month 1):**
- ✅ Python installed and configured
- ✅ All data types and structures mastered
- ✅ Control flow — conditions, loops, comprehensions
- ✅ File handling — text, CSV, JSON
- ✅ Error handling with try/except
- ✅ NumPy basics for statistical calculations
- ✅ Pandas fundamentals — DataFrames, filtering, groupby, cleaning
- ✅ Month 1 capstone project complete

**Why It Matters:**
This project combines everything from Month 1 into a real data science workflow: load → clean → analyze → report. This is what data scientists do daily.

**If Behind:**
Load any CSV, calculate averages, and export results. That's still a valid project.

---

# MONTH 2: Functions & Programming Logic

**Monthly Objective:** Master Python functions, OOP basics, and programming patterns. By the end of Month 2, you'll write reusable, modular code and build a statistical calculator from scratch.

---

## Week 5: Functions — Building Reusable Code

### **Day 29: Defining & Calling Functions**

**Prerequisites:** Month 1 complete

**Where to Learn:**
1. [Corey Schafer: Functions (YouTube)](https://www.youtube.com/watch?v=9Os0o3wzS_I)
2. [W3Schools: Python Functions](https://www.w3schools.com/python/python_functions.asp)
3. [Real Python: Defining Your Own Functions](https://realpython.com/defining-your-own-python-function/)

**120-Minute Breakdown:**
- 0–30m: Function syntax: `def`, parameters, `return` statement
- 30–55m: Positional and keyword arguments, default values
- 55–85m: Multiple return values, returning tuples/dicts
- 85–110m: Docstrings and function documentation
- 110–120m: Build a statistics function library

**Daily Exercise:**
Create `month02/week05/day29/functions_basics.py`:
1. Write `calculate_mean(data)` — returns mean of a list
2. Write `calculate_percentage(obtained, total)` — returns percentage
3. Write `assign_grade(percentage)` — returns letter grade
4. Write `student_summary(name, marks_dict)` — returns formatted summary
5. Call all functions and display results

**Deliverable:**
- Custom functions with proper docstrings
- Multiple return types demonstrated
- Statistical utility functions

**If Behind:**
Write one function that takes two numbers and returns their sum.

---

### **Day 30: *args, **kwargs & Advanced Parameters**

**Prerequisites:** Day 29 complete

**Where to Learn:**
1. [Corey Schafer: *args, **kwargs (YouTube)](https://www.youtube.com/watch?v=c0HeV8g5v2E)
2. [Real Python: *args and **kwargs](https://realpython.com/python-kwargs-and-args/)

**120-Minute Breakdown:**
- 0–30m: `*args` — variable positional arguments
- 30–55m: `**kwargs` — variable keyword arguments
- 55–85m: Combining regular, *args, and **kwargs
- 85–110m: Unpacking with `*` and `**` operators
- 110–120m: Build flexible statistical functions

**Daily Exercise:**
Create `month02/week05/day30/args_kwargs.py`:
1. Write `calculate_stats(*numbers)` — accepts any number of values, returns mean, median, mode
2. Write `student_report(**details)` — accepts any student info and formats it
3. Write `flexible_filter(data, **conditions)` — filter data based on dynamic conditions
4. Demonstrate argument unpacking with `*` and `**`

**Deliverable:**
- Flexible functions with *args/**kwargs
- Dynamic parameter handling
- Reusable statistical utilities

**If Behind:**
Write a function with `*args` that calculates the sum of any number of arguments.

---

### **Day 31: Lambda Functions & Higher-Order Functions**

**Prerequisites:** Day 30 complete

**Where to Learn:**
1. [Corey Schafer: Sorting (YouTube)](https://www.youtube.com/watch?v=D3JvDWO-BY4)
2. [Real Python: Lambda Functions](https://realpython.com/python-lambda/)
3. [W3Schools: Python Lambda](https://www.w3schools.com/python/python_lambda.asp)

**120-Minute Breakdown:**
- 0–25m: Lambda syntax: `lambda x: expression`
- 25–50m: `map()` — apply function to every element
- 50–75m: `filter()` — filter elements based on condition
- 75–100m: `sorted()` with `key` parameter
- 100–120m: `reduce()` from functools

**Daily Exercise:**
Create `month02/week05/day31/lambda_functions.py`:
1. Use `lambda` to calculate square, cube, percentage
2. Use `map()` to convert all marks to grades
3. Use `filter()` to get students with marks > 80
4. Sort list of student dicts by percentage using `sorted(key=lambda)`
5. Use `reduce()` to calculate product of list elements

**Deliverable:**
- Lambda functions demonstrated
- map, filter, sorted with lambda
- Functional programming basics

**If Behind:**
Write one lambda function and use it with `sorted()`.

---

### **Day 32: Scope, Closures & Decorators Intro**

**Prerequisites:** Day 31 complete

**Where to Learn:**
1. [Corey Schafer: Scopes (YouTube)](https://www.youtube.com/watch?v=QVdf0LgmICw)
2. [Corey Schafer: Closures (YouTube)](https://www.youtube.com/watch?v=swU3c34d2NQ)
3. [Corey Schafer: Decorators (YouTube)](https://www.youtube.com/watch?v=FsAPt_9Bf3U)

**120-Minute Breakdown:**
- 0–30m: Variable scope: local, enclosing, global, built-in (LEGB rule)
- 30–55m: `global` and `nonlocal` keywords
- 55–85m: Closures — functions returning functions
- 85–110m: Basic decorators — wrapping functions
- 110–120m: Practical use: timing decorator for functions

**Daily Exercise:**
Create `month02/week05/day32/scope_decorators.py`:
1. Demonstrate local vs global scope
2. Create a closure that remembers a multiplier
3. Build a `@timer` decorator that measures function execution time
4. Build a `@logger` decorator that logs function calls
5. Apply decorators to statistical functions

**Deliverable:**
- Scope rules understood
- Closure pattern demonstrated
- Custom decorators created

**If Behind:**
Just understand local vs global scope. Skip decorators for now.

---

### **Day 33: Generators & Iterators**

**Prerequisites:** Day 32 complete

**Where to Learn:**
1. [Corey Schafer: Generators (YouTube)](https://www.youtube.com/watch?v=bD05uGo_sVI)
2. [Real Python: Generators](https://realpython.com/introduction-to-python-generators/)

**120-Minute Breakdown:**
- 0–30m: Iterators — `__iter__()`, `__next__()`, `StopIteration`
- 30–60m: Generator functions with `yield`
- 60–85m: Generator expressions: `(x**2 for x in range(100))`
- 85–110m: Memory efficiency of generators vs lists
- 110–120m: Practical: generate statistical sequences

**Daily Exercise:**
Create `month02/week05/day33/generators.py`:
1. Create a generator that yields Fibonacci numbers
2. Create a generator for running mean of a data stream
3. Compare memory usage: list vs generator for 1 million numbers
4. Generator expression to filter large datasets
5. Chain generators for data processing pipeline

**Deliverable:**
- Generator functions and expressions
- Memory-efficient data processing
- Statistical sequence generators

**If Behind:**
Write one generator function that yields numbers 1 to 10.

---

### **Day 34-35: Week 5 Review & Statistical Functions Library**

**Prerequisites:** Days 29–33 complete

**Daily Exercise:**
Create `month02/week05/day34_35/stats_library.py`:
1. Build a comprehensive statistics module with functions:
   - `mean(data)`, `median(data)`, `mode(data)`
   - `variance(data)`, `std_dev(data)`
   - `range_calc(data)`, `iqr(data)`
   - `z_score(value, data)`, `percentile(data, p)`
2. Add proper docstrings and error handling
3. Create test cases for each function
4. Import and use in a separate script

**Weekly Deliverables Checklist (Week 5):**
- ✅ Functions with parameters, returns, docstrings
- ✅ *args, **kwargs for flexible functions
- ✅ Lambda functions with map, filter, sorted
- ✅ Scope, closures, and basic decorators
- ✅ Generators for memory efficiency
- ✅ Custom statistics library built

---

## Week 6: Object-Oriented Programming Basics

### **Day 36: Classes & Objects**

**Prerequisites:** Week 5 complete

**Where to Learn:**
1. [Corey Schafer: OOP 1 (YouTube)](https://www.youtube.com/watch?v=ZDa-Z5JzLYM)
2. [Real Python: OOP in Python](https://realpython.com/python3-object-oriented-programming/)
3. [W3Schools: Python Classes](https://www.w3schools.com/python/python_classes.asp)

**120-Minute Breakdown:**
- 0–30m: Class syntax, `__init__()`, `self`, instance attributes
- 30–60m: Instance methods, class attributes
- 60–90m: Build a `Student` class with attributes and methods
- 90–110m: String representation: `__str__()`, `__repr__()`
- 110–120m: Create multiple objects and interact with them

**Daily Exercise:**
Create `month02/week06/day36/classes_basics.py`:
1. Create `Student` class: name, roll_no, marks (dict), methods: total(), percentage(), grade()
2. Create 5 Student objects
3. Find the topper using class methods
4. Display formatted report card for each student
5. Add `__str__()` for readable output

**Deliverable:**
- Student class with attributes and methods
- Object creation and interaction
- String representation

**If Behind:**
Create a simple class with `__init__()` and one method.

---

### **Day 37: Inheritance & Polymorphism**

**Prerequisites:** Day 36 complete

**Where to Learn:**
1. [Corey Schafer: OOP 4 - Inheritance (YouTube)](https://www.youtube.com/watch?v=RSl87lqOXDE)
2. [Real Python: Inheritance in Python](https://realpython.com/inheritance-composition-python/)

**120-Minute Breakdown:**
- 0–30m: Inheritance syntax, `super()`, method overriding
- 30–60m: Create `GraduateStudent` extending `Student`
- 60–85m: Polymorphism — same method, different behavior
- 85–110m: `isinstance()`, `issubclass()` checks
- 110–120m: When to use inheritance vs composition

**Daily Exercise:**
Create `month02/week06/day37/inheritance.py`:
1. Create base class `Person(name, age)`
2. Create `Student(Person)` with marks and academic methods
3. Create `Teacher(Person)` with subject and salary
4. Override `__str__()` in each subclass
5. Create a `Classroom` that holds both students and teachers

**Deliverable:**
- Inheritance chain demonstrated
- Method overriding
- Polymorphism in action

**If Behind:**
Create one parent class and one child class with method overriding.

---

### **Day 38-39: Building a Statistical Calculator Class**

**Prerequisites:** Day 37 complete

**Daily Exercise:**
Create `month02/week06/day38_39/stat_calculator.py`:
1. Build `StatCalculator` class:
   - `__init__(self, data)` — accepts a list of numbers
   - `mean()`, `median()`, `mode()`, `variance()`, `std_dev()`
   - `quartiles()` — returns Q1, Q2, Q3
   - `outliers()` — using IQR method
   - `summary()` — returns complete five-number summary
   - `normalize()` — returns z-scores
2. Build `DataSet` class that uses `StatCalculator`:
   - Load data from CSV
   - Multiple columns analysis
   - Comparison between groups
3. Add `__str__()` for formatted output
4. Write comprehensive test cases

**Deliverable:**
- Complete StatCalculator class
- DataSet class for multi-column analysis
- Test cases passing

---

### **Day 40-42: Week 6 Review & Practice**

Build and test OOP-based projects. Create a `GradeBook` system using classes.

**Weekly Deliverables Checklist (Week 6):**
- ✅ Classes and objects basics
- ✅ Inheritance and polymorphism
- ✅ StatCalculator class built
- ✅ OOP design patterns understood

---

## Week 7: Advanced Python & Programming Patterns

### **Day 43-44: Working with APIs**

**Prerequisites:** Week 6 complete

**Where to Learn:**
1. [Corey Schafer: Requests Module (YouTube)](https://www.youtube.com/watch?v=tb8gHvYlCFs)
2. [Real Python: Python's Requests Library](https://realpython.com/python-requests/)

**120-Minute Breakdown (each day):**
- Day 43: HTTP basics, `requests.get()`, status codes, JSON responses
- Day 44: Query parameters, headers, error handling, rate limiting

**Daily Exercise:**
Create `month02/week07/day43_44/api_practice.py`:
1. Fetch data from a public API (e.g., JSONPlaceholder, OpenWeatherMap)
2. Parse JSON response and extract specific fields
3. Handle errors: connection errors, timeouts, bad responses
4. Save API data to CSV and JSON files
5. Build a simple data fetcher class

---

### **Day 45-46: Date/Time & Advanced Data Processing**

**Daily Exercise:**
Create `month02/week07/day45_46/datetime_processing.py`:
1. Work with `datetime` module — parsing, formatting, timedelta
2. Process time-series data
3. Calculate age, duration, days between events
4. Handle timezone awareness
5. Build a data processing pipeline combining all skills

---

### **Day 47-49: Week 7 Review & Integration**

Build a data collection and processing tool that:
1. Fetches data from an API or reads from multiple files
2. Cleans and processes the data using Pandas
3. Performs statistical analysis using custom functions
4. Saves results in multiple formats

**Weekly Deliverables Checklist (Week 7):**
- ✅ API data fetching with requests
- ✅ JSON response parsing
- ✅ Date/time handling
- ✅ Data processing pipeline

---

## Week 8: Month 2 Capstone

### **Day 50-56: Statistical Calculator Application**

**Monthly Project:** Build a complete Statistical Calculator application:

**Requirements:**
1. **Data Input:** Accept data from user input, CSV file, or random generation
2. **Descriptive Statistics:** Mean, median, mode, variance, std dev, range, IQR, skewness, kurtosis
3. **Data Display:** Frequency table, five-number summary, z-scores
4. **Comparison:** Compare two datasets (t-test concept, effect size)
5. **Export:** Save results as formatted report (text + CSV)
6. **OOP Design:** Use classes for Calculator, DataSet, Report
7. **Error Handling:** Robust input validation and error messages
8. **Documentation:** Complete README, docstrings, comments

**Deliverable:**
- Working statistical calculator application
- Clean OOP architecture
- Comprehensive documentation
- GitHub repository updated

**Monthly Deliverables Checklist (Month 2):**
- ✅ Functions — all parameter types, docstrings, returns
- ✅ Lambda functions, map, filter, reduce
- ✅ Scope, closures, decorators
- ✅ Generators and iterators
- ✅ OOP — classes, inheritance, polymorphism
- ✅ API data fetching
- ✅ Date/time handling
- ✅ Statistical Calculator capstone project

---

# MONTH 3: Data Handling & Visualization

**Monthly Objective:** Master advanced Pandas operations and data visualization with Matplotlib and Seaborn. By the end of Month 3, you'll produce a complete Exploratory Data Analysis (EDA) report.

---

## Week 9: Advanced Pandas

### **Day 57-58: Pandas Advanced Operations**

**Where to Learn:**
1. [Corey Schafer: Pandas Full Tutorial (YouTube)](https://www.youtube.com/watch?v=ZyhVh-qRZPA&list=PL-osiE80TeTsWmV9i9c58mdDCSskIFdDS)
2. [Kaggle: Pandas Course](https://www.kaggle.com/learn/pandas)

**Topics Covered:**
- Multi-index DataFrames and hierarchical indexing
- `.apply()`, `.applymap()`, `.pipe()` for custom transformations
- String methods with `.str` accessor
- Merging DataFrames: `pd.merge()`, `pd.concat()`, `.join()`
- Reshaping: `pd.melt()`, `pd.pivot()`, `.stack()`, `.unstack()`

**Daily Exercise:**
Create `month03/week09/day57_58/advanced_pandas.py`:
1. Merge two DataFrames — students with their class info (inner, outer, left joins)
2. Use `.apply()` to create custom grade categories
3. Reshape long-format data to wide-format and back
4. String operations on name columns
5. Multi-index groupby operations

---

### **Day 59-60: Time Series Data with Pandas**

**Topics Covered:**
- `pd.to_datetime()`, DatetimeIndex
- Resampling: `.resample('M')`, `.resample('W')`
- Rolling statistics: `.rolling(window=7).mean()`
- Shifting and lagging: `.shift()`, `.diff()`, `.pct_change()`

**Daily Exercise:**
Create `month03/week09/day59_60/time_series.py`:
1. Create a date-indexed DataFrame of daily temperatures
2. Resample to weekly and monthly averages
3. Calculate 7-day rolling mean
4. Compute daily changes with `.diff()` and percentage changes
5. Identify trends and seasonal patterns

---

### **Day 61-63: Week 9 Review**

Build a complete data transformation pipeline using advanced Pandas.

**Weekly Deliverables Checklist (Week 9):**
- ✅ Advanced Pandas — merge, reshape, apply
- ✅ Time series handling
- ✅ Data transformation pipeline

---

## Week 10: Data Visualization with Matplotlib

### **Day 64-65: Matplotlib Fundamentals**

**Where to Learn:**
1. [Corey Schafer: Matplotlib Tutorial (YouTube)](https://www.youtube.com/watch?v=UO98lJQ3QGI)
2. [Real Python: Python Plot With Matplotlib](https://realpython.com/python-matplotlib-guide/)
3. [Matplotlib Official Tutorial](https://matplotlib.org/stable/tutorials/index.html)

**Topics Covered:**
- Figure and Axes objects, `plt.subplots()`
- Line plots, bar charts, scatter plots, histograms
- Customization: titles, labels, legends, colors, styles
- Multiple subplots and figure layout
- Saving figures: `.savefig()` with DPI settings

**Daily Exercise:**
Create `month03/week10/day64_65/matplotlib_basics.py`:
1. Line plot: student marks trend over semesters
2. Bar chart: subject-wise class averages
3. Histogram: marks distribution for 100 students
4. Scatter plot: study hours vs marks
5. Subplots: 2×2 grid showing different visualizations

---

### **Day 66-67: Advanced Matplotlib & Statistical Plots**

**Topics Covered:**
- Box plots and violin plots for distribution comparison
- Pie charts and donut charts
- Error bars and confidence intervals visualization
- Annotations, text placement, arrows
- Custom color palettes and style sheets

**Daily Exercise:**
Create `month03/week10/day66_67/advanced_plots.py`:
1. Box plot: compare marks distribution across subjects
2. Violin plot: grade distribution by gender
3. Error bar chart: mean ± std dev for each subject
4. Annotated scatter plot highlighting outliers
5. Custom styled publication-quality figure

---

### **Day 68-70: Week 10 Review**

Create a visualization dashboard with 6+ different chart types.

**Weekly Deliverables Checklist (Week 10):**
- ✅ Matplotlib basics — line, bar, scatter, histogram
- ✅ Statistical plots — box, violin, error bars
- ✅ Custom styling and publication-quality figures

---

## Week 11: Seaborn & Advanced Visualization

### **Day 71-72: Seaborn for Statistical Visualization**

**Where to Learn:**
1. [Seaborn Official Tutorial](https://seaborn.pydata.org/tutorial.html)
2. [Data Science Handbook: Visualization with Seaborn](https://jakevdp.github.io/PythonDataScienceHandbook/04.14-visualization-with-seaborn.html)
3. [Keith Galli: Seaborn Tutorial (YouTube)](https://www.youtube.com/watch?v=6GUZXDef2U0)

**Topics Covered:**
- `sns.histplot()`, `sns.kdeplot()`, `sns.displot()` — distribution plots
- `sns.boxplot()`, `sns.violinplot()`, `sns.swarmplot()` — categorical plots
- `sns.scatterplot()`, `sns.regplot()`, `sns.lmplot()` — relationship plots
- `sns.heatmap()` — correlation matrices
- `sns.pairplot()`, `sns.jointplot()` — multi-variable exploration

**Daily Exercise:**
Create `month03/week11/day71_72/seaborn_plots.py`:
1. Distribution plot: marks histogram with KDE overlay
2. Box + swarm plot: marks by grade category
3. Heatmap: correlation matrix of all subjects
4. Pair plot: multi-variable relationships
5. Regression plot: study hours vs marks with confidence band

---

### **Day 73-74: Interactive Visualization (Plotly Introduction)**

**Topics Covered:**
- Plotly Express — quick interactive charts
- Interactive scatter, bar, line, and box plots
- Hover information and click events
- Saving interactive HTML charts

**Daily Exercise:**
Create `month03/week11/day73_74/plotly_intro.py`:
1. Interactive scatter plot with hover data
2. Animated bar chart showing marks over semesters
3. Interactive box plot comparing subjects
4. Export as standalone HTML file

---

### **Day 75-77: Week 11 Review**

Create a multi-library visualization portfolio.

**Weekly Deliverables Checklist (Week 11):**
- ✅ Seaborn statistical visualizations
- ✅ Plotly interactive charts
- ✅ Multi-library visualization skills

---

## Week 12: Month 3 Capstone — EDA Report

### **Day 78-84: Exploratory Data Analysis Report**

**Monthly Project:** Complete EDA on a real dataset:

**Choose a Dataset:** [Kaggle Datasets](https://www.kaggle.com/datasets) — Pick one:
- Student Performance Dataset
- Pakistan Weather Data
- Cricket Statistics
- Census Data

**Requirements:**
1. **Data Loading & Inspection:** Shape, types, missing values, duplicates
2. **Data Cleaning:** Handle missing data, fix types, remove outliers
3. **Univariate Analysis:** Distribution of each variable (histograms, KDE)
4. **Bivariate Analysis:** Relationships between variables (scatter, correlation)
5. **Multivariate Analysis:** Pair plots, grouped statistics
6. **Visual Report:** 10+ charts with proper titles, labels, insights
7. **Statistical Summary:** Descriptive statistics, five-number summary
8. **Written Insights:** Key findings documented in markdown
9. **Jupyter Notebook:** Complete analysis in `.ipynb` format

**Deliverable:**
- Complete EDA Jupyter Notebook
- 10+ publication-quality visualizations
- Written insights and recommendations
- GitHub repository updated

**Monthly Deliverables Checklist (Month 3):**
- ✅ Advanced Pandas — merge, reshape, time series
- ✅ Matplotlib — all chart types, customization
- ✅ Seaborn — statistical visualization
- ✅ Plotly — interactive charts
- ✅ EDA capstone report complete

---

# MONTH 4: Probability & Distributions in Python

**Monthly Objective:** Implement probability theory and statistical distributions using Python. Connect your statistics coursework to programming. By the end, you'll create simulation-based analyses.

---

## Week 13: Probability in Python

### **Day 85-86: Basic Probability Simulation**

**Where to Learn:**
1. [StatQuest: Probability (YouTube)](https://www.youtube.com/watch?v=uzkc-qNVoOk)
2. [Khan Academy: Probability](https://www.khanacademy.org/math/statistics-probability/probability-library)
3. [Think Stats (Free Book)](https://greenteapress.com/thinkstats2/)

**Topics Covered:**
- Simulating coin flips, dice rolls using `random` and `numpy.random`
- Law of Large Numbers — simulation
- Sample space, events, probability calculation
- Conditional probability simulation
- Bayes' theorem implementation

**Daily Exercise:**
Create `month04/week13/day85_86/probability_sim.py`:
1. Simulate 10, 100, 1000, 10000 coin flips — observe convergence to 0.5
2. Simulate dice rolls and verify theoretical probabilities
3. Birthday problem simulation — find probability of shared birthdays in group
4. Monty Hall problem simulation — prove switching wins more
5. Conditional probability: P(A|B) simulation with playing cards

---

### **Day 87-88: Combinatorics & Counting**

**Topics Covered:**
- Factorials, permutations, combinations using `math` and `scipy`
- `math.comb()`, `math.perm()`, `math.factorial()`
- `itertools.combinations()`, `itertools.permutations()`
- Probability calculations using counting methods

**Daily Exercise:**
Create `month04/week13/day87_88/combinatorics.py`:
1. Calculate lottery winning probability
2. Committee selection problems
3. Card hand probabilities (poker, specific combinations)
4. Verify results with simulation

---

### **Day 89-91: Week 13 Review**

Build a probability calculator and simulator tool.

**Weekly Deliverables Checklist (Week 13):**
- ✅ Probability simulation mastered
- ✅ Law of Large Numbers demonstrated
- ✅ Combinatorics calculations
- ✅ Classic probability problems solved

---

## Week 14: Discrete Distributions

### **Day 92-93: Binomial & Poisson Distributions**

**Where to Learn:**
1. [StatQuest: Binomial Distribution (YouTube)](https://www.youtube.com/watch?v=8idr1WZ1A7Q)
2. [SciPy Stats Documentation](https://docs.scipy.org/doc/scipy/reference/stats.html)

**Topics Covered:**
- `scipy.stats.binom` — PMF, CDF, mean, variance, random samples
- `scipy.stats.poisson` — rare event modeling
- Visualizing PMFs and CDFs
- Real-world applications

**Daily Exercise:**
Create `month04/week14/day92_93/discrete_distributions.py`:
1. Binomial: Probability of passing 7/10 exams if P(pass) = 0.6
2. Plot binomial PMF for different n and p values
3. Poisson: Model number of students arriving at library per hour
4. Compare Poisson approximation to binomial
5. Calculate and visualize both CDFs

---

### **Day 94-95: Geometric, Hypergeometric & Other Discrete**

**Topics Covered:**
- `scipy.stats.geom` — trials until first success
- `scipy.stats.hypergeom` — sampling without replacement
- `scipy.stats.nbinom` — negative binomial
- Choosing the right distribution for a problem

**Daily Exercise:**
Create `month04/week14/day94_95/more_discrete.py`:
1. Geometric: Expected attempts before first A+ grade
2. Hypergeometric: Quality control sampling problem
3. Compare all discrete distributions side by side
4. Real-world problem solving with each distribution

---

### **Day 96-98: Week 14 Review**

Build a discrete distribution explorer/visualizer.

**Weekly Deliverables Checklist (Week 14):**
- ✅ Binomial distribution — theory and code
- ✅ Poisson distribution
- ✅ Geometric and hypergeometric
- ✅ Distribution visualization

---

## Week 15: Continuous Distributions

### **Day 99-100: Normal Distribution — The Bell Curve**

**Where to Learn:**
1. [StatQuest: Normal Distribution (YouTube)](https://www.youtube.com/watch?v=rzFX5NWojp0)
2. [3Blue1Brown: Central Limit Theorem (YouTube)](https://www.youtube.com/watch?v=zeJD6dqJ5lo)

**Topics Covered:**
- `scipy.stats.norm` — PDF, CDF, PPF (inverse CDF)
- Standard normal (Z) distribution
- Z-scores and probability lookups
- Central Limit Theorem simulation
- Q-Q plots for normality testing

**Daily Exercise:**
Create `month04/week15/day99_100/normal_distribution.py`:
1. Plot normal PDF for different μ and σ
2. Calculate P(X < 75) for marks ~ N(70, 10)
3. Simulate CLT: show that sample means become normal
4. Q-Q plot to test if data is normally distributed
5. Create a Z-table using scipy

---

### **Day 101-102: t-Distribution, Chi-Square & F-Distribution**

**Topics Covered:**
- `scipy.stats.t` — small sample inference
- `scipy.stats.chi2` — goodness-of-fit, independence
- `scipy.stats.f` — ANOVA applications
- Comparing distributions and when to use each

**Daily Exercise:**
Create `month04/week15/day101_102/continuous_dists.py`:
1. Compare t-distribution to normal for different degrees of freedom
2. Chi-square distribution visualization
3. F-distribution and connection to ANOVA
4. Side-by-side comparison plots

---

### **Day 103-105: Week 15 Review**

Build a distribution fitting tool — given data, fit the best distribution.

**Weekly Deliverables Checklist (Week 15):**
- ✅ Normal distribution mastered
- ✅ Central Limit Theorem simulated
- ✅ t, chi-square, F distributions
- ✅ Distribution comparison and selection

---

## Week 16: Month 4 Capstone — Simulation-Based Analysis

### **Day 106-112: Simulation Project**

**Monthly Project:** Simulation-Based Statistical Analysis:

**Requirements:**
1. **Monte Carlo Simulation:** Estimate π using random points
2. **Probability Simulation:** Model a real-world scenario (e.g., exam pass rates, queue waiting times)
3. **Distribution Fitting:** Generate real dataset, fit distributions, compare
4. **Central Limit Theorem:** Full demonstration with visualizations
5. **Bootstrap Sampling:** Estimate confidence intervals using bootstrap
6. **Visualization:** All results with publication-quality plots
7. **Report:** Complete analysis in Jupyter Notebook

**Deliverable:**
- Simulation-based analysis notebook
- Monte Carlo and bootstrap implementations
- Distribution fitting analysis
- GitHub repository updated

**Monthly Deliverables Checklist (Month 4):**
- ✅ Probability simulation
- ✅ Combinatorics and counting
- ✅ All discrete distributions
- ✅ All continuous distributions
- ✅ Central Limit Theorem
- ✅ Monte Carlo and bootstrap methods
- ✅ Simulation capstone project

---

# MONTH 5: Statistical Inference & Regression

**Monthly Objective:** Implement hypothesis testing, confidence intervals, and regression analysis in Python. By the end of Month 5, you'll complete a full statistical inference case study.

---

## Week 17: Sampling & Estimation

### **Day 113-114: Sampling Methods & Sampling Distributions**

**Where to Learn:**
1. [StatQuest: Sampling Distributions (YouTube)](https://www.youtube.com/watch?v=z0Ry_3_qhDw)
2. [Khan Academy: Sampling Distributions](https://www.khanacademy.org/math/statistics-probability/sampling-distributions-library)
3. [Think Stats: Chapter 8](https://greenteapress.com/thinkstats2/)

**Topics Covered:**
- Simple random sampling, stratified, systematic, cluster sampling
- `df.sample()`, `np.random.choice()` with/without replacement
- Sampling distribution of the mean
- Standard error: SE = σ/√n
- Bias and variability in estimation

**Daily Exercise:**
Create `month05/week17/day113_114/sampling.py`:
1. Generate a population of 10,000 student marks
2. Take 100 samples of size 30 — plot distribution of sample means
3. Verify SE formula: compare calculated vs observed SE
4. Compare simple random vs stratified sampling
5. Show effect of sample size on sampling distribution width

---

### **Day 115-116: Confidence Intervals**

**Where to Learn:**
1. [StatQuest: Confidence Intervals (YouTube)](https://www.youtube.com/watch?v=TqOeMYtOc1w)
2. [Khan Academy: Confidence Intervals](https://www.khanacademy.org/math/statistics-probability/confidence-intervals-one-sample)

**Topics Covered:**
- Point estimates vs interval estimates
- Z-interval and t-interval construction
- `scipy.stats.norm.interval()`, `scipy.stats.t.interval()`
- Confidence level vs confidence width
- Bootstrap confidence intervals

**Daily Exercise:**
Create `month05/week17/day115_116/confidence_intervals.py`:
1. Calculate 95% CI for mean marks using z-interval
2. Calculate 95% CI using t-interval (small sample)
3. Visualize: show 100 CIs — how many capture true mean?
4. Compare CI width for 90%, 95%, 99% confidence levels
5. Bootstrap CI: resample 10,000 times and compute percentile CI

---

### **Day 117-119: Week 17 Review**

Build a sampling and estimation toolkit.

**Weekly Deliverables Checklist (Week 17):**
- ✅ Sampling methods implemented
- ✅ Sampling distributions visualized
- ✅ Confidence intervals — z, t, and bootstrap
- ✅ Standard error understood

---

## Week 18: Hypothesis Testing

### **Day 120-121: One-Sample & Two-Sample t-Tests**

**Where to Learn:**
1. [StatQuest: Hypothesis Testing (YouTube)](https://www.youtube.com/watch?v=0oc49DyA3hU)
2. [StatQuest: p-values (YouTube)](https://www.youtube.com/watch?v=vemZtEM63GY)
3. [SciPy: scipy.stats.ttest (Docs)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_1samp.html)

**Topics Covered:**
- Null and alternative hypotheses (H₀ vs H₁)
- Test statistic, p-value, significance level (α)
- `scipy.stats.ttest_1samp()` — one-sample t-test
- `scipy.stats.ttest_ind()` — independent two-sample t-test
- `scipy.stats.ttest_rel()` — paired t-test
- Type I and Type II errors

**Daily Exercise:**
Create `month05/week18/day120_121/hypothesis_tests.py`:
1. One-sample t-test: Is class mean significantly different from 70?
2. Two-sample t-test: Do boys and girls have different mean marks?
3. Paired t-test: Did marks improve after extra coaching?
4. Visualize the test: show distribution, critical region, test statistic
5. Calculate and interpret p-values, effect size (Cohen's d)

---

### **Day 122-123: Chi-Square & Non-Parametric Tests**

**Topics Covered:**
- `scipy.stats.chi2_contingency()` — chi-square test of independence
- `scipy.stats.chisquare()` — goodness-of-fit test
- `scipy.stats.mannwhitneyu()` — Mann-Whitney U test
- `scipy.stats.wilcoxon()` — Wilcoxon signed-rank test
- `scipy.stats.kruskal()` — Kruskal-Wallis test
- When to use parametric vs non-parametric tests

**Daily Exercise:**
Create `month05/week18/day122_123/chi_square_tests.py`:
1. Chi-square independence: Is grade related to gender?
2. Chi-square goodness-of-fit: Does grade distribution match expected?
3. Mann-Whitney U: Compare two groups when non-normal
4. Create a decision tree: which test to use when?
5. Visualize results with effect sizes

---

### **Day 124-126: Week 18 Review**

Build a hypothesis testing framework with automated test selection.

**Weekly Deliverables Checklist (Week 18):**
- ✅ One-sample, two-sample, paired t-tests
- ✅ Chi-square tests
- ✅ Non-parametric tests
- ✅ p-value interpretation and effect sizes

---

## Week 19: ANOVA & Regression

### **Day 127-128: ANOVA — Analysis of Variance**

**Where to Learn:**
1. [StatQuest: ANOVA (YouTube)](https://www.youtube.com/watch?v=oOuu8IBd-yo)
2. [SciPy: scipy.stats.f_oneway](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.f_oneway.html)

**Topics Covered:**
- One-way ANOVA: `scipy.stats.f_oneway()`
- Two-way ANOVA: `statsmodels.formula.api.ols()`
- Post-hoc tests: Tukey's HSD with `statsmodels`
- ANOVA assumptions: normality, homogeneity of variance
- Effect size: eta-squared (η²)

**Daily Exercise:**
Create `month05/week19/day127_128/anova.py`:
1. One-way ANOVA: Compare marks across 4 sections
2. Check assumptions: Levene's test, Shapiro-Wilk test
3. Post-hoc: Which sections are significantly different?
4. Two-way ANOVA: Effect of section AND gender on marks
5. Visualize results with grouped box plots

---

### **Day 129-130: Simple & Multiple Linear Regression**

**Where to Learn:**
1. [StatQuest: Linear Regression (YouTube)](https://www.youtube.com/watch?v=nk2CQITm_eo)
2. [Scikit-learn: Linear Regression](https://scikit-learn.org/stable/modules/linear_model.html)
3. [Statsmodels: OLS Regression](https://www.statsmodels.org/stable/regression.html)

**Topics Covered:**
- Simple linear regression: `y = β₀ + β₁x`
- `sklearn.linear_model.LinearRegression()`
- `statsmodels.api.OLS()` — detailed statistical output
- R², adjusted R², p-values for coefficients
- Multiple regression: `y = β₀ + β₁x₁ + β₂x₂ + ...`
- Residual analysis and diagnostics

**Daily Exercise:**
Create `month05/week19/day129_130/regression.py`:
1. Simple regression: predict marks from study hours
2. Plot regression line with confidence band
3. Multiple regression: predict marks from study hours + attendance + previous GPA
4. Analyze residuals: normality, homoscedasticity, independence
5. Compare models using R², AIC, BIC

---

### **Day 131-133: Week 19 Review**

Build a regression analysis toolkit.

**Weekly Deliverables Checklist (Week 19):**
- ✅ One-way and two-way ANOVA
- ✅ Post-hoc tests
- ✅ Simple and multiple linear regression
- ✅ Model diagnostics and evaluation

---

## Week 20: Month 5 Capstone — Inference Case Study

### **Day 134-140: Complete Statistical Inference Case Study**

**Monthly Project:** Full inference analysis on a real-world dataset:

**Choose a Research Question:**
- "Does study method affect exam scores?" (ANOVA)
- "Is there a relationship between attendance and performance?" (Regression)
- "Do male and female students perform differently?" (t-test, chi-square)

**Requirements:**
1. **Research Question:** Clearly stated hypothesis
2. **Data Collection:** Real or realistic dataset (n ≥ 100)
3. **Descriptive Statistics:** Complete summary with visualizations
4. **Assumption Checking:** Normality, homogeneity, independence
5. **Hypothesis Testing:** Appropriate test with full interpretation
6. **Regression Model:** Predictive model with diagnostics
7. **Effect Sizes:** Practical significance assessment
8. **Conclusions:** Statistical and practical interpretations
9. **Jupyter Notebook:** Professional analysis report

**Deliverable:**
- Complete inference case study
- Professional Jupyter Notebook
- Publication-quality visualizations
- Statistical conclusions with effect sizes
- GitHub repository updated

**Monthly Deliverables Checklist (Month 5):**
- ✅ Sampling methods and distributions
- ✅ Confidence intervals — z, t, bootstrap
- ✅ All hypothesis tests — t, chi-square, non-parametric
- ✅ ANOVA with post-hoc tests
- ✅ Linear regression and diagnostics
- ✅ Inference case study capstone

---

# MONTH 6: Applied Data Science Projects

**Monthly Objective:** Apply everything you've learned to build portfolio-ready data science projects. Focus on end-to-end workflows, machine learning basics, and professional presentation.

---

## Week 21: Introduction to Machine Learning

### **Day 141-142: ML Concepts & Scikit-learn Basics**

**Where to Learn:**
1. [StatQuest: Machine Learning Fundamentals (YouTube)](https://www.youtube.com/watch?v=Gv9_4yMHFhI)
2. [Scikit-learn Official Tutorial](https://scikit-learn.org/stable/tutorial/index.html)
3. [Kaggle: Intro to Machine Learning (Free)](https://www.kaggle.com/learn/intro-to-machine-learning)

**Topics Covered:**
- Supervised vs unsupervised learning
- Training/testing split: `train_test_split()`
- Feature matrix (X) and target vector (y)
- Model evaluation: accuracy, MSE, R²
- Scikit-learn API: `.fit()`, `.predict()`, `.score()`

**Daily Exercise:**
Create `month06/week21/day141_142/ml_basics.py`:
1. Load a dataset using `sklearn.datasets`
2. Split into training and testing sets
3. Train a linear regression model
4. Evaluate with R² and MSE
5. Visualize predictions vs actual values

---

### **Day 143-144: Classification Models**

**Topics Covered:**
- Logistic Regression: `sklearn.linear_model.LogisticRegression()`
- Decision Trees: `sklearn.tree.DecisionTreeClassifier()`
- K-Nearest Neighbors: `sklearn.neighbors.KNeighborsClassifier()`
- Evaluation: confusion matrix, accuracy, precision, recall, F1
- `sklearn.metrics.classification_report()`

**Daily Exercise:**
Create `month06/week21/day143_144/classification.py`:
1. Logistic regression: predict pass/fail from marks and attendance
2. Decision tree: classify student grade categories
3. KNN: classify students based on multi-feature data
4. Compare all three models using classification metrics
5. Visualize confusion matrices

---

### **Day 145-147: Week 21 Review**

Build and compare multiple ML models on a dataset.

**Weekly Deliverables Checklist (Week 21):**
- ✅ ML concepts understood
- ✅ Scikit-learn workflow mastered
- ✅ Regression and classification models
- ✅ Model evaluation metrics

---

## Week 22: Advanced ML & Feature Engineering

### **Day 148-149: Feature Engineering & Preprocessing**

**Topics Covered:**
- Feature scaling: `StandardScaler()`, `MinMaxScaler()`
- Encoding categorical variables: `LabelEncoder()`, `OneHotEncoder()`, `pd.get_dummies()`
- Handling imbalanced classes
- Feature selection: correlation, `SelectKBest()`
- Pipeline: `sklearn.pipeline.Pipeline()`

**Daily Exercise:**
Create `month06/week22/day148_149/feature_engineering.py`:
1. Scale numerical features
2. Encode categorical variables (city, gender, grade)
3. Select top features using statistical tests
4. Build a complete pipeline: preprocess → model → evaluate
5. Compare model performance before and after feature engineering

---

### **Day 150-151: Cross-Validation & Model Selection**

**Topics Covered:**
- K-fold cross-validation: `cross_val_score()`
- Grid search: `GridSearchCV()`
- Learning curves and validation curves
- Bias-variance tradeoff
- Overfitting detection and prevention

**Daily Exercise:**
Create `month06/week22/day150_151/model_selection.py`:
1. Perform 5-fold cross-validation on multiple models
2. Use GridSearchCV to tune hyperparameters
3. Plot learning curves to detect overfitting
4. Compare model performance with error bars
5. Select the best model with justification

---

### **Day 152-154: Week 22 Review**

Build an end-to-end ML pipeline with cross-validation.

**Weekly Deliverables Checklist (Week 22):**
- ✅ Feature engineering and preprocessing
- ✅ Cross-validation
- ✅ Hyperparameter tuning
- ✅ Model selection and evaluation

---

## Week 23: Portfolio Project Development

### **Day 155-161: Build Your Capstone Project**

**Choose ONE major project:**

**Option A: Student Performance Predictor**
- Predict student exam scores from demographics, study habits, and background
- Full EDA → Feature Engineering → Model Training → Evaluation
- Web form for predictions (optional, using Streamlit)

**Option B: Pakistan Census Data Analysis**
- Analyze population, education, and economic indicators
- Trend analysis, regional comparisons, predictive modeling
- Interactive dashboard with visualizations

**Option C: Cricket Stats Analyzer**
- Analyze player performance data (batting/bowling averages)
- Compare players, predict match outcomes
- Visualization-heavy analysis

**Option D: Weather Pattern Analysis**
- Analyze Pakistan city weather data
- Temperature trends, rainfall patterns, seasonal analysis
- Time series forecasting

**Project Requirements (for all options):**
1. **README.md:** Professional project documentation
2. **Data:** Clean, documented dataset
3. **EDA Notebook:** Exploratory analysis with 10+ visualizations
4. **Modeling Notebook:** At least 3 models compared
5. **Results:** Clear conclusions with statistical evidence
6. **Code Quality:** Functions, classes, comments, modular structure
7. **Git History:** Professional commit messages throughout

---

## Week 24: Portfolio Polish & Presentation

### **Day 162-168: Final Week — Portfolio Completion**

**Day 162-163: Code Review & Cleanup**
1. Refactor all project code — clean functions, proper classes
2. Add comprehensive docstrings and comments
3. Create `requirements.txt` for all dependencies
4. Ensure all scripts run without errors

**Day 164-165: Documentation & README**
1. Write professional README for each monthly project
2. Add project screenshots and sample outputs
3. Create a main repository README showcasing all projects
4. Add badges (Python version, license, etc.)

**Day 166-167: GitHub Portfolio Setup**
1. Organize repository with clear folder structure
2. Add `.gitignore` for Python projects
3. Create a portfolio description on GitHub profile
4. Pin best projects on GitHub profile

**Day 168: Final Review & Celebration 🎉**
1. Review entire 6-month journey
2. List all skills acquired
3. Update LinkedIn/resume with new skills
4. Plan next steps (advanced ML, deep learning, or job applications)

---

## Final Portfolio Structure

```
PyStatOrbit/
├── README.md                          # Main portfolio README
├── requirements.txt                   # All dependencies
├── month01_python_foundations/
│   ├── week01_setup/
│   ├── week02_control_flow/
│   ├── week03_file_handling/
│   ├── week04_numpy_pandas/
│   └── capstone_data_manipulation/
├── month02_functions_oop/
│   ├── week05_functions/
│   ├── week06_oop/
│   ├── week07_advanced/
│   └── capstone_stat_calculator/
├── month03_visualization/
│   ├── week09_advanced_pandas/
│   ├── week10_matplotlib/
│   ├── week11_seaborn_plotly/
│   └── capstone_eda_report/
├── month04_probability/
│   ├── week13_probability/
│   ├── week14_discrete_distributions/
│   ├── week15_continuous_distributions/
│   └── capstone_simulation/
├── month05_inference/
│   ├── week17_sampling_estimation/
│   ├── week18_hypothesis_testing/
│   ├── week19_anova_regression/
│   └── capstone_inference_study/
└── month06_applied_ds/
    ├── week21_ml_basics/
    ├── week22_advanced_ml/
    └── capstone_portfolio_project/
```

---

## 🎯 Skills Acquired After 6 Months

| Category | Skills |
|----------|--------|
| **Python Core** | Variables, data types, control flow, functions, OOP, file I/O, error handling |
| **Libraries** | NumPy, Pandas, Matplotlib, Seaborn, Plotly, SciPy, Scikit-learn |
| **Statistics** | Descriptive stats, probability, distributions, inference, regression, ANOVA |
| **Data Skills** | Data cleaning, EDA, visualization, feature engineering, modeling |
| **ML Basics** | Linear/logistic regression, decision trees, KNN, cross-validation, pipelines |
| **Tools** | VS Code, Jupyter Notebook, Git/GitHub, pip, virtual environments |
| **Soft Skills** | Documentation, code organization, project presentation, problem-solving |

---

## 📚 Recommended Resources Summary

| Resource | Type | Cost |
|----------|------|------|
| [Python for Everybody (Coursera)](https://www.coursera.org/specializations/python) | Course | Free to audit |
| [FreeCodeCamp Python (YouTube)](https://www.youtube.com/watch?v=rfscVS0vtbw) | Video | Free |
| [Automate the Boring Stuff](https://automatetheboringstuff.com/) | Book | Free online |
| [Corey Schafer (YouTube)](https://www.youtube.com/c/Coreyms) | Videos | Free |
| [StatQuest (YouTube)](https://www.youtube.com/c/joshstarmer) | Videos | Free |
| [Kaggle Learn](https://www.kaggle.com/learn) | Courses | Free |
| [Real Python](https://realpython.com/) | Tutorials | Free/Paid |
| [Think Stats](https://greenteapress.com/thinkstats2/) | Book | Free |
| [W3Schools Python](https://www.w3schools.com/python/) | Reference | Free |
| [HackerRank Python](https://www.hackerrank.com/domains/python) | Practice | Free |

---

## 💡 Daily Routine Template

```
⏰ 120-Minute Daily Session:

[0-10 min]   Review yesterday's code and notes
[10-40 min]  Learn new concept (video/reading)
[40-80 min]  Write code — practice exercises
[80-100 min] Build/extend daily project
[100-110 min] Debug and test your code
[110-120 min] Git commit, update README, reflect
```

---

## 🏆 Monthly Milestones Tracker

| Month | Milestone | Status |
|-------|-----------|--------|
| 1 | Data Manipulation Mini Project | ⬜ |
| 2 | Statistical Calculator Application | ⬜ |
| 3 | Exploratory Data Analysis Report | ⬜ |
| 4 | Simulation-Based Analysis | ⬜ |
| 5 | Complete Inference Case Study | ⬜ |
| 6 | Portfolio-Ready Capstone Project | ⬜ |

---

> **Remember:** Consistency beats intensity. 120 minutes daily for 6 months will transform you from a beginner to a confident data scientist. Your statistics background is your superpower — Python just gives you the tools to unleash it. 🚀
