# Part D – InvoiceTrust AI Prototype

## 1. Project Overview

**InvoiceTrust AI – Intelligent Invoice Processing & Verification System**

InvoiceTrust AI is an AI-assisted invoice processing and verification solution developed using UiPath. It helps finance and operations teams extract invoice information, compare invoice details with purchase order (PO) information, identify discrepancies and keep human reviewers in control of approval decisions.

The main objective is to reduce repetitive manual invoice checking while improving transparency and trust in AI-assisted workflows.

## 2. Technology Used

- UiPath Studio
- AI Data Extraction Agent
- Discrepancy Investigation Agent
- Purchase Order Entity Lookup
- UiPath Quick Form
- Gmail integration

## 3. Workflow Architecture

The prototype follows these steps:

1. **Invoice Received:** A vendor invoice arrives through Gmail.
2. **Data Extraction:** The Data Extraction Agent extracts invoice details, including invoice number, PO number, vendor name, dates and financial amounts.
3. **Purchase Order Lookup:** The workflow retrieves the corresponding purchase order information.
4. **Vendor Name Matching:** The workflow checks whether the invoice vendor matches the vendor recorded in the purchase order.
5. **Discrepancy Investigation:** The Discrepancy Investigation Agent identifies and explains mismatches in vendor details, invoice totals and freight amounts.
6. **Decision Routing:** The workflow routes the invoice based on the investigation results.
7. **Human Review:** A Quick Form displays the investigation findings and allows the reviewer to enter a corrected amount and reviewer comment, then select Approve or Reject.
8. **Email Report Generation:** The workflow generates an email containing the investigation findings and human review outcome.
9. **Workflow Completion:** The review result is communicated through Gmail.

## 4. Screenshots and Implementation Evidence

### 4.1 Final Investigation Report Email

Shows the generated invoice investigation report, human review status, corrected amount and identified discrepancies.

![Final Investigation Report Email](screenshots/01_final_investigation_report_email.png)

### 4.2 Input Invoice Email

Shows the invoice received through Gmail containing invoice details and financial information.

![Input Invoice Email](screenshots/02_input_invoice_email.png)

### 4.3 Complete UiPath Invoice Processing Workflow

Shows the overall workflow, including data extraction, purchase order lookup, discrepancy investigation, human review and email generation.

![Invoice Processing Workflow](screenshots/03_invoice_processing_workflow.png)

### 4.4 Human Review Quick Form

Shows the reviewer interface with discrepancy details, corrected amount, reviewer comment and Approve/Reject actions.

![Human Review Quick Form](screenshots/04_human_review_quick_form.png)

### 4.5 Discrepancy Investigation Agent

Shows the agent configuration and the invoice and purchase order information provided for discrepancy investigation.

![Discrepancy Investigation Agent](screenshots/05_discrepancy_investigation_agent.png)

### 4.6 Data Extraction Agent

Shows the Data Extraction Agent configuration used to extract invoice information from the incoming email.

![Data Extraction Agent](screenshots/06_data_extraction_agent.png)

### 4.7 Successful Execution Logs

Shows the successful workflow execution and Quick Form completion in UiPath.

![Successful Execution Logs](screenshots/07_successful_execution_logs.png)

## 5. Demonstration Video

The demonstration video shows the working InvoiceTrust AI workflow, including invoice input, extraction, discrepancy investigation, human review and generated email output.

**Watch the demonstration:** Open the `demo_video_link` file in this folder to access the Google Drive video link.

## 6. Project File

The UiPath project file is available in the `UiPath_Project` folder:

- `InvoiceTrust AI.uis`

## 7. Human-in-the-Loop and Trust Principles

- AI assists with invoice extraction and discrepancy investigation.
- Uncertain or mismatched information is presented for human review.
- Reviewers can enter corrections and comments.
- Approval and rejection decisions are made through the human review form.
- The workflow does not execute automatic payments.

## 8. Current Limitations

- The prototype is demonstrated using sample invoice data.
- The reviewer must verify important discrepancies before proceeding.
- The final demonstration report shows an unresolved vendor-name mismatch, even though the human review status is marked approved. Approval status should not be interpreted as proof that every discrepancy has been resolved.
- Persistent storage of corrections and a complete, durable audit history have not been verified.
- The prototype is not a replacement for formal accounting, tax or compliance approval.

## 9. Conclusion

InvoiceTrust AI demonstrates how AI-assisted invoice extraction and discrepancy investigation can reduce repetitive manual work while keeping important financial decisions under human control.

The prototype focuses on transparency, discrepancy identification and human review rather than fully autonomous financial processing.

---
