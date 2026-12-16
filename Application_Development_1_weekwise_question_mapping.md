# Application Development-1: weekwise question mapping

Mapping basis: the supplied `syllabus.md`. The source corpus contains 56 PDFs, 1,150 question entries and 4,526 options. The current PDFs retain **822 representative questions**; **328 repeated variants** are excluded. Original question numbers are retained.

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

## Week counts

| Week | Topic | Questions |
|---|---|---:|
| 1 | Web foundations and performance | 79 |
| 2 | HTML, CSS and information representation | 93 |
| 3 | Presentation layer and Jinja2 | 124 |
| 4 | Databases and SQLAlchemy models | 113 |
| 5 | Flask controllers and routing | 170 |
| 6 | APIs and REST | 69 |
| 7 | Backend systems and application state | 22 |
| 8 | Application frontend and interaction | 56 |
| 9 | Application security | 11 |
| 10 | Testing and debugging | 50 |
| 11 | HTML evolution and accessibility | 12 |
| 12 | Deployment and production workflows | 23 |

## Week 1: Web foundations and performance

Syllabus coverage: Client-server/P2P architecture, MVC and protocols; URLs, networks, bandwidth and latency; Application and algorithm performance.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 14 | 20 | Web foundations and performance |
| S01 | 16 | 20 | Web foundations and performance |
| S01 | 22 | 20, 21 | Web foundations and performance |
| S02 | 9 | 22 | Web foundations and performance |
| S02 | 31 | 22 | Web foundations and performance |
| S03 | 3 | 5 | Web foundations and performance |
| S03 | 10 | 5 | Web foundations and performance |
| S04 | 1 | 41 | Web foundations and performance |
| S04 | 20 | 41 | Web foundations and performance |
| S04 | 31 | 42 | Web foundations and performance |
| S04 | 32 | 43 | Web foundations and performance |
| S06 | 8 | 12 | Web foundations and performance |
| S06 | 10 | 12 | Web foundations and performance |
| S06 | 19 | 12, 13 | Web foundations and performance |
| S06 | 22 | 13 | Web foundations and performance |
| S07 | 2 | 14 | Web foundations and performance |
| S07 | 5 | 14 | Web foundations and performance |
| S07 | 19 | 14 | Web foundations and performance |
| S09 | 5 | 18 | Web foundations and performance |
| S09 | 7 | 18 | Web foundations and performance |
| S09 | 26 | 18 | Web foundations and performance |
| S10 | 4 | 27 | Web foundations and performance |
| S10 | 9 | 27 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S10 | 29 | 28 | Web foundations and performance |
| S10 | 30 | 28 | Web foundations and performance |
| S10 | 31 | 29 | Web foundations and performance |
| S10 | 32 | 29 | Web foundations and performance |
| S11 | 4 | 30 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S12 | 27 | 25 | Web foundations and performance |
| S12 | 28 | 25 | Web foundations and performance |
| S14 | 18 | 48 | Web foundations and performance |
| S14 | 21 | 48, 49 | Web foundations and performance |
| S14 | 32 | 49 | Web foundations and performance |
| S15 | 1 | 32 | Web foundations and performance |
| S15 | 2 | 32 | Web foundations and performance |
| S15 | 6 | 33 | Web foundations and performance |
| S15 | 23 | 33, 34 | Web foundations and performance |
| S15 | 32 | 34 | Web foundations and performance |
| S16 | 24 | 35 | Web foundations and performance |
| S17 | 3 | 37 | Web foundations and performance |
| S18 | 26 | 38 | Web foundations and performance |
| S19 | 13 | 10 | Web foundations and performance |
| S21 | 11 | 45 | Web foundations and performance |
| S21 | 18 | 45 | Network bandwidth and response size determine website request throughput; hardware specifications are incidental. |
| S22 | 10 | 11 | Web foundations and performance |
| S22 | 11 | 11 | Web foundations and performance |
| S23 | 9 | 7 | Generic curl/HTTP request methods and headers, with no REST resource or API implementation being tested. |
| S23 | 11 | 7 | Web foundations and performance |
| S24 | 1 | 36 | Web foundations and performance |
| S24 | 9 | 36 | Web foundations and performance |
| S25 | 9 | 44 | Web foundations and performance |
| S26 | 11 | 4 | Web foundations and performance |
| S28 | 10 | 16 | Web foundations and performance |
| S28 | 12 | 16, 17 | Web foundations and performance |
| S29 | 7 | 26 | Web foundations and performance |
| S30 | 11 | 40 | Web foundations and performance |
| S30 | 16 | 40 | Web foundations and performance |
| S31 | 11 | 9 | Web foundations and performance |
| S32 | 1 | 19 | Web foundations and performance |
| S32 | 11 | 19 | Web foundations and performance |
| S32 | 12 | 19 | Web foundations and performance |
| S33 | 8 | 31 | Web foundations and performance |
| S34 | 1 | 47 | Web foundations and performance |
| S34 | 11 | 47 | Web foundations and performance |
| S35 | 2 | 24 | Web foundations and performance |
| S35 | 5 | 24 | Web foundations and performance |
| S35 | 12 | 24 | Web foundations and performance |
| S37 | 15 | 46 | Web foundations and performance |
| S38 | 6 | 6 | Web foundations and performance |
| S40 | 3 | 15 | Web foundations and performance |
| S41 | 12 | 8 | Web foundations and performance |
| S45 | 1 | 23 | Web foundations and performance |
| S47 | 89 | 39 | Web foundations and performance |
| S54 | 13 | 3 | Web foundations and performance |
| S54 | 14 | 3 | Web foundations and performance |
| S54 | 25 | 3 | Web foundations and performance |
| S55 | 4 | 2 | Web foundations and performance |
| S55 | 8 | 2 | Web foundations and performance |
| S56 | 2 | 1 | Web foundations and performance |

## Week 2: HTML, CSS and information representation

