# Assignment HDL Files

This folder contains **HCM Data Loader (HDL)** template files for creating and updating worker assignments in Oracle Cloud HCM.

## File Overview

| File | Object | Purpose |
|------|--------|---------|
| `Assignment.dat` | `Assignment` | Core assignment record (job, grade, location, department, business unit) |
| `AssignmentGrade.dat` | `AssignmentGrade` | Grade ladder and grade step information for the assignment |
| `AssignmentSupervisor.dat` | `AssignmentSupervisor` | Line manager / supervisor relationship for the assignment |
| `AssignmentWorkMeasure.dat` | `AssignmentWorkMeasure` | FTE (Full-Time Equivalent) and Headcount values |

## Load Order

HDL objects must be loaded in dependency order. The `Assignment` object depends on `WorkTerms` (from the Workers folder), so load the Workers files first if creating new workers.

1. *(Workers folder files first, if creating new workers)*
2. `Assignment.dat`
3. `AssignmentGrade.dat`
4. `AssignmentSupervisor.dat`
5. `AssignmentWorkMeasure.dat`

## HDL File Format

Each `.dat` file follows the standard HDL format:

```
METADATA|ObjectName|Field1|Field2|...
DATA|ObjectName|Value1|Value2|...
```

- **METADATA** row – declares the object name and the ordered list of attributes.
- **DATA** rows – one row per record; values are pipe-delimited and must match the order declared in METADATA.
- Empty fields are represented by two consecutive pipes `||`.
- Use `4712-12-31` as the end date to represent "no end date" (open-ended).

## Assignment Types

| Code | Description |
|------|-------------|
| `E` | Employee Assignment |
| `C` | Contingent Worker Assignment |

## Assignment Status Codes

| Code | Description |
|------|-------------|
| `ACTIVE_PROCESS` | Active assignment |
| `INACTIVE_PROCESS` | Inactive / suspended assignment |
| `TERM_PROCESS` | Terminated assignment |

## Work Measure Units

| Unit | Description |
|------|-------------|
| `FTE` | Full-Time Equivalent (e.g., 1 = full-time, 0.5 = half-time) |
| `HEAD` | Headcount (typically 1 per active assignment) |

## Manager Types

| Code | Description |
|------|-------------|
| `LINE_MANAGER` | Direct line manager |
| `MATRIX_MANAGER` | Secondary / dotted-line manager |
| `PROJECT_MANAGER` | Project manager |

## How to Upload

1. Package all required `.dat` files into a single `.zip` archive.
2. Log in to Oracle Fusion HCM as an administrator.
3. Navigate to: **My Client Groups → Data Exchange → Import and Load Data**.
4. Upload the `.zip` file and submit the load process.
5. Monitor the process in **Import and Load Data** to check for errors.

## Sample Data

The sample data assigns three workers (matching the Workers folder sample data):

| AssignmentNumber | Worker | Job Code | Grade | Location | Department |
|-----------------|--------|---------|-------|----------|-----------|
| E-EMP001 | John Smith (EMP001) | IT_ANALYST | G05 | NEW_YORK_HQ | IT Department |
| E-EMP002 | Sarah Johnson (EMP002) | HR_SPECIALIST | G04 | CHICAGO_OFF | HR Department |
| C-EMP003 | David Williams (EMP003) | CONSULTANT | G06 | LA_OFFICE | Finance Department |

> **Note:** Replace all sample values (job codes, grade codes, location codes, manager person numbers, etc.) with values that exist in your Oracle Cloud HCM instance before loading.
