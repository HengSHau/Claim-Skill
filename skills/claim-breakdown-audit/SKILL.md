---
name: claim-breakdown-audit
description: Audit student assistant claim forms against the Team A or Team B salary breakdown, check that the master, breakdown and master breakdown totals tally, check shift codes and events against the calendar, and summarise how many people worked each event.
---

# Claim Breakdown Audit

## Identify the team

Take each person's team from the team list workbook, `team_list.xlsx`. It has one sheet, Team List, with columns Name, Nickname, Student ID, IC Number, Email, Team (A or B) and Notes. IC Number is blank for people who have not claimed yet; fill it in from their first claim form. It is usually in the folder above the monthly claim folders; if you cannot find it, ask the user where it is. It holds personal data, so never copy it into this plugin or any git repository.

Match each claim form to the list by IC number (claim cell E7), then confirm the name (claim cell E6). Compare IC numbers ignoring dashes, spaces and letter case; some are written without dashes, and international students have passport numbers instead. An IC number typed into a cell Excel treats as a number loses its leading 0 (for example 10203140567 for 010203-14-0567). Treat that as a match, and tell the user to format the form's IC cell as text. Where the IC number is missing on either side, match by name, ignoring case, extra spaces and the (A/V) prefix.

Once matched, the IC in the claim form's E7 must be written exactly as it is in the list, including the dashes (for example `010203-14-0567`, not `010203140567`). When a form's E7 differs from the list in any way, change it to the list's value straight away, without asking first. Format the cell as text so leading zeros stay. Differences include:

- missing dashes;
- a leading 0 lost because the cell is a number;
- stray characters such as a "/" in front;
- a different number.

The list is the reference. Afterwards, report each change with the form, the old value and the new value. List any change where the number itself was different, not just its format, separately, so the user can check that the list is right.

Fill in a missing IC or passport number yourself when the other side has it, without asking first:

- If a claim form's E7 is blank and the list has the person's number, write it into E7.
- If the list's IC Number is blank and the person's claim form has one, write it into the list.

Tell the user what you filled in, with the person and the file. If neither the form nor the list has the number, list those people and ask the user for their IC or passport numbers. Do this for the list too: name everyone whose IC Number is still blank, and say whether they claimed this month. When matching against the breakdown and master breakdown, also confirm the student ID. Report each of these and continue with the other claims:

- a person who is not on the list;
- an IC number that matches one person while the name matches another;
- a student ID that differs from the list;
- any Notes the list has for that person.

People who leave the team stay on the list with a note such as "Left on 30 Nov 2026". Their claims for work before that date are valid: audit them as usual against the team on the list, without reporting that the person has left. Report only work dated on or after the leaving date. If someone is not on the list at all, they may have left before the list was set up; say so in the report rather than treating the claim as invalid.

Also work out the team from the claim's rates as a cross-check. Read the duty code from column D and the hourly rate from column H on each populated duty row, and compare the code 1 and code 2 rates with the table below. If the rates point to a different team than the list, report it: either the form uses the wrong team's rates, or the list is out of date. Audit the claim against the team on the list and report every rate that differs from that team's rate.

For a person who is not on the list, fall back to the rates. Use only codes 1 and 2 to identify the team. If those rows conflict, have missing or unsupported rates, or there is no code 1 or 2 row, flag the claim for manual review with the row numbers and code/rate pairs, and skip that person's claim.

Ignore unused blank duty rows.

| Duty code | Duty | Team A (RM/hour) | Team B (RM/hour) |
| --- | --- | ---: | ---: |
| 1 | Operation | 6 | 5 |
| 2 | Event | 7 | 6 |
| 3 | Other / Special Task | 10 | 6 |

Team B has only two pay rates: RM 5/hour for normal operation shifts, and RM 6/hour for shifts after 6pm or on weekends.

## Check the claim month

The month and year in claim cells I8 and J8 must match the month folder being audited, and every shift date in column C must fall in that month and year. A form whose month or dates belong to another month may have been put in the wrong folder or filled in with the wrong month. Report it with the file, the I8/J8 month and the dates that do not fit, and ask the user which month it belongs to. Never leave a form out of the audit without saying so. Also report any shift dated after the day the form was last saved, because work cannot be claimed before it is done.

## Select the breakdown workbook

Use the confirmed team and claim month to select the workbook. For October 2026 the filenames are:

- Team A — Breakdown.Form_Team_A_October.2026.xlsx
- Team B — Breakdown.Form_Team_B_October.2026.xlsx

