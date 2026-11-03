# Claim Breakdown Audit Skill Guide

A reference guide and skill specification for auditing, reconciling, and cross-referencing individual student assistant claim forms against master monthly breakdown workbooks.

## 1. Overview & Cell Mapping Reference

### Individual Claim Form (`Name_Claim Form_Month Year.xlsx`)

| Cell | Description | Rate / Unit | 
| ----- | ----- | ----- | 
| **E6** | Assistant Full Name | Text | 
| **E7** | IC Number | Text | 
| **Q11** | Operation Duty (Code 1) | RM 6.00 / hour | 
| **Q12** | Event Duty (Code 2) | RM 7.00 / hour | 
| **Q13** | Other Duty / Special Task (Code 3) | RM 10.00 / hour | 
| **Q14** | Total Claimed Hours | Hours (`=SUM(Q11:Q13)`) | 
| **R14** | Total Claimed Pay | RM (`=SUM(R11:R13)`) | 

*Rule*: If any duty cell (Q11, Q12, Q13) is blank or null, evaluate it as `0`.

### Master Breakdown Form (`Breakdown Form_Month Year.xlsx` - `Salary` Sheet)

| Column | Header / Description | Rate / Note | 
| ----- | ----- | ----- | 
| **Col C** | Full Name | Formatted as `(A/V) Name` | 
| **Col D** | Student ID | E.g. `TP076360` | 
| **Col K** | Others - RM 6 / Hour | Corresponds to **Operation Duty** (`Q11`) | 
| **Col L** | Others - RM 10 / Hour | Corresponds to **Other Duty** (`Q13`) | 
| **Col M** | Others - RM 7 / Hour | Corresponds to **Event Duty** (`Q12`) | 
| **Col P** | Grand Total (Hours) | Expected formula: `=SUM(I# + K# + L# + M# + N#)` | 
| **Col Q** | Grand Total (RM) | Calculated total pay based on hourly rate multipliers | 

*Note on Column Positioning*: In the breakdown sheet, Column L (RM 10/hr) precedes Column M (RM 7/hr). Take care not to invert Event and Other duty hours.

## 2. Standard Audit Workflow

```
[ Individual Claim Form ]                    [ Master Breakdown Form ]
  E6 (Name)           ────── match ───────>   Column C (Name)
  Q11 (Op Duty, RM6)  ────── match ───────>   Column K (RM 6/hr)
  Q12 (Ev Duty, RM7)  ────── match ───────>   Column M (RM 7/hr)
  Q13 (Oth Duty,RM10) ────── match ───────>   Column L (RM 10/hr)
  Q14 (Total Hours)   ────── match ───────>   Column P (Total Hours)
  R14 (Total Pay)     ────── match ───────>   Column Q (Total RM)

```

### Verification Steps

1. **Name Matching**: Match the assistant's name from `E6` of the claim form against `Column C` in the breakdown form.

2. **Category Reconciliation**:

   * Check `Q11` against `Column K` (RM 6/hr rate).

   * Check `Q12` against `Column M` (RM 7/hr rate).

   * Check `Q13` against `Column L` (RM 10/hr rate).

3. **Total Reconciliation**:

   * Verify `Q14` matches `Column P`.

   * Verify `R14` matches `Column Q`.

4. **Formula & Anomaly Inspection**:

   * Load the breakdown workbook with `data_only=False` to verify that `Column P` contains the proper `=SUM(...)` formula and is not overwritten with hardcoded zero or static text.

   * Scan for blank rows that retain calculated zeroes or unlinked amounts.

   * Calculate exact variance (e.g., -1 hour in Col K = -RM 6.00 in Col Q).

## 3. Python Verification Script Template

```
import openpyxl

def audit_claim(claim_path, breakdown_path):
    # Load claim form
    wb_claim = openpyxl.load_workbook(claim_path, data_only=True)
    ws_claim = wb_claim.active
    name = ws_claim['E6'].value.strip()
    op_duty = ws_claim['Q11'].value or 0
    ev_duty = ws_claim['Q12'].value or 0
    oth_duty = ws_claim['Q13'].value or 0
    total_hrs = ws_claim['Q14'].value or 0
    total_pay = ws_claim['R14'].value or 0

    # Load breakdown form
    wb_bd = openpyxl.load_workbook(breakdown_path, data_only=True)
    ws_bd = wb_bd['Salary']
    
    # Also load formulas
    wb_bd_f = openpyxl.load_workbook(breakdown_path, data_only=False)
    ws_bd_f = wb_bd_f['Salary']

    matched = False
    for r in range(4, ws_bd.max_row + 1):
        c_name = str(ws_bd.cell(r, 3).value or '')
        if name.lower() in c_name.lower():
            matched = True
            bd_k = ws_bd.cell(r, 11).value or 0
            bd_l = ws_bd.cell(r, 12).value or 0
            bd_m = ws_bd.cell(r, 13).value or 0
            bd_p = ws_bd.cell(r, 16).value or 0
            bd_q = ws_bd.cell(r, 17).value or 0
            bd_p_formula = ws_bd_f.cell(r, 16).value

            print(f"Auditing: {name} (Row {r})")
            print(f"  Operation Duty: Claim={op_duty} | Breakdown={bd_k} -> {'OK' if op_duty == bd_k else 'MISMATCH'}")
            print(f"  Event Duty:     Claim={ev_duty} | Breakdown={bd_m} -> {'OK' if ev_duty == bd_m else 'MISMATCH'}")
            print(f"  Other Duty:     Claim={oth_duty} | Breakdown={bd_l} -> {'OK' if oth_duty == bd_l else 'MISMATCH'}")
            print(f"  Total Hours:    Claim={total_hrs} | Breakdown={bd_p} -> {'OK' if total_hrs == bd_p else 'MISMATCH'}")
            print(f"  Total Pay (RM): Claim={total_pay} | Breakdown={bd_q} -> {'OK' if total_pay == bd_q else 'MISMATCH'}")
            if bd_p_formula == 0:
                print(f"  WARNING: Column P formula is overwritten with hardcoded 0 in row {r}!")
            break

    if not matched:
        print(f"Error: {name} not found in breakdown sheet.")

```