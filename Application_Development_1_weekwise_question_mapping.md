# Application Development-1: weekwise question mapping

Mapping basis: the supplied `syllabus.md`. The source corpus contains 64 papers. The current PDFs contain **1,119 questions**; **178 repeated copies** are excluded. Original question numbers are retained.

## Assignment rules and overlaps

- Assign by the principal concept being tested, not the exam type or incidental library names.
- Week 2 covers static HTML/CSS and encoding; Week 8 covers forms, browser interaction and JavaScript; Week 11 covers HTML evolution, semantic web and accessibility.
- Week 3 covers standalone view/template and supporting Python-formatting problems. Flask request/routing/template integration belongs to Week 5; SQLAlchemy queries and models belong to Week 4 even inside a Flask program.
- A supplied Flask wrapper does not move a Jinja2 macro, loop, scope or inheritance question out of Week 3 when routing is incidental. Conversely, choosing a route, interpreting request arguments or configuring Flask templates requires Week 5. HTML containing the literal words Flask/SQLAlchemy is still Week 2 when only markup is tested.
- REST/API request construction belongs to Week 6. Generic curl/HTTP/URL/network fundamentals belong to Week 1. Serving HTML files belongs to Week 2. Stateful session/cookie behavior belongs to Week 7; authentication and attacks belong to Week 9.
- Python decorators supporting Flask controllers belong to Week 5. Questions testing url_for URL construction belong to Week 5 even when test_request_context is used merely to print the result. Native HTML5 form-validation exercises belong to Week 8.
- Logging is treated as debugging in Week 10. Git, dependency/virtual-environment management and CI/CD support deployment workflows in Week 12.
- Broad-syllabus interpretations: hardware memory/disk processing supports Backend Systems (Week 7); standalone complexity/performance calculations support Website Performance (Week 1); Python argument handling supporting view programs is grouped with Week 3. These subtopics are not separately named in the supplied syllabus.
- Original code images, diagrams, tables, all options and supplied answer keys are preserved. OCR is a mapping aid and is not substituted for source images in the output.

## Source PDFs

| Source | Short exam heading | Questions | Source file |
|---|---|---:|---|
| S01 | 2024 Sept01 ET | 32 | MAD-1-End-Term-1-Sept-2024-Set-QDF1-Quiz-Space.pdf |
| S02 | 2024 Sept01 ET | 32 | MAD-1-End-Term-1-Sept-2024-Set-QDF3-Quiz-Space.pdf |
| S03 | 2026 May10 ET | 25 | MAD-1-End-Term-10-May-2026-Quiz-Space.pdf |
| S04 | 2022 Dec11 ET | 32 | MAD-1-End-Term-11-Dec-2022-Set-ETD1-2-Quiz-Space.pdf |
| S05 | 2022 Dec11 ET | 32 | MAD-1-End-Term-11-Dec-2022-Set-ETD1-Quiz-Space.pdf |
| S06 | 2025 Apr13 ET | 32 | MAD-1-End-Term-13-Apr-2025-Set-QDD1-Quiz-Space.pdf |
| S07 | 2025 Apr13 ET | 32 | MAD-1-End-Term-13-Apr-2025-Set-QDD3-Quiz-Space.pdf |
| S08 | 2025 Dec21 ET | 21 | MAD-1-End-Term-21-Dec-2025-Quiz-Space.pdf |
| S09 | 2024 Dec22 ET | 32 | MAD-1-End-Term-22-Dec-2024-Quiz-Space.pdf |
| S10 | 2023 Dec24 ET | 32 | MAD-1-End-Term-24-Dec-2023-Set-ADD3-Quiz-Space.pdf |
| S11 | 2023 Dec24 ET | 32 | MAD-1-End-Term-24-Dec-2023-Set-FDD1-Quiz-Space.pdf |
| S12 | 2024 Apr28 ET | 32 | MAD-1-End-Term-28-Apr-2024-Set-QDF1-Quiz-Space.pdf |
| S13 | 2024 Apr28 ET | 32 | MAD-1-End-Term-28-Apr-2024-Set-QDF3-Quiz-Space.pdf |
| S14 | 2022 Apr03 ET | 32 | MAD-1-End-Term-3-Apr-2022-Quiz-Space.pdf |
| S15 | 2023 Sept03 ET | 32 | MAD-1-End-Term-3-Sept-2023-Set-QPD1-S1-Quiz-Space.pdf |
| S16 | 2023 Sept03 ET | 32 | MAD-1-End-Term-3-Sept-2023-Set-QPD1-S2-Quiz-Space.pdf |
| S17 | 2023 Apr30 ET | 32 | MAD-1-End-Term-30-Apr-2023-Set-QPD1-S1-Quiz-Space.pdf |
| S18 | 2023 Apr30 ET | 32 | MAD-1-End-Term-30-Apr-2023-Set-QPD1-S2-Quiz-Space.pdf |
| S19 | 2025 Aug31 ET | 32 | MAD-1-End-Term-31-Aug-2025-Set-QDB3-Quiz-Space.pdf |
| S20 | 2025 Aug31 ET | 32 | MAD-1-End-Term-31-Aug-2025-Set-QDD1-Quiz-Space.pdf |
| S21 | 2022 Aug07 ET | 32 | MAD-1-End-Term-7-Aug-2022-Quiz-Space.pdf |
| S22 | 2025 July13 Quiz-1 | 16 | MAD-1-Quiz-1-13-Jul-2025-Quiz-Space.pdf |
| S23 | 2026 Mar15 Quiz-1 | 15 | MAD-1-Quiz-1-15-Mar-2026-Quiz-Space.pdf |
| S24 | 2023 July16 Quiz-1 | 16 | MAD-1-Quiz-1-16-Jul-2023-Quiz-Space.pdf |
| S25 | 2022 Oct16 Quiz-1 | 17 | MAD-1-Quiz-1-16-Oct-2022-Quiz-Space.pdf |
| S26 | 2026 July19 Quiz-1 | 13 | MAD-1-Quiz-1-19-Jul-2026-Set-1-2-Quiz-Space.pdf |
| S27 | 2026 July19 Quiz-1 | 13 | MAD-1-Quiz-1-19-Jul-2026-Set-1-Quiz-Space.pdf |
| S28 | 2025 Feb23 Quiz-1 | 16 | MAD-1-Quiz-1-23-Feb-2025-Quiz-Space.pdf |
| S29 | 2024 Feb25 Quiz-1 | 16 | MAD-1-Quiz-1-25-Feb-2024-Quiz-Space.pdf |
| S30 | 2023 Feb26 Quiz-1 | 16 | MAD-1-Quiz-1-26-Feb-2023-Quiz-Space.pdf |
| S31 | 2025 Oct26 Quiz-1 | 16 | MAD-1-Quiz-1-26-Oct-2025-Quiz-Space.pdf |
| S32 | 2024 Oct27 Quiz-1 | 16 | MAD-1-Quiz-1-27-Oct-2024-Quiz-Space.pdf |
| S33 | 2023 Oct29 Quiz-1 | 16 | MAD-1-Quiz-1-29-Oct-2023-Quiz-Space.pdf |
| S34 | 2022 Jun05 Quiz-1 | 16 | MAD-1-Quiz-1-5-Jun-2022-Quiz-Space.pdf |
| S35 | 2024 July07 Quiz-1 | 16 | MAD-1-Quiz-1-7-Jul-2024-Quiz-Space.pdf |
| S36 | 2024 Dec01 Quiz-2 | 16 | MAD-1-Quiz-2-1-Dec-2024-Quiz-Space.pdf |
| S37 | 2022 July10 Quiz-2 | 16 | MAD-1-Quiz-2-10-Jul-2022-Quiz-Space.pdf |
| S38 | 2026 Apr12 Quiz-2 | 15 | MAD-1-Quiz-2-12-Apr-2026-Quiz-Space.pdf |
| S39 | 2026 Aug16 Quiz-2 | 13 | MAD-1-Quiz-2-16-Aug-2026-Quiz-Space.pdf |
| S40 | 2025 Mar16 Quiz-2 | 16 | MAD-1-Quiz-2-16-Mar-2025-Quiz-Space.pdf |
| S41 | 2025 Nov23 Quiz-2 | 16 | MAD-1-Quiz-2-23-Nov-2025-Quiz-Space.pdf |
| S42 | 2024 Mar24 Quiz-2 | 16 | MAD-1-Quiz-2-24-Mar-2024-Quiz-Space.pdf |
| S43 | 2025 Aug03 Quiz-2 | 16 | MAD-1-Quiz-2-3-Aug-2025-Quiz-Space.pdf |
| S44 | 2023 Dec03 Quiz-2 | 16 | MAD-1-Quiz-2-3-Dec-2023-Quiz-Space.pdf |
| S45 | 2024 Aug04 Quiz-2 | 16 | MAD-1-Quiz-2-4-Aug-2024-Quiz-Space.pdf |
| S46 | 2023 Aug06 Quiz-2 | 16 | MAD-1-Quiz-2-6-Aug-2023-Quiz-Space.pdf |
| S47 | 2023 Jan-Term Quiz-2 | 13 added | IITM official question paper: Jan 2023 term Quiz 2 (App Dev-1 section) |
| S48 | 2025 Dec21 ET | 11 added | IITM official question paper: Sep 2025 term End Term, AN session (App Dev-1 section) |
| S49 | 2026 May10 ET | 7 added | IITM official question paper: Jan 2026 term End Term, FN session (App Dev-1 section) |
| S50 | 2026 Mar15 Quiz-1 | 1 added | IITM official question paper: Jan 2026 term Quiz 1 (App Dev-1 section) |
| S51 | 2026 Apr12 Quiz-2 | 1 added | IITM official question paper: Jan 2026 term Quiz 2 (App Dev-1 section) |
| S52 | 2026 July19 Quiz-1 | 2 added | IITM official question paper: May 2026 term Quiz 1 (App Dev-1 section) |
| S53 | 2026 Aug16 Quiz-2 | 3 added | IITM official question paper: May 2026 term Quiz 2 (App Dev-1 section) |
| S54 | 2026 Sept13 ET | 31 added | IITM official question paper: May 2026 term End Term (App Dev-1 section) |
| S55 | 2026 Nov15 Quiz-1 | 14 added | IITM official question paper: Sep 2026 term Quiz 1 (App Dev-1 section) |
| S56 | 2026 Dec05 Quiz-2 | 14 added | IITM official question paper: Sep 2026 term Quiz 2 (App Dev-1 section) |
| S57 | 2022 Oct16 Quiz-1 | 17 added | IITM official question paper: Sep 2022 term Quiz 1 (App Dev-1 section) |
| S58 | 2022 Sep-Term Quiz-2 | 18 added | IITM official question paper: Sep 2022 term Quiz 2 (App Dev-1 section) |
| S59 | 2022 Jan-Term Quiz-2 | 16 added | IITM official question paper: Jan 2022 term Quiz 2 (App Dev-1 section) |
| S60 | 2022 Jan-Term Quiz-1 | 16 added | IITM official question paper: Jan 2022 term Quiz 1 (App Dev-1 section) |
| S61 | 2021 Sep-Term ET | 32 added | IITM official question paper: Sep 2021 term End Term (App Dev-1 section) |
| S62 | 2021 Sep-Term Quiz-3 | 16 added | IITM official question paper: Sep 2021 term Quiz 3 (App Dev-1 section) |
| S63 | 2021 Sep-Term Quiz-2 | 16 added | IITM official question paper: Sep 2021 term Quiz 2 (App Dev-1 section) |
| S64 | 2021 Sep-Term Quiz-1 | 16 added | IITM official question paper: Sep 2021 term Quiz 1 (App Dev-1 section) |

## Syllabus correction audit — 16 November 2026

Mixed-topic questions remain complete and appear once, under the concept needed to answer them. Incidental framework names do not determine the week.

