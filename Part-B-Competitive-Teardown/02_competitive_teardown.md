# 02 — Competitive Teardown

## 1. Objective

The objective of this teardown is to understand how existing expense and invoice management tools extract financial information, identify errors, support manual corrections, and help users trust AI-assisted workflows.

I tested two tools:

1. **Dext** — invoice/document extraction and review.
2. **Zoho Expense** — expense recording, categorization, and duplicate detection.

I tested two realistic tasks for an SMB Finance and Operations Manager.

---

## 2. Tool 1: Dext

### Task 1: Upload and extract information from a vendor invoice

**Scenario:** A finance manager receives a vendor invoice and wants to upload it, extract its details, and verify the information.

**What I tested:**
- Uploaded a sample vendor invoice.
- Opened the extracted invoice details.
- Reviewed the supplier, invoice date, invoice reference, purchase order number, and total amount.
- Checked the extracted tax information.

**Screenshot evidence**

![Dext upload screen](dext/01_upload_screen.png)

*Figure 1: Uploading the sample invoice into Dext.*

![Dext extracted invoice details](dext/02_extracted_invoice_details.png)

*Figure 2: Dext displaying extracted invoice information.*

### Observation

Dext provided a structured view of extracted invoice information. The user could review the original invoice alongside the extracted fields.

However, the initial tax extraction showed ₹0 even though the invoice displayed GST of ₹1,305. This creates a trust issue because a user may assume extracted financial information is correct without checking the original document.

### Task 2: Identify and correct an extraction error

**Scenario:** The finance manager notices that the tax amount extracted from an invoice does not match the original document.

**What I tested:**
- Checked the initially extracted tax amount.
- Compared it with the original invoice.
- Manually corrected the tax amount to ₹1,305.
- Opened the History tab to verify whether the correction was recorded.

**Screenshot evidence**

![Initial tax extraction](dext/03_tax_extraction_initial.png)

*Figure 3: Initial tax extraction showing ₹0.*

![Manual tax correction](dext/04_tax_correction.png)

*Figure 4: Tax amount manually corrected to ₹1,305.*

![Dext history](dext/05_history.png)

*Figure 5: History showing the tax correction.*

### Observation

Dext allowed the user to correct the extracted tax amount. Its History tab also showed that the tax amount was changed to ₹1,305.

This is useful for accountability, but the user still has to notice the extraction error and compare the information with the original invoice.

### Dext teardown summary

| Area | Observation |
|---|---|
| Document upload | Simple document upload flow |
| Information extraction | Extracts structured invoice fields |
| Accuracy | Tax amount was initially extracted incorrectly |
| Error correction | User could manually correct the amount |
| Auditability | History recorded the correction |
| Trust concern | Users must verify important financial fields themselves |

**Key learning:** AI extraction should not silently present uncertain financial values as correct. Important fields such as tax and total amount should be easy to verify against the original document.

---

## 3. Tool 2: Zoho Expense

### Task 1: Review an uploaded expense

**Scenario:** A finance manager wants to review a newly uploaded expense and check whether it is ready to be reported.

**What I tested:**
- Opened the Expenses section.
- Reviewed the Northstar Office Supplies expense.
- Checked its date, merchant, description, reference number, and amount.

**Screenshot evidence**

![Zoho expense list](zoho/01_expense_list.png)

*Figure 6: Expense list showing Northstar Office Supplies and ₹8,555.*

### Observation

Zoho Expense displayed expense information in a structured list. The user could quickly identify the merchant, date, description, and amount.

The expense was still unreported, meaning the user needed to continue reviewing it before completing the workflow.

### Task 2: Review expense warnings and manually verify fields

**Scenario:** The finance manager wants to check an expense before submitting it and resolve any missing or potentially incorrect information.

**What I tested:**
- Opened the expense details.
- Observed the warning that the expense might be a duplicate.
- Opened the edit screen.
- Reviewed the category, amount, description, and reference number.
- Observed the warning that the expense had not been categorized.

**Screenshot evidence**

![Zoho duplicate warning](zoho/02_duplicate_warning.png)

*Figure 7: Zoho Expense displaying a possible duplicate expense warning.*

![Zoho uncategorized warning](zoho/03_uncategorized_warning.png)

*Figure 8: Zoho Expense displaying an uncategorized expense warning.*

![Zoho manual review fields](zoho/04_manual_review_fields.png)

*Figure 9: Expense editing screen showing fields that require user review.*

### Observation

Zoho Expense provided warnings for a possible duplicate and an uncategorized expense. These warnings help users identify issues before completing the expense workflow.

However, the user still needs to investigate the duplicate warning and select or verify the correct category. A warning does not itself establish whether the expense is actually a duplicate.

### Zoho Expense teardown summary

| Area | Observation |
|---|---|
| Expense overview | Displays merchant, date, and amount |
| Duplicate detection | Shows a possible duplicate warning |
| Categorization | Warns when an expense is uncategorized |
| Manual review | Allows users to edit expense fields |
| Trust concern | User must interpret warnings and decide what to do |

**Key learning:** Warnings are useful only when users can understand why they appeared and what evidence supports them. A possible duplicate should not automatically be treated as a confirmed duplicate.

---

## 4. Comparative Analysis

| Evaluation area | Dext | Zoho Expense |
|---|---|---|
| Primary workflow tested | Invoice extraction and correction | Expense review and categorization |
| AI-assisted task | Extracting invoice information | Identifying possible expense issues |
| Observed issue | Incorrect initial tax extraction | Possible duplicate and missing category |
| User intervention | Manually corrected tax | Needs to review and resolve warnings |
| Transparency | History recorded the manual correction | Warning messages identified issues |
| Main trust gap | User must detect extraction errors | User must interpret warnings and decide what to do |

---

## 5. Key Product Opportunities

Based on these tests, I identified the following opportunities for an AI workflow copilot designed for SMB Finance and Operations Managers.

### Opportunity 1: Show evidence alongside extracted values

When extracting invoice information, show the original document evidence next to important fields such as invoice date, tax amount, supplier, and total amount.

### Opportunity 2: Explain uncertainty clearly

Instead of presenting every extracted value with equal confidence, identify fields that need verification and explain why.

### Opportunity 3: Keep users in control

For possible duplicates, conflicting values, or financial mismatches, ask the user to review and confirm rather than taking an irreversible action automatically.

### Opportunity 4: Maintain an audit trail

Record the original extracted value, the corrected value, who made the correction, and when it happened.

---

## 6. Final Takeaway

Testing Dext and Zoho Expense highlighted an important gap in AI-assisted financial workflows: extracting information and displaying warnings are not enough to create user trust.

Users need to understand where information came from, which values may be incorrect, why a warning appeared, and how their corrections are recorded.

The proposed AI workflow copilot should therefore prioritize **evidence-backed extraction, clear uncertainty indicators, human approval for risky actions, and an accessible audit trail**.
