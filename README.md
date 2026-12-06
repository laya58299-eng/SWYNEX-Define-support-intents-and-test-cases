# SWYNEX AI Internship — Task 1: Define Support Intents and Test Cases

## 1. Project Overview
This repository contains the intent definitions, expected response/abstention rules, and validation test cases for the simulated **Support Knowledge Assistant** project. All work strictly uses the supplied synthetic dataset (`practice-data.csv`, `mock-input.json`, `dataset-guide.csv`, and `validation-file.csv`) plus clearly labeled synthetic edge-case examples (`SYN-001` to `SYN-004`).

---

## 2. Deliverables Included
* **`SWYNEX_Task1_Intent_Matrix_and_Validation.xlsx`**: Complete multi-tab workbook containing the Intent Matrix (`INT-01` to `INT-04`), Validation Evidence (`T01` to `T04`), and Supplied Practice Data (`CASE-0001` to `CASE-0024`).
* **`README.md`**: Documentation of workflow, assumptions, decisions, and limitations.

---

## 3. Original-to-Output Workflow
1. **Schema & Data Inspection:** Reviewed `dataset-guide.csv` to verify column definitions (`case_id` preserved as text) and audited all 24 records in `practice-data.csv` and `mock-input.json`.
2. **Intent Grouping & Deduplication:** Grouped the 24 repeating practice records into 3 core canonical intents (`password reset`, `billing question`, and `unknown request`) and added a 4th defensive category (`missing_or_empty`) for empty-input handling.
3. **Rule Definition:** Mapped each intent to a deterministic `expected_action` (`answer`, `route to support`, or `abstain`) and verified reference response.
4. **Validation Execution:** Tested normal, empty, constraint-violating, and escalation inputs against the intent matrix and recorded expected vs. observed outcomes (`T01`–`T04`).

---

## 4. Key Decisions & Assumptions
* **Dataset Pattern Assumption:** The 24 rows in `practice-data.csv` cycle through 3 recurring scenarios (`CASE-0001` to `CASE-0003` repeated 8 times). We assumed these represent the baseline intent taxonomy and created labeled synthetic paraphrases (`SYN-001` to `SYN-004`) to test edge cases.
* **Strict Abstention on Privacy/Out-of-Scope Queries:** Any query asking for another user's records or unverified information is mapped to `unknown request` with `expected_action = abstain` to prevent data leakage or hallucination.
* **Human Escalation for Billing:** Invoice reviews require account-level verification outside self-service scope, so `billing question` is mapped to `route to support` rather than automated resolution.

---

## 5. Limitations
* **Narrow Training Vocabulary:** The supplied dataset contains only 3 unique question templates; real-world users will use varied phrasing, typos, or multi-intent queries.
* **No Live Backend Integration:** In Task 1, routing (`route to support`) and password resets (`answer`) return static reference guidance rather than triggering live APIs or ticketing workflows.

---

## 6. How to Reproduce
1. Clone or download this repository.
2. Open `SWYNEX_Task1_Intent_Matrix_and_Validation.xlsx`.
3. Review the **Intent Matrix** tab for intent definitions/abstention rules and the **Validation Evidence** tab (`T01`–`T04`) to verify expected vs. observed outputs against the **Supplied Practice Data** tab.

