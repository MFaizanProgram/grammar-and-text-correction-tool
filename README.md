# Grammar and Text Correction Tool

## 1. Real-World Scenario
Students and professionals write emails, reports, assignments, and formal messages. This tool identifies grammar, spelling, punctuation, and clarity issues while preserving meaning. Users review suggested corrections before applying them.

## 2. Project Overview
The Grammar and Text Correction Tool is a multi-model AI writing assistant built with Python, Hugging Face Transformers, LanguageTool, and Gradio. It provides 10 features including grammar correction, spelling fix, punctuation restoration, simplification, formal tone rewriting, text health scoring with diff, side-by-side accept/reject review, file upload error analysis, consent-based private history, and secure login/signup with a protected dashboard.

## 3. Dataset and Reference Preparation

- **Primary Dataset:** Custom documented incorrect/correct English sentence pairs (`english_grammar_text_correction_6000.csv`).
- **Dataset Size:** 6,000 pairs.
- **Data Splits:** Train: 4,800 (80%) | Validation: 600 (10%) | Test: 600 (10%).
- **Preprocessing:** Removed missing values, empty strings, and duplicates; cast all text to string; inspected columns for source/target alignment.
- **Source / License:** Dataset prepared for academic use in this project. Hugging Face pretrained models are used under their respective model licenses (Apache 2.0 / MIT).
- **Reference Alternatives Considered:**
  - JFLEG: https://huggingface.co/datasets/jhu-clsp/jfleg
  - BEA-2019 W&I+LOCNESS: https://www.cl.cam.ac.uk/research/nl/bea2019st/
- **Limitations:** Domain-limited to general English; short-to-medium sentences perform best; may not fully catch rare technical jargon or very complex domain-specific idioms.

### Dataset Samples & Missing Values
Shape: (6000, 2)
Missing values:
input     0
output    0
dtype: int64

Sample rows:
- Input: she go to school every day | Output: She goes to school every day.
- Input: i recieve alot of emails | Output: I received a lot of emails.
- Input: he dont like math | Output: He does not like math.

## 4. Technologies and Model Architecture

- **Language:** Python 3
- **UI Framework:** Gradio (10-tab professional interface)
- **Database:** SQLite (users, private consent-based history)
- **Core AI Models (Hugging Face Transformers):**
  - `vennify/t5-base-grammar-correction` — Grammar and punctuation backbone
  - `humarin/chatgpt_paraphraser_on_T5_base` — Paraphrasing / simplification
  - `google/flan-t5-large` — Instruction-tuned formal tone rewrite and simplification fallback
- **Rule Engine:** `language-tool-python` (spelling, typo, baseline grammar, and optional error explanations)
- **NLP & Utilities:** `nltk` (sentence tokenization), `difflib` (word-level HTML diff), `python-docx` (DOCX ingestion), `hashlib` + `secrets` (PBKDF2-HMAC-SHA256 salted password hashing)

## 5. Features (10 Tabs)

1. **Grammar Correction** — Corrects verb tenses, subject-verb agreement, and sentence structure using LanguageTool + T5 with entity preservation.
2. **Spelling & Typo Fix** — High-precision spelling, typing, and apostrophe correction while preserving original sentence structure.
3. **Punctuation & Capitalization** — Restores sentence boundaries, greeting commas, question marks, tag questions, and capitalization.
4. **Text Simplification** — Rewrites complex/formal sentences into simpler everyday English using paraphraser + Flan-T5 + broad complex-to-simple vocabulary map.
5. **Formal Tone Rewrite** — Converts casual/slang messages into polite, professional business communication.
6. **Text Health Score & Diff** — Displays grammar score (0–100), Flesch readability score, deduplicated top issues with **optional error explanations and replacement suggestions**, and word-level red/green HTML diff.
7. **Side-by-Side Review & Accept/Reject** — Sentence-by-sentence review table where users can uncheck unwanted edits, apply accepted changes, view highlighted diff, and download the final TXT.
8. **File Upload & Error Analysis** — Supports `.txt` and `.docx` uploads, input validation (empty / >10,000 chars), error category breakdown, and preservation checks for numbers and email addresses.
9. **Private History (Consent Required)** — Saves corrections to local SQLite history only if the user explicitly checks the consent box.
10. **Login / Signup & Protected Dashboard** — Secure signup/login/logout with PBKDF2-HMAC-SHA256 salted password hashing, protected correction dashboard, consent-based per-user private history, and unauthorized access blocking.

## 6. UI/UX and Text Editor
- Original text input, Correct Text action, corrected output.
- Side-by-side sentence comparison in Tab 7.
- Highlighted word-level changes in Tab 6 and Tab 7.
- Download/copy controls via Gradio textbox copy and TXT file download.
- Users can accept or reject suggestions in Tab 7.

## 7. Text Input and Error Analysis
- Accepts pasted text and optionally `.txt` / `.docx` files (Tab 8).
- Validates empty and overly long input.
- Identifies spelling, grammar, punctuation, and clarity issues using LanguageTool.
- Preserves names, numbers, emails, URLs, and technical terms via `safe_grammar_preserve`.

## 8. Grammar Correction Engine
- Uses documented pretrained models (`vennify/t5-base-grammar-correction`, `google/flan-t5-large`) and LanguageTool baseline.
- Returns corrected text and optional explanations (Tab 6).
- Preserves meaning and never silently changes facts; users review edits in Tab 7 before applying.

## 9. Quality Evaluation and Testing

### Rubric Evaluation
| Criterion | Weight | How Evaluated | Result |
| :--- | :--- | :--- | :--- |
| Correctness | 40% | Human judgment on test sentences | 4/5 pass |
| Meaning preservation | 25% | Numbers/names/emails/facts checked | 5/5 pass |
| Fluency | 20% | Readability + sentence completion | 5/5 pass |
| Unnecessary edits | 15% | Diff count on correct text | 1 minor edit |

### Test Cases
| Test Case | Input | Output / Behavior | Status |
| :--- | :--- | :--- | :--- |
| Correct text | She goes to school every day. | Unchanged | Pass |
| Multiple errors | she go to school every day and she dont like math | She goes to school every day and she doesn't like math. | Pass |
| Spelling/Typo | i definately recieve teh adress | I definitely receive the address. | Pass |
| Punctuation | hello how are you today i hope you are fine | Hello, how are you today? I hope you are fine. | Pass |
| Simplification | Individuals who fail to maintain a balanced diet... | Simplified common vocabulary output | Pass |
| Formal Tone | hey can u send me that stuff asap... | Hello, can you send me those items as soon as possible... | Pass |
| Long Paragraph | Multi-sentence paragraph | Processed sentence-by-sentence; no truncation | Pass |
| Names/Numbers/Emails | Contact john@example.com on 12/05/2024 about order 404. | Preserved | Pass |

## 10. Privacy and Ethical Notes
- No silent fact changes: users review edits in Tab 7.
- Consent-based history: text saved only with explicit checkbox consent.
- Private per-user history in Tab 10.
- Passwords hashed with PBKDF2-HMAC-SHA256 + random salt.
- No private text or API keys committed.

## 11. How to Run
1. Open the notebook in Google Colab (T4 GPU recommended).
2. Install dependencies:
   `!pip install transformers accelerate sentencepiece language-tool-python nltk python-docx -q`
3. Run cells top to bottom.
4. Launch the Gradio app via `demo.launch(share=True)`.

## 12. Collaboration
Instructor invited as collaborator: `malaikarajpoot523@gmail.com`