Syllabus coverage: HTML structure and CSS selectors/cascade/layout; Markup and information representation; Character encodings and number representations.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 2 | 35, 36 | HTML, CSS and information representation |
| S01 | 12 | 36 | HTML, CSS and information representation |
| S01 | 21 | 36 | HTML, CSS and information representation |
| S02 | 2 | 37 | HTML, CSS and information representation |
| S02 | 8 | 37, 38 | HTML, CSS and information representation |
| S02 | 10 | 38, 39 | HTML, CSS and information representation |
| S02 | 20 | 39, 40 | Serving HTML files and selecting the default HTML document: explicit Week 2 syllabus coverage. |
| S03 | 8 | 9 | HTML, CSS and information representation |
| S03 | 14 | 9, 10 | HTML, CSS and information representation |
| S04 | 3 | 81 | HTML, CSS and information representation |
| S04 | 23 | 81 | HTML, CSS and information representation |
| S05 | 14 | 82, 83 | Serving HTML files and selecting the default HTML document: explicit Week 2 syllabus coverage. |
| S06 | 7 | 22 | HTML, CSS and information representation |
| S06 | 9 | 23 | HTML, CSS and information representation |
| S07 | 9 | 24, 25 | HTML, CSS and information representation |
| S09 | 15 | 30, 31 | HTML, CSS and information representation |
| S09 | 24 | 32 | HTML, CSS and information representation |
| S09 | 25 | 33 | HTML, CSS and information representation |
| S10 | 2 | 52, 53 | HTML, CSS and information representation |
| S10 | 10 | 53 | HTML, CSS and information representation |
| S10 | 26 | 54, 55 | HTML, CSS and information representation |
| S11 | 12 | 56, 57 | HTML, CSS and information representation |
| S12 | 17 | 44 | HTML, CSS and information representation |
| S12 | 23 | 45, 46 | HTML, CSS and information representation |
| S14 | 1 | 99 | HTML, CSS and information representation |
| S14 | 2 | 99 | HTML, CSS and information representation |
| S14 | 3 | 100 | HTML, CSS and information representation |
| S14 | 13 | 101, 102 | HTML, CSS and information representation |
| S14 | 19 | 102, 103 | HTML, CSS and information representation |
| S15 | 11 | 61, 62 | HTML, CSS and information representation |
| S15 | 12 | 62 | HTML, CSS and information representation |
| S16 | 6 | 63, 64 | HTML, CSS and information representation |
| S17 | 10 | 70, 71 | HTML, CSS and information representation |
| S17 | 11 | 72, 73 | HTML, CSS and information representation |
| S17 | 16 | 73 | HTML, CSS and information representation |
| S17 | 17 | 73, 74 | HTML, CSS and information representation |
| S18 | 1 | 75 | HTML, CSS and information representation |
| S18 | 25 | 76, 77 | HTML, CSS and information representation |
| S19 | 15 | 16 | HTML, CSS and information representation |
| S20 | 11 | 17 | HTML, CSS and information representation |
| S20 | 14 | 18 | HTML, CSS and information representation |
| S21 | 6 | 89, 90 | HTML, CSS and information representation |
| S21 | 7 | 90, 91 | HTML, CSS and information representation |
| S21 | 21 | 91 | HTML, CSS and information representation |
| S21 | 28 | 92, 93, 94 | HTML, CSS and information representation |
| S22 | 1 | 19 | HTML, CSS and information representation |
| S22 | 3 | 20 | HTML, CSS and information representation |
| S22 | 7 | 21 | HTML, CSS and information representation |
| S23 | 2 | 12, 13 | HTML, CSS and information representation |
| S23 | 10 | 13 | HTML, CSS and information representation |
| S23 | 13 | 13 | HTML, CSS and information representation |
| S23 | 14 | 13 | HTML, CSS and information representation |
| S24 | 2 | 65 | HTML, CSS and information representation |
| S24 | 10 | 66, 67 | HTML, CSS and information representation |
| S24 | 13 | 67, 68, 69 | HTML, CSS and information representation |
| S25 | 5 | 84, 85 | HTML, CSS and information representation |
| S25 | 7 | 86 | HTML, CSS and information representation |
| S25 | 10 | 87 | Tests CSS selector specificity before and after a stated class removal; no JavaScript implementation is required. |
| S25 | 13 | 87, 88 | HTML, CSS and information representation |
| S26 | 1 | 6 | HTML, CSS and information representation |
| S28 | 1 | 26 | HTML, CSS and information representation |
| S28 | 5 | 27, 28 | HTML, CSS and information representation |
| S28 | 6 | 28 | HTML, CSS and information representation |
| S28 | 13 | 29 | HTML, CSS and information representation |
| S29 | 1 | 47, 48 | HTML, CSS and information representation |
| S29 | 4 | 48, 49 | HTML, CSS and information representation |
| S29 | 9 | 50, 51 | HTML, CSS and information representation |
| S29 | 11 | 51 | HTML, CSS and information representation |
| S30 | 3 | 79 | HTML, CSS and information representation |
| S30 | 7 | 79 | HTML, CSS and information representation |
| S30 | 9 | 80 | HTML, CSS and information representation |
| S31 | 3 | 14 | HTML, CSS and information representation |
| S31 | 9 | 14, 15 | HTML, CSS and information representation |
| S31 | 12 | 15 | HTML, CSS and information representation |
| S32 | 3 | 34 | HTML, CSS and information representation |
| S33 | 3 | 58 | HTML, CSS and information representation |
| S33 | 7 | 59 | HTML, CSS and information representation |
| S33 | 15 | 59, 60 | HTML, CSS and information representation |
| S34 | 3 | 96 | HTML, CSS and information representation |
| S34 | 4 | 96, 97 | HTML, CSS and information representation |
| S34 | 5 | 97, 98 | HTML, CSS and information representation |
| S35 | 6 | 41 | HTML, CSS and information representation |
| S35 | 11 | 41, 42, 43 | HTML, CSS and information representation |
| S37 | 13 | 95 | HTML, CSS and information representation |
| S38 | 7 | 11 | HTML, CSS and information representation |
| S39 | 4 | 5 | HTML, CSS and information representation |
| S47 | 85 | 78 | HTML, CSS and information representation |
| S52 | 16 | 7, 8 | HTML, CSS and information representation |
| S54 | 5 | 4 | HTML, CSS and information representation |
| S55 | 2 | 2 | HTML, CSS and information representation |
| S55 | 6 | 3 | HTML, CSS and information representation |
| S55 | 13 | 3 | HTML, CSS and information representation |
| S56 | 3 | 1 | HTML, CSS and information representation |

## Week 3: Presentation layer and Jinja2

