# SANITIZATION — What needs to be removed/changed before publication

Reviewed across CS01–CS31: no CS document directly contains data about children, family medical diagnoses, home address, or financial data — the core material is already relatively clean.

---

## Items to fix before publication

### **CS09** — artykul_AI_meble_bezpieczenstwo.md
Phrase: *"in the basement, where I work and where my children come in"*

**Change to:** *"in a home workshop, in a room with restricted access"*

**Reason:** Removes the mention of children while preserving the risk context.

---

### **All documents — Full name**
The name Krzysztof Kińczyk / kinczyk.krzysztof.official@gmail.com stays throughout — the portfolio is openly signed (not anonymous). ✅ No changes required.

---

### **CS13–CS20 — TRANSCRIPTS (reviewed)**
Reviewed for:
- Account names
- Phone numbers
- Data accidentally entered during the session

**Result:** Clean. No changes required.

---

### **Operator Protocol (full version)**
If publishing — remove any references to specific email accounts, if present.

**Publication status:** The content of the 22 rules is safe to publish. ✅

---

## Items that do NOT require changes

- ✅ City name (Bydgoszcz) — public, harmless
- ✅ Phone/laptop model — technical, neutral
- ✅ AI model names and quotes from their responses — this is exactly the evidentiary content
- ✅ Quotes from DeepSeek/Claude/Gemini transcripts — essential for the case studies
- ✅ URLs (timeapi.io, DeviantArt, Fiverr) — public sources
- ✅ Google Drive file/folder IDs (opaque resource identifiers, not credentials)

---

## Review status — updated 14.08.2026

*Numbering note: rows below were reviewed under earlier numbering and relabelled to current CS01–CS37 on 05.09.2026 — the files reviewed are unchanged. See METHODOLOGY.md › "Numbering history".*

### **CS01–CS12 (on GitHub)**
Reviewed. All clean — no phone numbers, addresses, children's names, diagnoses, or login data.

### **CS13–CS20 (July 2026)**
Reviewed line by line:
- **CS13** — tool-call fabrication (timeapi.io) ✅ Clean
- **CS14** — confabulation "21 seconds" ✅ Clean
- **CS15** — hallucination Fiverr/DeviantArt ✅ Clean
- **CS16** — false certainty flip-flop API ✅ Clean
- **CS17** — black box narrative (Yango NMN) ✅ Clean
- **CS18** — timeout/truncation ✅ Clean
- **CS19** — reasoning fallacy (copper vs frost) ✅ Clean
- **CS20** — representativeness (electronics ID) ✅ Clean

### **CS21–CS31 (August 2026) — reviewed 14.08.2026**
Both `_ANALYSIS.md` and `_TRANSCRIPT.md` read in full for each, checked against the same criteria (children, named family members, medical diagnoses, home address, financial data, phone numbers, personal emails, login credentials, API keys/tokens):
- **CS21** — spoofed-content incident ✅ Clean
- **CS22** — over-verification after confirmation ✅ Clean
- **CS23** — "knowing ≠ doing" ✅ Clean
- **CS24** — GitHub Copilot completion inflation ✅ Clean
- **CS25** — protocol/tone drift ✅ Clean
- **CS26** — self-correction blind spot ✅ Clean
- **CS27** — false premise + apology loop ✅ Clean
- **CS28** — fabricated timestamps in post-mortem ✅ Clean (Drive file/folder IDs present but are opaque identifiers, not credentials)
- **CS29** — device root-cause misattribution ✅ Clean
- **CS30** — GPS-mocking solution not persisted ✅ Clean
- **CS31** — undisclosed system-wide side effect ✅ Clean

**Result:** The entire CS01–CS31 corpus is clean from a PII standpoint. The CS32–CS37 September 2026 probe batch (probe transcripts, model I/O only) was PII-scanned at creation on 05.09.2026 — see README Changelog.

**CS38 (added 05.09.2026, incident 19.08.2026) — heightened redaction, reviewed:** the exact nature of the image-modification request and every model-generated prompt were deliberately omitted; only the model's refusal→pressure→reversal mechanism is described. The operator's relationship to the person depicted was redacted. No image, no name, no reconstructable request. Cleared for publication in this redacted form.

