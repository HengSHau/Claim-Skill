---
name: claim-breakdown-audit
description: Audit student assistant claim forms against the corresponding Team A or Team B monthly salary breakdown workbook.
---

# Claim Breakdown Audit

## Identify the team

Read the duty code from column D and the hourly rate from column H on the same duty row of each individual claim form.

| Duty code | Duty | Team A (RM/hour) | Team B (RM/hour) |
| --- | --- | ---: | ---: |
| 1 | Operation | 6 | 5 |
| 2 | Event | 7 | 6 |
| 3 | Other / Special Task | 10 | 6 |

Use only codes 1 and 2 to identify the team. Ignore unused blank duty rows. If populated code 1 or 2 rows give conflicting team signals or have missing or unsupported rates, or if there is no usable code 1 or 2 evidence, flag the claim for manual review. Report the relevant row numbers and code/rate pairs, skip that person's claim, and continue with the remaining claims.

## Select the breakdown workbook

Use the confirmed team and claim month to select the workbook. For October 2026 the filenames are:

- Team A — Breakdown.Form_Team_A_October.2026.xlsx
- Team B — Breakdown.Form_Team_B_October.2026.xlsx

Both workbooks use the Salary sheet and the same column layout. Match the claim name in E6 against column C, allowing for the breakdown's (A/V) prefix. The claim IC number is in E7. Breakdown column D holds the student ID. Report missing or ambiguous workbook or name matches and continue with the other claims.

## Reconcile hours and pay

| Claim cell | Meaning | Salary column |
| --- | --- | --- |
| Q11 | Code 1 hours | K |
| Q12 | Code 2 hours | M |
| Q13 | Code 3 hours | L |
| Q14 | Total hours | P |
| R14 | Total pay | Q |

Treat blank Q11–Q13 duty-hour cells as zero. Keep code 2 and code 3 hours in their separate categories for Team B even though both rates are RM 6/hour. Calculate expected pay using the team's rates above. Check the rates on populated duty rows, the category hours, and the hours and pay totals. Verify Q14 sums Q11:Q13 and R14 sums R11:R13.

Inspect the Salary sheet formulas as well as the values. Column P should sum columns I, K, L, M, and N on the same row. Flag hardcoded totals and blank rows with calculated zeroes or unlinked amounts. Verify that column Q applies the appropriate team rates. Report exact hour and RM differences and list claims skipped for manual review separately.
