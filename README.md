<!-- Building AI final project — README built on the official course template
     (https://buildingai.elementsofai.com/Conclusion/your-ai-idea). -->

# LOGOS: Rule-First, Human-Approved AI for Construction Finance

Final project for the Building AI course

## Summary

LOGOS combines my experience in auditing, internal control, finance and public accounting with AI. The result is a system that manages and audits a construction company end to end, directly from its ledger. Language models only read free text and make suggestions; rules calculate every amount, and a human approves every suggestion.

## Background

In construction finance, errors rarely come from the calculation itself. They come from the data that goes into it:

* **Contract parameters are typed in by hand.** One wrong retention rate makes the payment engine produce a flawlessly wrong result for the whole life of the contract.
* **Subcontractor spreadsheets use their own column headers.** Fixed templates fail, and the files are re-keyed manually.
* **Payment descriptions in the ERP are free text** written by accountants, for example "2nd PROGRESS PMT TRANSFER". Linking each payment to a contract and an expense type is slow manual work.
* **Duplicate or abnormally large payments** can stay unnoticed for months.

These problems recur every month in every contracting company that pays many subcontractors.

The interesting question for this project is not "can AI do this?" but **"which part should a model do, and which part a rule?"** Financial data must be correct, explainable and auditable. A model that sometimes invents a number is not acceptable there.

**Personal motivation.** My real goal is to build a new kind of intellectual system: one that can manage and audit a company end to end. I want to do this by combining my own professional knowledge with AI.

That knowledge comes from three places:
* a master's degree in auditing, with a focus on internal control;
* a master's degree in finance;
* hands-on experience as a certified public accountant.

These disciplines teach how a company *should* be controlled: segregation of duties, reconciliations, an audit trail, materiality, and the rule that every figure needs evidence. In most companies, however, this knowledge lives in people's heads and in spreadsheets, and it is applied only once a year during an audit.

I work inside the finance team of a construction group that runs several companies and many subcontractors. Before LOGOS, figures were copied from the ERP into Excel by hand, and progress-payment files were scanned and sent to management. Mistakes surfaced only when a supplier or a bank statement disagreed.

LOGOS turns audit and internal-control thinking into software that runs continuously, every day, on the company's own ledger. AI is the partner that makes this possible at scale: it reads the messy text that humans used to read. The control logic, however, stays explicit, explainable and auditable. That is also why the AI in LOGOS is built like an internal-control system itself: evidence for every output, independent checks, human approval and an immutable audit log.

## How is it used?

**Users** are the finance and accounting staff and managers of a construction company. LOGOS runs on the company's own server. It reads the accounting database in read-only mode and never writes to it.

![How AI is used in LOGOS](images/logos-ai-flow.svg)

AI appears in a few specific places, always as a suggestion:

1. **Contract upload.** The user uploads a contract PDF. The model suggests parameters (retention, advance, price escalation, VAT, withholding), and each suggestion comes with a quote from the contract. If the quote is not found in the PDF text, the suggestion is dropped. The user approves the rest one by one.
2. **Subcontractor spreadsheet import.** The model guesses which column is the item code and which is this period's quantity. Quantities are then read directly from the cells, never from the model. The user confirms the mapping.
3. **Expense classification.** Rules label the clear-cut records first. Only the records the rules cannot decide go to the model, which extracts the expense type, contract number and payment number. Every extracted value is checked against the original text and the database. Users can correct any label, and the correction is kept.
4. **Unusual payments.** Rules flag them: the same amount paid twice within 7 days, a payment more than 6× the counterparty's median, a large first payment, or a large payment with no description. The model only writes a one-sentence explanation, and every number in that sentence must appear in the source text.
5. **"Lira" assistant.** Managers ask questions in natural language. The model can only call read-only, permission-checked tools. It never writes SQL and never does arithmetic itself. A validator rejects any answer that contains a number not found in the tool results or in the user's own question.

The core idea behind the number validator, as a simplified illustration (not the production code):

```python
import re

def numbers_in(text):
    return set(re.findall(r"-?\d[\d.,]*", text))

def validate_answer(answer, tool_results, user_message):
    allowed = numbers_in(user_message)
    for result in tool_results:
        allowed |= numbers_in(result)
    unknown = numbers_in(answer) - allowed
    if unknown:
        return None   # ask the model once to fix it; if it fails again, show nothing
    return answer
```

## Data sources and AI methods

**Data:** everything comes from the company's own systems. No outside training data is used and no model is trained.

| Source | Format | How it is read |
|---|---|---|
| Accounting system (ERP) | SQL Server database | Read-only synchronisation |
| Contracts, site reports | PDF (text layer) | `pypdf` |
| Subcontractor quantity sheets | Excel | `openpyxl` |
| Bank statements | PDF / Excel | Text parsing |
| Real-estate index | Publicly available monthly values from [Endeksa](https://www.endeksa.com) | Entered by hand (no public API) |

**Where AI is used, and where it is not:**

| Task | Method | Why |
|---|---|---|
| Contract parameter extraction | LLM with keyword pre-filter + mandatory quotation check | Open-ended legal text; quotation makes fabrication detectable |
| Spreadsheet column mapping | LLM on 12 sample rows; values read from cells | Headers vary endlessly; numbers must not come from the model |
| Expense-type and counterparty extraction | Rules first, then LLM; every output validated in code | Measured: rules beat the model on closed sets |
| Anomaly detection | Statistical rules (median multiples, time windows) | Must be explainable and repeatable |
| Anomaly explanation | LLM, numbers validated against the source | Explanation only, no decision |
| Q&A assistant ("Lira") | LLM with tool calling + number validator | No free SQL, no model arithmetic |
| Name matching (timesheets ↔ payroll) | `difflib` sequence similarity, 0.9 threshold | Classical similarity is enough |
| Bank reconciliation, VAT checks, valuation | Deterministic rules and formulas | No AI needed |

**Models:**
* **Local (default):** `qwen2.5:7b-instruct` through [Ollama](https://ollama.com). Data never leaves the company's machine.
* **Cloud (opt-in):** [Anthropic Claude API](https://docs.anthropic.com). It gives better results but sends data outside the company, so it is switched on only by deliberate choice. In the assistant, each user brings their own API key, which is stored encrypted.
* **Two-model agreement:** two independent models can be asked the same question. If they disagree, the record goes to a human. This is used instead of the model's self-reported confidence.

**What the measurements showed** (small samples, recorded in the code):
* Across four task types, rules won the three closed-set tasks and the model won only on open-ended text.
* On 25 records where a rule had decided, the model disagreed 21 times and was wrong all 21 times. That is why LOGOS always tries rules first.
* With 12 descriptions per request, the model's answers shifted by one record without any visible error, so the batch size was cut to 5.
* The 7B model invented facts while explaining anomalies, which made the number validator mandatory.
* User corrections are logged, so rule-vs-model accuracy is measured continuously. Because users only correct wrong labels, this set is biased toward hard cases. The measured accuracy is therefore a lower bound and is used only to compare the two methods.

## Challenges

**What it does not solve yet:**
* Scanned PDFs cannot be read (no OCR).
* The local model is weak on Turkish accounting language. The cloud model is better, but it means sending data outside the company.
* The tests so far used small samples (20–25 records). A larger evaluation is still needed.
* Bulk processing is slow: about 30 minutes for 1,226 records with the local model.
* There is no learning from feedback yet. User corrections come back as rules and constraints, not as model training.

**Ethics and safety:**
* A person approves every suggestion; nothing is saved automatically.
* Every AI call is written to a log that cannot be changed.
* Per-user quotas limit AI usage.
* The assistant only sees what the user is allowed to see. Unauthorised topics get the same refusal as out-of-scope ones, so nothing leaks.
* Salary and payroll data are kept away from AI.
* Demos and tests use an anonymised "twin" dataset with consistent pseudonyms and scrambled IDs and IBANs.
* The real-estate value is labelled as internal decision support, not an official appraisal.

## What next?

* **OCR for scanned documents**, keeping the quotation check unchanged.
* **A small classifier trained on logged user corrections** (for example TF-IDF + logistic regression). It would be compared with the language model on the same hard cases.
* **Systematic measurement of two-model agreement versus accuracy.**
* **Anomaly thresholds learned from each counterparty's payment history**, instead of the fixed 6× and 7-day rules.

Skills and help needed:
* labelled Turkish accounting text for a fair evaluation;
* advice on data-protection compliance (KVKK/GDPR) for cloud models.

## Acknowledgments

* [Building AI](https://buildingai.elementsofai.com) by Reaktor Innovations and the University of Helsinki: course and README template.
* [Qwen2.5](https://github.com/QwenLM/Qwen2.5) by Alibaba Cloud, run locally through [Ollama](https://github.com/ollama/ollama) (MIT).
* [Anthropic Claude API](https://docs.anthropic.com) and the [`anthropic` Python SDK](https://github.com/anthropics/anthropic-sdk-python) (MIT).
* [pypdf](https://github.com/py-pdf/pypdf) (BSD-3-Clause) and [openpyxl](https://foss.heptapod.net/openpyxl/openpyxl) (MIT).
* Python standard library (`difflib`, `statistics`, `decimal`).
* [Endeksa](https://www.endeksa.com) publicly available real-estate index values, entered manually each month.

<!-- Before publishing: check each licence on its project page. Make sure no real company, client or person names, and no source code from the private LOGOS repository, are included. -->