| Source/question | Previous week | Corrected week | Reason |
|---|---:|---:|---|
| S02 Q20 | 1 | 2 | Serving HTML files and selecting the default HTML document: explicit Week 2 syllabus coverage. |
| S04 Q7 | 1 | 2 | Serving HTML files and selecting the default HTML document: explicit Week 2 syllabus coverage. |
| S05 Q14 | 1 | 2 | Serving HTML files and selecting the default HTML document: explicit Week 2 syllabus coverage. |
| S29 Q3 | 1 | 2 | Serving HTML files and selecting the default HTML document: explicit Week 2 syllabus coverage. |
| S32 Q6 | 1 | 2 | Serving HTML files and selecting the default HTML document: explicit Week 2 syllabus coverage. |
| S03 Q1 | 1 | 5 | Mixed matching question includes HTML and Flask @app.route decorators; requires controller knowledge beyond web foundations. |
| S04 Q8 | 1 | 6 | Mixed API/MVC/routing/stateless matching: API concepts are explicitly introduced in Week 6. |
| S05 Q15 | 1 | 6 | Mixed API/MVC/routing/stateless matching: API concepts are explicitly introduced in Week 6. |
| S09 Q12 | 3 | 4 | Determining the rendered result requires SQLAlchemy filter_by query selection; template loop alone is insufficient. |
| S17 Q8 | 3 | 4 | Determining the rendered result requires SQLAlchemy filter_by query selection; template loop alone is insufficient. |
| S18 Q16 | 3 | 4 | Determining the rendered result requires SQLAlchemy filter_by query selection; template loop alone is insufficient. |
| S21 Q5 | 3 | 5 | Tests Flask route matching, trailing slashes and url_for alongside template rendering. |
| S10 Q9 | 6 | 1 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S11 Q4 | 6 | 1 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S23 Q9 | 6 | 1 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S28 Q2 | 6 | 1 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S21 Q18 | 7 | 1 | Network bandwidth and response size determine website request throughput; hardware specifications are incidental. |
| S25 Q10 | 8 | 2 | Tests CSS selector specificity before and after a stated class removal; no JavaScript implementation is required. |

## PYQ audit — 16 December 2026

Every retained question from 2023 onward was matched to its official IITM paper (App Dev-1 section only in combined papers) and its options, answer key, type and numbers were checked. All answer keys agree with the official keys.

- **Corrections:** S06 Q19 (Week 1): "3 x" was misplaced; the paper reads "before the two machines collide … to be 3 x 10⁸ m/s". S39 Q4 (Week 2): the two list items ran into the sentence; restored as the paper's numbered list with its bold text.
- **Additions:** 97 questions from ten official papers (S47–S56) that were missing from the site, giving 822 questions. Sources S48–S53 add questions the earlier transcriptions skipped from exams already on the site; S47 and S54–S56 are exams that were not on the site. They are numbered by the paper's own question numbers.
- **Not added:** 9 questions that repeat a retained or already-excluded question (listed in the exclusions table), and new 2022 papers.
- **Order:** every week now lists exams newest first. Two sets of the same exam keep their order.
- **Dates:** 2026 Sept13 ET, 2026 Nov15 Quiz-1 and 2026 Dec05 Quiz-2 come from the BS student handbook's exam-date table. The Jan 2023 term Quiz 2 date is not published there, so its heading names the term.

## PYQ audit — 22 December 2026

Every question was compared again with the official IITM papers (App Dev-1 section), this time including the 2022 and 2021 papers.

- **Additions:** 297 questions that were missing, giving 1,119. They come from papers already on the site (questions left out earlier because only the numbers or the ask were different) and from eight papers that were not on the site (S57–S64).
- **Not added:** questions that another paper already has (listed in the exclusions table).
- **Numbering:** an added question carries its position in the App Dev-1 section, counted the same way as the other questions of that source.
- **Answers:** the key printed in the paper is always shown. Where the printed code or data does not agree with the key, a short "Source note" says so below it. Five written questions have no key in the paper; they show "not published" and a worked answer marked as not official.
- **Dates:** the Jan 2022, Sep 2022 (Quiz 2) and Sep 2021 exam dates are not published, so those headings name the term.

## Week counts

| Week | Topic | Questions |
|---|---|---:|
| 1 | Web foundations and performance | 128 |
| 2 | HTML, CSS and information representation | 138 |
| 3 | Presentation layer and Jinja2 | 166 |
| 4 | Databases and SQLAlchemy models | 151 |
| 5 | Flask controllers and routing | 211 |
| 6 | APIs and REST | 95 |
| 7 | Backend systems and application state | 35 |
| 8 | Application frontend and interaction | 71 |
| 9 | Application security | 12 |
| 10 | Testing and debugging | 76 |
| 11 | HTML evolution and accessibility | 12 |
| 12 | Deployment and production workflows | 24 |

## Week 1: Web foundations and performance

Syllabus coverage: Client-server/P2P architecture, MVC and protocols; URLs, networks, bandwidth and latency; Application and algorithm performance.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 14 | 26 | Web foundations and performance |
| S01 | 16 | 26 | Web foundations and performance |
| S01 | 22 | 27 | Web foundations and performance |
| S02 | 9 | 28 | Web foundations and performance |
| S02 | 31 | 28 | Web foundations and performance |
| S03 | 3 | 6 | Web foundations and performance |
| S03 | 10 | 6 | Web foundations and performance |
| S04 | 1 | 56 | Web foundations and performance |
| S04 | 20 | 56 | Web foundations and performance |
| S04 | 31 | 57 | Web foundations and performance |
| S04 | 32 | 58 | Web foundations and performance |
| S05 | 8 | 59 | Web foundations and performance |
| S05 | 27 | 60 | Web foundations and performance |
| S06 | 8 | 16 | Web foundations and performance |
| S06 | 10 | 16 | Web foundations and performance |
| S06 | 19 | 17 | Web foundations and performance |
| S06 | 22 | 17 | Web foundations and performance |
| S07 | 2 | 18 | Web foundations and performance |
| S07 | 5 | 18 | Web foundations and performance |
| S07 | 19 | 18 | Web foundations and performance |
| S09 | 5 | 22 | Web foundations and performance |
| S09 | 7 | 22 | Web foundations and performance |
| S09 | 26 | 22 | Web foundations and performance |
| S10 | 1 | 35 | Web foundations and performance |
| S10 | 4 | 36 | Web foundations and performance |
| S10 | 9 | 36 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S10 | 29 | 37 | Web foundations and performance |
| S10 | 30 | 37 | Web foundations and performance |
| S10 | 31 | 38 | Web foundations and performance |
| S10 | 32 | 38 | Web foundations and performance |
| S11 | 4 | 39 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S11 | 28 | 39 | Web foundations and performance |
| S11 | 29 | 39 | Web foundations and performance |
| S12 | 4 | 31 | Web foundations and performance |
| S12 | 27 | 31 | Web foundations and performance |
| S12 | 28 | 31 | Web foundations and performance |
| S13 | 24 | 32 | Web foundations and performance |
| S14 | 18 | 67 | Web foundations and performance |
| S14 | 21 | 68 | Web foundations and performance |
| S14 | 31 | 68 | Web foundations and performance |
| S14 | 32 | 68 | Web foundations and performance |
| S15 | 1 | 42 | Web foundations and performance |
| S15 | 2 | 42 | Web foundations and performance |
| S15 | 6 | 43 | Web foundations and performance |
| S15 | 7 | 44 | Web foundations and performance |
| S15 | 23 | 44 | Web foundations and performance |
| S15 | 32 | 44 | Web foundations and performance |
| S16 | 24 | 45 | Web foundations and performance |
| S17 | 3 | 49 | Web foundations and performance |
| S17 | 6 | 50 | Web foundations and performance |
| S17 | 27 | 51 | Web foundations and performance |
| S17 | 28 | 51 | Web foundations and performance |
| S18 | 26 | 52 | Web foundations and performance |
| S18 | 28 | 52 | Web foundations and performance |
| S18 | 29 | 53 | Web foundations and performance |
| S19 | 13 | 14 | Web foundations and performance |
| S21 | 11 | 64 | Web foundations and performance |
| S21 | 18 | 64 | Network bandwidth and response size determine website request throughput; hardware specifications are incidental. |
| S21 | 22 | 64 | Web foundations and performance |
| S22 | 10 | 15 | Web foundations and performance |
| S22 | 11 | 15 | Web foundations and performance |
| S23 | 9 | 10 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S23 | 11 | 10 | Web foundations and performance |
| S24 | 1 | 46 | Web foundations and performance |
| S24 | 4 | 47 | Web foundations and performance |
| S24 | 6 | 48 | Web foundations and performance |
| S24 | 9 | 48 | Web foundations and performance |
| S25 | 9 | 62 | Web foundations and performance |
| S26 | 11 | 4 | Web foundations and performance |
| S28 | 10 | 20 | Web foundations and performance |
| S28 | 12 | 21 | Web foundations and performance |
| S29 | 7 | 34 | Web foundations and performance |
| S30 | 11 | 55 | Web foundations and performance |
| S30 | 16 | 55 | Web foundations and performance |
| S31 | 11 | 13 | Web foundations and performance |
| S32 | 1 | 24 | Web foundations and performance |
| S32 | 2 | 24 | Web foundations and performance |
| S32 | 9 | 25 | Web foundations and performance |
| S32 | 11 | 25 | Web foundations and performance |
| S32 | 12 | 25 | Web foundations and performance |
| S33 | 8 | 41 | Web foundations and performance |
| S33 | 12 | 41 | Web foundations and performance |
| S34 | 1 | 66 | Web foundations and performance |
| S34 | 11 | 66 | Web foundations and performance |
| S34 | 16 | 66 | Web foundations and performance |
| S35 | 2 | 30 | Web foundations and performance |
| S35 | 5 | 30 | Web foundations and performance |
| S35 | 12 | 30 | Web foundations and performance |
| S36 | 14 | 23 | Web foundations and performance |
| S36 | 16 | 23 | Web foundations and performance |
| S37 | 15 | 65 | Web foundations and performance |
| S38 | 6 | 8 | Web foundations and performance |
| S40 | 3 | 19 | Web foundations and performance |
| S40 | 7 | 19 | Web foundations and performance |
| S41 | 1 | 12 | Web foundations and performance |
| S41 | 12 | 12 | Web foundations and performance |
| S42 | 7 | 33 | Web foundations and performance |
| S44 | 12 | 40 | Web foundations and performance |
| S45 | 1 | 29 | Web foundations and performance |
| S45 | 3 | 29 | Web foundations and performance |
| S47 | 89 | 54 | Web foundations and performance |
| S49 | 14 | 7 | Web foundations and performance |
| S50 | 2 | 11 | Web foundations and performance |
| S51 | 6 | 9 | Web foundations and performance |
| S52 | 6 | 5 | Web foundations and performance |
| S54 | 13 | 3 | Web foundations and performance |
| S54 | 14 | 3 | Web foundations and performance |
| S54 | 25 | 3 | Web foundations and performance |
| S55 | 4 | 2 | Web foundations and performance |
| S55 | 8 | 2 | Web foundations and performance |
| S56 | 2 | 1 | Web foundations and performance |
| S57 | 9 | 63 | Web foundations and performance |
| S57 | 11 | 63 | Web foundations and performance |
| S58 | 9 | 61 | Web foundations and performance |
| S58 | 13 | 61 | Web foundations and performance |
| S59 | 15 | 69 | Web foundations and performance |
| S60 | 3 | 70 | Web foundations and performance |
| S60 | 9 | 70 | Web foundations and performance |
| S60 | 10 | 71 | Web foundations and performance |
| S60 | 12 | 72 | Web foundations and performance |
| S60 | 13 | 73 | Web foundations and performance |
| S61 | 22 | 74 | Web foundations and performance |
| S62 | 2 | 75 | Web foundations and performance |
| S62 | 6 | 75, 76 | Web foundations and performance |
| S64 | 1 | 77 | Web foundations and performance |
| S64 | 4 | 77 | Web foundations and performance |
| S64 | 5 | 77 | Web foundations and performance |
| S64 | 15 | 77 | Web foundations and performance |

## Week 2: HTML, CSS and information representation

