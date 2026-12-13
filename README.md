# Try This First

Double-click **`review-workbench.html`** (opens right in Chrome or Safari).

1. It opens straight into a **Body Lotion** screening example (`0.60%` Benzyl Salicylate).
2. Click **"Try as Hand Cream →"**. Same ingredient, same concentration, same market, same date — watch the applicable legal limit flip from `0.70%` to `0.50%` immediately while the allergen disclosure obligation stays active.
3. Click any screening result to jump straight to the exact rule and highlighted lines in the Official Journal text.

Everything inside `review-workbench.html` runs **100% locally in your browser**. You can turn off Wi-Fi and keep using it.

---

## Want to Index Another Regulation Yourself?

Click the **"Index New Regulation"** tab inside `review-workbench.html`. No Terminal, no Python, no manual JSON editing.

1. Upload a `.txt` file or paste an official public regulation. Click **Check Footnote Completeness** to verify no footnote paragraphs were dropped before extraction.
2. Click **"Copy Extraction Prompt"** (bundles Prompt 1 + Schema + line-numbered source) and run it in **Claude** (or ChatGPT/Gemini).
3. Paste or upload the AI's JSON response back into the workbench — it strips Markdown fences, runs deterministic checks (CAS/EC check digits, dates, verbatim quotes, source IDs, operators), and gives you a **"Copy Repair Prompt"** button if anything came back broken.
4. Click **"Copy Independent Audit Prompt"** (bundles Prompt 2 + line-numbered source + Pass 1 JSON) and run it in a **different model family** in a fresh chat.
5. Paste the auditor's JSON response back in, click **Accept Correction** or **Keep Current** on each finding (saved automatically to Audit History), review & approve in **Review Rules**, and export **Approved JSON** or **Approved CSV**.

*(Privacy note: the workbench runs locally and offline. Browser chats with Claude, ChatGPT, or Gemini send pasted text to those external services — use this workflow only with public regulatory documents and non-confidential templates.)*

---

## Why This Catches Things Single-Model Indexing Misses (Real Example Inside)

While building this worked example on **Commission Regulation (EU) 2026/909** (entered into force May 18, 2026, with Jan 1, 2027 / Jul 1, 2028 / Aug 1, 2028 transition deadlines + two May 2026 Corrigenda), we hit a real-world failure mode that explains why naive AI indexing is risky:

- EUR-Lex's official HTML omitted a `<p>` tag on **one single table cell** — footnote `(**)`.
- A standard HTML-to-text conversion silently dropped that paragraph, leaving `(**)` stacked above `(***)` (`1 August 2028`).
- That silently gave **40 out of 65 rules** an extra illegal month of sell-through (`August 1, 2028` instead of `July 1, 2028`).
- Worse: two models reading the same damaged text can agree and both be wrong.
- Cross-checking against the Official Journal PDF caught it, and we added a deterministic **footnote-completeness check** plus a real second-model forensic audit (which caught 7 additional compliance logic bugs like a Cat. 2 reprotoxic positive-list over-broadening on `face_makeup`, missing pediatric zinc bans, and carried-forward 2026 obligations).

You can inspect the exact before-and-after catch inside the **Review Rules** tab.

---

## Optional: Running This in T3 Code (Multi-Model Orchestration)

If you want to run this folder inside T3 Code with two models configured, drop your new regulation into `sources/` and paste:

> Work only inside this folder. Read the supplied regulation, any corrections, `schema/potion_rule_schema.json`, and the prompts in `prompts/`. Create a new run without overwriting previous runs. Extract the rules, then have a different model family independently audit the official source and extraction. Record its findings separately. Run `scripts/validate_and_export.py` to verify all proposed corrections and generate a review project JSON I can open in `review-workbench.html`. Leave unresolved legal questions for me. Do not approve rules, change production code, or connect to external databases. If a second model is unavailable, clearly mark the independent audit as pending.

---

## What's in This Folder

| File / Folder | What it does |
|---|---|
| `review-workbench.html` | Self-contained offline app: Formula Screening (5 demos), 3-pane Rule Review, and guided New Regulation wizard |
| `sources/` | Full unabridged EUR-Lex official text of EU 2026/909 (repaired lossless extraction) + both May 2026 Corrigenda |
| `data/verified_rules.json` & `.csv` | The audited EU 2026/909 rule dataset (with real second-model audit catches applied; human sign-off left `pending` for you) |
| `data/audit_findings_real.json` | Complete machine-readable log of the real independent audit catches & 6 human legal sign-off questions |
| `schema/potion_rule_schema.json` | Stable canonical interchange schema (v2.0) |
| `schema/EDIT_YOUR_SCHEMA.md` & `export_mapping_example.json` | How Vishnu can map approved exports into Potion's format without modifying the workbench |
| `prompts/01–03` | Reusable prompts for extraction, independent adversarial audit, and corrigendum patching |
| `scripts/validate_and_export.py` | Zero-dependency Python deterministic validator + self-test suite + CSV exporter |
| `scripts/build_workbench.py` | Optional rebuild script if you want to bake a new dataset permanently into `review-workbench.html` |
