# InvoiceTrust AI – AntBox Product Intern Assignment

**Product Intern Take-Home Assignment | AntBox**

## 1. Project Overview

InvoiceTrust AI is an AI-assisted invoice processing and verification solution designed for Finance and Operations teams.

The project focuses on improving trust in AI-powered workflows by combining automated invoice data extraction, purchase order verification, discrepancy investigation and human review.

The main idea is to make AI decisions more transparent and reviewable while keeping humans in control of important financial decisions.

**Product principle:** AI assists with invoice processing, but humans remain responsible for important approval decisions.

## 2. Problem Statement

Finance and Operations teams often spend significant time manually reviewing vendor invoices, checking purchase order details, identifying incorrect amounts and resolving discrepancies.

Although AI can reduce repetitive work, incorrect extraction, unexplained recommendations and limited review options can reduce user confidence.

InvoiceTrust AI explores how evidence-based AI assistance and human review can make invoice processing more reliable and transparent.

## 3. Target User

**Primary Persona: SMB Finance and Operations Managers**

Their responsibilities include:

- Reviewing vendor invoices.
- Matching invoices with purchase orders.
- Checking invoice amounts, taxes and freight charges.
- Identifying incorrect or missing information.
- Investigating discrepancies.
- Coordinating invoice approvals.

## 4. Key Product Features

The InvoiceTrust AI prototype includes:

1. **Invoice Data Extraction:** Extracts invoice details from incoming invoice emails.
2. **Purchase Order Lookup:** Retrieves relevant purchase order information from UiPath Data Fabric.
3. **Discrepancy Investigation:** Identifies differences between invoice and purchase order information.
4. **Human Review:** Allows reviewers to inspect findings through UiPath Quick Form.
5. **Correction and Comments:** Provides fields for corrected amounts and reviewer comments.
6. **Approval and Rejection:** Allows the human reviewer to select Approve or Reject.
7. **Email Notification:** Generates an email communicating investigation findings and the review outcome.

## 5. Assignment Deliverables

This repository contains all five parts of the AntBox Product Intern Take-Home Assignment.

### Part A – User Research

**File:** [`01_user_research.md`](Part-A-User-Research/01_user_research.md)

This section includes:

- Survey questions and research evidence.
- Respondent profile and survey findings.
- Common invoice and expense management pain points.
- Interest in AI-assisted bill reading.
- Assumptions invalidated and research limitations.

Supporting documents:

- [Survey Form Questions](Part-A-User-Research/survey_form_questions.pdf)
- [Survey Response Evidence](Part-A-User-Research/survey_response_evidence.pdf)

### Part B – Competitive Teardown

**File:** [`02_competitive_teardown.md`](Part-B-Competitive-Teardown/02_competitive_teardown.md)

This section evaluates two existing tools using practical invoice-related tasks:

**Dext**
- Invoice upload.
- Extracted invoice details.
- Initial tax extraction.
- Manual tax correction.
- History of changes.

**Zoho Expense**
- Expense list.
- Duplicate warning.
- Uncategorized expense warning.
- Manual review fields.

Screenshots of the tested workflows are included in the respective `dext` and `zoho` folders.

### Part C – PRD and Strategy

**File:** [`03_prd_and_strategy.md`](Part-C-PRD-and-Strategy/03_prd_and_strategy.md)

This section covers:

- Target segment and Job-to-Be-Done.
- Product requirements and prioritised features.
- Four-week development scope.
- Features excluded from the MVP.
- AI failure scenarios and handling strategies.
- User experience patterns and human-review requirements.
- Current UiPath workflow implementation status.

### Part D – Prototype

**Folder:** [`Part-D-Prototype`](Part-D-Prototype/)

This section contains the InvoiceTrust AI UiPath prototype.

**Project file:** [`InvoiceTrust AI.uis`](Part-D-Prototype/UiPath_Project/InvoiceTrust%20AI.uis)

The prototype workflow includes:

1. Invoice received through Gmail.
2. Data Extraction Agent extracts invoice information.
3. Purchase order information is retrieved from UiPath Data Fabric.
4. Vendor details are checked against purchase order information.
5. Discrepancy Investigation Agent analyses possible mismatches.
6. Quick Form allows human review and correction.
7. Reviewer selects Approve or Reject.
8. Email generation communicates investigation findings and review outcome.

**Supporting evidence:**
- Seven screenshots of the UiPath workflow and its execution.
- Demonstration video link: [`demo_video_link`](Part-D-Prototype/demo_video_link)

### Part E – Metrics and Experiment

**File:** [`05_metrics_and_experiment.md`](Part-E-Metrics-and-Experiment/05_metrics_and_experiment.md)

This section defines how I would evaluate InvoiceTrust AI in a future pilot.

It includes:

- North Star Metric.
- Activation Metric.
- Week-3 Retention Metric.
- AI Override Rate.
- Critical Silent Error Rate.
- Proposed Shadow Mode to Assisted Review experiment.
- Proposed ship-or-kill decision criteria.
- Current prototype limitations and evaluation requirements.

The purchase-order dataset screenshot is available here:

[View Purchase Orders Dataset](Part-E-Metrics-and-Experiment/screenshots/07_purchase_orders_dataset.png)

## 6. Technology and Tools Used

| Tool / Technology | Purpose |
|---|---|
| UiPath Studio / Maestro | Workflow development and orchestration |
| Data Extraction Agent | Invoice information extraction |
| Discrepancy Investigation Agent | Invoice and purchase order comparison |
| UiPath Data Fabric | Purchase order data lookup |
| UiPath Quick Form | Human review and decision |
| Gmail | Invoice input and email notifications |
| GitHub | Project documentation and submission |
| Google Drive | Demonstration video hosting |

## 7. Prototype Workflow Overview

```text
Invoice Received
       |
       v
Data Extraction Agent
       |
       v
Extract Invoice Details
       |
       v
Purchase Order Lookup
(UiPath Data Fabric)
       |
       v
Vendor Matching
       |
       v
Discrepancy Investigation Agent
       |
       v
Human Review – Quick Form
       |
       +------------------+
       |                  |
       v                  v
    Approve             Reject
       |                  |
       +--------+---------+
                |
                v
       Email Notification
                |
                v
               End
```

## 8. Current Prototype Limitations

The current prototype is a demonstration built using sample invoice and purchase order data.

The following limitations are acknowledged:

- It has not been validated in a live business environment.
- The purchase order dataset contains sample records.
- Persistent correction storage and a complete audit history have not been verified.
- AI override and silent error rates are not automatically tracked.
- The proposed experiment and metric targets have not yet been measured.
- Human review remains necessary for important financial decisions.
- The workflow does not execute automatic payments.

## 9. Future Scope

Potential future improvements include:

- Evidence-backed invoice extraction.
- Field-level confidence indicators.
- Better detection of conflicting invoice and purchase order information.
- Persistent correction history.
- More comprehensive audit tracking.
- Analytics for measuring AI accuracy and reviewer overrides.
- Testing with a larger and more representative invoice dataset.

## 10. Conclusion

InvoiceTrust AI demonstrates how AI-assisted invoice extraction and discrepancy investigation can support repetitive Finance and Operations tasks.

The project focuses on transparency, human review and correction rather than fully autonomous financial decisions.

The goal is to build an AI workflow that users can understand, verify and trust.

---

**Submitted as part of the AntBox Product Intern Take-Home Assignment.**