Syllabus coverage: HTML structure and CSS selectors/cascade/layout; Markup and information representation; Character encodings and number representations.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 2 | 42, 43 | HTML, CSS and information representation |
| S01 | 12 | 43 | HTML, CSS and information representation |
| S01 | 21 | 43 | HTML, CSS and information representation |
| S02 | 2 | 44 | HTML, CSS and information representation |
| S02 | 8 | 44, 45 | HTML, CSS and information representation |
| S02 | 10 | 46 | HTML, CSS and information representation |
| S02 | 12 | 47, 48 | HTML, CSS and information representation |
| S02 | 20 | 48, 49 | Serving HTML files and selecting the default HTML document: explicit Week 2 syllabus coverage. |
| S03 | 8 | 12 | HTML, CSS and information representation |
| S03 | 14 | 13 | HTML, CSS and information representation |
| S04 | 3 | 103 | HTML, CSS and information representation |
| S04 | 23 | 103 | HTML, CSS and information representation |
| S05 | 7 | 104 | HTML, CSS and information representation |
| S05 | 10 | 104 | HTML, CSS and information representation |
| S05 | 14 | 104, 105 | Serving HTML files and selecting the default HTML document: explicit Week 2 syllabus coverage. |
| S06 | 7 | 28 | HTML, CSS and information representation |
| S06 | 9 | 29 | HTML, CSS and information representation |
| S07 | 1 | 30 | HTML, CSS and information representation |
| S07 | 9 | 30, 31 | HTML, CSS and information representation |
| S09 | 15 | 36, 37 | HTML, CSS and information representation |
| S09 | 24 | 38 | HTML, CSS and information representation |
| S09 | 25 | 39 | HTML, CSS and information representation |
| S10 | 2 | 65, 66 | HTML, CSS and information representation |
| S10 | 7 | 66 | HTML, CSS and information representation |
| S10 | 10 | 66 | HTML, CSS and information representation |
| S10 | 26 | 67, 68 | HTML, CSS and information representation |
| S11 | 2 | 69 | HTML, CSS and information representation |
| S11 | 8 | 70 | HTML, CSS and information representation |
| S11 | 12 | 71, 72 | HTML, CSS and information representation |
| S11 | 23 | 72, 73 | HTML, CSS and information representation |
| S12 | 17 | 54 | HTML, CSS and information representation |
| S12 | 23 | 55, 56 | HTML, CSS and information representation |
| S13 | 22 | 57, 58 | HTML, CSS and information representation |
| S14 | 1 | 130 | HTML, CSS and information representation |
| S14 | 2 | 130 | HTML, CSS and information representation |
| S14 | 3 | 131 | HTML, CSS and information representation |
| S14 | 13 | 132, 133 | HTML, CSS and information representation |
| S14 | 19 | 133, 134 | HTML, CSS and information representation |
| S15 | 11 | 79, 80 | HTML, CSS and information representation |
| S15 | 12 | 80 | HTML, CSS and information representation |
| S16 | 5 | 81 | HTML, CSS and information representation |
| S16 | 6 | 81, 82 | HTML, CSS and information representation |
| S17 | 1 | 89 | HTML, CSS and information representation |
| S17 | 10 | 90, 91 | HTML, CSS and information representation |
| S17 | 11 | 92, 93 | HTML, CSS and information representation |
| S17 | 15 | 93 | HTML, CSS and information representation |
| S17 | 16 | 93 | HTML, CSS and information representation |
| S17 | 17 | 94 | HTML, CSS and information representation |
| S18 | 1 | 95 | HTML, CSS and information representation |
| S18 | 13 | 95 | HTML, CSS and information representation |
| S18 | 19 | 96, 97 | HTML, CSS and information representation |
| S18 | 25 | 98, 99 | HTML, CSS and information representation |
| S19 | 15 | 21 | HTML, CSS and information representation |
| S20 | 11 | 22 | HTML, CSS and information representation |
| S20 | 14 | 23 | HTML, CSS and information representation |
| S21 | 6 | 119, 120 | HTML, CSS and information representation |
| S21 | 7 | 120, 121 | HTML, CSS and information representation |
| S21 | 21 | 121 | HTML, CSS and information representation |
| S21 | 28 | 122, 123, 124 | HTML, CSS and information representation |
| S22 | 1 | 25 | HTML, CSS and information representation |
| S22 | 3 | 26 | HTML, CSS and information representation |
| S22 | 7 | 27 | HTML, CSS and information representation |
| S23 | 2 | 15, 16 | HTML, CSS and information representation |
| S23 | 10 | 16 | HTML, CSS and information representation |
| S23 | 13 | 16 | HTML, CSS and information representation |
| S23 | 14 | 17 | HTML, CSS and information representation |
| S24 | 2 | 83 | HTML, CSS and information representation |
| S24 | 5 | 83 | HTML, CSS and information representation |
| S24 | 8 | 84, 85 | HTML, CSS and information representation |
| S24 | 10 | 85, 86 | HTML, CSS and information representation |
| S24 | 13 | 86, 87, 88 | HTML, CSS and information representation |
| S25 | 5 | 107, 108 | HTML, CSS and information representation |
| S25 | 7 | 109 | HTML, CSS and information representation |
| S25 | 10 | 110 | Tests CSS selector specificity before and after a stated class removal; no JavaScript implementation is required. |
| S25 | 13 | 111 | HTML, CSS and information representation |
| S26 | 1 | 8 | HTML, CSS and information representation |
| S28 | 1 | 32 | HTML, CSS and information representation |
| S28 | 3 | 32 | HTML, CSS and information representation |
| S28 | 5 | 33, 34 | HTML, CSS and information representation |
| S28 | 6 | 34 | HTML, CSS and information representation |
| S28 | 13 | 35 | HTML, CSS and information representation |
| S29 | 1 | 60, 61 | HTML, CSS and information representation |
| S29 | 4 | 61, 62 | HTML, CSS and information representation |
| S29 | 9 | 63, 64 | HTML, CSS and information representation |
| S29 | 11 | 64 | HTML, CSS and information representation |
| S30 | 3 | 101 | HTML, CSS and information representation |
| S30 | 7 | 101 | HTML, CSS and information representation |
| S30 | 9 | 102 | HTML, CSS and information representation |
| S31 | 3 | 18 | HTML, CSS and information representation |
| S31 | 9 | 19 | HTML, CSS and information representation |
| S31 | 12 | 20 | HTML, CSS and information representation |
| S32 | 3 | 41 | HTML, CSS and information representation |
| S33 | 3 | 74 | HTML, CSS and information representation |
| S33 | 4 | 75, 76 | HTML, CSS and information representation |
| S33 | 7 | 77 | HTML, CSS and information representation |
| S33 | 15 | 77, 78 | HTML, CSS and information representation |
| S34 | 2 | 126 | HTML, CSS and information representation |
| S34 | 3 | 126 | HTML, CSS and information representation |
| S34 | 4 | 127 | HTML, CSS and information representation |
| S34 | 5 | 128, 129 | HTML, CSS and information representation |
| S35 | 6 | 50 | HTML, CSS and information representation |
| S35 | 8 | 51 | HTML, CSS and information representation |
| S35 | 11 | 52, 53 | HTML, CSS and information representation |
| S36 | 9 | 40 | HTML, CSS and information representation |
| S37 | 13 | 125 | HTML, CSS and information representation |
| S38 | 7 | 14 | HTML, CSS and information representation |
| S39 | 4 | 7 | HTML, CSS and information representation |
| S42 | 5 | 59 | HTML, CSS and information representation |
| S43 | 14 | 24 | HTML, CSS and information representation |
| S47 | 85 | 100 | HTML, CSS and information representation |
| S52 | 2 | 9 | HTML, CSS and information representation |
| S52 | 14 | 9 | HTML, CSS and information representation |
| S52 | 16 | 10, 11 | HTML, CSS and information representation |
| S54 | 5 | 6 | HTML, CSS and information representation |
| S55 | 2 | 2 | HTML, CSS and information representation |
| S55 | 6 | 3 | HTML, CSS and information representation |
| S55 | 11 | 4, 5 | HTML, CSS and information representation |
| S55 | 13 | 5 | HTML, CSS and information representation |
| S56 | 3 | 1 | HTML, CSS and information representation |
| S57 | 1 | 112 | HTML, CSS and information representation |
| S57 | 5 | 113, 114, 115 | HTML, CSS and information representation |
| S57 | 7 | 116 | HTML, CSS and information representation |
| S57 | 10 | 117 | HTML, CSS and information representation |
| S57 | 13 | 118 | HTML, CSS and information representation |
| S58 | 18 | 106 | HTML, CSS and information representation |
| S60 | 1 | 135 | HTML, CSS and information representation |
| S60 | 2 | 136, 137 | HTML, CSS and information representation |
| S60 | 6 | 138 | HTML, CSS and information representation |
| S60 | 16 | 138 | HTML, CSS and information representation |
| S61 | 5 | 139 | HTML, CSS and information representation |
| S61 | 9 | 140 | HTML, CSS and information representation |
| S61 | 29 | 141 | HTML, CSS and information representation |
| S61 | 30 | 141 | HTML, CSS and information representation |
| S62 | 15 | 142 | HTML, CSS and information representation |
| S64 | 6 | 143 | HTML, CSS and information representation |
| S64 | 7 | 144, 145, 146 | HTML, CSS and information representation |
| S64 | 13 | 146 | HTML, CSS and information representation |
| S64 | 16 | 147 | HTML, CSS and information representation |

## Week 3: Presentation layer and Jinja2