Syllabus coverage: Python formatting and command-line inputs supporting views; Jinja2 expressions, filters, loops and inheritance; Dynamic HTML generation.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 1 | 66 | Presentation layer and Jinja2 |
| S01 | 17 | 67, 68 | Presentation layer and Jinja2 |
| S01 | 19 | 69, 70 | Presentation layer and Jinja2 |
| S01 | 23 | 70, 71 | Presentation layer and Jinja2 |
| S02 | 4 | 72 | Presentation layer and Jinja2 |
| S03 | 12 | 14 | Presentation layer and Jinja2 |
| S03 | 22 | 15 | Presentation layer and Jinja2 |
| S04 | 4 | 112 | Presentation layer and Jinja2 |
| S04 | 11 | 112, 113 | Presentation layer and Jinja2 |
| S04 | 19 | 113 | Presentation layer and Jinja2 |
| S04 | 24 | 114 | Presentation layer and Jinja2 |
| S04 | 25 | 115 | Presentation layer and Jinja2 |
| S05 | 11 | 116 | Presentation layer and Jinja2 |
| S06 | 1 | 46 | Presentation layer and Jinja2 |
| S06 | 2 | 46, 47 | Presentation layer and Jinja2 |
| S06 | 17 | 47, 48 | Presentation layer and Jinja2 |
| S06 | 21 | 49, 50 | Presentation layer and Jinja2 |
| S07 | 20 | 51 | Presentation layer and Jinja2 |
| S08 | 1 | 22, 23 | Presentation layer and Jinja2 |
| S08 | 2 | 23 | Presentation layer and Jinja2 |
| S09 | 3 | 61 | Presentation layer and Jinja2 |
| S09 | 14 | 62 | Presentation layer and Jinja2 |
| S09 | 17 | 63 | Presentation layer and Jinja2 |
| S10 | 11 | 86 | Presentation layer and Jinja2 |
| S10 | 16 | 87 | Presentation layer and Jinja2 |
| S10 | 17 | 88, 89, 90 | Presentation layer and Jinja2 |
| S11 | 5 | 91 | Presentation layer and Jinja2 |
| S12 | 1 | 76 | Presentation layer and Jinja2 |
| S12 | 16 | 77 | Presentation layer and Jinja2 |
| S12 | 26 | 77, 78 | Presentation layer and Jinja2 |
| S12 | 31 | 78, 79 | Presentation layer and Jinja2 |
| S13 | 31 | 80, 81 | Presentation layer and Jinja2 |
| S14 | 6 | 143, 144 | Presentation layer and Jinja2 |
| S14 | 17 | 144, 145 | Presentation layer and Jinja2 |
| S14 | 20 | 146, 147 | Presentation layer and Jinja2 |
| S14 | 22 | 147, 148 | Presentation layer and Jinja2 |
| S14 | 25 | 149 | Presentation layer and Jinja2 |
| S14 | 26 | 150, 151, 152 | Presentation layer and Jinja2 |
| S15 | 9 | 95 | Presentation layer and Jinja2 |
| S15 | 13 | 96, 97 | Presentation layer and Jinja2 |
| S15 | 14 | 97, 98 | Presentation layer and Jinja2 |
| S15 | 28 | 98, 99 | Presentation layer and Jinja2 |
| S17 | 5 | 103 | Presentation layer and Jinja2 |
| S17 | 23 | 103, 104 | Presentation layer and Jinja2 |
| S18 | 11 | 105 | Presentation layer and Jinja2 |
| S18 | 27 | 106, 107 | Presentation layer and Jinja2 |
| S19 | 9 | 35 | Presentation layer and Jinja2 |
| S19 | 12 | 35 | Presentation layer and Jinja2 |
| S19 | 21 | 36 | Presentation layer and Jinja2 |
| S20 | 17 | 37, 38 | Presentation layer and Jinja2 |
| S21 | 2 | 123, 124, 125 | Presentation layer and Jinja2 |
| S21 | 9 | 125, 126 | Presentation layer and Jinja2 |
| S21 | 16 | 127 | Presentation layer and Jinja2 |
| S21 | 17 | 128 | Presentation layer and Jinja2 |
| S21 | 25 | 129 | Presentation layer and Jinja2 |
| S22 | 4 | 39 | Presentation layer and Jinja2 |
| S22 | 5 | 40 | Presentation layer and Jinja2 |
| S22 | 8 | 41 | Presentation layer and Jinja2 |
| S22 | 9 | 42, 43 | Presentation layer and Jinja2 |
| S22 | 12 | 43, 44 | Presentation layer and Jinja2 |
| S22 | 14 | 45 | Presentation layer and Jinja2 |
| S23 | 5 | 18 | Presentation layer and Jinja2 |
| S23 | 6 | 18, 19 | Presentation layer and Jinja2 |
| S23 | 7 | 19 | Presentation layer and Jinja2 |
| S23 | 12 | 19 | Presentation layer and Jinja2 |
| S23 | 15 | 20 | Presentation layer and Jinja2 |
| S24 | 7 | 100 | Presentation layer and Jinja2 |
| S24 | 12 | 101 | Presentation layer and Jinja2 |
| S24 | 14 | 102 | Presentation layer and Jinja2 |
| S25 | 4 | 117 | Presentation layer and Jinja2 |
| S25 | 12 | 118, 119 | Presentation layer and Jinja2 |
| S25 | 14 | 120, 121, 122 | Presentation layer and Jinja2 |
| S26 | 7 | 10 | Presentation layer and Jinja2 |
| S26 | 13 | 11 | Presentation layer and Jinja2 |
| S28 | 7 | 54, 55, 56 | Presentation layer and Jinja2 |
| S28 | 8 | 56 | Presentation layer and Jinja2 |
| S28 | 14 | 57, 58 | Presentation layer and Jinja2 |
| S28 | 15 | 58, 59 | Presentation layer and Jinja2 |
| S28 | 16 | 59, 60 | Presentation layer and Jinja2 |
| S29 | 5 | 83 | Presentation layer and Jinja2 |
| S29 | 6 | 84, 85 | Presentation layer and Jinja2 |
| S29 | 10 | 85 | Presentation layer and Jinja2 |
| S30 | 5 | 110 | Presentation layer and Jinja2 |
| S30 | 10 | 110, 111 | Presentation layer and Jinja2 |
| S31 | 1 | 32 | Presentation layer and Jinja2 |
| S31 | 5 | 32, 33 | Presentation layer and Jinja2 |
| S31 | 6 | 33 | Presentation layer and Jinja2 |
| S31 | 7 | 34 | Presentation layer and Jinja2 |
| S32 | 4 | 64 | Presentation layer and Jinja2 |
| S32 | 7 | 65 | Presentation layer and Jinja2 |
| S33 | 5 | 93 | Presentation layer and Jinja2 |
| S33 | 10 | 94 | Presentation layer and Jinja2 |
| S33 | 14 | 94 | Presentation layer and Jinja2 |
| S34 | 6 | 134 | Presentation layer and Jinja2 |
| S34 | 7 | 134, 135, 136, 137 | Presentation layer and Jinja2 |
| S34 | 10 | 138 | Presentation layer and Jinja2 |
| S34 | 14 | 139, 140 | Presentation layer and Jinja2 |
| S34 | 15 | 141, 142 | Presentation layer and Jinja2 |
| S35 | 3 | 73 | Presentation layer and Jinja2 |
| S35 | 10 | 74, 75 | Presentation layer and Jinja2 |
| S37 | 6 | 130, 131 | Presentation layer and Jinja2 |
| S37 | 14 | 132, 133 | Presentation layer and Jinja2 |
| S39 | 5 | 9 | Presentation layer and Jinja2 |
| S40 | 5 | 52, 53 | Presentation layer and Jinja2 |
| S42 | 6 | 82 | Presentation layer and Jinja2 |
| S44 | 6 | 92 | Presentation layer and Jinja2 |
| S47 | 92 | 108, 109 | Presentation layer and Jinja2 |
| S48 | 2 | 24, 25 | Presentation layer and Jinja2 |
| S48 | 8 | 26, 27 | Presentation layer and Jinja2 |
| S48 | 14 | 28, 29 | Presentation layer and Jinja2 |
| S48 | 15 | 30, 31 | Presentation layer and Jinja2 |
| S49 | 10 | 16 | Presentation layer and Jinja2 |
| S49 | 17 | 16, 17 | Presentation layer and Jinja2 |
| S50 | 14 | 21 | Presentation layer and Jinja2 |
| S52 | 15 | 12, 13 | Presentation layer and Jinja2 |
| S54 | 4 | 5 | Presentation layer and Jinja2 |
| S54 | 6 | 6 | Presentation layer and Jinja2 |
| S54 | 7 | 6 | Presentation layer and Jinja2 |
| S54 | 23 | 7, 8 | Presentation layer and Jinja2 |
| S55 | 3 | 2 | Presentation layer and Jinja2 |
| S55 | 5 | 2 | Presentation layer and Jinja2 |
| S55 | 9 | 3 | Presentation layer and Jinja2 |
| S55 | 14 | 4 | Presentation layer and Jinja2 |
| S56 | 10 | 1 | Presentation layer and Jinja2 |

## Week 4: Databases and SQLAlchemy models