Both workbooks use the Salary sheet and the same column layout. The title in cell C1 reads "TECHNICAL ASSISTANT TOTAL WORKING HOURS BREAKDOWN FOR THE MONTH OF <MONTH> <YEAR>". The month and year in it must be the claim forms' month and year (claim cells I8 and J8), not one left over from the template such as APRIL. Report a title whose month or year differs, with the corrected title. Match the claim name in E6 against column C, allowing for the breakdown's (A/V) prefix. The claim IC number is in E7. Breakdown column D holds the student ID. Report missing or ambiguous workbook or name matches and continue with the other claims. Report anyone who appears in the other team's breakdown or master instead of, or as well as, their own team's.

## Reconcile hours and pay

| Claim cell | Meaning | Team A Salary column | Team B Salary column |
| --- | --- | --- | --- |
| Q11 | Code 1 hours | K (RM 6) | K (RM 5) |
| Q12 | Code 2 hours | M (RM 7) | L (RM 6) |
| Q13 | Code 3 hours | L (RM 10) | M (RM 6) |
| Q14 | Total hours | P | P |
| R14 | Total pay | Q | Q |

In the Team B breakdown both L and M are paid RM 6/hour: check that the L and M headers say RM 6 and that column Q multiplies both by 6. A Team B M column headed or paid at RM 7 is a template error; report it with the RM difference for anyone who has code 3 hours.

The claim form's bottom totals must match its summary: I66 (total hours) must equal Q14, and J66 (total pay) must equal R14. Report a blank, typed or different I66 or J66 with both values. Recommend `=Q14` in I66 and `=R14` in J66; some forms still have the duty-row formulas copied into row 66, which leaves them blank.

Treat blank Q11–Q13 duty-hour cells as zero. Keep code 1, code 2 and code 3 hours in their separate categories for each team, including Team B's code 2 and code 3 hours even though both are paid RM 6/hour. Calculate expected pay using the team's rates above. Check the rates on populated duty rows, the category hours, and the hours and pay totals. Verify Q14 sums Q11:Q13 and R14 sums R11:R13.

Check the multipliers in the claim form's summary formulas as well as its values. R11, R12 and R13 must multiply Q11, Q12 and Q13 by the team's code 1, code 2 and code 3 rates: ×6, ×7 and ×10 for Team A, and ×5, ×6 and ×6 for Team B. A Team B form copied from the Team A template still multiplies by 7 and 10. Report every wrong multiplier, even when that code has no hours this month, because it will overpay as soon as it does.

The same Team A rates can also be left in two other places on a Team B form, so check them too:

- **Rate formula in column H.** Each duty row's H formula picks the rate from the code in column D, for example `=IF(D11=1,5,IF(D11=2,6,IF(D11=3,6,…)))` for Team B. Check the formula on every duty row (11 to 65), not only the rows in use, and report a formula that gives a rate other than the team's for any code. A Team B form copied from Team A gives 7 for code 2 and 10 for code 3.
- **Rate labels in O11 to O13.** The duty code descriptions state the hourly rate, for example "OTHER (Special Task/Sunday Shift) RM10 / HOUR RATE" in O13. Each label must state the team's rate for that code. Report a label with another team's rate, with the corrected wording.

When you fix a form, fix all of these together: the H formulas, R11 to R13, and the O11 to O13 labels. Then recalculate and check that R14 and J66 still show the rounded total.

Before saving a form or workbook, check that nobody has it open: look for an Excel lock file (`~$` followed by the file name) in the same folder. Excel cannot save over a file that someone else has open, and when it is driven by a script with alerts turned off the save can fail without an error. If the file is open, ask the user to close it first. After saving, reopen the file read-only and confirm the changed cells, then report any file that did not save.

Inspect the Salary sheet formulas as well as the values. Column P should sum columns I, K, L, M, and N on the same row. Flag hardcoded totals and blank rows with calculated zeroes or unlinked amounts. Verify that column Q applies the appropriate team rates. Report exact hour and RM differences and list claims skipped for manual review separately.

### Round each person's pay to whole ringgit (from November 2026)

From the November 2026 claims onwards, each person's total pay for the month is rounded to whole ringgit so that nobody is paid in coins:

- RM 0.01 to RM 0.49 of cents rounds down. For example, RM 152.25 becomes RM 152.00.
- RM 0.50 to RM 0.99 of cents rounds up. For example, RM 87.50 becomes RM 88.00.