Syllabus coverage: Python formatting and command-line inputs supporting views; Jinja2 expressions, filters, loops and inheritance; Dynamic HTML generation.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 1 | 74 | Presentation layer and Jinja2 |
| S01 | 17 | 75, 76 | Presentation layer and Jinja2 |
| S01 | 19 | 77, 78 | Presentation layer and Jinja2 |
| S01 | 23 | 79 | Presentation layer and Jinja2 |
| S02 | 4 | 80 | Presentation layer and Jinja2 |
| S03 | 12 | 15 | Presentation layer and Jinja2 |
| S03 | 22 | 16 | Presentation layer and Jinja2 |
| S04 | 4 | 135 | Presentation layer and Jinja2 |
| S04 | 11 | 136 | Presentation layer and Jinja2 |
| S04 | 19 | 137 | Presentation layer and Jinja2 |
| S04 | 24 | 138 | Presentation layer and Jinja2 |
| S04 | 25 | 139 | Presentation layer and Jinja2 |
| S05 | 11 | 140 | Presentation layer and Jinja2 |
| S05 | 20 | 141 | Presentation layer and Jinja2 |
| S05 | 24 | 142 | Presentation layer and Jinja2 |
| S06 | 1 | 52 | Presentation layer and Jinja2 |
| S06 | 2 | 53 | Presentation layer and Jinja2 |
| S06 | 17 | 54, 55 | Presentation layer and Jinja2 |
| S06 | 21 | 55, 56 | Presentation layer and Jinja2 |
| S07 | 20 | 57 | Presentation layer and Jinja2 |
| S08 | 1 | 26, 27 | Presentation layer and Jinja2 |
| S08 | 2 | 27 | Presentation layer and Jinja2 |
| S09 | 2 | 68, 69 | Presentation layer and Jinja2 |
| S09 | 3 | 69 | Presentation layer and Jinja2 |
| S09 | 14 | 70 | Presentation layer and Jinja2 |
| S09 | 17 | 71 | Presentation layer and Jinja2 |
| S10 | 11 | 101 | Presentation layer and Jinja2 |
| S10 | 16 | 102 | Presentation layer and Jinja2 |
| S10 | 17 | 103, 104, 105 | Presentation layer and Jinja2 |
| S10 | 25 | 105 | Presentation layer and Jinja2 |
| S11 | 3 | 106 | Presentation layer and Jinja2 |
| S11 | 5 | 106 | Presentation layer and Jinja2 |
| S11 | 19 | 107, 108 | Presentation layer and Jinja2 |
| S12 | 1 | 85 | Presentation layer and Jinja2 |
| S12 | 10 | 86, 87 | Presentation layer and Jinja2 |
| S12 | 16 | 87 | Presentation layer and Jinja2 |
| S12 | 20 | 88, 89 | Presentation layer and Jinja2 |
| S12 | 26 | 90 | Presentation layer and Jinja2 |
| S12 | 31 | 91 | Presentation layer and Jinja2 |
| S12 | 32 | 92 | Presentation layer and Jinja2 |
| S13 | 13 | 93 | Presentation layer and Jinja2 |
| S13 | 14 | 94 | Presentation layer and Jinja2 |
| S13 | 31 | 94, 95 | Presentation layer and Jinja2 |
| S13 | 32 | 95, 96 | Presentation layer and Jinja2 |
| S14 | 6 | 179, 180 | Presentation layer and Jinja2 |
| S14 | 17 | 180, 181 | Presentation layer and Jinja2 |
| S14 | 20 | 182, 183 | Presentation layer and Jinja2 |
| S14 | 22 | 183, 184 | Presentation layer and Jinja2 |
| S14 | 25 | 185 | Presentation layer and Jinja2 |
| S14 | 26 | 186, 187, 188 | Presentation layer and Jinja2 |
| S15 | 9 | 113 | Presentation layer and Jinja2 |
| S15 | 13 | 114, 115 | Presentation layer and Jinja2 |
| S15 | 14 | 116 | Presentation layer and Jinja2 |
| S15 | 28 | 117, 118 | Presentation layer and Jinja2 |
| S16 | 18 | 119 | Presentation layer and Jinja2 |
| S17 | 5 | 125 | Presentation layer and Jinja2 |
| S17 | 23 | 125, 126 | Presentation layer and Jinja2 |
| S18 | 11 | 127 | Presentation layer and Jinja2 |
| S18 | 27 | 128, 129 | Presentation layer and Jinja2 |
| S19 | 9 | 39 | Presentation layer and Jinja2 |
| S19 | 12 | 39 | Presentation layer and Jinja2 |
| S19 | 21 | 40 | Presentation layer and Jinja2 |
| S20 | 17 | 41, 42 | Presentation layer and Jinja2 |
| S21 | 2 | 159, 160, 161 | Presentation layer and Jinja2 |
| S21 | 9 | 161, 162 | Presentation layer and Jinja2 |
| S21 | 16 | 163 | Presentation layer and Jinja2 |
| S21 | 17 | 164 | Presentation layer and Jinja2 |
| S21 | 25 | 165 | Presentation layer and Jinja2 |
| S22 | 4 | 44 | Presentation layer and Jinja2 |
| S22 | 5 | 45 | Presentation layer and Jinja2 |
| S22 | 8 | 46 | Presentation layer and Jinja2 |
| S22 | 9 | 47, 48 | Presentation layer and Jinja2 |
| S22 | 12 | 48, 49 | Presentation layer and Jinja2 |
| S22 | 13 | 50 | Presentation layer and Jinja2 |
| S22 | 14 | 51 | Presentation layer and Jinja2 |
| S23 | 5 | 21 | Presentation layer and Jinja2 |
| S23 | 6 | 22 | Presentation layer and Jinja2 |
| S23 | 7 | 23 | Presentation layer and Jinja2 |
| S23 | 12 | 23 | Presentation layer and Jinja2 |
| S23 | 15 | 24 | Presentation layer and Jinja2 |
| S24 | 7 | 120 | Presentation layer and Jinja2 |
| S24 | 11 | 121, 122 | Presentation layer and Jinja2 |
| S24 | 12 | 123 | Presentation layer and Jinja2 |
| S24 | 14 | 124 | Presentation layer and Jinja2 |
| S25 | 4 | 145 | Presentation layer and Jinja2 |
| S25 | 12 | 146, 147 | Presentation layer and Jinja2 |
| S25 | 14 | 148, 149, 150 | Presentation layer and Jinja2 |
| S26 | 7 | 10 | Presentation layer and Jinja2 |
| S26 | 13 | 11 | Presentation layer and Jinja2 |
| S28 | 7 | 60, 61, 62 | Presentation layer and Jinja2 |
| S28 | 8 | 62 | Presentation layer and Jinja2 |
| S28 | 9 | 63 | Presentation layer and Jinja2 |
| S28 | 14 | 64, 65 | Presentation layer and Jinja2 |
| S28 | 15 | 66 | Presentation layer and Jinja2 |
| S28 | 16 | 67 | Presentation layer and Jinja2 |
| S29 | 5 | 98 | Presentation layer and Jinja2 |
| S29 | 6 | 99, 100 | Presentation layer and Jinja2 |
| S29 | 10 | 100 | Presentation layer and Jinja2 |
| S30 | 4 | 132 | Presentation layer and Jinja2 |
| S30 | 5 | 133 | Presentation layer and Jinja2 |
| S30 | 10 | 134 | Presentation layer and Jinja2 |
| S31 | 1 | 35 | Presentation layer and Jinja2 |
| S31 | 5 | 36 | Presentation layer and Jinja2 |
| S31 | 6 | 37 | Presentation layer and Jinja2 |
| S31 | 7 | 38 | Presentation layer and Jinja2 |
| S32 | 4 | 72 | Presentation layer and Jinja2 |
| S32 | 7 | 73 | Presentation layer and Jinja2 |
| S33 | 5 | 110 | Presentation layer and Jinja2 |
| S33 | 9 | 111 | Presentation layer and Jinja2 |
| S33 | 10 | 112 | Presentation layer and Jinja2 |
| S33 | 14 | 112 | Presentation layer and Jinja2 |
| S34 | 6 | 170 | Presentation layer and Jinja2 |
| S34 | 7 | 171, 172, 173 | Presentation layer and Jinja2 |
| S34 | 10 | 174 | Presentation layer and Jinja2 |
| S34 | 14 | 175, 176 | Presentation layer and Jinja2 |
| S34 | 15 | 177, 178 | Presentation layer and Jinja2 |
| S35 | 3 | 81 | Presentation layer and Jinja2 |
| S35 | 7 | 82 | Presentation layer and Jinja2 |
| S35 | 10 | 83, 84 | Presentation layer and Jinja2 |
| S37 | 6 | 166, 167 | Presentation layer and Jinja2 |
| S37 | 14 | 168, 169 | Presentation layer and Jinja2 |
| S39 | 5 | 9 | Presentation layer and Jinja2 |
| S40 | 5 | 58, 59 | Presentation layer and Jinja2 |
| S42 | 6 | 97 | Presentation layer and Jinja2 |
| S43 | 7 | 43 | Presentation layer and Jinja2 |
| S44 | 6 | 109 | Presentation layer and Jinja2 |
| S47 | 92 | 130, 131 | Presentation layer and Jinja2 |
| S48 | 2 | 28, 29 | Presentation layer and Jinja2 |
| S48 | 8 | 29, 30, 31 | Presentation layer and Jinja2 |
| S48 | 14 | 31, 32 | Presentation layer and Jinja2 |
| S48 | 15 | 33, 34 | Presentation layer and Jinja2 |
| S49 | 10 | 17 | Presentation layer and Jinja2 |
| S49 | 17 | 18, 19 | Presentation layer and Jinja2 |
| S50 | 14 | 25 | Presentation layer and Jinja2 |
| S51 | 12 | 20 | Presentation layer and Jinja2 |
| S52 | 12 | 12 | Presentation layer and Jinja2 |
| S52 | 15 | 13, 14 | Presentation layer and Jinja2 |
| S54 | 4 | 6 | Presentation layer and Jinja2 |
| S54 | 6 | 7 | Presentation layer and Jinja2 |
| S54 | 7 | 7 | Presentation layer and Jinja2 |
| S54 | 23 | 8 | Presentation layer and Jinja2 |
| S55 | 3 | 2 | Presentation layer and Jinja2 |
| S55 | 5 | 3 | Presentation layer and Jinja2 |
| S55 | 9 | 4 | Presentation layer and Jinja2 |
| S55 | 14 | 5 | Presentation layer and Jinja2 |
| S56 | 10 | 1 | Presentation layer and Jinja2 |
| S57 | 3 | 151, 152 | Presentation layer and Jinja2 |
| S57 | 4 | 153 | Presentation layer and Jinja2 |
| S57 | 12 | 154, 155, 156 | Presentation layer and Jinja2 |
| S57 | 14 | 156, 157, 158 | Presentation layer and Jinja2 |
| S58 | 10 | 143, 144 | Presentation layer and Jinja2 |
| S59 | 4 | 189 | Presentation layer and Jinja2 |
| S59 | 10 | 190 | Presentation layer and Jinja2 |
| S60 | 4 | 191, 192 | Presentation layer and Jinja2 |
| S60 | 5 | 192 | Presentation layer and Jinja2 |
| S60 | 7 | 193 | Presentation layer and Jinja2 |
| S60 | 14 | 194 | Presentation layer and Jinja2 |
| S60 | 15 | 195 | Presentation layer and Jinja2 |
| S61 | 1 | 196 | Presentation layer and Jinja2 |
| S61 | 6 | 196 | Presentation layer and Jinja2 |
| S63 | 6 | 197, 198 | Presentation layer and Jinja2 |
| S64 | 2 | 199 | Presentation layer and Jinja2 |
| S64 | 8 | 200 | Presentation layer and Jinja2 |
| S64 | 9 | 200 | Presentation layer and Jinja2 |
| S64 | 10 | 201, 202, 203 | Presentation layer and Jinja2 |
| S64 | 11 | 204 | Presentation layer and Jinja2 |

## Week 4: Databases and SQLAlchemy models