Syllabus coverage: SQLite, SQL and database design; SQLAlchemy models, keys and relationships; Queries, transactions, indexing and migrations.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 15 | 53 | Databases and SQLAlchemy models |
| S01 | 26 | 54, 55 | Databases and SQLAlchemy models |
| S02 | 26 | 56 | Databases and SQLAlchemy models |
| S02 | 27 | 56 | Databases and SQLAlchemy models |
| S03 | 4 | 10 | Databases and SQLAlchemy models |
| S03 | 9 | 10 | Databases and SQLAlchemy models |
| S04 | 15 | 91 | Databases and SQLAlchemy models |
| S04 | 17 | 91 | Databases and SQLAlchemy models |
| S04 | 22 | 92, 93 | Databases and SQLAlchemy models |
| S04 | 26 | 93 | Databases and SQLAlchemy models |
| S04 | 27 | 94, 95 | Databases and SQLAlchemy models |
| S05 | 19 | 96 | Databases and SQLAlchemy models |
| S05 | 23 | 97, 98 | Databases and SQLAlchemy models |
| S06 | 4 | 36 | Databases and SQLAlchemy models |
| S06 | 31 | 36, 37 | Databases and SQLAlchemy models |
| S06 | 32 | 37, 38 | Databases and SQLAlchemy models |
| S07 | 7 | 39 | Databases and SQLAlchemy models |
| S07 | 15 | 40, 41 | Databases and SQLAlchemy models |
| S07 | 27 | 41 | Databases and SQLAlchemy models |
| S07 | 28 | 42 | Databases and SQLAlchemy models |
| S08 | 10 | 17 | Databases and SQLAlchemy models |
| S09 | 1 | 47 | Databases and SQLAlchemy models |
| S09 | 4 | 47 | Databases and SQLAlchemy models |
| S09 | 12 | 48, 49 | Determining the rendered result requires SQLAlchemy filter_by query selection; template loop alone is insufficient. |
| S09 | 23 | 49 | Databases and SQLAlchemy models |
| S10 | 15 | 69 | Databases and SQLAlchemy models |
| S10 | 23 | 69 | Databases and SQLAlchemy models |
| S10 | 24 | 70 | Databases and SQLAlchemy models |
| S11 | 6 | 71 | Databases and SQLAlchemy models |
| S11 | 15 | 71 | Databases and SQLAlchemy models |
| S12 | 8 | 62 | Databases and SQLAlchemy models |
| S12 | 9 | 62, 63 | Databases and SQLAlchemy models |
| S12 | 18 | 63 | Databases and SQLAlchemy models |
| S12 | 25 | 63, 64 | Databases and SQLAlchemy models |
| S13 | 17 | 65 | Databases and SQLAlchemy models |
| S14 | 12 | 116 | Databases and SQLAlchemy models |
| S14 | 23 | 117, 118 | Databases and SQLAlchemy models |
| S14 | 24 | 118, 119 | Databases and SQLAlchemy models |
| S15 | 3 | 76 | Databases and SQLAlchemy models |
| S15 | 19 | 76, 77 | Databases and SQLAlchemy models |
| S15 | 21 | 77, 78 | Databases and SQLAlchemy models |
| S16 | 7 | 79 | Databases and SQLAlchemy models |
| S17 | 12 | 80, 81 | Databases and SQLAlchemy models |
| S17 | 14 | 81, 82 | Databases and SQLAlchemy models |
| S17 | 29 | 82 | Databases and SQLAlchemy models |
| S17 | 30 | 83 | Databases and SQLAlchemy models |
| S18 | 20 | 84 | Databases and SQLAlchemy models |
| S19 | 1 | 28 | Databases and SQLAlchemy models |
| S19 | 2 | 28 | Databases and SQLAlchemy models |
| S19 | 14 | 28, 29 | Databases and SQLAlchemy models |
| S20 | 28 | 30, 31 | Databases and SQLAlchemy models |
| S21 | 4 | 106 | Databases and SQLAlchemy models |
| S21 | 29 | 107 | Databases and SQLAlchemy models |
| S21 | 30 | 108 | Databases and SQLAlchemy models |
| S25 | 2 | 99 | Databases and SQLAlchemy models |
| S25 | 8 | 99, 100 | Databases and SQLAlchemy models |
| S25 | 15 | 101 | Databases and SQLAlchemy models |
| S25 | 16 | 102, 103 | Databases and SQLAlchemy models |
| S25 | 17 | 104, 105 | Databases and SQLAlchemy models |
| S28 | 4 | 44 | Databases and SQLAlchemy models |
| S28 | 11 | 45, 46 | Databases and SQLAlchemy models |
| S29 | 14 | 68 | Databases and SQLAlchemy models |
| S30 | 6 | 87 | Databases and SQLAlchemy models |
| S30 | 12 | 88 | Databases and SQLAlchemy models |
| S30 | 15 | 89, 90 | Databases and SQLAlchemy models |
| S33 | 13 | 75 | Databases and SQLAlchemy models |
| S34 | 8 | 115 | Databases and SQLAlchemy models |
| S35 | 4 | 61 | Databases and SQLAlchemy models |
| S35 | 14 | 61 | Databases and SQLAlchemy models |
| S36 | 2 | 50, 51 | Databases and SQLAlchemy models |
| S36 | 10 | 51, 52 | Databases and SQLAlchemy models |
| S37 | 3 | 109 | Databases and SQLAlchemy models |
| S37 | 4 | 110 | Databases and SQLAlchemy models |
| S37 | 5 | 111 | Databases and SQLAlchemy models |
| S37 | 7 | 112, 113 | Databases and SQLAlchemy models |
| S37 | 11 | 113, 114 | Databases and SQLAlchemy models |
| S38 | 1 | 15 | Databases and SQLAlchemy models |
| S38 | 14 | 15 | Databases and SQLAlchemy models |
| S38 | 15 | 16 | Databases and SQLAlchemy models |
| S40 | 1 | 43 | Databases and SQLAlchemy models |
| S40 | 13 | 43 | Databases and SQLAlchemy models |
| S41 | 8 | 26 | Databases and SQLAlchemy models |
| S41 | 9 | 26 | Databases and SQLAlchemy models |
| S41 | 16 | 27 | Databases and SQLAlchemy models |
| S42 | 8 | 66, 67 | Databases and SQLAlchemy models |
| S42 | 14 | 67 | Databases and SQLAlchemy models |
| S43 | 3 | 32 | Databases and SQLAlchemy models |
| S43 | 12 | 32 | Databases and SQLAlchemy models |
| S43 | 15 | 33, 34 | Databases and SQLAlchemy models |
| S43 | 16 | 34, 35 | Databases and SQLAlchemy models |
| S44 | 5 | 72 | Databases and SQLAlchemy models |
| S44 | 9 | 72, 73 | Databases and SQLAlchemy models |
| S44 | 11 | 73, 74 | Databases and SQLAlchemy models |
| S45 | 2 | 57 | Databases and SQLAlchemy models |
| S45 | 4 | 58, 59 | Databases and SQLAlchemy models |
| S45 | 13 | 59, 60 | Databases and SQLAlchemy models |
| S47 | 90 | 85 | Databases and SQLAlchemy models |
| S47 | 98 | 85, 86 | Databases and SQLAlchemy models |
| S48 | 7 | 18, 19 | Databases and SQLAlchemy models |
| S48 | 16 | 19, 20, 21 | Databases and SQLAlchemy models |
| S48 | 17 | 21, 22, 23 | Databases and SQLAlchemy models |
| S48 | 18 | 24, 25 | Databases and SQLAlchemy models |
| S49 | 5 | 11 | Databases and SQLAlchemy models |
| S49 | 28 | 12, 13, 14 | Databases and SQLAlchemy models |
| S53 | 2 | 8 | Databases and SQLAlchemy models |
| S53 | 3 | 9 | Databases and SQLAlchemy models |
| S54 | 8 | 2 | Databases and SQLAlchemy models |
| S54 | 18 | 3, 4 | Databases and SQLAlchemy models |
| S54 | 19 | 4, 5 | Databases and SQLAlchemy models |
| S54 | 30 | 6 | Databases and SQLAlchemy models |
| S54 | 31 | 7 | Databases and SQLAlchemy models |
| S56 | 13 | 1 | Databases and SQLAlchemy models |
| S56 | 14 | 1 | Databases and SQLAlchemy models |

## Week 5: Flask controllers and routing

