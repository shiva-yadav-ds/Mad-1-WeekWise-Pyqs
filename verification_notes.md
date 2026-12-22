# APP DEV-1 verification — 17 November 2026, updated 22 December 2026

## Audit — 22 December 2026

- 297 missing questions were added from the official papers, including 2022 and 2021, giving 1,119. Text, pictures, options and keys were taken from the papers themselves; 178 repeated copies are excluded.
- All 822 earlier questions are unchanged in text, pictures, options and keys. The check compares the old and new PDFs question by question.
- Keys of the new questions were checked by working the question out, or against the same kind of question in another paper. Disagreements are shown as a "Source note"; the key itself is never changed.
- The site now opens PDFs in the scratch-to-reveal reader.

## Audit — 16 December 2026

- All 590 retained questions from 2023 onward were matched to the official papers: answer keys, option counts, types and numerical answers agree. Text was compared word by word; two errors were fixed (S06 Q19, S39 Q4).
- 97 missing questions were added from ten official papers (S47–S56), converted from the papers' own text and images and checked against page crops. 9 further questions were not added because they repeat existing ones.
- PDFs are rebuilt in LaTeX from the existing content with the same styling; every existing question block is unchanged apart from its number and the two fixes. Exams run newest first.


## Selection and coverage

Papers: 64. In the PDFs: **1,119 questions and 4,359 options**. Excluded: **178 repeated copies**.

The mapping MD records each retained source/question/week and each excluded variant with its representative and reason. Distinct logic, edge cases and response methods were retained. Similarity candidates were reviewed rather than automatically discarded.

Final output: 12 PDFs, 1,167 pages.

| Week | Questions | Options | Pages |
|---|---:|---:|---:|
| 1 | 128 | 472 | 77 |
| 2 | 138 | 509 | 147 |
| 3 | 166 | 669 | 204 |
| 4 | 151 | 600 | 165 |
| 5 | 211 | 825 | 234 |
| 6 | 95 | 382 | 129 |
| 7 | 35 | 121 | 32 |
| 8 | 71 | 285 | 62 |
| 9 | 12 | 48 | 13 |
| 10 | 76 | 303 | 74 |
| 11 | 12 | 48 | 10 |
| 12 | 24 | 97 | 20 |

## Verification completed

- Preserved the syllabus correction audit and its 18 reassigned questions. HTML/CSS foundations are Week 2, Jinja/Python formatting Week 3, databases Week 4, and Flask controllers/routing Week 5. Mixed questions are assigned by the tested concept and kept whole.
- Checked every selected source/question reference against its mapped week and verified all option labels, native text and source-answer occurrences.
- Verified staged image assets byte-for-byte, continuous split-image coverage and image placements. Source diagrams, code indentation and image options remain preserved.
- Automated bounds, image, footer and font checks passed on all pages of the November build with no reported layout issues.
- Rendered all pages of that build to review sheets; visually sampled all 12 title pages and inspected the latest Week 5 title page at larger size using Poppler.
- Body typography remains Latin Modern Roman, 10.909 PDF points (LaTeX 11pt), matching the supplied reference. Source-image text retains its own typography.
- All PDFs retain double-border week headings, short exam labels and `Shiva(25f1000035)` at bottom right on every page. The unwanted disclaimer is absent.
- Site checks passed for 13 HTML pages, links, anchors, selected counts and 12 PDF targets. JavaScript syntax and simulated desktop/mobile viewer navigation/download/deep-link tests passed.
- All 12 versioned HTTP PDF responses match final local files byte-for-byte. PDF cache version: `027f9d424bc2`.

## Limits

- Source answer keys were preserved, not independently solved or certified.
- S04 Q20 has an unclear source math symbol in four options; original visual content is preserved. Its repeated S05 Q21 variant was excluded. Some source screenshots are soft.
- All pages received automated checks; visual inspection was sampled. The site was opened and used in a real browser at desktop and phone sizes.
- Pattern equivalence involves judgment; ambiguous questions testing potentially different logic were retained. The mapping retains the reviewed selection and exclusion reasons.
- Live site: https://shiva-yadav-ds.github.io/Mad-1-WeekWise-Pyqs/ . To run it locally, see README.md.
