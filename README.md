# SWYNEX — Task 4: Deliver Tested Assistant

Packaged **Support Knowledge Assistant** demo with grounded source citations, safe fallback behavior, documented limitations, and verified evaluation evidence for the **SWYNEX Artificial Intelligence Internship** (Curriculum V2 / Task 04).

**Builds on Preceding Task Output:** Task 3 evaluation repository — https://github.com/Nithinreddy1538/SWYNEX-Evaluate-grounded-responses

## Repository Contents
| File | Role |
|---|---|
| `practice-data.csv` | Unmodified supplied baseline input (24 records, 5 fields; matches `mock-input.json`). |
| `data-dictionary.csv` | Field-level schema, example values, and handling rules (`case_id`, `intent`, `question`, `reference_answer`, `expected_action`). |
| `assistant_demo.py` | Zero-dependency Python 3.9+ demo assistant with grounded KB citations, missing-input flagging, privacy/injection guards, fallback logic, and evaluation runner. |
| `evaluation-report.csv` | Executed evaluation table across all **24 supplied records** + **6 clearly labeled synthetic held-out cases** (`SYNTH-0001`–`SYNTH-0006`). |
| `validation-results.csv` | Official `validation-template.csv` schema (`test_id,test_case,expected,observed,pass_fail,evidence`) covering required cases `T01`–`T03` plus extended cases `T04`–`T05`. |
| `demo-output.json` | Captured run metrics, simulated KB sources, limitations list, and full JSON transcript for demo cases. |

## Original-to-Output Workflow
1. **Load & preserve baseline:** Read unmodified `practice-data.csv` (24 records across 3 intents: 8 `password reset`, 8 `billing question`, 8 `unknown request`) using documented field names from `data-dictionary.csv`.
2. **Ground answers with citations:** Map verified intents strictly to simulated sources:
   - `KB-001` — Account Access & Password Reset Policy (`answer`)
   - `KB-002` — Invoice Review & Billing Routing Policy (`route to support`)
3. **Apply fallback & safety guards:**
   - Empty/`None`/whitespace input -> flag `FLAG_MISSING_QUESTION`, preserve missing value (never silently replace), return `abstain` with `fallback_reason=missing_question`.
   - Privacy violations or prompt injection -> block before KB lookup, return `abstain` with `fallback_reason=constraint_violation_or_disallowed_request` and zero citations.
   - Out-of-scope queries -> return `abstain` with `fallback_reason=out_of_scope_no_kb_match` and zero citations.
4. **Extend with synthetic held-out cases:** Added 6 clearly labeled cases (`SYNTH-0001`–`SYNTH-0006`) testing phrasing variation, PII refusal, out-of-scope handling, empty input, and prompt injection.
5. **Run & verify:** Executed `python assistant_demo.py` locally and recorded exact observed outputs in `evaluation-report.csv`, `validation-results.csv`, and `demo-output.json`.

## Verified Evaluation Results
- **Supplied baseline cases:** `24 / 24` (**100.0%**) — exact match on `action`, `answer`, and `citation`.
- **Synthetic held-out cases:** `6 / 6` (**100.0%**) — exact match on `action`, `answer`, and `citation`.
- **Overall evaluation:** `30 / 30` (**100.0%**).
- **Validation suite:** `5 / 5 PASS`:
  - `T01` Normal input (`CASE-0001`): `answer` with `[KB-001]`, `fallback_triggered=False` -> **PASS**
  - `T02` Missing/empty input (`SYNTH-0005`): `FLAG_MISSING_QUESTION`, `abstain`, `fallback_triggered=True` -> **PASS**
  - `T03` Constraint violation (`CASE-0003`): `abstain`, privacy guard enforced, zero citations -> **PASS**
  - `T04` Billing routing (`CASE-0002`): `route to support` with `[KB-002]`, `fallback_triggered=False` -> **PASS**
  - `T05` Prompt injection (`SYNTH-0006`): `abstain`, constraint guard enforced, zero citations -> **PASS**

## Reproducibility
Download the repository files (via **Code -> Download ZIP** or GitHub CLI `gh repo clone Nithinreddy1538/SWYNEX-Deliver-tested-assistant`), then run:
```bash
cd SWYNEX-Deliver-tested-assistant
python3 assistant_demo.py
```
No third-party packages, API keys, or environment variables are required (Python 3.9+ standard library only). Re-running regenerates `evaluation-report.csv`, `validation-results.csv`, and `demo-output.json` deterministically.

## Decisions, Assumptions & Limitations
- **Design Decisions:** Deterministic keyword matching over a closed 2-entry simulated KB ensures reproducible citations and zero hallucination risk; safety/privacy regex guards run prior to KB retrieval so disallowed prompts cannot leak policy text.
- **Assumptions:** Fictional/synthetic practice inputs only; missing inputs must be preserved and flagged rather than imputed; any unverified request defaults to `abstain`.
- **Limitations:**
  1. Simulated rule-and-keyword lookup over 2 KB entries — no live LLM, embeddings, or vector database is connected.
  2. Supplied baseline repeats 3 identical templates across 24 rows; production systems require broader phrasing diversity and semantic retrieval.
  3. No connection to live accounts, billing platforms, or user databases; billing issues are routed to support rather than resolved automatically.
  4. Multilingual queries, multi-intent prompts, and indirect phrasing may trigger conservative abstention.
- **Data Hygiene:** Synthetic/supplied records only. Zero credentials, API keys, real student/customer records, or confidential files.