Round only the person's monthly total, not each shift row or duty code: the hours, the code 1/2/3 subtotals (R11–R13) and the master's per-shift amounts (column M) keep their cents. Work out the exact total to the cent first, then round, so that a total such as 2.4999999 from Excel's floating point is treated as RM 2.50 and rounded up.

The rounded amount is the one paid, so it must appear in:

- the claim form total pay, R14 and J66;
- the breakdown column Q;
- the master's per-person subtotal in column O;
- the master breakdown column G, the TOTAL row and the RM amount in the filename.

The month's grand totals are the sum of the rounded per-person amounts, not the rounded sum of the exact amounts. Every grand total is therefore a whole number.

For November 2026 and later, report every per-person total that still has cents, or that is rounded the wrong way, with the file, cell, the amount shown, the correct rounded amount and the difference. Also report a total that is rounded but by a typed number instead of a formula. Recommend formulas such as `=ROUND(SUM(R11:R13),0)` for R14 and wrapping the breakdown Q formula in `ROUND(…,0)`. Excel's ROUND rounds RM x.50 up, which matches the rule.

Check the formulas in every claim form, not only the totals that show cents. R14 must be `=ROUND(SUM(R11:R13),0)` and J66 must be `=R14`. A form whose R14 is still `=SUM(R11:R13)`, or whose J66 adds up the duty rows itself, may show a whole number this month by chance but will show cents as soon as the hours change. List these forms separately from those that already show cents, and offer to fix them all in one go. Do not round, and do not report cents, for October 2026 and earlier.

## Tally the master, breakdown and master breakdown

Check that the month's totals agree across the three files. There is one master for the whole month, combining Team A and Team B, with everyone in A–Z order and each shift paid at its own team's rate. The breakdown is still one file per team, so add the Team A and Team B breakdowns together. If a month has separate Team A and Team B masters (as in September 2026), add them together, and recommend combining them into one master.

| File | Layout | Per person | Grand total |
| --- | --- | --- | --- |
| Master (one for all teams) | One row per shift; column A holds the name; column L is the rate for that person's team | Hours = sum of J, RM = sum of M over that person's rows; column O shows the subtotal on each person's last row | Column M on the row after the last shift |
| Breakdown (one per team) | Salary sheet, one row per person; column C holds the name with an (A/V) prefix | Hours in P, RM in Q, student ID in D | Q on the "Total Amount (RM)" row; P on the "Total Hours" row |
| Master breakdown (`1 <Month>- AV - RM <total>.xlsx`, one for all teams) | SUMMARY sheet, one row per person; column B holds the name with an (A/V) prefix | RM in G, student ID (TP number) in C | G on the TOTAL row, plus the RM amount in the filename |

For each person, verify that:

- the master RM, the breakdown Q and the master breakdown G are equal. From November 2026, compare the rounded amount: the master's sum of column M for the person, rounded as described in "Round each person's pay", must equal the master's column O subtotal, the breakdown Q and the master breakdown G;
- the master hours equal the breakdown P, and also the breakdown K + L + M + N;
- the breakdown student ID (D) matches the master breakdown TP number (C).

For the whole month, verify that:

- the master grand total equals the sum of the column O subtotals (from November 2026, the sum of the rounded subtotals, so the master grand total must add up column O rather than column M);
- the master grand total, the breakdown "Total Amount (RM)", the master breakdown TOTAL and the filename amount are all equal;
- the breakdown "Total Hours" equals the master's total hours.

Report anyone who appears in one file but not another. The breakdown and master breakdown list only people who are paid that month: report every person row whose amount (breakdown Q, master breakdown G) is zero or blank, so it can be deleted. Unused blank template rows with no name are not reported.

Every person row in the breakdown must be visible and look like the rows around it: the same row height and the same cell formats (font, number format, borders). The template's spare rows can be hidden, shorter or bordered differently, so a person added to a spare row can end up hidden or squashed. Report each person row that is hidden or differs, with the row, the name and what differs. When you add a person to a spare row yourself, give it the height and formats of a normal person row.

List people in A–Z order of name, ignoring the (A/V) prefix and letter case:

- the breakdown: Salary sheet rows by column C;
- the master: each person's block of rows by column A, with that person's shifts in date and time order inside the block;
- the master breakdown: SUMMARY sheet rows by column B, with the running number in column A still counting 1, 2, 3 from the top.

Report anyone out of order, with the row and the name that should come before or after them. For example, a name starting "Is…" placed before one starting "Ht…" is out of order. Flag P or Q cells that hold typed numbers instead of formulas even when they currently match, because they break as soon as that person works. Report each mismatch with the file, cell, both values and the difference.

