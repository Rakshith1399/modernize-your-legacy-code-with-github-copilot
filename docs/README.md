# Documentation

## Overview
This repository contains COBOL source code for managing student accounts and related operations. The documentation below describes each COBOL source file, key functions, and business rules.

## COBOL Source Files

$(git ls-files '*.cob' '*.cbl' | sort | while read -r file; do
  cat <<FILE
### $file
- Purpose: Describe the role of $file in the student account workflow.
- Key functions:
  - \`<primary routines / sections>\`
  - \`<secondary routines / sections>\`
- Notes: Update this section with specifics for $file.

FILE
done)

## Key Functions
- Data validation for student IDs and account status.
- Calculation of balances, fees, payments, and adjustments.
- Generation of account statements and reporting.
- Input/output handling for student records and batch processing.

## Business Rules for Student Accounts
- Each student must have a unique student ID.
- Accounts are tracked per term/semester and include tuition, fees, and payments.
- Scholarships and waivers apply before calculating the net balance.
- Overpayments are credited to future terms; underpayments may trigger holds.
- Enrollment holds are applied if the account balance exceeds allowed limits.
- Late fees are assessed based on payment dates relative to due dates.

