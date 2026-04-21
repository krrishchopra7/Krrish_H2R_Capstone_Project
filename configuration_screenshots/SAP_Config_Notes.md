# SAP H2R Configuration Reference Notes
## Krrish Chopra | Roll: 2305301

---

## 1. Organisational Management (OM)

### Transaction: PPOME
**Steps to create Org Structure:**
1. Go to PPOME → Select Plan Version 01
2. Create Root Org Unit: `Krrish Global Enterprises` (Object ID: O 50002000)
3. Create Child Org Units under each Division:
   - Corporate Functions → Finance, HR, IT, Procurement
   - Manufacturing → Plant Operations, Production Support, Quality
   - R&D → Product Development, Testing, Innovation Labs
4. Create Positions under each Org Unit
5. Assign Cost Centers via IT1008

**Key Infotypes:**
- IT1000: Object Name
- IT1001: Structural Relationship
- IT1008: Account Assignment Feature

---

## 2. Personnel Administration (PA)

### Transaction: PA40 (Hiring)
**Hiring Action Steps:**
1. Enter Personnel Number (system-generated)
2. Select Action Type: `01 – Hiring`
3. Enter Action Date (Date of Joining)
4. System triggers infotype sequence:
   - IT0000: Actions
   - IT0001: Organizational Assignment
   - IT0002: Personal Data
   - IT0007: Planned Working Time
   - IT0008: Basic Pay
   - IT0009: Bank Details

### Enterprise Structure
```
Client: 100
Company Code: KRSH
Personnel Area: 1000 (Bhubaneswar), 2000 (Delhi)
Employee Group: 1 (Active), 2 (Pensioner), 3 (External)
Employee Subgroup: U1 (Salaried), U2 (Hourly), U3 (Trainee)
```

---

## 3. Time Management (TM)

### Holiday Calendar Setup
- Transaction: SCAL
- Calendar ID: IN (India)
- Add public holidays: Republic Day (26-Jan), Independence Day (15-Aug), etc.
- Link to Factory Calendar

### Work Schedule Rule: KRSH_STD
```
Daily Working Hours: 9
Break Duration: 60 minutes
Work Start: 09:00
Work End: 18:00
Working Days: Monday to Friday
```

### Leave Quota (IT2006)
- Leave Type: 10 (Paid Leave)
- Accrual: 1 day per 20 working days
- Maximum balance: 30 days
- Carry-forward: Up to 15 days

### Absence Types (IT2001)
| Absence | Wage Type | Deduction Rule |
|---------|-----------|----------------|
| Unpaid Leave | LWP | Daily rate via T554C |
| Sick Leave | None (paid) | No deduction if within quota |
| Casual Leave | None (paid) | No deduction if within quota |

---

## 4. Payroll (PY) — Schema IN00

### Transaction: PC00_M40_CALC
**Payroll Run Steps:**
1. Set Payroll Control Record (PA03) — Lock period
2. Run simulation first: PC00_M40_CALC (Test mode)
3. Review payroll log for errors
4. Run actual payroll
5. Release Payroll
6. Bank Transfer: PC00_M40_CIPE
7. Post to Accounting: PCP0

### Key Configuration Tables
- T512W: Wage Type Valuation
- T554C: Absence Valuation
- T511: Payroll Constants (PF threshold, PT slabs)
- T7INA9: Professional Tax Slab (India)

### Indian Statutory Deductions
```
Provident Fund (PF):
  - Employee: 12% of Basic Salary
  - Employer: 12% of Basic Salary
  - Wage ceiling: Rs.15,000/month (statutory minimum basis)

Professional Tax (PT):
  - Delhi: Nil (Delhi does not levy PT)
  - Odisha (Bhubaneswar): Up to Rs.100/month (varies by slab)

TDS (Income Tax):
  - Calculated on annual taxable income
  - Spread evenly across 12 months
  - Recalculated on declarations, arrears, and regime changes
```

---

## 5. FI Integration

### Transaction: PCP0 (Post to Accounting)
**Symbolic Account Mapping:**
```
Symbolic A/c 1000 → GL 600000 (Salary Expense)
Symbolic A/c 2000 → GL 200100 (Bank Clearing)
Symbolic A/c 3000 → GL 230000 (PF Payable)
Symbolic A/c 4000 → GL 231000 (TDS Payable)
```

### Full & Final Settlement Checklist
- [ ] Resignation date entered in IT0000
- [ ] Last Working Day (LWD) confirmed
- [ ] Leave balance encashment calculated (IT2006)
- [ ] Loan recovery balance verified (IT0045)
- [ ] Notice period recovery/payment computed
- [ ] Gratuity eligibility checked (min 5 years)
- [ ] Final payslip generated
- [ ] Form-16 generated
- [ ] IT0000 status updated to '0' (Withdrawn)

---

*Configuration reference for KIIT-DU SAP Training — Capstone Project 2026*
