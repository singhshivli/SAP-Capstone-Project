# 🏢 End-to-End SAP Business Process Cycles — Implementation & Analysis

> **Capstone Project** · B.Tech CSE · Kalinga Institute of Industrial Technology (KIIT)

---

## 📋 Project Overview

This project demonstrates the **complete lifecycle of six core enterprise business processes** using SAP ERP, replicating workflows used by Fortune 500 companies. Each scenario is implemented step-by-step across SAP MM, SD, FICO, HCM, PP modules and custom ABAP programming.

| Detail | Info |
|--------|------|
| **Author** | Shivli Singh |
| **Roll No.** | 23053301 |
| **Program** | B.Tech CSE |
| **Institution** | KIIT — Deemed to be University |

---

## 🔄 Business Process Cycles Implemented

| # | Cycle | SAP Module | Scope |
|---|-------|-----------|-------|
| 1 | Procure-to-Pay (P2P) | SAP MM | Full purchasing cycle — PR to vendor payment |
| 2 | Order-to-Cash (O2C) | SAP SD | Complete sales cycle — inquiry to receipt |
| 3 | Record-to-Report (R2R) | SAP FICO | Month-end / year-end financial close |
| 4 | Hire-to-Retire (H2R) | SAP HCM | Complete employee lifecycle management |
| 5 | Plan-to-Produce | SAP PP | Manufacturing planning and order execution |
| 6 | Custom ALV Report | ABAP | Real-time custom business reporting |

---

## ⚙️ Process Details

<details>
<summary><strong>1. Procure-to-Pay (P2P) — SAP MM</strong></summary>

Covers the full purchasing lifecycle from material requirement to vendor payment, with SAP FI integration for financial postings.

**Transaction Flow:**
- `ME51N` → Purchase Requisition
- `ME41 / ME49` → RFQ issued & evaluated
- `ME21N` → Purchase Order creation
- `MIGO` → Goods Receipt; stock updated
- `MIRO` → Invoice Verification (3-way match: PO–GR–Invoice)
- `F-53` → Vendor Payment in SAP FI

</details>

<details>
<summary><strong>2. Order-to-Cash (O2C) — SAP SD</strong></summary>

Complete customer sales process from inquiry to payment with real-time inventory deduction and automated revenue recognition.

**Transaction Flow:**
- `VA11 / VA21` → Customer Inquiry & Quotation
- `VA01` → Sales Order with pricing & availability check
- `VL01N / VL02N` → Outbound Delivery, picking, goods issue
- `VF01` → Customer Invoice generation
- `F-28` → Payment Receipt cleared in SAP FI

</details>

<details>
<summary><strong>3. Record-to-Report (R2R) — SAP FICO</strong></summary>

All journal entries, reconciliations, and period-close procedures across Financial Accounting and Controlling, supporting IFRS and local GAAP.

**Transaction Flow:**
- Chart of Accounts & cost-centre setup
- `FB50 / F-02` → Journal Entry posting
- `AFAB` → Asset depreciation; `FF67` → Bank reconciliation
- CO transactions → Overhead allocations
- `S_ALR_87012284` → Year-End close: P&L & Balance Sheet

</details>

<details>
<summary><strong>4. Hire-to-Retire (H2R) — SAP HCM</strong></summary>

Full employee lifecycle management — recruitment to final settlement — with automatic payroll posting to FI-CO and statutory compliance (PF, ESI, TDS).

**Transaction Flow:**
- `PA40 / PA30` → Recruitment, hiring & master data
- Organisational assignment to position & cost centre
- `PT61` → Time Management: attendance, leave, absence
- `PC00_MXX_CALC` → Monthly payroll run
- `PA40` → Final settlement on separation / retirement

</details>

<details>
<summary><strong>5. Plan-to-Produce — SAP PP</strong></summary>

Manufacturing planning and shop-floor execution, feeding real-time data back into inventory (MM) and product cost controlling (CO).

**Transaction Flow:**
- `MD01` → MRP run; planned orders generated
- `CO01` → Production Order; raw materials issued (Mvt 261)
- `CO11N` → Production confirmation; finished goods (Mvt 101)
- `KO88` → Order settlement to product cost collector

</details>

<details>
<summary><strong>6. Custom ABAP Development — ALV Report</strong></summary>

Custom ABAP program extracting real-time data from SAP tables (EKKO, EKPO, LFA1) displayed via an interactive ALV Grid with dynamic selection screens.

**Development Flow:**
- `SE38` → Program with optimised SELECT JOINs
- `REUSE_ALV_GRID_DISPLAY` → Formatted, sortable output
- Dynamic selection screen for end-user filtering
- `SE09` → Transport: DEV → QA → PROD

</details>

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| ERP Platform | SAP ECC 6.0 / SAP S/4HANA |
| Procurement | SAP MM (Materials Management) |
| Sales | SAP SD (Sales & Distribution) |
| Finance | SAP FI/CO |
| Human Resources | SAP HCM |
| Production | SAP PP |
| Programming Language | ABAP |
| Report Framework | ALV Grid (`REUSE_ALV_GRID_DISPLAY`) |
| Database | SAP HANA / MaxDB |
| Dev IDE | ABAP Workbench (SE38, SE80) |
| Transport | SAP Transport Management (SE09) |

---

## ✨ Key Highlights

- **Cross-Module Integration** — Six interlinked cycles where a sales order triggers delivery, reduces inventory, and may trigger procurement, demonstrating true end-to-end ERP data flow.
- **Custom ABAP Development** — Real ALV report bridging functional SAP knowledge with technical programming.
- **Financial Accuracy** — Every operational event generates a corresponding FI accounting document.
- **Industry-Aligned** — Processes replicate Fortune 500 company workflows, directly relevant to SAP consulting and implementation careers.

---

## 🚀 Future Improvements

- [ ] **SAP S/4HANA Migration** — In-memory computing and embedded real-time analytics
- [ ] **SAP Fiori UI** — Mobile-friendly, role-based apps replacing SAP GUI
- [ ] **AI-Powered Procurement** — SAP Ariba + ML for demand prediction and vendor selection
- [ ] **Intelligent Financial Close** — Automated month-end close via SAP Financial Closing Cockpit
- [ ] **SAP SuccessFactors** — Cloud HCM for talent management and workforce analytics
- [ ] **IoT Production Monitoring** — Shop-floor IoT sensors integrated with SAP PP
- [ ] **ABAP OOP & CDS Views** — Cloud-ready, high-performance custom enhancements

---

## 📁 Repository Structure

```
📦 sap-capstone/
├── 📄 README.md
├── 📄 SAP_Capstone_Report_Shivli_Singh.pdf
├── 📂 screenshots/
│   ├── 01_ME21N_purchase_order.png
│   ├── 02_VA01_sales_order.png
│   ├── 03_MIGO_goods_receipt.png
│   ├── 04_MIRO_invoice_verification.png
│   ├── 05_SALR_balance_sheet.png
│   ├── 06_PC00_payroll.png
│   ├── 07_CO01_production_order.png
│   └── 08_SE38_alv_report.png
└── 📂 abap/
    └── custom_alv_report.abap
```

---

## 📄 License

This project is submitted as an academic capstone at KIIT University. All SAP transaction implementations are for educational purposes.

---

<p align="center">Made with ❤️ by <strong>Shivli Singh</strong> · KIIT University</p>
