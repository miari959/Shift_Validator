# Shift Roster Validator

A Python script that processes raw HR timestamp data to validate clinical employee shifts against Spanish Labor Law (Estatuto de los Trabajadores).

## Overview
Auditing 24/7 shift schedules manually is prone to error. Standard HR software exports raw punch-clock data rather than calculated hours. This tool parses those raw timestamps, calculates time deltas across midnights, and automates the compliance check.

## Legal Logic Validated
The script checks the data against the following regulations:
* **Art. 34.3 (Jornada máxima):** Flags regular shifts exceeding the 9-hour limit.
* **Art. 34.4 (Pausas):** Flags continuous shifts over 6 hours that are missing the mandatory 15-minute break.
* **Art. 36.1 (Trabajo nocturno):** Identifies night workers (logging 3+ hours between 22:00 and 06:00) and flags shifts exceeding the 8-hour limit.

## Tech Stack
* Python 3
* Pandas (Vectorized time calculations and data processing)
* Openpyxl (Excel file handling)

## Setup and Execution
1. Clone the repository to your local machine.
2. Activate a virtual environment and install dependencies:
   ```bash
   pip install pandas openpyxl