Syllabus coverage: SQLite, SQL and database design; SQLAlchemy models, keys and relationships; Queries, transactions, indexing and migrations.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 15 | 57 | Databases and SQLAlchemy models |
| S01 | 26 | 58, 59 | Databases and SQLAlchemy models |
| S02 | 24 | 60 | Databases and SQLAlchemy models |
| S02 | 26 | 61 | Databases and SQLAlchemy models |
| S02 | 27 | 61 | Databases and SQLAlchemy models |
| S03 | 4 | 12 | Databases and SQLAlchemy models |
| S03 | 9 | 12 | Databases and SQLAlchemy models |
| S04 | 15 | 105 | Databases and SQLAlchemy models |
| S04 | 17 | 105 | Databases and SQLAlchemy models |
| S04 | 22 | 106, 107 | Databases and SQLAlchemy models |
| S04 | 26 | 107 | Databases and SQLAlchemy models |
| S04 | 27 | 108, 109 | Databases and SQLAlchemy models |
| S05 | 17 | 110 | Databases and SQLAlchemy models |
| S05 | 19 | 110 | Databases and SQLAlchemy models |
| S05 | 23 | 111, 112 | Databases and SQLAlchemy models |
| S06 | 4 | 37 | Databases and SQLAlchemy models |
| S06 | 31 | 38 | Databases and SQLAlchemy models |
| S06 | 32 | 39, 40 | Databases and SQLAlchemy models |
| S07 | 7 | 41 | Databases and SQLAlchemy models |
| S07 | 15 | 42, 43 | Databases and SQLAlchemy models |
| S07 | 27 | 43 | Databases and SQLAlchemy models |
| S07 | 28 | 44 | Databases and SQLAlchemy models |
| S08 | 10 | 18 | Databases and SQLAlchemy models |
| S09 | 1 | 51 | Databases and SQLAlchemy models |
| S09 | 4 | 51 | Databases and SQLAlchemy models |
| S09 | 12 | 52, 53 | Determining the rendered result requires SQLAlchemy filter_by query selection; template loop alone is insufficient. |
| S09 | 23 | 53 | Databases and SQLAlchemy models |
| S10 | 15 | 75 | Databases and SQLAlchemy models |
| S10 | 23 | 75 | Databases and SQLAlchemy models |
| S10 | 24 | 76 | Databases and SQLAlchemy models |
| S11 | 6 | 77 | Databases and SQLAlchemy models |
| S11 | 15 | 77 | Databases and SQLAlchemy models |
| S12 | 8 | 67 | Databases and SQLAlchemy models |
| S12 | 9 | 68 | Databases and SQLAlchemy models |
| S12 | 18 | 69 | Databases and SQLAlchemy models |
| S12 | 25 | 69 | Databases and SQLAlchemy models |
| S13 | 17 | 70 | Databases and SQLAlchemy models |
| S13 | 25 | 70 | Databases and SQLAlchemy models |
| S14 | 12 | 143 | Databases and SQLAlchemy models |
| S14 | 23 | 144, 145 | Databases and SQLAlchemy models |
| S14 | 24 | 146 | Databases and SQLAlchemy models |
| S15 | 3 | 85 | Databases and SQLAlchemy models |
| S15 | 19 | 85, 86 | Databases and SQLAlchemy models |
| S15 | 21 | 86, 87 | Databases and SQLAlchemy models |
| S15 | 22 | 88 | Databases and SQLAlchemy models |
| S16 | 7 | 89 | Databases and SQLAlchemy models |
| S17 | 12 | 90, 91 | Databases and SQLAlchemy models |
| S17 | 14 | 91, 92 | Databases and SQLAlchemy models |
| S17 | 29 | 93 | Databases and SQLAlchemy models |
| S17 | 30 | 94 | Databases and SQLAlchemy models |
| S18 | 16 | 95, 96 | Databases and SQLAlchemy models |
| S18 | 20 | 97 | Databases and SQLAlchemy models |
| S19 | 1 | 29 | Databases and SQLAlchemy models |
| S19 | 2 | 29 | Databases and SQLAlchemy models |
| S19 | 14 | 30 | Databases and SQLAlchemy models |
| S20 | 28 | 31, 32 | Databases and SQLAlchemy models |
| S21 | 4 | 130 | Databases and SQLAlchemy models |
| S21 | 8 | 131, 132 | Databases and SQLAlchemy models |
| S21 | 29 | 132, 133 | Databases and SQLAlchemy models |
| S21 | 30 | 133 | Databases and SQLAlchemy models |
| S25 | 2 | 117 | Databases and SQLAlchemy models |
| S25 | 8 | 117, 118 | Databases and SQLAlchemy models |
| S25 | 15 | 119 | Databases and SQLAlchemy models |
| S25 | 16 | 120, 121 | Databases and SQLAlchemy models |
| S25 | 17 | 121, 122 | Databases and SQLAlchemy models |
| S28 | 4 | 48 | Databases and SQLAlchemy models |
| S28 | 11 | 49, 50 | Databases and SQLAlchemy models |
| S29 | 14 | 74 | Databases and SQLAlchemy models |
| S30 | 6 | 101 | Databases and SQLAlchemy models |
| S30 | 12 | 102 | Databases and SQLAlchemy models |
| S30 | 15 | 103, 104 | Databases and SQLAlchemy models |
| S33 | 13 | 84 | Databases and SQLAlchemy models |
| S34 | 8 | 140 | Databases and SQLAlchemy models |
| S34 | 9 | 141, 142 | Databases and SQLAlchemy models |
| S35 | 4 | 66 | Databases and SQLAlchemy models |
| S35 | 14 | 66 | Databases and SQLAlchemy models |
| S36 | 2 | 54, 55 | Databases and SQLAlchemy models |
| S36 | 10 | 55, 56 | Databases and SQLAlchemy models |
| S37 | 3 | 134 | Databases and SQLAlchemy models |
| S37 | 4 | 135 | Databases and SQLAlchemy models |
| S37 | 5 | 136 | Databases and SQLAlchemy models |
| S37 | 7 | 137, 138 | Databases and SQLAlchemy models |
| S37 | 11 | 139 | Databases and SQLAlchemy models |
| S38 | 1 | 16 | Databases and SQLAlchemy models |
| S38 | 14 | 16 | Databases and SQLAlchemy models |
| S38 | 15 | 17 | Databases and SQLAlchemy models |
| S40 | 1 | 45 | Databases and SQLAlchemy models |
| S40 | 10 | 45, 46 | Databases and SQLAlchemy models |
| S40 | 13 | 47 | Databases and SQLAlchemy models |
| S41 | 8 | 27 | Databases and SQLAlchemy models |
| S41 | 9 | 27 | Databases and SQLAlchemy models |
| S41 | 16 | 28 | Databases and SQLAlchemy models |
| S42 | 8 | 71, 72 | Databases and SQLAlchemy models |
| S42 | 14 | 73 | Databases and SQLAlchemy models |
| S43 | 3 | 33 | Databases and SQLAlchemy models |
| S43 | 12 | 33 | Databases and SQLAlchemy models |
| S43 | 15 | 34, 35 | Databases and SQLAlchemy models |
| S43 | 16 | 35, 36 | Databases and SQLAlchemy models |
| S44 | 1 | 78, 79 | Databases and SQLAlchemy models |
| S44 | 5 | 79 | Databases and SQLAlchemy models |
| S44 | 8 | 80 | Databases and SQLAlchemy models |
| S44 | 9 | 81 | Databases and SQLAlchemy models |
| S44 | 11 | 82, 83 | Databases and SQLAlchemy models |
| S45 | 2 | 62 | Databases and SQLAlchemy models |
| S45 | 4 | 63, 64 | Databases and SQLAlchemy models |
| S45 | 13 | 64, 65 | Databases and SQLAlchemy models |
| S47 | 90 | 98 | Databases and SQLAlchemy models |
| S47 | 98 | 99, 100 | Databases and SQLAlchemy models |
| S48 | 7 | 19, 20 | Databases and SQLAlchemy models |
| S48 | 16 | 20, 21, 22 | Databases and SQLAlchemy models |
| S48 | 17 | 22, 23, 24 | Databases and SQLAlchemy models |
| S48 | 18 | 25, 26 | Databases and SQLAlchemy models |
| S49 | 5 | 13 | Databases and SQLAlchemy models |
| S49 | 28 | 14, 15 | Databases and SQLAlchemy models |
| S53 | 2 | 9 | Databases and SQLAlchemy models |
| S53 | 3 | 10 | Databases and SQLAlchemy models |
| S53 | 4 | 11 | Databases and SQLAlchemy models |
| S54 | 8 | 3 | Databases and SQLAlchemy models |
| S54 | 18 | 4, 5 | Databases and SQLAlchemy models |
| S54 | 19 | 5, 6 | Databases and SQLAlchemy models |
| S54 | 30 | 6, 7 | Databases and SQLAlchemy models |
| S54 | 31 | 7, 8 | Databases and SQLAlchemy models |
| S56 | 11 | 1 | Databases and SQLAlchemy models |
| S56 | 13 | 1 | Databases and SQLAlchemy models |
| S56 | 14 | 2 | Databases and SQLAlchemy models |
| S57 | 2 | 123 | Databases and SQLAlchemy models |
| S57 | 8 | 123, 124 | Databases and SQLAlchemy models |
| S57 | 15 | 125 | Databases and SQLAlchemy models |
| S57 | 16 | 126, 127 | Databases and SQLAlchemy models |
| S57 | 17 | 128, 129 | Databases and SQLAlchemy models |
| S58 | 3 | 113 | Databases and SQLAlchemy models |
| S58 | 4 | 114 | Databases and SQLAlchemy models |
| S58 | 5 | 114 | Databases and SQLAlchemy models |
| S58 | 8 | 115 | Databases and SQLAlchemy models |
| S58 | 16 | 116 | Databases and SQLAlchemy models |
| S59 | 1 | 147, 148 | Databases and SQLAlchemy models |
| S59 | 2 | 148 | Databases and SQLAlchemy models |
| S59 | 14 | 149 | Databases and SQLAlchemy models |
| S60 | 8 | 150, 151 | Databases and SQLAlchemy models |
| S60 | 11 | 151 | Databases and SQLAlchemy models |
| S61 | 19 | 152 | Databases and SQLAlchemy models |
| S61 | 21 | 153, 154 | Databases and SQLAlchemy models |
| S63 | 1 | 155 | Databases and SQLAlchemy models |
| S63 | 2 | 156, 157 | Databases and SQLAlchemy models |
| S63 | 3 | 157, 158 | Databases and SQLAlchemy models |
| S63 | 4 | 158 | Databases and SQLAlchemy models |
| S63 | 5 | 159 | Databases and SQLAlchemy models |
| S63 | 7 | 160, 161 | Databases and SQLAlchemy models |
| S63 | 9 | 161, 162 | Databases and SQLAlchemy models |
| S64 | 3 | 163 | Databases and SQLAlchemy models |
| S64 | 14 | 164, 165 | Databases and SQLAlchemy models |

## Week 5: Flask controllers and routing