## Check shifts against date, time and the event calendar

Check each shift's code against its date and times. A shift that starts on a Saturday or Sunday is code 3. A weekday shift that starts at 18:00 or later is code 2, and a weekday shift that ends by 18:00 is code 1. On a weekday, work before 18:00 is always code 1, whatever it is: an event, a rehearsal or maintenance. Report a weekday code 2 or code 3 row before 18:00 with the RM overpaid. Weekends stay code 3 all day. Report any shift whose code does not fit, with the row, date, times, remark and the RM difference.

The remark (column K) on a code 2 or code 3 row must be the name of the event worked, as written in the calendar. A code 2 or code 3 row whose remark is Standby, Morning duty or blank is wrong even when the date and time fit the code.

The remark is the calendar's event name and nothing else:

- No role or job: remove words such as PIC, FOH, FOH Crew, Stagecrew or Standby. "Tales Of Archipelago 2026 Stagecrew & PIC" becomes "Tales of Archipelago", and "Graduation Standby" becomes "Graduation November 2026".
- A rehearsal, setup or audition keeps that word only when the calendar's entry for that day uses it, for example "Graduation November 2026 Setup". When the calendar lists only the rehearsal that day, the remark is the rehearsal, and when it lists only the event, the remark is the event.
- Spelling, spacing, capitals and the year are as in the calendar, for example "IBOH 2026" not "IBOH2026", and "Graduation November 2026" not "Graduation Novermber 2026" or "Graduation November 2027".
- Several events on one row are separated by commas, not " / " or "&".

Report every remark that differs, with the form, row, date, remark and the calendar name. Offer to rewrite the remarks in the claim forms. Where the row's date and time fit more than one calendar event, or none, show the candidates and ask instead of choosing.

Standby alone is never a valid remark on a code 2 or code 3 row, on a weekday evening or at the weekend, even with Office as the location. Only code 1 rows may say Standby. Report every code 2 or code 3 Standby row. The person was on standby for an event, so suggest the calendar event running at that date and time, for example "Graduation November 2026" for Standby on the graduation Saturday. If no event is running then, the row may be code 1 work or not claimable, so ask the user. Report any part of the row that falls outside the event's calendar hours, for example a row from 18:00 to 19:00 when the event ends at 18:00.

Weekend maintenance is allowed as code 3 with a Maintenance remark (including "Testing & Maintenance"). Do not report it as an error. List it in a separate **Maintenance to verify** section, so admin can contact the person for proof. Give the person, row, date, times, hours, RM and remark, and any calendar events that day. Maintenance on a weekday before 18:00 is simply code 1. Report it with the row, date, times and remark, and list the calendar events on that day and time as the likely names. Code 1 rows may say Standby or Morning duty.

From September 2026, code 1 runs only until 18:00.

A person who works a code 1 duty up to 18:00 must take a 30-minute break before starting code 2. Their code 2 duty can start at 18:30 at the earliest, and 18:00–18:30 is not claimed. A person who did no duty before 18:00 that day may start code 2 at 18:00. Report a code 2 row that starts before 18:30 straight after a code 1 row ending at 18:00. Give the row, the date, the times, the correct start of 18:30, and the RM overpaid for the half hour.

A weekday shift that starts before 18:00 and ends after 18:00 must be split into two rows: code 1 up to 18:00, then code 2 from 18:30. For example, Wednesday 17:00 to 01:00 is claimed as two rows:

- 17:00–18:00 code 1 (1 hour);
- 18:30–01:00 code 2 (6.5 hours).

Report a single row that crosses 18:00, whatever code it uses, with the two rows it should be and the RM difference. For Team A, 17:00–01:00 claimed as one code 1 row is RM 48 (8 × 6). Split correctly, it is RM 51.50 (1 × 6 + 6.5 × 7).

For August 2026 and earlier, do not split. A weekday shift that started before 18:00 was code 1 for its whole length (for example Standby 14:00–18:30), so do not report those rows.

### Breaks

Everyone must take a break of at least 30 minutes after every 6 hours of continuous work. This rule has applied for a long time, so check it in every month, including past months. For each person and day, join rows that follow each other with a gap of less than 30 minutes, including a shift that runs past midnight. Report any stretch longer than 6 hours, with the rows, the times, the length of the stretch and where the 30-minute break should be. Exactly 6 hours is allowed. For example, 08:00–14:00 then 14:30–19:30 is fine; 08:00–14:00 then 14:15–19:30, or one row of 18:00–01:00, is not. The break is not claimed, so the hours on either side of it are claimed as separate rows.

