# 05 – Metrics and Experiment

## 1. Purpose

This document explains how I would evaluate InvoiceTrust AI in a future pilot. The aim is to understand whether the product helps Finance and Operations teams review invoices efficiently while maintaining accuracy, transparency and human control.

**Important:** The metrics, targets and decision rules below are proposed plans for future evaluation. They are not measured results from the current prototype.

## 2. North Star Metric

**Proposed North Star Metric: Number of invoices reviewed by a person with the help of InvoiceTrust AI each week.**

This metric reflects whether the product is being used to complete real invoice-review work. A completed review should include checking extracted information and resolving or explicitly escalating important discrepancies.

The current prototype does not automatically collect this weekly usage metric. It would need event tracking in a future pilot.

## 3. Activation Metric

**Proposed Activation Metric: Percentage of new users who complete their first invoice review within 7 days of starting.**

A user would count as activated after they:

- Submit an invoice to the workflow.
- Review the extracted invoice information.
- Inspect any discrepancy warnings.
- Complete the human review step.

**Proposed target:** At least 70% of new users.

This would indicate whether new users can reach the product's first useful outcome without needing extensive assistance.

## 4. Retention Metric

**Proposed Retention Metric: Week-3 Returning Reviewer Rate.**

I would measure the percentage of users who complete their first review and then return to review at least one more invoice during their third week after activation.

**Formula:**

Week-3 Retention (%) = (Activated users who complete at least one review in Week 3 / Total users activated in the cohort) × 100

**Proposed target:** At least 50% of activated users.

This would help assess whether users continue to find value in InvoiceTrust AI beyond their first experience.

## 5. AI Guardrail Metrics

These metrics would help identify whether AI suggestions are reliable and safe enough to support invoice review.

### 5.1 AI Override Rate

I would track the percentage of AI-extracted critical fields that a human reviewer changes after checking the original invoice.

**Formula:**

AI Override Rate (%) = (Critical extracted fields corrected by reviewers / Critical fields reviewed) × 100

**Proposed threshold:** Investigate if the rate is above 15%.

A high override rate may indicate extraction problems, unclear evidence or a mismatch between the AI output and the source document. The current prototype does not automatically track this metric.

### 5.2 Critical Silent Error Rate

I would measure how often an incorrect critical value, such as vendor name, invoice number or total amount, remains undetected at the end of the review process.

**Formula:**

Critical Silent Error Rate (%) = (Reviewed invoices with an undetected critical error / Total invoices independently checked) × 100

**Proposed threshold:** Below 1%.

This would require an independent check of completed invoice reviews against the original invoice and relevant purchase-order records. This metric has not been measured in the current prototype.

## 6. Proposed Shadow Mode to Assisted Review Experiment

### Stage 1 – Shadow Mode

In Shadow Mode, the AI extracts invoice information and identifies possible discrepancies, but its recommendations do not determine the approval decision. The existing human process remains responsible for checking and deciding.

**Purpose:**

- Compare AI-extracted fields with source invoice information.
- Identify incorrect vendor, invoice number and amount extraction.
- Measure how often reviewers disagree with AI suggestions.
- Find critical errors before relying on AI suggestions in the review interface.

### Stage 2 – Assisted Review

In Assisted Review, the AI displays extracted invoice information and discrepancy explanations to help the reviewer. The reviewer can inspect the evidence, correct values, add comments and make the final approval or rejection decision.

The AI must not independently approve invoices or execute payments.

### Proposed Ship-or-Kill Rule

I would move from Shadow Mode to a limited Assisted Review pilot only if all the following conditions are met:

- At least 100 representative invoices have been evaluated.
- Critical silent error rate is below 1%.
- AI override rate is at or below 15%.
- The thresholds are maintained for four consecutive weeks.
- Every identified critical mismatch has a visible human-review or escalation path.

**Ship:** If all conditions are met, begin a limited Assisted Review pilot with human approval mandatory.

**Do not ship:** If any condition is not met, remain in Shadow Mode, investigate the errors and improve extraction, evidence display or discrepancy handling before retesting.

These are proposed decision criteria. I have not conducted a 100-invoice Shadow Mode experiment or launched an Assisted Review pilot.

## 7. Current Prototype and Dataset

The current work is a UiPath Studio/Maestro prototype. It includes:

- Data Extraction Agent for extracting invoice information from an incoming email.
- Discrepancy Investigation Agent for comparing invoice information with purchase-order information.
- Purchase-order lookup using UiPath Data Fabric.
- Quick Form for human review, corrected amount and reviewer comments.
- Approve and Reject actions in the Quick Form.
- Email-generation step for communicating investigation findings and the review outcome.

The UiPath Data Fabric `Purchase_Orders` entity currently contains **7 sample purchase-order records**. This is a small dataset used for prototype testing. It is not a 100-invoice evaluation dataset and should not be treated as evidence of production accuracy.

### Purchase Orders Dataset Screenshot

The screenshot below shows the sample purchase-order records available in UiPath Data Fabric.

![UiPath Data Fabric Purchase Orders Dataset](screenshots/07_purchase_orders_dataset.png)

## 8. What Has Not Been Completed

The following work has not been completed as part of the current prototype:

- Collecting activation and retention data from real users.
- Automatically tracking AI override rate and critical silent error rate.
- Evaluating the workflow on 100 representative invoices.
- Running a formal Shadow Mode experiment.
- Launching an Assisted Review pilot.
- Measuring the proposed metric targets.
- Implementing a complete analytics and persistent audit-tracking system.

The current workflow has been debug-tested with sample data. It has not been validated in a live business environment and does not make real payments.

## 9. Conclusion

The current prototype demonstrates invoice extraction, purchase-order lookup, discrepancy investigation and a human-review step. The metrics and experiment in this document describe how I would evaluate the product in a future pilot. Further testing with representative invoices and real target users would be required before deciding whether InvoiceTrust AI is ready for Assisted Review.

---
