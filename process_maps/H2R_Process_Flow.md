# SAP Hire-to-Retire (H2R) — End-to-End Process Flow
## Krrish Global Enterprises | Krrish Chopra | Roll: 2305301

---

## H2R Process Overview

```
RECRUIT → HIRE → ONBOARD → ACTIVE SERVICE → EXIT → RETIRE
   |         |        |            |              |
  JD      PA40     IT0001-      Transfers     PA40      
 posted   Action   IT0009      Promotions    Action
                  configured    Pay Rev.    (Leaving)
                                Leaves
```

---

## Phase 1: Recruitment to Hire

**Trigger:** Approved headcount requisition from business unit

**Steps:**
1. Job requisition raised in Org Management (OM)
2. Position created/activated in PPOME
3. Candidate selected externally
4. **PA40 – Hiring Action** initiated:
   - Action type: `01 – Hiring`
   - Date of Joining entered
   - Infotype sequence executed (IT0000 → IT0001 → IT0002 → IT0007 → IT0008 → IT0009)
5. Employee number generated (system)
6. Org assignment confirmed (company code, personnel area, org unit, position)

**Output:** Active employee record in SAP; payroll eligibility activated

---

## Phase 2: Active Service Events

### 2a. Transfer
- **Transaction:** PA40, Action Type: `10 – Transfer`
- Update IT0001 (new org unit, position, cost center)
- New work schedule assigned if location changes
- Payroll area may change; retro calculation triggered if backdated

### 2b. Promotion
- **Transaction:** PA40, Action Type: `12 – Promotion`
- Update IT0001 (new position, grade)
- Update IT0008 (new salary, wage type)
- If backdated → Retroactive accounting triggers arrear wage type 4100

### 2c. Salary Revision
- **Transaction:** PA30 → IT0008
- New wage type amount entered with validity date
- If effective in prior period → schema IN00 triggers retro run

### 2d. Leave Application
- Employee applies via ESS (Self-Service)
- Manager approves via MSS
- Absence recorded in IT2001
- TM evaluates against IT2006 quota
- Unpaid leave → LWP deduction in next payroll

---

## Phase 3: Monthly Payroll Cycle

```
Step 1: Lock Payroll Period     →  PA03 (Set to "Start Payroll")
Step 2: Run Payroll Simulation  →  PC00_M40_CALC (Test=X)
Step 3: Review Logs & Errors    →  Fix master data issues
Step 4: Run Actual Payroll      →  PC00_M40_CALC (Live)
Step 5: Release Results         →  PA03 (Set to "Release")
Step 6: Bank Transfer File      →  PC00_M40_CIPE
Step 7: Post to FI              →  PCP0
Step 8: Archive Payslips        →  PC00_M40_CEDT
```

**Monthly Compliance Outputs:**
- PF Challan (12A)
- PT Return (State-specific)
- TDS Summary for projection
- Payroll Register

---

## Phase 4: Separation / Exit

**Trigger:** Resignation letter / Retirement date reached / Termination

**Steps:**
1. **PA40 – Leaving Action** (Action Type: `30 – Leaving`)
   - Enter Last Working Day (LWD)
   - System prompts for exit reason
2. Calculate Full & Final Settlement:
   - **Gratuity:** (Basic x 15 x Years of Service) / 26
   - **Notice Pay:** Salary for shortfall days
   - **Leave Encashment:** Unused PL x Daily Rate
3. Final payroll run for the month
4. F&F payslip generated with all components
5. **Form-16** generated for the financial year
6. IT0000 updated: Status 0 (Withdrawn)
7. Bank transfer for final settlement amount

---

## KPIs & Success Metrics

| KPI | Target | Measurement |
|-----|--------|-------------|
| Data Accuracy Rate | > 98% | Master data audit monthly |
| Payroll Exception Rate | < 2% | Exceptions per total employees |
| Onboarding Turnaround | < 2 days | PA40 to IT0009 completion |
| F&F Processing Time | < 7 days | Resignation to settlement |
| Compliance Exceptions | 0 | PF/PT/TDS late filings |
| HR Case Resolution | < 48 hours | Helpdesk ticket closure |

---

*Process documentation for KIIT-DU SAP Training Capstone Project — April 2026*
