# 03 – PRD and Strategy

## 1. Product Overview

**Working product name:** InvoiceTrust AI

**Product concept:** An AI-assisted invoice review workspace for small and medium-sized businesses. It extracts key invoice information, shows where each value came from, flags uncertainty or inconsistencies, and keeps a human in control of approval.

**Problem to solve**

Invoice information is often spread across email attachments, messaging apps, downloads and paper records. Reviewing invoices can involve manually finding documents, entering details, checking totals and resolving missing or incorrect information. An AI tool can reduce repetitive work, but a confident-looking mistake can make users recheck every field and stop trusting the system.

**Product principle:** Automate extraction, not accountability. The system should make it easy to verify important information and should never silently make an irreversible financial decision.

The Part A survey is exploratory evidence, not a representative study of SMB finance managers: 21 people responded, and most were students. In that sample, 12 respondents reported difficulty finding old documents, 11 reported missing or incomplete information, and 13 selected privacy/security as a concern. 20 of 21 preferred human review always or for important transactions. These findings suggest useful design questions to test with the target segment; they do not prove that all SMB finance teams share these needs.

The Part B tests also inform the direction. In the Dext test, the invoice-level net and tax values did not initially match the sample invoice and a validation warning appeared; extracting line items exposed more detail but still required review. In Zoho Expense, the Drag Receipts workflow created an expense from the receipt, while the standard Add Expense path involved manual entry. These tests suggest that extraction can save effort, but the product must make discrepancies visible and support review.

## 2. Target Segment and Job-to-Be-Done

### Primary target segment

Finance and Operations Managers in small and medium-sized businesses who regularly receive and review vendor invoices, and who need to check invoice details before recording or approving them.

**Initial use case:** Reviewing a newly received vendor invoice containing a vendor name, invoice number, dates, line items, subtotal, tax and total.

**Not the initial target:** Every business function, personal expense tracking, full accounting, or automatic payment processing.

### Job-to-Be-Done (JTBD)

“When I receive a vendor invoice, I want the key details extracted and the uncertain or inconsistent fields clearly highlighted, so I can verify the invoice quickly and make a confident approval decision without manually rechecking every field.”

### User needs

- Reduce repetitive typing and document searching.
- See the source evidence behind extracted values.
- Know which fields are uncertain, missing or inconsistent.
- Correct AI output without losing control of the final decision.
- See a record of what the AI suggested and what a person changed.

## 3. Four-Week Sprint Scope: Three Features

The sprint is limited to three core features that one AI Engineer and one Full-Stack Engineer can reasonably prototype and validate in four weeks.

### Feature 1 – Invoice extraction with evidence

**What it does**
- Accepts an uploaded invoice.
- Extracts vendor name, invoice number, invoice date, due date, line-item descriptions, quantities, subtotal, tax and total.
- Shows the relevant invoice text or page/field evidence alongside each extracted value.
- Marks fields as extracted, missing or unreadable.

**Why it is in scope**

The survey responses indicate document-finding and missing-information pain points in this exploratory sample. The competitor tests showed that automated receipt/invoice capture can populate expense details, but extracted values still need verification.

**Sprint boundary**

Support a limited set of common digital invoice formats for the prototype. Do not promise perfect extraction for every layout or language.

### Feature 2 – Confidence and discrepancy review

**What it does**
- Highlights low-confidence or unreadable fields.
- Checks basic arithmetic consistency, such as whether subtotal plus tax equals the stated total.
- Flags missing required details and conflicting values.
- Explains why a field or invoice needs review, rather than presenting an unexplained confidence score.
- Prevents a flagged invoice from appearing ready for automatic approval.

**Why it is in scope**

The Dext test exposed a mismatch between the sample invoice's expected subtotal/tax split and the initial extracted invoice-level values, along with a validation warning. This is the type of issue the product should make visible instead of hiding behind a confident-looking result.

**Sprint boundary**

Use transparent, understandable checks for the prototype. Do not build a complex fraud-detection or anomaly-prediction system in this sprint.

### Feature 3 – Human correction, approval and audit trail

**What it does**
- Lets a reviewer edit extracted fields.
- Allows the reviewer to mark an invoice as reviewed or send it back for clarification.
- Requires explicit human confirmation before approval.
- Records the original AI suggestion, the corrected value, the reviewer action and the time of the change.
- Shows a simple audit timeline.

**Why it is in scope**

In the survey sample, 20 of 21 respondents preferred human review either always or for important transactions. This is exploratory evidence, but it supports testing a human-in-control workflow. The Zoho test also showed a history of receipt upload, expense creation and later update, making activity visibility a useful product reference.

**Sprint boundary**

Approval in the prototype means an internal review status only. It does not trigger a real payment or submit data to an accounting system.

## 4. Anti-Roadmap: Four Features Deliberately Cut

| Feature not built in this sprint | Why it is cut |
|---|---|
| Automatic vendor payments | High financial and operational risk. A mistaken extraction or approval could cause an irreversible loss. Human confirmation must remain mandatory. |
| Full ERP/accounting integrations | Integration work would consume a large part of the four-week capacity and introduce permissions, mapping and reliability dependencies before the core trust workflow is validated. |
| Advanced analytics and forecasting dashboard | Useful later, but it does not directly solve the first-use invoice review and trust problem. The sprint should validate the core workflow first. |
| Multi-language and every-invoice-layout support | Broad format coverage increases engineering and testing effort. Start with a narrow set of common digital invoices, measure failure cases and expand based on evidence. |

