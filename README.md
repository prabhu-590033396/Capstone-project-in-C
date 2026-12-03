# Student Management System in C

## Problem Statement
Managing student records, academic results and class performance manually is time-consuming and prone to errors. This project provides a menu-driven C application to store, retrieve, update and analyse student academic records using persistent file storage.

## Team Details

- **Team name:** To be confirmed
- **Batch:** 16
- **University:** UPES
- **Programme:** B.Tech CSE, First Year
- **Team members:** Prabhu Dayal Nagpal, Madhav, Mahak

## Objectives

- Automate student record management and result calculation.
- Maintain records across program executions.
- Analyse individual and class academic performance.
- Apply modular C programming and dynamic memory management.

## Features

- Add, display, update and delete student records.
- Store student name, SAP ID, semester, programme, subject marks and attendance.
- Calculate total marks, average, grade and pass/fail status.
- Calculate class averages and subject-wise averages using subject codes.
- Identify toppers.
- Save and reload records using a text file.
- Provide a menu-driven terminal interface.

## Project Structure

```text
studentManagement/
├── main.c        # Main menu and program control
├── record.c      # Student records and persistence
├── result.c      # Academic result processing
├── analytics.c   # Class and subject performance analysis
├── connected.h   # Shared declarations and structures
├── student.txt   # Student data file
└── README.md     # Project documentation
```

## Algorithm / Pseudocode

```text
START
    Initialise student record storage
    Load existing records from student.txt, if available
    REPEAT
        Display menu
        Read user choice
        Perform selected operation:
            Add student: read and validate details, allocate storage
            Display student records
            Update or delete selected record
            Process results: calculate total, average, grade and status
            Analyse performance: calculate averages and identify toppers
            Save records to file
            Exit: finish program
    UNTIL exit is selected
    Release dynamically allocated memory
STOP
```

## C Programming Concepts Used

| Concept | Application |
| --- | --- |
| Structures | Group student information and academic details |
| Arrays | Store and process collections of records and marks |
| Pointers | Access records and dynamically allocated data |
| Dynamic memory allocation | Manage variable-sized student and subject data |
| Functions | Separate record, result and analytics operations |
| File handling | Persist records using text files and formatted I/O |
| Strings | Handle names, programme names and subject codes |
| Loops and conditional statements | Implement menus, calculations and validation |
| Header files and modular programming | Share declarations across source files |

## Compilation and Execution

### Prerequisites

- GCC compiler with C11 support
- Linux terminal (or a compatible C development environment)

Open a terminal in the project directory containing all source files.

```bash
gcc -Wall -Wextra -std=c11 main.c record.c result.c analytics.c -o studentManagement -lm
./studentManagement
```

Use the displayed menu to select operations. Keep `student.txt` in the working directory so that saved records can be loaded in subsequent runs.

To inspect the stored data on Linux:

```bash
cat student.txt
```

## Sample Test Cases

The actual results below are based on previously reported project tests, not a fresh execution of the current repository. Output formatting is abbreviated for readability.

| Test | Input / operation | Expected output | Previously reported actual output |
| --- | --- | --- | --- |
| Add student | Asha Sharma, SAP ID 1234567890, semester 3 | Record added | Student added successfully |
| Result calculation | Asha Sharma, aggregate marks 258 out of 300 | Total 258/300, average 86.00, grade B, PASS | Total 258/300, average 86.00, grade B, PASS |
| Class average | Single student with average 86.00 | 86.00 | 86.00 |
| Subject analytics | Previously tested subject dataset | CS101: 80; MA101: 85; PH101: 90 | CS101: 80; MA101: 85; PH101: 90 |
| Persistence | Save three records and reload | Three records restored | 3/3 records reloaded |
| Exit | Select exit | Program terminates | Exiting program |

### Sample Result Output

```text
Student added successfully
Name: Asha Sharma
SAP ID: 1234567890
Semester: 3
Total: 258/300
Average: 86.00
Grade: B
Status: PASS
Class Average: 86.00
```

### Additional Recommended Tests

Test invalid marks, invalid semester values, duplicate SAP IDs, missing records, multiple consecutive student entries and empty datasets. These cases should be checked against the final source code before submission.

## Conclusion

The Student Management System demonstrates how modular C programming, structures, pointers, dynamic memory allocation and file handling can be combined to solve a practical academic record-management problem.
