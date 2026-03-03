# Workers HDL Files

This folder contains **HCM Data Loader (HDL)** template files for creating new workers in Oracle Cloud HCM.

## File Overview

| File | Object | Purpose |
|------|--------|---------|
| `Worker.dat` | `Worker` | Core worker biographical record (person number, date of birth, country of birth) |
| `PersonName.dat` | `PersonName` | Legal name (first, middle, last), title, and display name |
| `PersonNationalIdentifier.dat` | `PersonNationalIdentifier` | National identifier such as SSN (US) or NI number (UK) |
| `PersonAddress.dat` | `PersonAddress` | Home or work postal address |
| `PersonEmail.dat` | `PersonEmail` | Work or personal email address |
| `PersonPhone.dat` | `PersonPhone` | Work or personal phone number |
| `WorkRelationship.dat` | `WorkRelationship` | Employment relationship with a legal employer (employee or contingent worker) |
| `WorkTerms.dat` | `WorkTerms` | Work terms record linking the worker to a payroll and business unit |

## Load Order

HDL objects must be loaded in dependency order. Load these files in the sequence below:

1. `Worker.dat`
2. `PersonName.dat`
3. `PersonNationalIdentifier.dat`
4. `PersonAddress.dat`
5. `PersonEmail.dat`
6. `PersonPhone.dat`
7. `WorkRelationship.dat`
8. `WorkTerms.dat`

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

## Worker Types

| Code | Description |
|------|-------------|
| `E` | Employee |
| `C` | Contingent Worker |

## How to Upload

1. Package all required `.dat` files into a single `.zip` archive.
2. Log in to Oracle Fusion HCM as an administrator.
3. Navigate to: **My Client Groups → Data Exchange → Import and Load Data**.
4. Upload the `.zip` file and submit the load process.
5. Monitor the process in **Import and Load Data** to check for errors.

## Sample Data

The sample data uses three workers:

| PersonNumber | Name | Start Date | Worker Type |
|-------------|------|-----------|-------------|
| EMP001 | John Michael Smith | 2024-01-15 | Employee |
| EMP002 | Sarah Anne Johnson | 2024-02-01 | Employee |
| EMP003 | David James Williams | 2024-03-10 | Contingent Worker |

> **Note:** Replace all sample values (names, national identifiers, addresses, etc.) with real data before loading into a production environment. Never load real Social Security Numbers or other sensitive data into non-production environments.