Syllabus coverage: Flask application setup and routes; HTTP request/response handling and redirects; Connecting templates and models to controllers.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 3 | 98 | Flask controllers and routing |
| S01 | 4 | 98, 99 | Flask controllers and routing |
| S01 | 10 | 100, 101 | Flask controllers and routing |
| S01 | 24 | 101 | Flask controllers and routing |
| S01 | 25 | 102 | Flask controllers and routing |
| S01 | 27 | 103 | Flask controllers and routing |
| S01 | 29 | 104, 105 | Flask controllers and routing |
| S01 | 30 | 105 | Flask controllers and routing |
| S01 | 31 | 106, 107 | Flask controllers and routing |
| S01 | 32 | 107, 108 | Flask controllers and routing |
| S03 | 1 | 24 | Mixed matching question includes HTML and Flask @app.route decorators; requires controller knowledge beyond web foundations. |
| S03 | 6 | 24, 25 | Flask controllers and routing |
| S03 | 7 | 25 | Flask controllers and routing |
| S03 | 16 | 26 | Flask controllers and routing |
| S03 | 17 | 27 | Flask controllers and routing |
| S03 | 23 | 28 | Flask controllers and routing |
| S03 | 25 | 29 | Flask controllers and routing |
| S04 | 5 | 158 | Flask controllers and routing |
| S04 | 12 | 158, 159 | Flask controllers and routing |
| S04 | 13 | 159 | Flask controllers and routing |
| S04 | 21 | 160, 161 | Flask controllers and routing |
| S05 | 5 | 162 | Flask controllers and routing |
| S06 | 6 | 75 | Flask controllers and routing |
| S06 | 11 | 76 | Flask controllers and routing |
| S06 | 15 | 77 | Flask controllers and routing |
| S06 | 20 | 78 | Flask controllers and routing |
| S06 | 26 | 79 | Flask controllers and routing |
| S06 | 27 | 80 | Flask controllers and routing |
| S06 | 28 | 81 | Flask controllers and routing |
| S08 | 3 | 36 | Flask controllers and routing |
| S09 | 6 | 86 | Flask controllers and routing |
| S09 | 13 | 87 | Flask controllers and routing |
| S09 | 18 | 88 | Flask controllers and routing |
| S09 | 20 | 89, 90 | Flask controllers and routing |
| S09 | 27 | 90 | Flask controllers and routing |
| S09 | 28 | 91 | Flask controllers and routing |
| S10 | 21 | 133 | Flask controllers and routing |
| S10 | 22 | 134 | Flask controllers and routing |
| S10 | 27 | 135 | Flask controllers and routing |
| S11 | 17 | 136 | Flask controllers and routing |
| S11 | 24 | 136, 137 | Flask controllers and routing |
| S11 | 27 | 137, 138 | Flask controllers and routing |
| S12 | 2 | 119 | Flask controllers and routing |
| S12 | 12 | 120 | Flask controllers and routing |
| S12 | 29 | 121, 122 | Flask controllers and routing |
| S14 | 8 | 176 | Flask controllers and routing |
| S14 | 15 | 177, 178 | Flask controllers and routing |
| S14 | 27 | 178 | Flask controllers and routing |
| S14 | 29 | 179, 180 | Flask controllers and routing |
| S15 | 8 | 142, 143 | Flask controllers and routing |
| S15 | 25 | 143, 144 | Flask controllers and routing |
| S15 | 30 | 144 | Flask controllers and routing |
| S15 | 31 | 145 | Flask controllers and routing |
| S17 | 13 | 153 | Flask controllers and routing |
| S18 | 2 | 154 | Flask controllers and routing |
| S18 | 21 | 154, 155 | Flask controllers and routing |
| S19 | 4 | 51 | Flask controllers and routing |
| S19 | 10 | 51, 52 | Flask controllers and routing |
| S19 | 19 | 52, 53 | Flask controllers and routing |
| S19 | 26 | 53, 54, 55 | Flask controllers and routing |
| S19 | 27 | 55, 56 | Flask controllers and routing |
| S19 | 30 | 57 | Flask controllers and routing |
| S19 | 31 | 58 | Flask controllers and routing |
| S19 | 32 | 59 | Flask controllers and routing |
| S20 | 2 | 60 | Flask controllers and routing |
| S20 | 4 | 60 | Flask controllers and routing |
| S20 | 6 | 60, 61 | Flask controllers and routing |
| S20 | 26 | 61, 62 | Flask controllers and routing |
| S20 | 27 | 62, 63 | Flask controllers and routing |
| S20 | 29 | 63, 64, 65 | Flask controllers and routing |
| S21 | 3 | 164, 165 | Flask controllers and routing |
| S21 | 5 | 165, 166, 167, 168 | Tests Flask route matching, trailing slashes and url_for alongside template rendering. |
| S21 | 10 | 169, 170 | Flask controllers and routing |
| S21 | 19 | 170, 171 | Flask controllers and routing |
| S21 | 27 | 171, 172 | Flask controllers and routing |
| S22 | 2 | 69 | Flask controllers and routing |
| S22 | 6 | 70 | Flask controllers and routing |
| S22 | 15 | 71, 72 | Flask controllers and routing |
| S22 | 16 | 73, 74 | Flask controllers and routing |
| S23 | 3 | 34 | Flask controllers and routing |
| S23 | 4 | 35 | Flask controllers and routing |
| S23 | 8 | 35 | Flask controllers and routing |
| S24 | 15 | 151, 152 | Flask controllers and routing |
| S25 | 6 | 163 | Flask controllers and routing |
| S26 | 3 | 21, 22 | Flask controllers and routing |
| S26 | 6 | 22 | Flask controllers and routing |
| S26 | 8 | 22, 23 | Flask controllers and routing |
| S26 | 9 | 23 | Flask controllers and routing |
| S29 | 12 | 130 | Flask controllers and routing |
| S29 | 15 | 131 | Flask controllers and routing |
| S29 | 16 | 132 | Flask controllers and routing |
| S31 | 4 | 44 | Flask controllers and routing |
| S31 | 8 | 44, 45 | Flask controllers and routing |
| S31 | 10 | 46 | Flask controllers and routing |
| S31 | 13 | 47 | Flask controllers and routing |
| S31 | 14 | 48 | Flask controllers and routing |
| S31 | 15 | 49 | Flask controllers and routing |
| S31 | 16 | 50 | Flask controllers and routing |
| S32 | 13 | 95 | Flask controllers and routing |
| S32 | 15 | 96 | Flask controllers and routing |
| S32 | 16 | 97 | Flask controllers and routing |
| S33 | 16 | 141 | Flask controllers and routing |
| S35 | 9 | 115 | Flask controllers and routing |
| S35 | 13 | 116 | Flask controllers and routing |
| S35 | 15 | 117 | Flask controllers and routing |
| S35 | 16 | 118 | Flask controllers and routing |
| S36 | 4 | 92 | Flask controllers and routing |
| S36 | 5 | 93 | Flask controllers and routing |
| S36 | 8 | 94 | Flask controllers and routing |
| S37 | 1 | 173, 174 | Flask controllers and routing |
| S37 | 2 | 174, 175 | Flask controllers and routing |
| S38 | 3 | 30 | Flask controllers and routing |
| S38 | 4 | 31 | Flask controllers and routing |
| S38 | 9 | 31 | Flask controllers and routing |
| S38 | 10 | 32 | Flask controllers and routing |
| S38 | 13 | 32, 33 | Flask controllers and routing |
| S39 | 6 | 17, 18 | Flask controllers and routing |
| S40 | 4 | 82 | Flask controllers and routing |
| S40 | 6 | 83 | Flask controllers and routing |
| S40 | 12 | 84 | Flask controllers and routing |
| S40 | 14 | 85 | Flask controllers and routing |
| S41 | 2 | 40 | Flask controllers and routing |
| S41 | 3 | 41 | Flask controllers and routing |
| S41 | 4 | 41, 42 | Flask controllers and routing |
| S41 | 10 | 42 | Flask controllers and routing |
| S41 | 11 | 43 | Flask controllers and routing |
| S42 | 1 | 123 | Flask controllers and routing |
| S42 | 2 | 124 | Flask controllers and routing |
| S42 | 4 | 125 | Flask controllers and routing |
| S42 | 9 | 126 | Flask controllers and routing |
| S42 | 11 | 127 | Flask controllers and routing |
| S42 | 12 | 128 | Flask controllers and routing |
| S42 | 13 | 129 | Flask controllers and routing |
| S43 | 5 | 66, 67 | Flask controllers and routing |
| S43 | 6 | 67 | Flask controllers and routing |
| S43 | 10 | 68 | Flask controllers and routing |
| S44 | 4 | 139 | Flask controllers and routing |
| S44 | 14 | 140 | Flask controllers and routing |
| S45 | 5 | 109 | Flask controllers and routing |
| S45 | 6 | 110, 111 | Flask controllers and routing |
| S45 | 10 | 111, 112 | Flask controllers and routing |
| S45 | 11 | 112, 113 | Flask controllers and routing |
| S45 | 15 | 113, 114 | Flask controllers and routing |
| S46 | 1 | 146 | Flask controllers and routing |
| S46 | 5 | 147 | Flask controllers and routing |
| S46 | 8 | 148 | Flask controllers and routing |
| S46 | 15 | 149 | Flask controllers and routing |
| S46 | 16 | 150 | Flask controllers and routing |
| S47 | 87 | 156 | Flask controllers and routing |
| S47 | 88 | 156, 157 | Flask controllers and routing |
| S47 | 93 | 157 | Flask controllers and routing |
| S48 | 3 | 37, 38 | Flask controllers and routing |
| S48 | 10 | 38, 39 | Flask controllers and routing |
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

## Week 6: APIs and REST