Syllabus coverage: Flask application setup and routes; HTTP request/response handling and redirects; Connecting templates and models to controllers.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 3 | 109 | Flask controllers and routing |
| S01 | 4 | 110 | Flask controllers and routing |
| S01 | 10 | 111, 112 | Flask controllers and routing |
| S01 | 24 | 112 | Flask controllers and routing |
| S01 | 25 | 113 | Flask controllers and routing |
| S01 | 27 | 114 | Flask controllers and routing |
| S01 | 29 | 115, 116 | Flask controllers and routing |
| S01 | 30 | 116 | Flask controllers and routing |
| S01 | 31 | 117, 118 | Flask controllers and routing |
| S01 | 32 | 118, 119 | Flask controllers and routing |
| S02 | 25 | 120 | Flask controllers and routing |
| S02 | 28 | 121 | Flask controllers and routing |
| S02 | 30 | 122, 123 | Flask controllers and routing |
| S03 | 1 | 27 | Mixed matching question includes HTML and Flask @app.route decorators; requires controller knowledge beyond web foundations. |
| S03 | 6 | 28 | Flask controllers and routing |
| S03 | 7 | 29 | Flask controllers and routing |
| S03 | 16 | 30 | Flask controllers and routing |
| S03 | 17 | 31 | Flask controllers and routing |
| S03 | 23 | 32 | Flask controllers and routing |
| S03 | 25 | 33 | Flask controllers and routing |
| S04 | 5 | 185 | Flask controllers and routing |
| S04 | 12 | 186 | Flask controllers and routing |
| S04 | 13 | 186 | Flask controllers and routing |
| S04 | 21 | 187, 188 | Flask controllers and routing |
| S05 | 5 | 189 | Flask controllers and routing |
| S05 | 22 | 190, 191 | Flask controllers and routing |
| S06 | 6 | 83 | Flask controllers and routing |
| S06 | 11 | 84 | Flask controllers and routing |
| S06 | 15 | 85 | Flask controllers and routing |
| S06 | 20 | 86 | Flask controllers and routing |
| S06 | 26 | 87 | Flask controllers and routing |
| S06 | 27 | 88 | Flask controllers and routing |
| S06 | 28 | 89 | Flask controllers and routing |
| S08 | 3 | 40 | Flask controllers and routing |
| S09 | 6 | 95 | Flask controllers and routing |
| S09 | 13 | 96 | Flask controllers and routing |
| S09 | 18 | 97 | Flask controllers and routing |
| S09 | 20 | 98 | Flask controllers and routing |
| S09 | 27 | 99 | Flask controllers and routing |
| S09 | 28 | 100 | Flask controllers and routing |
| S10 | 21 | 152 | Flask controllers and routing |
| S10 | 22 | 153 | Flask controllers and routing |
| S10 | 27 | 154 | Flask controllers and routing |
| S11 | 17 | 155 | Flask controllers and routing |
| S11 | 24 | 155, 156 | Flask controllers and routing |
| S11 | 27 | 156, 157 | Flask controllers and routing |
| S12 | 2 | 136 | Flask controllers and routing |
| S12 | 12 | 137 | Flask controllers and routing |
| S12 | 29 | 138, 139 | Flask controllers and routing |
| S13 | 2 | 140 | Flask controllers and routing |
| S13 | 10 | 141 | Flask controllers and routing |
| S14 | 8 | 212 | Flask controllers and routing |
| S14 | 15 | 213, 214 | Flask controllers and routing |
| S14 | 27 | 214 | Flask controllers and routing |
| S14 | 29 | 215, 216 | Flask controllers and routing |
| S15 | 8 | 163, 164 | Flask controllers and routing |
| S15 | 25 | 164, 165 | Flask controllers and routing |
| S15 | 27 | 165 | Flask controllers and routing |
| S15 | 30 | 166 | Flask controllers and routing |
| S15 | 31 | 167 | Flask controllers and routing |
| S16 | 31 | 168 | Flask controllers and routing |
| S17 | 13 | 177 | Flask controllers and routing |
| S17 | 21 | 178, 179 | Flask controllers and routing |
| S18 | 2 | 180 | Flask controllers and routing |
| S18 | 21 | 181 | Flask controllers and routing |
| S19 | 4 | 58 | Flask controllers and routing |
| S19 | 10 | 59 | Flask controllers and routing |
| S19 | 19 | 60, 61 | Flask controllers and routing |
| S19 | 26 | 61, 62, 63 | Flask controllers and routing |
| S19 | 27 | 63, 64 | Flask controllers and routing |
| S19 | 30 | 65 | Flask controllers and routing |
| S19 | 31 | 66 | Flask controllers and routing |
| S19 | 32 | 67 | Flask controllers and routing |
| S20 | 2 | 68 | Flask controllers and routing |
| S20 | 4 | 68 | Flask controllers and routing |
| S20 | 6 | 69 | Flask controllers and routing |
| S20 | 26 | 69, 70 | Flask controllers and routing |
| S20 | 27 | 70, 71 | Flask controllers and routing |
| S20 | 29 | 71, 72, 73 | Flask controllers and routing |
| S21 | 3 | 198, 199 | Flask controllers and routing |
| S21 | 5 | 199, 200, 201, 202 | Tests Flask route matching, trailing slashes and url_for alongside template rendering. |
| S21 | 10 | 203, 204 | Flask controllers and routing |
| S21 | 19 | 204, 205 | Flask controllers and routing |
| S21 | 24 | 205, 206, 207 | Flask controllers and routing |
| S21 | 27 | 208 | Flask controllers and routing |
| S22 | 2 | 77 | Flask controllers and routing |
| S22 | 6 | 78 | Flask controllers and routing |
| S22 | 15 | 79, 80 | Flask controllers and routing |
| S22 | 16 | 81, 82 | Flask controllers and routing |
| S23 | 3 | 38 | Flask controllers and routing |
| S23 | 4 | 39 | Flask controllers and routing |
| S23 | 8 | 39 | Flask controllers and routing |
| S24 | 15 | 175, 176 | Flask controllers and routing |
| S25 | 6 | 196 | Flask controllers and routing |
| S26 | 3 | 21, 22 | Flask controllers and routing |
| S26 | 6 | 22 | Flask controllers and routing |
| S26 | 8 | 23 | Flask controllers and routing |
| S26 | 9 | 24 | Flask controllers and routing |
| S29 | 12 | 149 | Flask controllers and routing |
| S29 | 15 | 150 | Flask controllers and routing |
| S29 | 16 | 151 | Flask controllers and routing |
| S31 | 2 | 50 | Flask controllers and routing |
| S31 | 4 | 51 | Flask controllers and routing |
| S31 | 8 | 52 | Flask controllers and routing |
| S31 | 10 | 53 | Flask controllers and routing |
| S31 | 13 | 54 | Flask controllers and routing |
| S31 | 14 | 55 | Flask controllers and routing |
| S31 | 15 | 56 | Flask controllers and routing |
| S31 | 16 | 57 | Flask controllers and routing |
| S32 | 8 | 104 | Flask controllers and routing |
| S32 | 10 | 105 | Flask controllers and routing |
| S32 | 13 | 106 | Flask controllers and routing |
| S32 | 15 | 107 | Flask controllers and routing |
| S32 | 16 | 108 | Flask controllers and routing |
| S33 | 11 | 161 | Flask controllers and routing |
| S33 | 16 | 162 | Flask controllers and routing |
| S35 | 9 | 132 | Flask controllers and routing |
| S35 | 13 | 133 | Flask controllers and routing |
| S35 | 15 | 134 | Flask controllers and routing |
| S35 | 16 | 135 | Flask controllers and routing |
| S36 | 4 | 101 | Flask controllers and routing |
| S36 | 5 | 102 | Flask controllers and routing |
| S36 | 8 | 103 | Flask controllers and routing |
| S37 | 1 | 209, 210 | Flask controllers and routing |
| S37 | 2 | 210, 211 | Flask controllers and routing |
| S38 | 3 | 34 | Flask controllers and routing |
| S38 | 4 | 35 | Flask controllers and routing |
| S38 | 9 | 35 | Flask controllers and routing |
| S38 | 10 | 36 | Flask controllers and routing |
| S38 | 13 | 37 | Flask controllers and routing |
| S39 | 6 | 17, 18 | Flask controllers and routing |
| S40 | 4 | 90 | Flask controllers and routing |
| S40 | 6 | 91 | Flask controllers and routing |
| S40 | 12 | 92 | Flask controllers and routing |
| S40 | 14 | 93 | Flask controllers and routing |
| S40 | 16 | 94 | Flask controllers and routing |
| S41 | 2 | 44 | Flask controllers and routing |
| S41 | 3 | 45 | Flask controllers and routing |
| S41 | 4 | 46 | Flask controllers and routing |
| S41 | 5 | 47 | Flask controllers and routing |
| S41 | 10 | 48 | Flask controllers and routing |
| S41 | 11 | 49 | Flask controllers and routing |
| S42 | 1 | 142 | Flask controllers and routing |
| S42 | 2 | 143 | Flask controllers and routing |
| S42 | 4 | 144 | Flask controllers and routing |
| S42 | 9 | 145 | Flask controllers and routing |
| S42 | 11 | 146 | Flask controllers and routing |
| S42 | 12 | 147 | Flask controllers and routing |
| S42 | 13 | 148 | Flask controllers and routing |
| S43 | 5 | 74, 75 | Flask controllers and routing |
| S43 | 6 | 75 | Flask controllers and routing |
| S43 | 10 | 76 | Flask controllers and routing |
| S44 | 3 | 158 | Flask controllers and routing |
| S44 | 4 | 159 | Flask controllers and routing |
| S44 | 14 | 160 | Flask controllers and routing |
| S45 | 5 | 124 | Flask controllers and routing |
| S45 | 6 | 125, 126 | Flask controllers and routing |
| S45 | 8 | 126, 127 | Flask controllers and routing |
| S45 | 9 | 128 | Flask controllers and routing |
| S45 | 10 | 129 | Flask controllers and routing |
| S45 | 11 | 130, 131 | Flask controllers and routing |
| S45 | 15 | 131 | Flask controllers and routing |
| S46 | 1 | 169 | Flask controllers and routing |
| S46 | 5 | 170 | Flask controllers and routing |
| S46 | 8 | 171 | Flask controllers and routing |
| S46 | 13 | 172 | Flask controllers and routing |
| S46 | 15 | 173 | Flask controllers and routing |
| S46 | 16 | 174 | Flask controllers and routing |
| S47 | 87 | 182 | Flask controllers and routing |
| S47 | 88 | 183 | Flask controllers and routing |
| S47 | 93 | 184 | Flask controllers and routing |
| S48 | 3 | 41, 42 | Flask controllers and routing |
| S48 | 10 | 42, 43 | Flask controllers and routing |
| S52 | 4 | 25, 26 | Flask controllers and routing |
| S52 | 7 | 26 | Flask controllers and routing |
| S53 | 9 | 19, 20 | Flask controllers and routing |
| S54 | 9 | 10 | Flask controllers and routing |
| S54 | 20 | 11 | Flask controllers and routing |
| S54 | 21 | 12 | Flask controllers and routing |
| S54 | 24 | 13 | Flask controllers and routing |
| S54 | 26 | 14 | Flask controllers and routing |
| S54 | 29 | 15 | Flask controllers and routing |
| S54 | 33 | 16 | Flask controllers and routing |
| S55 | 7 | 5 | Flask controllers and routing |
| S55 | 12 | 6 | Flask controllers and routing |
| S55 | 15 | 7 | Flask controllers and routing |
| S55 | 16 | 8 | Flask controllers and routing |
| S55 | 17 | 9 | Flask controllers and routing |
| S56 | 4 | 1 | Flask controllers and routing |
| S56 | 15 | 2 | Flask controllers and routing |
| S56 | 16 | 3 | Flask controllers and routing |
| S56 | 17 | 4 | Flask controllers and routing |
| S57 | 6 | 197 | Flask controllers and routing |
| S58 | 1 | 192 | Flask controllers and routing |
| S58 | 2 | 192 | Flask controllers and routing |
| S58 | 6 | 193 | Flask controllers and routing |
| S58 | 11 | 194 | Flask controllers and routing |
| S58 | 12 | 195 | Flask controllers and routing |
| S59 | 7 | 217, 218 | Flask controllers and routing |
| S59 | 11 | 219, 220 | Flask controllers and routing |
| S61 | 7 | 221 | Flask controllers and routing |
| S61 | 10 | 222 | Flask controllers and routing |
| S61 | 17 | 223, 224 | Flask controllers and routing |
| S61 | 18 | 225, 226 | Flask controllers and routing |
| S62 | 16 | 227 | Flask controllers and routing |
| S63 | 8 | 228, 229 | Flask controllers and routing |
| S63 | 11 | 230 | Flask controllers and routing |
| S63 | 12 | 231 | Flask controllers and routing |
| S63 | 13 | 232, 233 | Flask controllers and routing |
| S63 | 16 | 233 | Flask controllers and routing |
| S64 | 12 | 234 | Flask controllers and routing |

## Week 6: APIs and REST

Syllabus coverage: REST architectural constraints and resource design; API methods, status codes and JSON exchange; Flask-RESTful resources and request parsing.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 8 | 41, 42 | APIs and REST |
| S03 | 15 | 6 | APIs and REST |
| S03 | 20 | 6 | APIs and REST |
| S04 | 6 | 80 | APIs and REST |
| S04 | 8 | 81 | Mixed API/MVC/routing/stateless matching: API concepts are explicitly introduced in Week 6. |
| S04 | 28 | 81, 82, 83 | APIs and REST |
| S04 | 29 | 83, 84 | APIs and REST |
| S04 | 30 | 84, 85 | APIs and REST |
| S05 | 13 | 86 | APIs and REST |
| S05 | 30 | 87, 88 | APIs and REST |
| S05 | 31 | 89, 90 | APIs and REST |
| S06 | 12 | 18 | APIs and REST |
| S06 | 25 | 19, 20 | APIs and REST |
| S07 | 24 | 21 | APIs and REST |
| S08 | 15 | 9 | APIs and REST |
| S09 | 29 | 25, 26 | APIs and REST |
| S09 | 30 | 27, 28 | APIs and REST |
| S09 | 31 | 28, 29, 30 | APIs and REST |
| S09 | 32 | 31, 32 | APIs and REST |
| S11 | 30 | 51, 52 | APIs and REST |
| S11 | 31 | 52, 53 | APIs and REST |
| S11 | 32 | 54, 55 | APIs and REST |
| S12 | 22 | 44, 45 | APIs and REST |
| S13 | 16 | 46 | APIs and REST |
| S13 | 20 | 46, 47, 48 | APIs and REST |
| S14 | 7 | 107, 108 | APIs and REST |
| S15 | 10 | 59 | APIs and REST |
| S15 | 26 | 60, 61 | APIs and REST |
| S16 | 8 | 62 | APIs and REST |
| S16 | 25 | 63 | APIs and REST |
| S17 | 20 | 66 | APIs and REST |
| S17 | 24 | 67, 68 | APIs and REST |
| S17 | 25 | 69, 70 | APIs and REST |
| S17 | 26 | 71, 72 | APIs and REST |
| S17 | 31 | 73 | APIs and REST |
| S17 | 32 | 74 | APIs and REST |
| S19 | 28 | 12, 13 | APIs and REST |
| S19 | 29 | 13, 14 | APIs and REST |
| S20 | 1 | 15 | APIs and REST |
| S20 | 20 | 15 | APIs and REST |
| S21 | 13 | 94, 95 | APIs and REST |
| S21 | 15 | 95, 96 | APIs and REST |
| S21 | 20 | 96, 97, 98, 99 | APIs and REST |
| S21 | 31 | 99, 100, 101 | APIs and REST |
| S21 | 32 | 102, 103 | APIs and REST |
| S30 | 8 | 79 | APIs and REST |
| S33 | 2 | 58 | APIs and REST |
| S36 | 3 | 33, 34, 35 | APIs and REST |
| S36 | 7 | 36, 37 | APIs and REST |
| S36 | 11 | 37, 38 | APIs and REST |
| S36 | 12 | 38, 39, 40 | APIs and REST |
| S37 | 9 | 104 | APIs and REST |
| S37 | 16 | 104, 105, 106 | APIs and REST |
| S39 | 7 | 4 | APIs and REST |
| S40 | 9 | 22 | APIs and REST |
| S40 | 15 | 23, 24 | APIs and REST |
| S41 | 6 | 10 | APIs and REST |
| S41 | 7 | 10 | APIs and REST |
| S41 | 15 | 11 | APIs and REST |
| S42 | 16 | 49, 50 | APIs and REST |
| S43 | 11 | 16 | APIs and REST |
| S43 | 13 | 16, 17 | APIs and REST |
| S44 | 7 | 56 | APIs and REST |
| S44 | 10 | 56, 57 | APIs and REST |
| S45 | 7 | 43 | APIs and REST |
| S46 | 2 | 64 | APIs and REST |
| S46 | 14 | 65 | APIs and REST |
| S47 | 94 | 75 | APIs and REST |
| S47 | 95 | 76 | APIs and REST |
| S47 | 97 | 77, 78 | APIs and REST |
| S51 | 15 | 7, 8 | APIs and REST |
| S53 | 13 | 5 | APIs and REST |
| S54 | 10 | 3 | APIs and REST |
| S56 | 9 | 1 | APIs and REST |
| S56 | 18 | 2 | APIs and REST |
| S58 | 7 | 91, 92 | APIs and REST |
| S58 | 14 | 92 | APIs and REST |
| S58 | 15 | 93 | APIs and REST |
| S59 | 3 | 109, 110 | APIs and REST |
| S59 | 5 | 111 | APIs and REST |
| S59 | 6 | 112, 113 | APIs and REST |
| S59 | 8 | 114 | APIs and REST |
| S59 | 9 | 115, 116 | APIs and REST |
| S61 | 8 | 117 | APIs and REST |
| S61 | 20 | 118 | APIs and REST |
| S61 | 24 | 119 | APIs and REST |
| S61 | 25 | 119 | APIs and REST |
| S61 | 27 | 119 | APIs and REST |
| S61 | 31 | 120, 121 | APIs and REST |
| S61 | 32 | 122 | APIs and REST |
| S62 | 4 | 123, 124 | APIs and REST |
| S62 | 13 | 125, 126 | APIs and REST |
| S63 | 10 | 127 | APIs and REST |
| S63 | 14 | 128 | APIs and REST |
| S63 | 15 | 129 | APIs and REST |

