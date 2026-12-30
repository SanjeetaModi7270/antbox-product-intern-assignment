# Part C: Product Requirements and Strategy

## 1. Target Segment and Job-to-Be-Done

### Target Segment

Small and medium-sized businesses (SMBs) with finance and operations managers who regularly handle vendor invoices, expense records, tax amounts, and payment-related information.

These users often need to check whether information extracted from invoices is correct before approving or recording expenses. Incorrect amounts, missing categories, and duplicate records can create extra work and reduce trust in AI-powered finance tools.

### Primary User Persona

**Role:** SMB Finance and Operations Manager

**Responsibilities:**
- Reviewing vendor invoices and expense documents.
- Checking invoice dates, supplier names, tax amounts, and totals.
- Identifying duplicate or incorrectly categorized expenses.
- Correcting inaccurate information before approval.
- Maintaining reliable financial records.

### Core Problem

AI-powered expense tools can reduce manual data entry, but users still need to verify important information. When extracted values are incorrect, unclear, or accompanied by warnings without sufficient explanation, users may lose confidence in the system.

### Job-to-Be-Done

"When I receive a vendor invoice, I want an AI assistant to extract the important information, show me the evidence behind each value, and highlight anything uncertain or inconsistent, so that I can review and process invoices faster without risking incorrect financial records."

### Product Goal

Build a trustworthy AI invoice-review assistant that combines automated extraction with transparent evidence, clear warnings, and human approval.

---

## 2. Sprint Scope: Three Features for a Four-Week Sprint

The first release will focus on three features that two engineers can build within four weeks.

### Feature 1: Evidence-Backed Invoice Extraction

**Description:**

The system extracts important invoice fields, including:
- Supplier name
- Invoice number
- Invoice date
- Due date
- Purchase order number
- Subtotal
- Tax amount
- Grand total

Each extracted value should be connected to the relevant information in the original invoice.

**User benefit:**

Users can compare extracted information with the source document instead of blindly trusting the AI.

**Priority:** High

### Feature 2: Confidence and Mismatch Alerts

**Description:**

The system identifies fields that are unclear or potentially incorrect. It also checks whether important amounts are consistent.

Examples:
- Tax amount does not match the invoice.
- Subtotal plus tax does not equal the grand total.
- Invoice number is difficult to read.
- The same invoice may already exist.

The system should clearly distinguish between a confirmed error and a possible issue.

**User benefit:**

Users can focus their attention on fields that need verification instead of checking every field manually.

**Priority:** High

### Feature 3: Human Review and Audit Trail

**Description:**

Users can:
- Correct extracted invoice values.
- Confirm or reject AI suggestions.
- Review the original and corrected values.
- See who made a change and when it happened.

The system records corrections in an activity history.

**User benefit:**

Users remain in control of financial information, and every correction is traceable.

**Priority:** High

### Four-Week Implementation Plan

| Week | Engineering focus | Expected outcome |
|---|---|---|
| Week 1 | Invoice upload and basic field extraction | Invoice information is extracted |
| Week 2 | Evidence display and confidence checks | Users can verify values and identify uncertain fields |
| Week 3 | Mismatch alerts and manual corrections | Users can review and correct issues |
| Week 4 | Audit history, testing, and usability improvements | A working invoice-review MVP |

---

## 3. Anti-Roadmap: Four Features We Will Not Build Now

The following features are intentionally excluded from the first release.

| Feature not included | Reason for cutting it |
|---|---|
| Automatic invoice payments | Financial actions carry significant risk. Payment automation should only be considered after reliable verification and approval controls are established. |
| Full accounting software integrations | Multiple integrations would increase engineering effort and are not necessary to validate the core invoice-review experience. |
| Advanced conversational AI chatbot | A chatbot is not essential to solving the immediate problem of invoice extraction and verification. |
| Predictive cash-flow dashboard | This is a separate product capability and does not directly address the trust problems in invoice processing. |

**Reasoning:**

The first release should solve one important problem well: helping finance users verify AI-extracted invoice information. Adding unrelated features would increase complexity and delay the validation of the core product.

---

## 4. AI Failure Matrix

The product must respond safely and transparently when the AI is uncertain, encounters conflicting information, or receives a correction from the user.

| Situation | UX pattern | Exact microcopy | Fallback | Feedback signal |
|---|---|---|---|---|
| Low confidence or unclear input | Highlight the uncertain field and show the original invoice area for review. | "We couldn't read this value clearly. Please check the highlighted section of the invoice." | Ask the user to enter or confirm the value manually. Do not automatically approve the field. | Percentage of uncertain fields corrected or confirmed by users. |
| Conflicting sources | Display both values side by side and explain the mismatch. | "These values do not match. The invoice shows ₹8,555, but the extracted record shows ₹8,550. Please review before continuing." | Pause approval of the affected record until the user resolves the conflict. | Number of conflicts resolved and percentage of users accepting each suggested value. |
| User overrides the AI | Allow manual editing and show the correction in the activity history. | "Your correction has been saved. The original AI-extracted value is available in the history." | Save the user's value and preserve the original AI value for traceability. | Override rate and frequency of repeated corrections to the same field. |
| High-stakes action that cannot be undone | Require an explicit confirmation step with a clear summary of the action. | "This action may affect a financial record and cannot be easily undone. Please verify the details before confirming." | Do not perform the action automatically. Require authorized human approval. | Confirmation rate, cancellation rate, and number of actions stopped before completion. |

### Design Principles for AI Failure Handling

1. **Transparency:** Show users what the AI extracted and where the information came from.
2. **Human control:** Allow users to review and correct important values.
3. **No silent failures:** Clearly communicate uncertainty, mismatches, and possible duplicates.
4. **Traceability:** Keep a record of AI suggestions and user corrections.
5. **Safe defaults:** Never allow uncertain information to trigger an irreversible financial action automatically.

---

## 5. Competitive Insights Applied to the Product

The Part B competitive teardown of Dext and Zoho Expense helped identify practical opportunities for a more trustworthy invoice-review experience.

### Observation 1: Dext

During testing, the invoice details initially showed a tax amount of ₹0.00. After manual correction, the tax amount was changed to ₹1,305. The History section recorded the correction.

**Product implication:**

The proposed product should make uncertain financial fields easier to identify and should preserve a clear record of AI-generated values and user corrections.

### Observation 2: Zoho Expense

During testing, Zoho Expense displayed a duplicate-expense warning and an uncategorized-expense warning. The review screen also allowed the user to inspect and edit expense information.

**Product implication:**

The proposed product should explain warnings clearly, highlight the affected fields, and guide users towards resolving issues before approval.

### Opportunity

Rather than focusing only on extracting invoice data, the proposed product will focus on making AI decisions understandable, verifiable, and correctable.

---

## 6. Success Criteria for the First Release

The MVP will be considered successful if:

- Users can upload an invoice and review the extracted fields.
- Important extracted values have visible supporting evidence.
- Uncertain or mismatched fields are clearly highlighted.
- Users can correct values without losing the original AI result.
- Corrections are recorded in an audit history.
- Irreversible financial actions require explicit human approval.

The first release will prioritize user trust and reliable review over maximum automation.

## Conclusion

The product strategy is to build a focused AI invoice-review assistant for SMB Finance and Operations Managers. Instead of attempting to automate every financial workflow, the MVP will make invoice extraction easier to verify, errors easier to identify, and corrections easier to track.

The central product principle is:

**AI should make invoice processing faster, but users should remain in control of financial decisions.**
