# Employee Management System

A robust, modular Command-Line Interface (CLI) application built in Python for efficiently managing employee records. This utility demonstrates core software engineering principles, including data validation, custom sorting algorithms, and structured in-memory data management.

## 🚀 Features

- **CRUD Operations:** Seamlessly insert, view, and delete employee records.
- **Data Validation:** Built-in logic prevents duplicate primary keys (Employee IDs) during data entry to ensure data integrity.
- **Custom Sorting Algorithm:** Implements a custom Bubble Sort algorithm to dynamically organize and display records in ascending order based on Employee ID.
- **In-Memory Storage:** Utilizes Python lists and dictionaries for structured, fast-access temporary data management.
- **Interactive CLI:** A user-friendly, loop-driven command-line menu for continuous operation.

## 🛠️ Tech Stack

- **Language:** Python 3.x
- **Core Concepts:** Data Structures (Lists, Dictionaries), Algorithmic Sorting, Input Validation, Control Flow.

## 💻 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/NotCatfish/employeeManagementSystem.git
   ```
2. Navigate to the project directory:
   ```bash
   cd employeeManagementSystem
   ```
3. Run the Python script:
   ```bash
   python EmployeeManagementSytem2.py
   ```

## 📋 Usage Instructions

Upon running the script, you will be greeted with the main menu:

1. **Insert new employee:** Prompts for unique ID, Name, Age, Weight, and Salary.
2. **Delete an employee:** Removes an employee by their ID. Prompts for confirmation and retry if the ID is not found.
3. **Print all employee details:** Automatically sorts all current records by ID and prints them in a tabulated format.
4. **Exit the system:** Safely terminates the application.