## Week 7: Backend systems and application state

Syllabus coverage: Backend memory/storage and server processing; Application state, cookies and sessions; Caching, background processing and service integration.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 6 | 11 | Backend systems and application state |
| S01 | 9 | 11, 12 | Backend systems and application state |
| S01 | 20 | 13 | Backend systems and application state |
| S02 | 16 | 14 | Backend systems and application state |
| S02 | 21 | 14 | Backend systems and application state |
| S03 | 24 | 6 | Backend systems and application state |
| S06 | 29 | 7 | Backend systems and application state |
| S06 | 30 | 7 | Backend systems and application state |
| S07 | 21 | 8 | Backend systems and application state |
| S14 | 14 | 24, 25 | Backend systems and application state |
| S14 | 28 | 25 | Backend systems and application state |
| S14 | 30 | 25, 26, 27 | Backend systems and application state |
| S15 | 24 | 18 | Backend systems and application state |
| S16 | 2 | 19 | Backend systems and application state |
| S18 | 5 | 20 | Backend systems and application state |
| S21 | 23 | 22 | Backend systems and application state |
| S36 | 1 | 10 | Backend systems and application state |
| S36 | 15 | 10 | Backend systems and application state |
| S37 | 12 | 23 | Backend systems and application state |
| S39 | 13 | 4 | Backend systems and application state |
| S40 | 8 | 9 | Backend systems and application state |
| S42 | 3 | 16 | Backend systems and application state |
| S44 | 13 | 17 | Backend systems and application state |
| S45 | 12 | 15 | Backend systems and application state |
| S47 | 96 | 21 | Backend systems and application state |
| S53 | 14 | 5 | Backend systems and application state |
| S54 | 16 | 2 | Backend systems and application state |
| S54 | 22 | 3 | Backend systems and application state |
| S54 | 27 | 3 | Backend systems and application state |
| S56 | 6 | 1 | Backend systems and application state |
| S59 | 16 | 28 | Backend systems and application state |
| S61 | 23 | 29 | Backend systems and application state |
| S61 | 26 | 30 | Backend systems and application state |
| S62 | 1 | 31 | Backend systems and application state |
| S62 | 9 | 32 | Backend systems and application state |

## Week 8: Application frontend and interaction

Syllabus coverage: Forms, input handling and validation; JavaScript, DOM and browser events; Frontend workflows and client-side interaction.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S03 | 18 | 5 | Application frontend and interaction |
| S03 | 19 | 5 | Application frontend and interaction |
| S04 | 9 | 45 | Application frontend and interaction |
| S05 | 1 | 46, 47 | Application frontend and interaction |
| S06 | 13 | 19 | Application frontend and interaction |
| S06 | 23 | 20 | Application frontend and interaction |
| S06 | 24 | 21, 22 | Application frontend and interaction |
| S07 | 8 | 23 | Application frontend and interaction |
| S08 | 4 | 9 | Application frontend and interaction |
| S08 | 5 | 9 | Application frontend and interaction |
| S08 | 7 | 10 | Application frontend and interaction |
| S08 | 8 | 11 | Application frontend and interaction |
| S08 | 9 | 12 | Application frontend and interaction |
| S08 | 14 | 13 | Application frontend and interaction |
| S08 | 16 | 13 | Application frontend and interaction |
| S09 | 9 | 25 | Application frontend and interaction |
| S09 | 10 | 26 | Application frontend and interaction |
| S09 | 22 | 26 | Application frontend and interaction |
| S10 | 19 | 34 | Application frontend and interaction |
| S12 | 5 | 30 | Application frontend and interaction |
| S12 | 6 | 30 | Application frontend and interaction |
| S13 | 4 | 31 | Application frontend and interaction |
| S14 | 10 | 50 | Application frontend and interaction |
| S14 | 11 | 51 | Application frontend and interaction |
| S14 | 16 | 52 | Application frontend and interaction |
| S16 | 1 | 37 | Application frontend and interaction |
| S16 | 14 | 37 | Application frontend and interaction |
| S17 | 18 | 41, 42 | Application frontend and interaction |
| S18 | 14 | 43 | Application frontend and interaction |
| S19 | 5 | 15 | Application frontend and interaction |
| S19 | 6 | 15 | Application frontend and interaction |
| S20 | 5 | 16 | Application frontend and interaction |
| S24 | 3 | 40 | Application frontend and interaction |
| S33 | 1 | 36 | Application frontend and interaction |
| S36 | 6 | 27 | Application frontend and interaction |
| S36 | 13 | 28 | Application frontend and interaction |
| S37 | 8 | 49 | Application frontend and interaction |
| S38 | 2 | 8 | Application frontend and interaction |
| S38 | 12 | 8 | Application frontend and interaction |
| S39 | 3 | 4 | Application frontend and interaction |
| S39 | 8 | 4 | Application frontend and interaction |
| S39 | 12 | 4 | Application frontend and interaction |
| S40 | 2 | 24 | Application frontend and interaction |
| S41 | 13 | 14 | Application frontend and interaction |
| S41 | 14 | 14 | Application frontend and interaction |
| S42 | 15 | 32, 33 | Application frontend and interaction |
| S43 | 2 | 17 | Application frontend and interaction |
| S43 | 4 | 17 | Application frontend and interaction |
| S43 | 9 | 18 | Application frontend and interaction |
| S44 | 15 | 35 | Application frontend and interaction |
| S45 | 16 | 29 | Application frontend and interaction |
| S46 | 6 | 38 | Application frontend and interaction |
| S46 | 12 | 39 | Application frontend and interaction |
| S47 | 86 | 44 | Application frontend and interaction |
| S49 | 29 | 6, 7 | Application frontend and interaction |
| S54 | 15 | 3 | Application frontend and interaction |
| S54 | 32 | 3 | Application frontend and interaction |
| S56 | 5 | 1 | Application frontend and interaction |
| S56 | 7 | 2 | Application frontend and interaction |
| S56 | 8 | 2 | Application frontend and interaction |
| S58 | 17 | 48 | Application frontend and interaction |
| S59 | 12 | 53 | Application frontend and interaction |
| S61 | 2 | 54 | Application frontend and interaction |
| S61 | 11 | 55 | Application frontend and interaction |
| S61 | 12 | 56, 57 | Application frontend and interaction |
| S61 | 14 | 57 | Application frontend and interaction |
| S61 | 15 | 58 | Application frontend and interaction |
| S62 | 3 | 59 | Application frontend and interaction |
| S62 | 5 | 60, 61 | Application frontend and interaction |
| S62 | 10 | 61 | Application frontend and interaction |
| S62 | 14 | 62 | Application frontend and interaction |

## Week 9: Application security

Syllabus coverage: Authentication and authorization; Passwords, encryption and transport security; Injection, XSS, CSRF and browser security policies.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S03 | 13 | 1 | Application security |
| S04 | 2 | 10, 11 | Application security |
| S05 | 9 | 12, 13 | Application security |
| S07 | 4 | 5 | Application security |
| S08 | 21 | 2 | Application security |
| S09 | 11 | 6 | Application security |
| S16 | 16 | 7 | Application security |
| S18 | 7 | 8 | Application security |
| S18 | 15 | 8 | Application security |
| S19 | 3 | 3 | Application security |
| S43 | 8 | 4 | Application security |
| S47 | 91 | 9 | Application security |

## Week 10: Testing and debugging

Syllabus coverage: Unit, integration, system and regression tests; Pytest and Flask test clients; Debugging, logging and test results.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 5 | 28 | Testing and debugging |
| S01 | 7 | 29 | Testing and debugging |
| S01 | 13 | 30 | Testing and debugging |
| S01 | 18 | 31 | Testing and debugging |
| S01 | 28 | 32, 33 | Testing and debugging |
| S02 | 15 | 34, 35 | Testing and debugging |
| S02 | 22 | 35 | Testing and debugging |
| S02 | 23 | 36 | Testing and debugging |
| S02 | 29 | 37, 38 | Testing and debugging |
| S03 | 2 | 5 | Testing and debugging |
| S03 | 21 | 5 | Testing and debugging |
| S04 | 10 | 64 | Testing and debugging |
| S05 | 2 | 65 | Testing and debugging |
| S06 | 14 | 19 | Testing and debugging |
| S06 | 16 | 20, 21 | Testing and debugging |
| S06 | 18 | 22 | Testing and debugging |
| S07 | 6 | 23 | Testing and debugging |
| S08 | 6 | 9 | Testing and debugging |
| S08 | 11 | 9 | Testing and debugging |
| S08 | 12 | 10 | Testing and debugging |
| S08 | 17 | 10 | Testing and debugging |
| S08 | 18 | 11 | Testing and debugging |
| S08 | 19 | 12 | Testing and debugging |
| S09 | 8 | 24 | Testing and debugging |
| S09 | 16 | 25 | Testing and debugging |
| S09 | 19 | 26 | Testing and debugging |
| S09 | 21 | 27 | Testing and debugging |
| S10 | 3 | 45 | Testing and debugging |
| S10 | 6 | 46 | Testing and debugging |
| S10 | 18 | 47 | Testing and debugging |
| S11 | 10 | 48 | Testing and debugging |
| S11 | 11 | 49 | Testing and debugging |
| S11 | 13 | 50 | Testing and debugging |
| S11 | 21 | 51 | Testing and debugging |
| S12 | 11 | 40 | Testing and debugging |
| S12 | 13 | 41 | Testing and debugging |
| S12 | 19 | 42 | Testing and debugging |
| S13 | 9 | 43 | Testing and debugging |
| S14 | 9 | 68 | Testing and debugging |
| S15 | 15 | 53 | Testing and debugging |
| S15 | 16 | 54 | Testing and debugging |
| S15 | 17 | 55 | Testing and debugging |
| S16 | 4 | 56, 57 | Testing and debugging |
| S16 | 21 | 57 | Testing and debugging |
| S16 | 27 | 58 | Testing and debugging |
| S17 | 4 | 59 | Testing and debugging |
| S17 | 9 | 60 | Testing and debugging |
| S17 | 19 | 61 | Testing and debugging |
| S18 | 3 | 62 | Testing and debugging |
| S18 | 12 | 62 | Testing and debugging |
| S18 | 23 | 63 | Testing and debugging |
| S19 | 17 | 14 | Testing and debugging |
| S19 | 20 | 14, 15, 16 | Testing and debugging |
| S19 | 23 | 16 | Testing and debugging |
| S19 | 24 | 17, 18 | Testing and debugging |
| S21 | 12 | 66 | Testing and debugging |
| S21 | 14 | 67 | Testing and debugging |
| S42 | 10 | 44 | Testing and debugging |
| S44 | 16 | 52 | Testing and debugging |
| S45 | 14 | 39 | Testing and debugging |
| S48 | 6 | 13 | Testing and debugging |
| S49 | 15 | 6 | Testing and debugging |
| S49 | 31 | 7, 8 | Testing and debugging |
| S54 | 3 | 2 | Testing and debugging |
| S54 | 12 | 3 | Testing and debugging |
| S54 | 17 | 4 | Testing and debugging |
| S54 | 28 | 4 | Testing and debugging |
| S59 | 13 | 69 | Testing and debugging |
| S61 | 3 | 70 | Testing and debugging |
| S61 | 4 | 71 | Testing and debugging |
| S61 | 13 | 71 | Testing and debugging |
| S61 | 16 | 72 | Testing and debugging |
| S61 | 28 | 72 | Testing and debugging |
| S62 | 7 | 73 | Testing and debugging |
| S62 | 8 | 73 | Testing and debugging |
| S62 | 11 | 74 | Testing and debugging |

## Week 11: HTML evolution and accessibility

Syllabus coverage: HTML5 and evolving web capabilities; Semantic web and accessibility principles; Modern browser APIs and multimedia.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S02 | 3 | 2 | HTML evolution and accessibility |
| S06 | 5 | 1 | HTML evolution and accessibility |
| S10 | 12 | 6 | HTML evolution and accessibility |
| S10 | 14 | 6 | HTML evolution and accessibility |
| S11 | 7 | 7 | HTML evolution and accessibility |
| S13 | 27 | 4 | HTML evolution and accessibility |
| S17 | 7 | 8 | HTML evolution and accessibility |
| S18 | 4 | 9 | HTML evolution and accessibility |
| S18 | 6 | 9 | HTML evolution and accessibility |
| S29 | 2 | 5 | HTML evolution and accessibility |
| S34 | 12 | 10 | HTML evolution and accessibility |
| S35 | 1 | 3 | HTML evolution and accessibility |

