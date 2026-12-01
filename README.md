 # Sports Equipment Issue Register

**Student Name:** Sahil Kumar\
**Project Category:** Sports Management\
**Language:** C++

## 1. Project Overview

The Sports Equipment Issue Register is a console-based application
designed for a college sports room. It keeps records of sports equipment
issued to students and equipment returned by them.

Each issue entry stores the student's name, equipment name, quantity
issued, and issue time. Issue records are appended to `issue.txt`, while
return records are appended to `return.txt`. The application reads both
files to prepare a pending-return report.

## 2. Objectives

-   Maintain a record of equipment issued to students.
-   Record equipment returns separately.
-   Track the total quantity of equipment currently issued using a
    static class member.
-   Calculate pending returns by comparing issue and return records.
-   Prevent issuing more equipment than the available stock.
-   Display equipment-wise stock availability.

## 3. Concepts Used

-   Classes and Objects
-   Constructors
-   Static Data Members
-   File Handling (reading, writing, and appending)
-   Exception Handling
-   Basic input/output operations

## 4. Main Classes

  -----------------------------------------------------------------------
  Class                               Responsibility
  ----------------------------------- -----------------------------------
  `Equipment`                         Stores equipment details and
                                      stock/availability information.

  `IssueEntry`                        Stores the student, equipment,
                                      quantity, and issue time for an
                                      issue record.

  `SportsRoom`                        Manages equipment, issues, returns,
                                      stock checks, and reports.
  -----------------------------------------------------------------------

## 5. Files Used

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `issue.txt`                         Stores issue entries. New entries
                                      are appended to this file.

  `return.txt`                        Stores equipment return entries.
                                      New return entries are appended to
                                      this file.
  -----------------------------------------------------------------------

Keep these files in the program's working directory. The program should
create them when needed or report a file error if it cannot open them.

## 6. Main Features

1.  **Issue equipment:** Enter the student's name, equipment, quantity,
    and issue time. The issue is saved in `issue.txt`.
2.  **Return equipment:** Record returned equipment in `return.txt`.
3.  **Stock validation:** Reject an issue if the requested quantity is
    greater than the available stock. An exception is used to handle
    this condition.
4.  **Pending-return report:** Read the issue and return files and
    calculate the quantity still pending for each relevant
    issue/equipment record.
5.  **Availability report:** Display equipment-wise available stock.
6.  **Shared count:** Use a static member to maintain the total quantity
    of equipment currently out during the program's execution.

## 7. How to Compile and Run

Make sure a C++ compiler (such as `g++`) is installed.

### Windows (MinGW)

Open a terminal in the folder containing the source code and run:

``` bash
g++ main.cpp -o sports_register
sports_register.exe
```

### Linux / macOS

``` bash
g++ main.cpp -o sports_register
./sports_register
```

If your source file has a different name, replace `main.cpp` with that
filename.

## 8. Working of the Project

-   The user selects an operation from the console menu.
-   For an issue, the application checks available stock before saving
    the entry.
-   For a return, the application saves the returned quantity in
    `return.txt`.
-   For the pending report, the application reads both files and
    subtracts recorded returns from issued quantities.
-   The availability report displays the remaining stock for each
    equipment item.

## 9. Important Notes

-   The exact text format used in `issue.txt` and `return.txt` must be
    consistent when writing and reading records.
-   Pending quantities should be calculated by matching the correct
    issue/student/equipment records, so one student's return is not
    incorrectly counted against another student's issue.
-   A static member exists only while the program is running. To keep
    the total-out count correct after restarting the application,
    initialize or recalculate it from the saved files.
-   Update stock only after validating the requested issue or return
    quantity.

## 10. Expected Outcome

The project provides a simple file-based system for managing college
sports equipment. It helps maintain issue and return records, identify
pending returns, prevent stock over-issuing, and view equipment-wise
availability.