Syllabus coverage: REST architectural constraints and resource design; API methods, status codes and JSON exchange; Flask-RESTful resources and request parsing.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 8 | 40, 41 | APIs and REST |
| S03 | 15 | 5 | APIs and REST |
| S03 | 20 | 5 | APIs and REST |
| S04 | 6 | 77 | APIs and REST |
| S04 | 8 | 77, 78 | Mixed API/MVC/routing/stateless matching: API concepts are explicitly introduced in Week 6. |
| S04 | 28 | 78, 79 | APIs and REST |
| S04 | 29 | 80, 81 | APIs and REST |
| S04 | 30 | 81, 82 | APIs and REST |
| S05 | 13 | 83 | APIs and REST |
| S06 | 12 | 17 | APIs and REST |
| S06 | 25 | 18, 19 | APIs and REST |
| S07 | 24 | 20 | APIs and REST |
| S08 | 15 | 8 | APIs and REST |
| S09 | 29 | 24, 25 | APIs and REST |
| S09 | 30 | 26, 27 | APIs and REST |
| S09 | 31 | 27, 28, 29 | APIs and REST |
| S09 | 32 | 30, 31 | APIs and REST |
| S11 | 30 | 51, 52 | APIs and REST |
| S11 | 31 | 53, 54 | APIs and REST |
| S11 | 32 | 54, 55 | APIs and REST |
| S12 | 22 | 43, 44 | APIs and REST |
| S13 | 16 | 45 | APIs and REST |
| S13 | 20 | 46, 47, 48 | APIs and REST |
| S14 | 7 | 97, 98 | APIs and REST |
| S15 | 10 | 59 | APIs and REST |
| S15 | 26 | 60, 61 | APIs and REST |
| S17 | 24 | 64, 65 | APIs and REST |
| S17 | 25 | 66, 67 | APIs and REST |
| S17 | 26 | 68, 69 | APIs and REST |
| S17 | 31 | 70 | APIs and REST |
| S17 | 32 | 71 | APIs and REST |
| S19 | 28 | 11, 12 | APIs and REST |
| S19 | 29 | 12, 13 | APIs and REST |
| S20 | 1 | 14 | APIs and REST |
| S20 | 20 | 14 | APIs and REST |
| S21 | 13 | 84, 85 | APIs and REST |
| S21 | 15 | 85, 86 | APIs and REST |
| S21 | 20 | 87, 88, 89 | APIs and REST |
| S21 | 31 | 89, 90, 91 | APIs and REST |
| S21 | 32 | 92, 93 | APIs and REST |
| S30 | 8 | 76 | APIs and REST |
| S33 | 2 | 58 | APIs and REST |
| S36 | 3 | 32, 33, 34 | APIs and REST |
| S36 | 7 | 35, 36 | APIs and REST |
| S36 | 11 | 36, 37 | APIs and REST |
| S36 | 12 | 38, 39 | APIs and REST |
| S37 | 9 | 94 | APIs and REST |
| S37 | 16 | 95, 96 | APIs and REST |
| S39 | 7 | 4 | APIs and REST |
| S40 | 9 | 21 | APIs and REST |
| S40 | 15 | 22, 23 | APIs and REST |
| S41 | 6 | 9 | APIs and REST |
| S41 | 7 | 9 | APIs and REST |
| S41 | 15 | 10 | APIs and REST |
| S42 | 16 | 49, 50 | APIs and REST |
| S43 | 11 | 15 | APIs and REST |
| S43 | 13 | 15, 16 | APIs and REST |
| S44 | 7 | 56 | APIs and REST |
| S44 | 10 | 56, 57 | APIs and REST |
| S45 | 7 | 42 | APIs and REST |
| S46 | 2 | 62 | APIs and REST |
| S46 | 14 | 62, 63 | APIs and REST |
| S47 | 94 | 72 | APIs and REST |
| S47 | 95 | 72, 73 | APIs and REST |
| S47 | 97 | 74, 75 | APIs and REST |
| S51 | 15 | 6, 7 | APIs and REST |
| S54 | 10 | 3 | APIs and REST |
| S56 | 9 | 1 | APIs and REST |
| S56 | 18 | 2 | APIs and REST |

## Week 7: Backend systems and application state

Syllabus coverage: Backend memory/storage and server processing; Application state, cookies and sessions; Caching, background processing and service integration.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S01 | 6 | 8 | Backend systems and application state |
| S01 | 9 | 8, 9 | Backend systems and application state |
| S01 | 20 | 9, 10 | Backend systems and application state |
| S03 | 24 | 4 | Backend systems and application state |
| S06 | 29 | 5 | Backend systems and application state |
| S06 | 30 | 5 | Backend systems and application state |
| S07 | 21 | 6 | Backend systems and application state |
| S14 | 14 | 18, 19 | Backend systems and application state |
| S14 | 28 | 19 | Backend systems and application state |
| S14 | 30 | 19, 20, 21 | Backend systems and application state |
| S15 | 24 | 13 | Backend systems and application state |
| S16 | 2 | 14 | Backend systems and application state |
| S18 | 5 | 15 | Backend systems and application state |
| S21 | 23 | 16 | Backend systems and application state |
| S36 | 1 | 7 | Backend systems and application state |
| S37 | 12 | 17 | Backend systems and application state |
| S39 | 13 | 3 | Backend systems and application state |
| S42 | 3 | 11 | Backend systems and application state |
| S44 | 13 | 12 | Backend systems and application state |
| S54 | 16 | 1 | Backend systems and application state |
| S54 | 22 | 1, 2 | Backend systems and application state |
| S54 | 27 | 2 | Backend systems and application state |

## Week 8: Application frontend and interaction

Syllabus coverage: Forms, input handling and validation; JavaScript, DOM and browser events; Frontend workflows and client-side interaction.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S03 | 18 | 5 | Application frontend and interaction |
| S03 | 19 | 5 | Application frontend and interaction |
| S04 | 9 | 43 | Application frontend and interaction |
| S06 | 13 | 18 | Application frontend and interaction |
| S06 | 23 | 19 | Application frontend and interaction |
| S06 | 24 | 20, 21 | Application frontend and interaction |
| S07 | 8 | 22 | Application frontend and interaction |
| S08 | 4 | 9 | Application frontend and interaction |
| S08 | 5 | 9 | Application frontend and interaction |
| S08 | 7 | 9, 10 | Application frontend and interaction |
| S08 | 8 | 10, 11 | Application frontend and interaction |
| S08 | 9 | 11 | Application frontend and interaction |
| S08 | 14 | 12 | Application frontend and interaction |
| S08 | 16 | 12 | Application frontend and interaction |
| S09 | 9 | 24 | Application frontend and interaction |
| S09 | 10 | 25 | Application frontend and interaction |
| S09 | 22 | 25 | Application frontend and interaction |
| S10 | 19 | 33 | Application frontend and interaction |
| S12 | 5 | 29 | Application frontend and interaction |
| S12 | 6 | 29 | Application frontend and interaction |
| S13 | 4 | 30 | Application frontend and interaction |
| S14 | 10 | 44 | Application frontend and interaction |
| S14 | 11 | 45 | Application frontend and interaction |
| S14 | 16 | 46 | Application frontend and interaction |
| S16 | 1 | 36 | Application frontend and interaction |
| S17 | 18 | 39, 40 | Application frontend and interaction |
| S18 | 14 | 41 | Application frontend and interaction |
| S19 | 5 | 14 | Application frontend and interaction |
| S19 | 6 | 14 | Application frontend and interaction |
| S20 | 5 | 15 | Application frontend and interaction |
| S24 | 3 | 38 | Application frontend and interaction |
| S33 | 1 | 35 | Application frontend and interaction |
| S36 | 6 | 26 | Application frontend and interaction |
| S36 | 13 | 27 | Application frontend and interaction |
| S38 | 2 | 8 | Application frontend and interaction |
| S38 | 12 | 8 | Application frontend and interaction |
| S39 | 3 | 4 | Application frontend and interaction |
| S39 | 8 | 4 | Application frontend and interaction |
| S39 | 12 | 4 | Application frontend and interaction |
| S40 | 2 | 23 | Application frontend and interaction |
| S41 | 13 | 13 | Application frontend and interaction |
| S41 | 14 | 13 | Application frontend and interaction |
| S42 | 15 | 31, 32 | Application frontend and interaction |
| S43 | 2 | 16 | Application frontend and interaction |
| S43 | 4 | 16 | Application frontend and interaction |
| S43 | 9 | 17 | Application frontend and interaction |
| S44 | 15 | 34 | Application frontend and interaction |
| S45 | 16 | 28 | Application frontend and interaction |
| S46 | 6 | 37 | Application frontend and interaction |
| S47 | 86 | 42 | Application frontend and interaction |
| S49 | 29 | 6, 7 | Application frontend and interaction |
| S54 | 15 | 3 | Application frontend and interaction |
| S54 | 32 | 3 | Application frontend and interaction |
| S56 | 5 | 1 | Application frontend and interaction |
| S56 | 7 | 1, 2 | Application frontend and interaction |
| S56 | 8 | 2 | Application frontend and interaction |