## Week 12: Deployment and production workflows

Syllabus coverage: Hosting, WSGI and server environments; Git, dependencies and deployment workflows; CI/CD, production configuration and scaling.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S02 | 1 | 7 | Deployment and production workflows |
| S03 | 5 | 2 | Deployment and production workflows |
| S04 | 14 | 17 | Deployment and production workflows |
| S04 | 16 | 17 | Deployment and production workflows |
| S06 | 3 | 6 | Deployment and production workflows |
| S08 | 20 | 3 | Deployment and production workflows |
| S10 | 13 | 10 | Deployment and production workflows |
| S11 | 16 | 11 | Deployment and production workflows |
| S12 | 7 | 8 | Deployment and production workflows |
| S13 | 6 | 9 | Deployment and production workflows |
| S13 | 26 | 9 | Deployment and production workflows |
| S14 | 4 | 19 | Deployment and production workflows |
| S14 | 5 | 19 | Deployment and production workflows |
| S15 | 5 | 12 | Deployment and production workflows |
| S16 | 15 | 13 | Deployment and production workflows |
| S17 | 2 | 15 | Deployment and production workflows |
| S17 | 22 | 15 | Deployment and production workflows |
| S18 | 22 | 16 | Deployment and production workflows |
| S19 | 18 | 4 | Deployment and production workflows |
| S37 | 10 | 18 | Deployment and production workflows |
| S43 | 1 | 5 | Deployment and production workflows |
| S46 | 3 | 14 | Deployment and production workflows |
| S54 | 2 | 1 | Deployment and production workflows |
| S62 | 12 | 20 | Deployment and production workflows |

## Repeated-question exclusions

One copy of each question is kept. A question is excluded only when another paper already has the same question. Versions with different numbers, a different ask or different options are kept as separate questions.

| Week | Retained question | Excluded copies | Basis |
|---|---|---|---|
| 1 | S01Q14 | S12Q21, S13Q21 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S01Q16 | S02Q32 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S01Q22 | S47Q84 | Definition of a stateless server; wording/options vary. |
| 1 | S02Q9 | S30Q2 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S04Q1 | S11Q1, S21Q1 | Identify URL scheme, domain, path, query and fragment; changed host/path literals. |
| 1 | S04Q20 | S05Q21 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S04Q31 | S05Q26 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S06Q8 | S25Q11 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S06Q19 | S07Q18 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S07Q5 | S29Q8 | Data consumed before moving out of tower range: range/speed multiplied by bandwidth. |
| 1 | S10Q4 | S30Q1 | Connect a netcat client to a simple shell server; port/text changes only. |
| 1 | S12Q28 | S13Q28 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S15Q23 | S16Q22, S18Q30 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S15Q32 | S16Q30 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S19Q13 | S20Q8 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S23Q9 | S28Q2 | Same question in another paper, or the same options and wording in a different order. |
| 1 | S26Q11 | S27Q11 | Same question in another official paper: same wording, data and key. |
| 1 | S29Q7 | S55Q10 | Same question in a later official paper (identical or reordered options, same key). |
| 1 | S52Q6 | S27Q4 | Same question in another official paper: same wording, data and key. |
| 2 | S01Q12 | S30Q13 | Same question in another paper, or the same options and wording in a different order. |
| 2 | S01Q21 | S02Q7, S11Q14 | Same question in another paper, or the same options and wording in a different order. |
| 2 | S02Q2 | S25Q1 | Same question in another paper, or the same options and wording in a different order. |
| 2 | S02Q8 | S34Q13 | Same question in another paper, or the same options and wording in a different order. |
| 2 | S02Q20 | S04Q7, S29Q3, S32Q6 | Python HTTP server serves index.html at the base URL. |
| 2 | S06Q9 | S07Q11 | Same question in another paper, or the same options and wording in a different order. |
| 2 | S07Q9 | S19Q8 | Same question in another paper, or the same options and wording in a different order. |
| 2 | S12Q17 | S13Q15 | HTML anchor href syntax for navigation between local pages. |
| 2 | S19Q15 | S20Q10 | Same question in another paper, or the same options and wording in a different order. |
| 2 | S26Q1 | S27Q1 | Same question in another official paper: same wording, data and key. |
| 2 | S28Q5 | S30Q14 | Same question in another paper, or the same options and wording in a different order. |
| 2 | S52Q14 | S27Q12 | Same question in another official paper: same wording, data and key. |
| 3 | S01Q1 | S02Q11 | Match argv-based Jinja text rendering to command line inputs; changed names and professions. |
| 3 | S01Q17 | S02Q5, S13Q8 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S01Q19 | S02Q14, S13Q19, S15Q20, S16Q12 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S01Q23 | S29Q13 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S04Q11 | S05Q3 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S04Q25 | S05Q25 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S06Q17 | S07Q25 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S07Q20 | S20Q22 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S10Q17 | S11Q20 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S12Q1 | S13Q1 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S15Q28 | S16Q26 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S19Q12 | S20Q7 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S23Q5 | S25Q3 | Same question in another paper, or the same options and wording in a different order. |
| 3 | S26Q7 | S27Q7 | Same question in another official paper: same wording, data and key. |
| 3 | S26Q13 | S27Q13 | Same question in another official paper: same wording, data and key. |
| 3 | S29Q5 | S32Q5 | Trace substitute versus safe_substitute with missing keys and a final KeyError. |
| 3 | S52Q12 | S27Q10 | Same question in another official paper: same wording, data and key. |
| 4 | S01Q15 | S11Q9 | Same question in another paper, or the same options and wording in a different order. |
| 4 | S02Q27 | S04Q18, S05Q18 | Same question in another paper, or the same options and wording in a different order. |
| 4 | S03Q9 | S39Q1 | Same question in another paper, or the same options and wording in a different order. |
| 4 | S04Q26 | S05Q28 | Same question in another paper, or the same options and wording in a different order. |
| 4 | S04Q27 | S05Q29 | Same question in another paper, or the same options and wording in a different order. |
| 4 | S06Q4 | S20Q12 | Same question in another paper, or the same options and wording in a different order. |
| 4 | S07Q15 | S46Q11 | Retrieve a model object, update its attributes, commit and print resulting rows. |
| 4 | S09Q12 | S17Q8 | SQLAlchemy filter_by selects records, then a Jinja loop prints their fields. |
| 4 | S10Q23 | S18Q8 | Same customer/order ERD optionality and one-to-many cardinality. |
| 4 | S12Q8 | S13Q5 | Same question in another paper, or the same options and wording in a different order. |
| 4 | S12Q9 | S13Q7, S46Q9 | Complete one-to-many SQLAlchemy foreign key and relationship declarations. |
| 4 | S12Q18 | S01Q11, S10Q8 | Infer one-to-many relationship from a non-unique foreign key; renamed models. |
| 4 | S13Q17 | S18Q24, S46Q10 | Infer one-to-one relationship from a unique foreign key; renamed models. |
| 4 | S15Q19 | S16Q11 | Filter records by designation/gender, assign new field values and commit. |
| 4 | S15Q21 | S16Q13 | Same question in another paper, or the same options and wording in a different order. |
| 4 | S17Q14 | S21Q26 | Same question in another paper, or the same options and wording in a different order. |
| 4 | S19Q14 | S20Q9 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S01Q3 | S02Q13 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S01Q10 | S02Q19, S10Q5 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S01Q29 | S10Q28, S11Q26 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S01Q30 | S18Q9, S32Q14 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S03Q23 | S07Q16 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S04Q5 | S05Q12 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S04Q12 | S05Q4 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S06Q6 | S24Q16 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S06Q11 | S07Q12 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S06Q15 | S07Q13, S19Q16, S20Q13 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S06Q26 | S20Q23 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S06Q27 | S07Q29 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S06Q28 | S07Q30 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S09Q6 | S12Q3, S13Q3, S46Q4 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S09Q20 | S18Q10 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S10Q27 | S11Q25 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S12Q29 | S13Q29 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S15Q30 | S16Q28 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S15Q31 | S16Q29 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S19Q19 | S20Q18 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S19Q30 | S20Q30 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S19Q31 | S20Q31 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S19Q32 | S20Q32 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S26Q3 | S27Q3 | Same question in another official paper: same wording, data and key. |
| 5 | S26Q6 | S27Q6 | Same question in another official paper: same wording, data and key. |
| 5 | S26Q8 | S27Q8 | Same question in another official paper: same wording, data and key. |
| 5 | S26Q9 | S27Q9 | Same question in another official paper: same wording, data and key. |
| 5 | S31Q4 | S33Q6 | Find route mismatch among dynamic path declarations and an extra literal path segment. |
| 5 | S32Q13 | S40Q11 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S43Q10 | S44Q2 | Same question in another paper, or the same options and wording in a different order. |
| 5 | S52Q4 | S27Q2 | Same question in another official paper: same wording, data and key. |
| 5 | S52Q7 | S27Q5 | Same question in another official paper: same wording, data and key. |
| 6 | S01Q8 | S02Q17, S12Q15, S16Q3 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S03Q15 | S08Q13 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S04Q8 | S05Q15 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S04Q30 | S05Q32 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S06Q12 | S46Q7 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S06Q25 | S07Q26 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S07Q24 | S19Q22, S39Q11 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S15Q10 | S16Q19 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S15Q26 | S16Q32 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S17Q31 | S18Q31 | Same question in another paper, or the same options and wording in a different order. |
| 6 | S17Q32 | S18Q32 | Same question in another paper, or the same options and wording in a different order. |
| 7 | S01Q6 | S13Q12 | Same question in another paper, or the same options and wording in a different order. |
| 7 | S01Q9 | S02Q18, S10Q20, S11Q18 | Same question in another paper, or the same options and wording in a different order. |
| 7 | S01Q20 | S12Q14, S38Q8, S54Q11 | Same question in another paper, or the same options and wording in a different order. |
| 7 | S06Q29 | S07Q31 | Same question in another paper, or the same options and wording in a different order. |
| 7 | S06Q30 | S07Q32 | Same question in another paper, or the same options and wording in a different order. |
| 7 | S15Q24 | S16Q23 | Same question in another paper, or the same options and wording in a different order. |
| 8 | S06Q23 | S07Q22 | Same question in another paper, or the same options and wording in a different order. |
| 8 | S06Q24 | S07Q23, S19Q25, S20Q25 | Set input fontWeight to bold through DOM access after a button click. |
| 8 | S07Q8 | S20Q3 | Same question in another paper, or the same options and wording in a different order. |
| 8 | S10Q19 | S11Q22 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S01Q5 | S13Q18, S15Q29 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S01Q7 | S12Q24, S13Q23 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S01Q13 | S13Q11 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S01Q18 | S02Q6, S15Q18, S16Q10 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S01Q28 | S12Q30, S13Q30 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S06Q16 | S07Q14, S19Q11 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S06Q18 | S07Q17 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S15Q17 | S16Q9 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S17Q4 | S18Q18 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S19Q17 | S20Q15 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S19Q20 | S20Q19 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S19Q23 | S20Q21 | Same question in another paper, or the same options and wording in a different order. |
| 10 | S19Q24 | S20Q24 | Same question in another paper, or the same options and wording in a different order. |
| 11 | S02Q3 | S47Q83 | Same question in a later official paper (identical or reordered options, same key). |
| 11 | S06Q5 | S07Q10 | Same question in another paper, or the same options and wording in a different order. |
| 11 | S11Q7 | S15Q4 | Same question in another paper, or the same options and wording in a different order. |
| 11 | S13Q27 | S16Q20 | Same question in another paper, or the same options and wording in a different order. |
| 12 | S04Q14 | S05Q6 | Same question in another paper, or the same options and wording in a different order. |
| 12 | S04Q16 | S05Q16 | Same question in another paper, or the same options and wording in a different order. |
| 12 | S06Q3 | S07Q3, S19Q7 | Same question in another paper, or the same options and wording in a different order. |
| 12 | S15Q5 | S16Q17 | Same question in another paper, or the same options and wording in a different order. |
| 12 | S17Q2 | S18Q17 | Same question in another paper, or the same options and wording in a different order. |
| 12 | S19Q18 | S20Q16 | Same question in another paper, or the same options and wording in a different order. |
