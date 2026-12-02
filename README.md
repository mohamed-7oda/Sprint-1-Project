# Sprint 1 – Invoice Validation Robot

## 1. Project Overview

This project is part of Sprint 1 of the Automation & Agentic AI track.

The robot helps the Accounts Payable (AP) team at Delta Trading validate supplier invoices. Before automation, Ahmed manually checks invoices against purchase orders (POs) and enters approved invoices into the ERP system.

The robot reads invoices from Excel, applies business rules, and marks each invoice as READY or HOLD. It also provides a reason for each held invoice, helping Ahmed focus on exceptions.

The robot does not enter invoices into the ERP system. This remains a manual task.

## 2. Project Objectives

- Reduce manual invoice checking and human errors.
- Apply business rules consistently.
- Identify invoices that need further review.
- Generate an Excel report and execution logs.
- Practice UiPath automation, control flow, debugging, and Git.

## 3. Tools and Technologies

- UiPath Studio (Windows project, VB expressions)
- Microsoft Excel
- Draw.io (BPMN process maps)
- Git and GitHub
- UiPath.System.Activities
- UiPath.Excel.Activities

## 4. Business Rules

The robot checks the rules in order and stops checking the current invoice at the first failed rule.

| Rule | Condition | Status | Reason |
| --- | --- | --- | --- |
| BR-01 | PO number is empty | HOLD | Missing PO |
| BR-02 | Vendor is not approved | HOLD | Unknown vendor |
| BR-03 | Absolute difference between invoice total and PO total is greater than 2% of the PO total | HOLD | Amount differs from PO by more than 2% |
| Passed | All three rules pass | READY | Empty |

### Approved Vendors

- Nile Paper
- Cairo Office Supplies
- Delta Packaging

### Amount Validation

```vb
amountDifference = Math.Abs(invoiceTotal - poTotal)
allowedDifference = poTotal * 0.02D
```

An invoice is held when `amountDifference > allowedDifference`.

A difference of exactly 2% is accepted.

## 5. Process Maps

### As-Is Process

Ahmed receives invoices, checks the PO number, validates the vendor, compares the amounts, and enters approved invoices into the ERP system.

Invoices that fail a rule are held for review.

### To-Be Process

Ahmed prepares the invoice list and runs the robot. The robot checks the business rules, assigns a status and reason, and saves the results.

Ahmed reviews exceptions and handles ERP entry for approved invoices.

## 6. Robot Workflow

The main workflow is implemented in `Main.xaml`.

1. Read `invoices.xlsx` into a DataTable.
2. Add the Status and Reason columns.
3. Loop through invoices using For Each Row in Data Table.
4. Read the invoice information and initialize the status and reason.
5. Apply BR-01, BR-02, and BR-03 using If activities.
6. Update the invoice status and reason.
7. Count READY and HOLD invoices.
8. Log one message for each invoice.
9. Write the validated invoices to `output.xlsx`.
10. Log the final invoice counts.

## 7. Input and Output

### Input: invoices.xlsx

The input file contains the following columns:

| Column | Description |
| --- | --- |
| InvoiceNo | Unique invoice identifier |
| Vendor | Supplier name |
| PONumber | Purchase order number |
| InvoiceTotal | Invoice amount |
| POTotal | Purchase order amount |

### Output: output.xlsx

The output file contains all original invoice columns and two additional columns:

- **Status:** READY or HOLD.
- **Reason:** The first failed business rule's reason, or empty if the invoice is READY.

## 8. How to Run the Robot

1. Open UiPath Studio.
2. Open the project's `project.json` file.
3. Restore the required activity packages if necessary.
4. Make sure `invoices.xlsx` is available in the configured input folder.
5. Make sure the configured output folder exists.
6. Close `output.xlsx` if it is open.
7. Open `Main.xaml` and run the robot.
8. Open `output.xlsx` to review the results.
9. Check the Output panel in UiPath Studio for execution logs.

## 9. Test Results

The robot was successfully tested using eight sample invoices.

| Invoice | Status | Reason |
| --- | --- | --- |
| INV-101 | READY | - |
| INV-102 | HOLD | Amount differs from PO by more than 2% |
| INV-103 | HOLD | Missing PO |
| INV-104 | HOLD | Unknown vendor |
| INV-105 | READY | - |
| INV-106 | HOLD | Amount differs from PO by more than 2% |
| INV-107 | READY | - |
| INV-108 | READY | - |

### Final Execution Summary

```text
Done. Total invoices: 8 | READY: 4 | HOLD: 4
```

- Total invoices: 8
- READY invoices: 4
- HOLD invoices: 4
- Correct validation results: 8 out of 8

All eight invoices were processed successfully, and the results matched the expected results.

### Boundary Case

INV-105 has an invoice total of 7,140 and a PO total of 7,000.

The difference is 140, which is exactly 2% of the PO total.

The robot correctly marks this invoice as READY because the difference is not greater than 2%.

## 10. Debugging

The breakpoint is recommended on the `BR-01 - Check Missing PO` activity inside the invoice loop.

To debug the robot:

1. Select the activity and press F9 to add a breakpoint.
2. Start the robot in Debug mode.
3. Inspect the current invoice variables when execution pauses.
4. Continue execution and verify the status and reason.

The sprint requires debugging with at least one breakpoint.

## 11. Git Version Control

Git and GitHub are used to track project changes and support team collaboration.

The project requires at least three meaningful Git commits.

Suggested commit messages:

- Initialize invoice validation project and read input data.
- Implement invoice validation business rules.
- Add Excel output, logging and test evidence.

## 12. Project Deliverables

- As-Is BPMN process map (.drawio and PNG).
- To-Be BPMN process map (.drawio and PNG).
- Process Definition Document (PDD_v1.pdf).
- UiPath project folder.
- Input file (invoices.xlsx).
- Output file (output.xlsx).
- Execution logs and debugging evidence.
- GitHub repository link and team members.
- README.md.

## 13. Expected Benefits

- Faster invoice validation.
- Fewer human errors.
- Consistent application of business rules.
- Reduced manual workload.
- Better tracking of invoice exceptions.
- More time for Ahmed to focus on important tasks.

It improves consistency, reduces manual work, and helps Ahmed identify invoices that require attention before ERP entry.

The project demonstrates the practical use of BPMN, PDD, UiPath automation, business rules, debugging, and Git version control.
