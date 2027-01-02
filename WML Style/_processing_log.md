# Processing log

Source folder: Claude_Architect_Study_Guide
Output folder: Claude_Architect_Study_Guide/Rewritten (originals untouched)

## Files discovered
| File | Action |
|---|---|
| The Claude Certified Architect Study Guide All Chapters.mhtml (18 MB) | Processed: split into 23 per-chapter HTML files |
| The Claude Certified Architect Study Guide.mhtml (0.8 MB) | Skipped, as instructed (use the All Chapters file only) |
| Chapter-1.docx | Skipped, as instructed (ignore the .docx) |
| ~$apter-1.docx | Skipped: Word lock file |

## Outputs from the All Chapters file
The book has 25 top-level sections. The two part openers (Foundations and Professional) are short and were folded into Chapter 1 and Chapter 7, so 23 files result. All 23 are status DONE.

| Source section | Output file | Status |
|---|---|---|
| Copyright | 00 - Copyright.html | Done (kept verbatim) |
| About the Author | 01 - About the Author.html | Done |
| Introduction | 02 - Introduction.html | Done |
| Part opener: Foundations (CCAR-F) | folded into 04 - Chapter 1 | Done |
| Chapters 1-6 | 04 to 09 | Done |
| Part opener: Professional (CCAR-P) | folded into 11 - Chapter 7 | Done |
| Chapters 7-16 | 11 to 20 | Done |
| Conclusion | 21 - Conclusion Exam-Day Readiness.html | Done |
| Appendix A: Answers | 22 - Appendix A Answers to the Review Questions.html | Done |
| Appendix B: Glossary | 23 - Appendix B Glossary.html | Done |
| Appendix C: List of Tables | 24 - Appendix C List of Tables.html | Done (table titles verbatim; only the intro sentence reworded) |

Images are in the images/ subfolder and are referenced relatively. 29 images are used by the chapters.

## Verification (per file)
Placeholders (code blocks, tables, figures, footnotes) appear once and in source order; inline code, em/strong spans, URLs and number tokens match; word-count ratio rewrite/source is 0.99 to 1.03 for every file (prose only). Differing words were reviewed and are connective or restructuring words only.

## Extraction problems
None blocking. Footnotes sit in the following section in the source; they were re-attached to the chapter that cites them (Chapter 6's footnotes were stored under the Professional opener).

## Items for manual review
1. Raw markdown footnote markers appear as literal text in the source and were kept verbatim: `[^ch04-mcp-scopes]` (twice, Ch 4), `[^ch05-batch-recovery]` (Ch 5), `[^ch09-cache-pricing]` (Ch 9), `[^ch12-batch]` (Ch 12), `[^ch14-scope]`, `[^ch14-retention]` (twice), `[^ch14-residency]`, `[^ch14-lawful-basis]`, `[^ch14-automated-decisions]` (Ch 14), `[^ch16-skills]` (Ch 16).
2. Ch 8: the numbered list "Choosing the Architecture Pattern" has a stray fifth item that reads like a review question. Kept verbatim.
3. Ch 14, "Worked Example: One Field, Seven Stores": the prose list was rendered as an ordered list, with the second half using start="4".
4. Ch 9: two connective lead-in sentences were added ("Consider three examples:", "Four cases show how the failure picks the fix:"). No new facts.
5. Prose lists in several chapters, and most of Appendix A, were converted into bullet or numbered lists where the source enumerated items inline. This is restructuring only.
6. Appendix A, Ch 3 answer 11 and similar: a few extra `<code>` wrappers on terms already used as code in the same answer (for example `auto`, `any`).
7. Copyright page: verbatim, including the standard publisher text.
8. The source is British English; spelling was kept.
