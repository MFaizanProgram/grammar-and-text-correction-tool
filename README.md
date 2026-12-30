# Grammar and Text Correction Tool

## Project Overview
The Grammar and Text Correction Tool is a multi-model AI writing assistant built with Python, Hugging Face Transformers, LanguageTool, and Gradio. Designed for students and professionals, it identifies and corrects grammar, spelling, punctuation, and clarity issues while preserving original meaning, numbers, emails, and technical terms.

## Dataset and Reference Preparation
- Primary Dataset: Custom documented incorrect/correct English sentence pairs (english_grammar_text_correction_6000.csv)
- Dataset Size: 6,000 pairs
- Data Splits: Train: 4,800 (80%) | Validation: 600 (10%) | Test: 600 (10%)
- Preprocessing: Removed missing values, empty strings, and duplicates; cast all text to string.
- Reference Alternatives Considered: JFLEG (https://huggingface.co/datasets/jhu-clsp/jfleg), BEA-2019 W&I+LOCNESS
- Limitations: Domain-limited to general English; short-to-medium sentences perform best.

## Technologies and Model Architecture
- Language: Python 3
- UI Framework: Gradio (10-tab professional interface)
- Database: SQLite (users, private consent-based history)
- Core AI Models:
  - vennify/t5-base-grammar-correction
  - humarin/chatgpt_paraphraser_on_T5_base
  - google/flan-t5-large
- Rule Engine: language-tool-python
- NLP and Utilities: nltk, difflib, python-docx, hashlib + secrets (PBKDF2-HMAC-SHA256)

## Features (10 Tabs)
1. Grammar Correction
2. Spelling and Typo Fix
3. Punctuation and Capitalization
4. Text Simplification
5. Formal Tone Rewrite
6. Text Health Score and Diff
7. Side-by-Side Review and Accept/Reject
8. File Upload and Error Analysis (.txt/.docx)
9. Private History (Consent Required)
10. Login / Signup and Protected Dashboard

## Quality Evaluation and Testing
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

## Privacy and Ethical Notes
- No silent fact changes: users review edits in Tab 7.
- Consent-based history: text saved only with explicit checkbox consent.
- Private per-user history in Tab 10.
- Passwords hashed with PBKDF2-HMAC-SHA256 + random salt.
- No private text or API keys committed.

## Collaboration
Instructor invited as collaborator: malaikarajpoot523@gmail.com