## Week 9: Application security

Syllabus coverage: Authentication and authorization; Passwords, encryption and transport security; Injection, XSS, CSRF and browser security policies.

| Source | Original question | PDF pages | Assignment basis |
|---|---:|---|---|
| S03 | 13 | 1 | Application security |
| S04 | 2 | 10, 11 | Application security |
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
| S01 | 5 | 26 | Testing and debugging |
| S01 | 7 | 27 | Testing and debugging |
| S01 | 13 | 28 | Testing and debugging |
| S01 | 18 | 29 | Testing and debugging |
| S01 | 28 | 30, 31 | Testing and debugging |
| S02 | 22 | 32 | Testing and debugging |
| S02 | 23 | 33 | Testing and debugging |
| S03 | 2 | 4 | Testing and debugging |
| S03 | 21 | 4 | Testing and debugging |
| S04 | 10 | 46 | Testing and debugging |
| S06 | 14 | 18 | Testing and debugging |
| S06 | 16 | 19, 20 | Testing and debugging |
| S06 | 18 | 20, 21 | Testing and debugging |
| S07 | 6 | 22 | Testing and debugging |
| S08 | 6 | 8 | Testing and debugging |
| S08 | 11 | 8 | Testing and debugging |
| S08 | 12 | 9 | Testing and debugging |
| S08 | 17 | 9 | Testing and debugging |
| S08 | 18 | 10 | Testing and debugging |
| S08 | 19 | 10, 11 | Testing and debugging |
| S09 | 8 | 23 | Testing and debugging |
| S09 | 19 | 24 | Testing and debugging |
| S09 | 21 | 25 | Testing and debugging |
| S10 | 3 | 36 | Testing and debugging |
| S10 | 18 | 36, 37 | Testing and debugging |
| S11 | 11 | 38 | Testing and debugging |
| S14 | 9 | 49 | Testing and debugging |
| S15 | 17 | 40 | Testing and debugging |
| S16 | 21 | 41 | Testing and debugging |
| S17 | 4 | 42 | Testing and debugging |
| S17 | 9 | 43 | Testing and debugging |
| S17 | 19 | 43, 44 | Testing and debugging |
| S18 | 3 | 45 | Testing and debugging |
| S18 | 12 | 45 | Testing and debugging |
| S19 | 17 | 13 | Testing and debugging |
| S19 | 20 | 14, 15 | Testing and debugging |
| S19 | 23 | 15 | Testing and debugging |
| S19 | 24 | 16, 17 | Testing and debugging |
| S21 | 12 | 47 | Testing and debugging |
| S21 | 14 | 48 | Testing and debugging |
| S42 | 10 | 35 | Testing and debugging |
| S44 | 16 | 39 | Testing and debugging |
| S45 | 14 | 34 | Testing and debugging |
| S48 | 6 | 12 | Testing and debugging |
| S49 | 15 | 5 | Testing and debugging |
| S49 | 31 | 6, 7 | Testing and debugging |
| S54 | 3 | 1, 2 | Testing and debugging |
| S54 | 12 | 2, 3 | Testing and debugging |
| S54 | 17 | 3 | Testing and debugging |
| S54 | 28 | 3 | Testing and debugging |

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

## Repeated-pattern exclusions

One complete source question represents each reviewed family. Numeric/name-only variants are excluded; distinct operations, constraints and error paths remain separate. Original questions/options are not rewritten or shortened.