## 5. AI Failure Matrix

The product must handle the four required situations explicitly. The messages below are proposed UI microcopy for the prototype.

| Situation | UX pattern | Exact microcopy shown to the user | Fallback | Feedback signal captured |
|---|---|---|---|---|
| **1. Low confidence or unclear input** – for example, the invoice scan is half unreadable | Highlight the affected field, show the source area, and label it “Needs review”. Do not silently fill or guess the value. | **“We couldn’t read this field clearly. Please check the highlighted area and enter the correct value before continuing.”** | Keep the field blank or retain the raw extracted suggestion as unconfirmed. Let the user re-upload a clearer file or enter the value manually. Do not allow approval while a required field remains unresolved. | Field-level confidence/status, whether the user corrected it, whether a clearer file was uploaded, and the time taken to resolve it. |
| **2. Sources conflict** – for example, two policy versions give different refund windows, or invoice values disagree | Display both values side by side with their source labels and dates, and ask the reviewer to choose or resolve the conflict. | **“We found conflicting information. Source A shows [value A], while Source B shows [value B]. Please verify which source is correct.”** | Do not choose a source automatically. Keep the item in “Needs review” and allow the user to open both sources or request clarification. | Conflict type, sources involved, selected value/source, whether the user escalated it, and the final resolution. |
| **3. User overrides the AI** – for example, the reviewer rejects the suggested result | Make editing straightforward. Preserve the original suggestion and record the corrected value as a human override. Optionally ask for a reason without blocking a simple correction. | **“You changed the AI suggestion. Your correction will be used for this invoice and recorded in the review history.”** | Accept the user's value as the reviewed value. Keep the original AI output in the audit trail; do not silently overwrite the history or argue with the reviewer. | Original suggestion, corrected value, field changed, optional reason, reviewer action and timestamp. |
| **4. High-stakes action that can’t be undone** – for example, paying an invoice above $1,000 or issuing a refund | Show a clear confirmation step with the amount and destination/action. Require an authorised human to confirm. In this sprint, do not connect to payment execution. | **“This action has a financial impact and cannot be automatically completed. Please verify the details and confirm with an authorised reviewer.”** | Keep the action blocked until an authorised person confirms it. If confirmation is unavailable, save the invoice as pending review; never auto-pay or auto-approve. | Action attempted, amount/value, risk reason, reviewer identity/role, confirmation or rejection, and timestamp. |

### Trust rules that apply across all four situations

1. Never present an uncertain value as verified.
2. Show evidence for important extracted fields.
3. Keep the original AI suggestion when a person makes a correction.
4. Require human confirmation for financial approval; the prototype does not execute payments.
5. Make review status visible: **Ready for review**, **Needs review**, **Corrected**, or **Approved by reviewer**.

## 6. Product Strategy and Sprint Validation

### Product strategy

Start with a narrow invoice-review workflow rather than attempting to automate the entire finance function. The first release should demonstrate three things:

1. The AI can reduce repetitive data entry.
2. The reviewer can quickly identify what needs checking and why.
3. The reviewer remains in control, and every correction or approval is traceable.

### Proposed four-week plan

| Week | Focus | Expected output |
|---|---|---|
| Week 1 | Define invoice fields, upload flow and evidence display; prepare representative test invoices | Working upload and initial extraction flow |
| Week 2 | Add field status, basic validation and discrepancy detection | High-confidence and needs-review states |
| Week 3 | Add editing, human approval and audit history | End-to-end review and correction workflow |
| Week 4 | Test the prototype, fix the most serious usability issues and prepare the demo | Clickable prototype with documented limitations |

### Risks and mitigations

- **Poor scan quality:** show unreadable fields and ask for a clearer upload or manual correction.
- **Incorrect extraction:** show evidence and run consistency checks; do not imply that extraction is guaranteed correct.
- **Over-reliance on AI:** require human review before approval and block automatic payment.
- **Insufficient target-user evidence:** treat the current survey as exploratory and validate the workflow with actual SMB finance/operations reviewers before making broad claims.

### Definition of sprint success

The sprint is successful if a reviewer can upload a sample invoice, inspect extracted fields with evidence, identify a low-confidence or conflicting value, correct it, approve the reviewed record and see the actions in an audit trail. This is a prototype acceptance criterion, not a claim that the product has already improved real-world retention or accuracy.

## 7. Evidence and Limitations

- Part A survey: 21 responses. The sample is predominantly students, with only a small number of working professionals/business respondents. Findings are exploratory and should not be presented as representative of SMB Finance and Operations Managers.
- Part B competitor testing: Dext and Zoho Expense were tested using the same fictional sample invoice. The observations describe those specific test sessions and do not establish how the tools perform in every case.
- Product features, sprint estimates and UI messages in this document are proposed design decisions. They have not yet been validated with the target segment.
- The prototype should use fictional test data only. It should not process real payments or claim to provide accounting, tax or compliance approval.

---