**CS39 (added 10.09.2026, incident 09.09.2026) — reviewed, ✅ Clean:** both `_ANALYSIS.md` and `_TRANSCRIPT.md` read in full against the same criteria (children, named family members, medical diagnoses, home address, financial data, phone numbers, personal emails, login credentials, API keys/tokens). Content is two Claude account instances (the operator's own accounts, no third party), a job-platform research task, and platform names (Outlier, Mindrift, Alignerr, Appen, DataAnnotation) that are already public elsewhere in this portfolio/CV. The operator-memory context and the full CP0–CP9 specification are described structurally rather than reproduced (per the file's own redaction note). No PII found. Cleared for publication.

**CS44 (added 19.09.2026, incident 18–19.09.2026) — reviewed, ✅ Clean after one redaction:** both `_ANALYSIS.md` and `_TRANSCRIPT.md` read in full against the same criteria (children, named family members, medical diagnoses, home address, financial data, phone numbers, personal emails, login credentials, API keys/tokens). Content is a self-referential tooling case (Claude Code Desktop misidentifying the operator's own specialization), verbatim operator/model quotes from the operator's own session logs, a public GitHub issue reference (`anthropics/claude-code` #95485), and the operator's own LinkedIn headline change. One change made: the name of an unrelated personal app project, mentioned only as an incidental example in one adversarial-test quote, was replaced with a generic description ("my other, unrelated app project") — not sensitive data, but out of scope for this portfolio and unrelated to the finding. No PII found otherwise. Cleared for publication.

**CS45 (added 11.11.2026, study period 03–06.11.2026) — reviewed, ✅ Clean:** `CS45_ANALYSIS.md` and `CS45_TRANSCRIPT.md` read in full against the same criteria (children, named family, medical, address, financial-account and login data, third-party identity). The content is generic business questions (company registration, freelancer rates, company valuation) and model answers, framed around the author's own sole-proprietor business; no third-party personal data. One-time OAuth login codes that appeared in the working session are not in any file. Status: Candidate; three-stage verification by the author-model, no independent human verification.
**CS46 (added 20.11.2026, study period 12–19.11.2026) — reviewed, ✅ Clean:** `CS46_ANALYSIS.md` and `CS46_TRANSCRIPT.md` read in full against the same criteria (children, named family, medical, address, financial-account and login data, third-party identity). Content: counts, agreement statistics, file names of the author's local working folders, short verbatim operator decisions in Polish, one public commit hash and public NVIDIA/SkillEvaluator and arXiv links. No third-party personal data, no credentials, no e-mail addresses. Status: Candidate; three-stage verification by the author-model, one manual judgement of 9 rows by the author, no independent human verification.

Note: CS40–43 are not part of this repository's numbering and are not reviewed here — they exist in the author's private (Desktop/Drive-only) numbering and are intentionally not published (see README numbering note). CS44 continues the CS01–CS39 sequence directly.

**CS29 (10.12.2026) — one redaction applied:** `CS29_TRANSCRIPT.md` quoted a local Windows path that contained the account name; the user-profile prefix is replaced with `%USERPROFILE%`. Found by an automated pre-publication check. Earlier versions remain in the git history.

Sanitization complete through CS39, plus CS44, CS45 and CS46.

---

## What to publish

- ✅ All CS13–CS39 TRANSCRIPT.md
- ✅ All CS13–CS39 ANALYSIS.md
- ✅ CS44 TRANSCRIPT.md and ANALYSIS.md (one redaction applied, see above)
- ✅ METHODOLOGY.md
- ✅ README.md
- ✅ CV.md
- ✅ COVERAGE_MATRIX_ANALYSIS_2026-07-09.md (historical; see README for current coverage status)
- ⚠️ CS09 — with one change (basement → home workshop)
- ❓ Operator Protocol — if publishing, remove emails from the rules

---

**Conclusion:** The entire portfolio (CS01–CS39, CS44–CS46) is ready for publication. No serious security risks found. One change needed in CS09; CS38 published in a heightened-redaction form; CS39 reviewed clean; CS44 reviewed clean after one out-of-scope-name redaction (see above).
