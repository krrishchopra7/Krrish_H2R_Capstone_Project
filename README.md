# Krrish H2R Capstone Project

**SAP ERP HCM Hire-to-Retire (H2R) Implementation Blueprint**

---

## 📋 Project Overview

This capstone project presents a complete **SAP ERP HCM Hire-to-Retire (H2R) implementation** for a fictitious mid-sized enterprise (Krrish Global Enterprises, 500–5,000 employees).

### What This Project Includes

- **Organizational Management (OM):** 3-division hierarchy with cost center inheritance
- **Personnel Administration (PA):** PA40-driven lifecycle from hire to exit across 6 mandatory infotypes
- **Time Management (TM):** Negative time recording, Indian holiday calendar, leave quotas
- **Payroll (PY):** Indian payroll schema (IN00), PF/PT/TDS calculations, retroactive accounting, Full & Final (F&F) settlement
- **Finance/Controlling (FI/CO):** Symbolic account mapping, GL posting, integrated settlement

---

## 🎯 Problem Solved

Replaced fragmented, manual HR processes with a unified SAP platform:
- ✅ Eliminated data silos
- ✅ Reduced payroll errors
- ✅ Ensured Indian statutory compliance
- ✅ Automated employee lifecycle management
- ✅ Integrated F&F settlement with gratuity & leave encashment

---

## 🛠️ Tech Stack

| Component | Details |
|-----------|---------|
| **Platform** | SAP ERP HCM (ECC 6.0) |
| **Modules** | OM, PA, TM, PY (IN00), FI/CO |
| **Configuration Tools** | PPOME, PA40, PA30, PC00_M40_CALC, PCP0, SCAL |
| **Compliance** | Indian PF, PT, TDS, Payment of Gratuity Act |

---

## 📁 Project Structure

```
├── documentation/
│   └── Krrish_SAP_H2R_Report.pdf    # Main report (9 pages) - Full implementation details
├── configuration_screenshots/
│   └── SAP_Config_Notes.md          # SAP configuration reference & screenshots
├── process_maps/
│   └── H2R_Process_Flow.md          # Process documentation & workflow diagrams
├── project_summary.md               # Executive summary
└── README.md                        # This file
```

---

## 🔑 Key Features

### 1. **Indian Payroll Schema (IN00)**
- Complete payroll processing with Indian statutory deductions
- Retroactive accounting for salary adjustments
- PF (Provident Fund), PT (Professional Tax), TDS (Tax Deducted at Source) integration

### 2. **Dynamic Employee Lifecycle**
- Hire → Onboarding → Active Employment → Exit → Full & Final Settlement
- Automated infotype population via Dynamic Actions (V_T588Z)
- Leave and time accrual tracking throughout employment

### 3. **Integrated Finance Settlement**
- Full & Final (F&F) settlement with:
  - Gratuity calculations (as per Indian law)
  - Notice pay settlement
  - Leave encashment
  - Loan adjustments
  - GL posting to finance

### 4. **Scalable Architecture**
- Designed with enterprise growth in mind
- Planned SuccessFactors migration roadmap for future upgrades

---

## 👤 Project Details

- **Student:** Krrish Chopra
- **Roll:** 2305301
- **Batch:** B.Tech CSE, KIIT-DU (2023–2027)
- **Submission Date:** April 21, 2026

---

## 📚 Documentation

For detailed information, refer to:

1. **Main Report:** See `documentation/Krrish_SAP_H2R_Report.pdf` for comprehensive implementation analysis
2. **Configuration Notes:** See `configuration_screenshots/SAP_Config_Notes.md` for SAP configuration details
3. **Process Flows:** See `process_maps/H2R_Process_Flow.md` for workflow diagrams and process documentation

---

## 🚀 Getting Started

1. Download/clone this repository
2. Review `documentation/Krrish_SAP_H2R_Report.pdf` for full project context
3. Check `configuration_screenshots/SAP_Config_Notes.md` for implementation specifics
4. Reference `process_maps/H2R_Process_Flow.md` for operational workflows

---

## 📝 License

This project is submitted as an academic capstone project at KIIT-DU.

---

**Last Updated:** April 21, 2026
