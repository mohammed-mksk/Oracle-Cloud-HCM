# Oracle Cloud HCM

This repository contains **HCM Data Loader (HDL)** templates for Oracle Cloud HCM. Use these files to bulk-load or migrate HR data into your Oracle Fusion HCM environment.

## Repository Structure

```
HDL/
├── Workers/          # HDL files for creating new workers (employees & contingent workers)
│   ├── Worker.dat
│   ├── PersonName.dat
│   ├── PersonNationalIdentifier.dat
│   ├── PersonAddress.dat
│   ├── PersonEmail.dat
│   ├── PersonPhone.dat
│   ├── WorkRelationship.dat
│   ├── WorkTerms.dat
│   └── README.md
│
└── Assignment/       # HDL files for worker assignments
    ├── Assignment.dat
    ├── AssignmentGrade.dat
    ├── AssignmentSupervisor.dat
    ├── AssignmentWorkMeasure.dat
    └── README.md
```

## Folders

### [`HDL/Workers/`](HDL/Workers/)

Contains HDL template files for creating new worker records in Oracle Cloud HCM, including:
- Core worker biographical information
- Legal name
- National identifier (e.g., SSN)
- Home address
- Email and phone
- Employment relationship and work terms

### [`HDL/Assignment/`](HDL/Assignment/)

Contains HDL template files for creating and managing worker assignments, including:
- Assignment record (job, grade, location, department)
- Grade ladder and grade step
- Line manager relationship
- FTE and headcount work measures

## Getting Started

1. Clone this repository.
2. Open the relevant folder (`Workers` or `Assignment`).
3. Edit the `.dat` files, replacing sample values with your actual HR data.
4. Zip the `.dat` files and upload them via **My Client Groups → Data Exchange → Import and Load Data** in Oracle Cloud HCM.
5. Monitor the load status and resolve any errors reported.

Refer to each folder's `README.md` for detailed field descriptions, load order, and usage notes.

## What is HDL?

**HCM Data Loader (HDL)** is Oracle's bulk-data loading tool for Oracle Fusion HCM. It uses pipe-delimited flat files (`.dat`) to create, update, or delete HCM objects such as workers, assignments, salaries, and absences. Each file contains a `METADATA` header row followed by `DATA` rows.