| Week | Retained question | Excluded variants | Basis |
|---|---|---|---|
| 1 | S01Q14 | S03Q11, S12Q21, S13Q21, S49Q14 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S01Q16 | S02Q32, S18Q29 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S01Q22 | S12Q4, S13Q24, S36Q16, S47Q84 | Definition of a stateless server; wording/options vary. |
| 1 | S02Q31 | S18Q28 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S02Q9 | S30Q2 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S03Q3 | S26Q4, S27Q4 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S04Q1 | S05Q8, S10Q1, S11Q1, S17Q6, S21Q1, S24Q4, S32Q2 | Identify URL scheme, domain, path, query and fragment; changed host/path literals. |
| 1 | S04Q20 | S05Q21 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S04Q31 | S05Q26 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S04Q32 | S05Q27 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S06Q10 | S33Q12 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S06Q19 | S07Q18 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S06Q8 | S25Q11 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S07Q5 | S23Q1, S24Q6, S29Q8 | Data consumed before moving out of tower range: range/speed multiplied by bandwidth. |
| 1 | S09Q26 | S38Q5, S40Q7 | Maximum request rate is the smaller of network capacity and application processing capacity. |
| 1 | S09Q7 | S14Q31 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S10Q31 | S11Q28, S17Q27 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S10Q32 | S11Q29, S17Q28 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S10Q4 | S30Q1 | Connect a netcat client to a simple shell server; port/text changes only. |
| 1 | S12Q28 | S13Q28, S15Q7 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S14Q32 | S21Q22 | Scale sorting time from a known sample using n log n. |
| 1 | S15Q23 | S16Q22, S18Q30 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S15Q32 | S16Q30 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S18Q26 | S42Q7 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S19Q13 | S20Q8 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S21Q11 | S32Q9 | Additional bandwidth when both request size and request count change. |
| 1 | S22Q11 | S34Q16, S44Q12 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S23Q9 | S28Q2 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S24Q9 | S36Q14 | Order DNS resolution, request, server response and browser processing. |
| 1 | S26Q11 | S27Q11, S41Q1 | Propagation-only round trip time 2d/v; medium and distance change. |
| 1 | S33Q8 | S45Q3 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 1 | S29Q7 | S55Q10 | Same question in a later official paper (identical or reordered options, same key). |
| 2 | S01Q12 | S28Q3, S30Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S01Q2 | S02Q12 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S01Q21 | S02Q7, S10Q7, S11Q14, S16Q5 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S02Q10 | S17Q15, S18Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S02Q2 | S07Q1, S25Q1 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S02Q20 | S04Q7, S29Q3, S32Q6 | Python HTTP server serves index.html at the base URL. |
| 2 | S02Q8 | S34Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S04Q23 | S05Q7 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S04Q3 | S05Q10 | Order of inline, internal and external CSS styles. |
| 2 | S06Q9 | S07Q11, S24Q5 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S07Q9 | S19Q8 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S10Q10 | S11Q2 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S10Q2 | S11Q8 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S10Q26 | S11Q23 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S12Q17 | S13Q15, S17Q1 | HTML anchor href syntax for navigation between local pages. |
| 2 | S12Q23 | S13Q22 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S14Q1 | S34Q2 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S14Q2 | S26Q12, S27Q12 | Minimum fixed-width bits per character from alphabet cardinality. |
| 2 | S17Q10 | S18Q19 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S18Q25 | S24Q8, S35Q8 | CSS ID selector overrides element rules for shared properties; other properties persist. |
| 2 | S19Q15 | S20Q10 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S24Q13 | S33Q4 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S26Q1 | S27Q1 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S28Q5 | S30Q14, S55Q11 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S33Q7 | S36Q9, S42Q5 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 2 | S35Q6 | S43Q14 | Change in fixed-width encoded document size when the character alphabet grows. |
| 3 | S01Q1 | S02Q11, S24Q11 | Match argv-based Jinja text rendering to command line inputs; changed names and professions. |
| 3 | S01Q17 | S02Q5, S12Q10, S13Q8 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S01Q19 | S02Q14, S09Q2, S12Q20, S13Q19, S15Q20, S16Q12 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S01Q23 | S29Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S03Q12 | S26Q10, S27Q10 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S04Q11 | S05Q3 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S04Q19 | S05Q20 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S04Q25 | S05Q24, S05Q25 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S06Q17 | S07Q25 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S06Q2 | S30Q4 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S07Q20 | S20Q22 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S09Q3 | S10Q25 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S10Q11 | S11Q3, S28Q9 | Imported module executes first; sys.argv remains that of the main script. |
| 3 | S10Q16 | S11Q19 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S10Q17 | S11Q20 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S12Q1 | S13Q1 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S12Q16 | S13Q14 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S12Q26 | S13Q13, S16Q18, S33Q9, S43Q7 | Identify substitutions that supply every required string.Template key. |
| 3 | S12Q31 | S12Q32, S13Q32 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S15Q28 | S16Q26 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S19Q12 | S20Q7 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S22Q12 | S22Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S23Q5 | S25Q3 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S26Q13 | S27Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S26Q7 | S27Q7 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 3 | S29Q5 | S32Q5, S35Q7 | Trace substitute versus safe_substitute with missing keys and a final KeyError. |
| 3 | S39Q5 | S38Q11 | Jinja set inside a loop does not bind the outer variable. |
| 4 | S01Q15 | S02Q24, S11Q9 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S02Q27 | S04Q18, S05Q18 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S03Q9 | S39Q1 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S04Q17 | S05Q17 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S04Q26 | S05Q28 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S04Q27 | S05Q29 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S06Q4 | S20Q12 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S07Q15 | S40Q10, S44Q1, S46Q11 | Retrieve a model object, update its attributes, commit and print resulting rows. |
| 4 | S09Q12 | S17Q8, S18Q16 | SQLAlchemy filter_by selects records, then a Jinja loop prints their fields. |
| 4 | S10Q23 | S18Q8, S56Q11 | Same customer/order ERD optionality and one-to-many cardinality. |
| 4 | S12Q18 | S01Q11, S10Q8, S39Q2, S44Q8 | Infer one-to-many relationship from a non-unique foreign key; renamed models. |
| 4 | S12Q25 | S13Q25, S15Q22 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S12Q8 | S13Q5 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S12Q9 | S13Q7, S46Q9 | Complete one-to-many SQLAlchemy foreign key and relationship declarations. |
| 4 | S13Q17 | S18Q24, S46Q10 | Infer one-to-one relationship from a unique foreign key; renamed models. |
| 4 | S15Q19 | S16Q11 | Filter records by designation/gender, assign new field values and commit. |
| 4 | S15Q21 | S16Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S17Q12 | S21Q8 | Filter female workers, increment salary and commit; renamed table/data. |
| 4 | S17Q14 | S21Q26 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S19Q14 | S20Q9 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 4 | S25Q8 | S34Q9 | Trace an equijoin between users and books; changed records and projected attribute. |
| 5 | S01Q10 | S02Q19, S10Q5 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S01Q24 | S02Q25 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S01Q25 | S02Q28 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S01Q29 | S02Q30, S10Q28, S11Q26 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S01Q3 | S02Q13, S33Q11 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S01Q30 | S18Q9, S32Q14 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S01Q31 | S45Q8 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S01Q32 | S45Q9 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S03Q16 | S26Q2, S27Q2 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S03Q23 | S07Q16 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S04Q12 | S05Q4 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S04Q21 | S05Q22 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S04Q5 | S05Q12 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S06Q11 | S07Q12, S46Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S06Q15 | S07Q13, S19Q16, S20Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S06Q26 | S20Q23 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S06Q27 | S07Q29 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S06Q28 | S07Q30 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S06Q6 | S24Q16 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S09Q18 | S44Q3 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S09Q20 | S17Q21, S18Q10 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S09Q6 | S12Q3, S13Q3, S46Q4 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S10Q27 | S11Q25 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S12Q12 | S13Q10, S15Q27, S16Q31 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S12Q2 | S13Q2 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S12Q29 | S13Q29 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S14Q15 | S21Q24 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S15Q30 | S16Q28 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S15Q31 | S16Q29 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S19Q10 | S26Q5, S27Q5 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S19Q19 | S20Q18 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S19Q30 | S20Q30 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S19Q31 | S20Q31 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S19Q32 | S20Q32 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S23Q4 | S31Q2, S41Q5 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S26Q3 | S27Q3 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S26Q6 | S27Q6 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S26Q8 | S27Q8 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S26Q9 | S27Q9 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S29Q12 | S32Q10 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S31Q4 | S32Q8, S33Q6 | Find route mismatch among dynamic path declarations and an extra literal path segment. |
| 5 | S32Q13 | S40Q11 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S33Q16 | S40Q16 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 5 | S43Q10 | S44Q2 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S01Q8 | S02Q17, S12Q15, S16Q3 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S03Q15 | S08Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S03Q20 | S39Q9 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S04Q28 | S05Q30 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S04Q29 | S05Q31 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S04Q30 | S05Q32 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S04Q8 | S05Q15 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S06Q12 | S16Q8, S46Q7 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S06Q25 | S07Q26 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S07Q24 | S17Q20, S19Q22, S39Q11 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S12Q22 | S16Q25 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S15Q10 | S16Q19 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S15Q26 | S16Q32 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S17Q31 | S18Q31 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 6 | S17Q32 | S18Q32 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 7 | S01Q20 | S02Q16, S12Q14, S38Q8, S54Q11, S56Q6 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 7 | S01Q6 | S02Q21, S13Q12, S40Q8, S47Q96 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 7 | S01Q9 | S02Q18, S10Q20, S11Q18 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 7 | S03Q24 | S39Q10 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 7 | S06Q29 | S07Q31 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 7 | S06Q30 | S07Q32 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 7 | S15Q24 | S16Q23 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 7 | S18Q5 | S36Q15 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 7 | S36Q1 | S45Q12 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 8 | S04Q9 | S05Q1, S37Q8 | JSON.parse followed by DOM text concatenation from object fields. |
| 8 | S06Q23 | S07Q22, S46Q12 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 8 | S06Q24 | S07Q23, S19Q25, S20Q25 | Set input fontWeight to bold through DOM access after a button click. |
| 8 | S07Q8 | S16Q14, S20Q3 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 8 | S10Q19 | S11Q22 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 9 | S04Q2 | S05Q9 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S01Q13 | S13Q11, S15Q16 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S01Q18 | S02Q6, S12Q11, S13Q9, S15Q18, S16Q10 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S01Q28 | S02Q29, S10Q6, S11Q13, S12Q30, S13Q30, S16Q4 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S01Q5 | S11Q10, S12Q19, S13Q18, S15Q29, S16Q27 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S01Q7 | S02Q15, S12Q24, S13Q23 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S02Q22 | S18Q23 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S02Q23 | S12Q13 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S04Q10 | S05Q2 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S06Q16 | S07Q14, S19Q11 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S06Q18 | S07Q17, S09Q16 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S09Q8 | S15Q15 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S10Q18 | S11Q21 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S15Q17 | S16Q9 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S17Q4 | S18Q18 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S19Q17 | S20Q15 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S19Q20 | S20Q19 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S19Q23 | S20Q21 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 10 | S19Q24 | S20Q24 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 11 | S06Q5 | S07Q10 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 11 | S11Q7 | S15Q4 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 11 | S13Q27 | S16Q20 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 11 | S02Q3 | S47Q83 | Same question in a later official paper (identical or reordered options, same key). |
| 12 | S04Q14 | S05Q6 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 12 | S04Q16 | S05Q16 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 12 | S06Q3 | S07Q3, S19Q7 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 12 | S15Q5 | S16Q17 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 12 | S17Q2 | S18Q17 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
| 12 | S19Q18 | S20Q16 | Same solution pattern; repeated paper, reordered wording/options, or changed numeric/literal inputs. Distinct operations and edge cases are kept separately. |
