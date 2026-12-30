# Flutter Internship Task 01 – Job Navigation Design

## 1. Project Overview

This project documents the navigation design for a Job Management application. It defines the navigation flow between the Job List, Job Details and Job Completion screens.

The project also includes sample input data and a validation document covering three test scenarios.

## 2. Tools Used

- **diagrams.net (Draw.io):** Used to create the application navigation map.
- **Microsoft Excel:** Used to create and view sample CSV input files and the validation template.
- **CSV:** Used to store sample job records and validation results.

## 3. Project Structure

```text
Flutter_Internship_Task01/
│
├── input/
│   ├── practice-data.csv
│   ├── empty-input.csv
│   └── invalid-status.csv
│
├── output/
│   ├── navigation-map.drawio
│   └── navigation-map(1).png
│
├── validation/
│   ├── validation-template.csv
│   └── evidence/
│       ├── NormalInput.drawio
│       ├── MissingInput.drawio
│       └── ConstraintViolation.drawio
│
└── README.md
```

## 4. Navigation Design

The navigation map defines three screens:

1. **Job List Screen**
   - Route: `/jobs`
   - Displays available job records.
   - Provides an empty-state message when no jobs are available.

2. **Job Details Screen**
   - Route: `/jobs/:job_id`
   - Displays Job ID, Service, Slot, Status and Technician.
   - Provides navigation to the Job Completion screen.

3. **Job Completion Screen**
   - Route: `/jobs/:job_id/complete`
   - Provides options to confirm or cancel job completion.

The navigation map also documents the expected navigation paths between these screens.

## 5. Validation Test Cases

Three test scenarios are documented in `validation-template.csv`.

### T01 – Normal Input
- Input: `practice-data.csv`
- Expected result: Display the available job records and allow navigation to the selected job's details and completion screen.
- Evidence: `T01_normal_input.png`

### T02 – Empty Input
- Input: `empty-input.csv`
- Expected result: Display "No jobs available" when there are no job records.
- Evidence: `T02_empty_input.png`

### T03 – Constraint Violation
- Input: `invalid-status.csv`
- Expected result: Reject a job record containing a value that violates the defined data constraints, such as an invalid job status.
- Evidence: `T03_invalid_status.png`

## 6. Assumptions

- Each job record contains Job ID, Service, Slot, Status and Technician fields.
- Job IDs must be unique and non-empty.
- Job status must belong to the permitted set of status values.
- Job records used for testing are synthetic sample data.
- The navigation map represents the intended application behaviour.

## 7. Steps to Review

1. Open `output/navigation-map.drawio` using diagrams.net to view or edit the navigation design.
2. Open `output/navigation-map.png` to view the exported navigation map.
3. Review the CSV files inside the `input` folder to understand the three test scenarios.
4. Open `validation/validation-template.csv` to review the expected results, observations and test statuses.
5. Refer to the screenshots inside `validation/evidence/` for supporting evidence of the test inputs.

## 8. Limitations

- This submission focuses on navigation design and validation documentation.
- A functional Flutter application and backend have not been implemented.
- The test cases are documented design-level checks and do not represent automated or runtime execution.
- The validation results do not establish that the application actually processes or rejects the input records.
- No production data, credentials or external services are used.

## 9. Conclusion

This project documents the proposed navigation flow for a Job Management application and provides three validation scenarios covering normal input, empty input and constraint violations. The navigation map, sample input files and validation documentation are provided for review and reproducibility.