### Location (column L)

Write every place in full, as people on campus would read it:

- Auditoriums are "Auditorium 1" to "Auditorium 7". Report short forms such as "Audi 1", "Aud 1", "A1" or "Auditorium1".
- Classrooms use the full room code block-floor-room, with two-digit floor and room numbers, for example "B-01-01" or "A-06-04". Report short forms such as "B11", "B-1-1", "B1-1" or "B0101".
- Other places use their full name, for example "Office", "Atrium", "Exam Hall", "Storeroom level 6", "PG Lounge Level 3".
- A row with several places separates them with commas, and each one must be in full.

Report each short form with the row and the full name it should be. If you cannot tell which room is meant, ask the user rather than guessing.

Morning duty is done around the campus, not in the office:

- A row whose remark is "Morning duty" alone must not have "Office" in its location.
- A row whose remark is "Morning duty & Standby" must have "Office" in its location, because the standby part is done in the office. For example "…, Cafeteria, Fine Dinning, Exam Hall & Office".

Report any row that breaks either rule, with the row, remark and location.

### Overnight shifts

A shift whose time out is earlier than its time in ran past midnight. For example, 22:00 to 01:00 is 3 hours.

- **Rate:** crossing midnight does not change the code; the day the shift (or its post-18:00 part) starts decides it. Friday 22:00 to Saturday 01:00 is all code 2, and Sunday 22:00 to Monday 01:00 is all code 3. Crossing 18:00 on a weekday does change the code, so split the row at 18:00 as described above. Friday 17:00 to Saturday 01:00 is 17:00–18:00 code 1, then 18:30–01:00 code 2 after the 30-minute break.
- **Claim form:** one row, dated the start day, with the real time in and time out. The form's hours formula in column I only handles shifts that end between 00:00 and 00:59; a shift ending at 01:00 or later shows negative hours and negative pay. Report every row with zero or negative hours, or hours that differ from (time out − time in), adding 24 hours when the time out is earlier. Give the correct hours and RM. Recommend replacing the column I formula with `=IF(G11<>"",ROUND(MOD(G11-F11,1)*24,2),"")`, copied down.
- **Master:** the check-in date is the start day, and the check-out date (columns F–H) must be the next day. The month and year move on as well when the shift starts on the last day of the month. A check-out date equal to the check-in date gives negative hours in column J. Report it.
- **Master time cells:** keep the time cells (E and I) as text such as "10:00 PM". If a time is typed as a real Excel time, the column L rate formula shows #VALUE!. Report any #VALUE! or other error in J, L or M.

The month folder may hold the sound engineer's calendar export, for example `Calender\October Calender.pdf`. Each event has a title, a line such as `Sat 2026-10-24 8:30 - 17:00`, and a Location. Each claim form row describes the work in column K (Remarks) and the venue in column L (Location).

1. Treat Standby, Morning duty, Morning duty & Standby, Maintenance and Testing & Maintenance as routine duties, not events.
2. A remark that lists several events separated by commas counts the person towards each event.
3. Rehearsal, 2nd Rehearsal, Setup, Dismantle and Audition belong to the event named before them. Merge spelling and capitalisation variants and names joined by " / " (for example "Club Remix Night / Night Remix Party" and "Night Remix Party").
4. Match each event to the calendar by its wording, preferring the calendar entry closest in date. Do not match on generic words alone, such as "Workshop" or "Media Shooting".
5. Report:
   - an event shift on a day the calendar does not list that event;
   - a rehearsal, setup or audition that is not within 7 days before the event.
6. Report every code 2 or code 3 event that cannot be matched to a calendar event, because these remarks must use the calendar's event name. Show the closest calendar events on that day as suggestions. If the event really happened but is missing from the calendar (evening student and club events often are), the user confirms it.

Then summarise the month's events:

- **Events:** event name, number of people, their names, shifts, total hours claimed by everyone on that event (not the length of the event), days worked, codes used, and the calendar date, time and location.
- **By day:** each event and stage (event, rehearsal, setup, audition) per date, with the number of people, names, total hours claimed and shift times.
- **Routine duty:** people, shifts, hours and codes for each routine duty.
- **Checks:** everything reported above.
- **Maintenance to verify:** every weekend maintenance row, for admin to ask the person for proof.
- **Calendar not claimed:** calendar events nobody's remark mentions, for information only.

Offer to save the summary as an Excel workbook in the month folder.
