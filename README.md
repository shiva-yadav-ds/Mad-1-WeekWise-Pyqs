# Application Development-1 question portal

Run from this folder:

```bash
python3 -m http.server 8003 --bind 127.0.0.1
```

Open http://localhost:8003. No package installation is needed to use the site.

The 12 week PDFs are in `output/pdf/`. The syllabus-based source/question mapping is in `Application_Development_1_weekwise_question_mapping.md`.

The final website, PDFs, syllabus, mapping and verification notes are retained.

The PDFs contain 1,119 questions; 178 repeated copies are excluded and listed in the mapping.

Questions open in `scratch.html`, a PDF reader that keeps every answer covered until it is scratched. Run `python3 scripts/check-site.py` and `node scripts/test-viewer.cjs` after a change.
# Mad-1-WeekWise-Pyqs

## Topic filter and question analysis

The reader has a "Questions" menu. *Exam order* shows the weekly PDF as it is. *Topic-wise* shows the same questions grouped by topic, and one topic can be picked. *Question Analysis* (under Week-12 in the sidebar) counts the questions by week and topic. Direct links: `index.html?week=4&view=topics&topic=migrations` and `index.html?view=analysis&week=4`.

`source/topics.json` holds the topic list and, for every question, a stable id (its paper and question number), one main topic and optional further topics (`also`). A question is matched by a fingerprint of its text. Every question here stands on its own; the build stops if one with more than one answer is added, because its parts would need topics of their own. A question about "the previous question" names it in `after`, and the build keeps it directly below.

Topics stand in learning order, not by count or name: what a topic builds on comes before it. `learningOrder` of a topic gives its place in each week, and the check stops when a week is not numbered 1, 2, 3, …. The topic menu, *All Topics* and the count tables of the analysis follow it; the charts there rank by count.

The weekly PDFs are mostly code pictures, so the topic-wise pages are stored without them. A `.tail` file in `output/pdf/topics/` holds the pages in topic order and uses the pictures inside the weekly PDF. The reader joins the two, also for *Download*. Whenever a weekly PDF changes, build the topics again.

After changing a question or a topic, run:

```sh
python3 scripts/build-topics.py --check   # every question has its topic?
python3 scripts/build-topics.py           # build (needs xelatex, poppler and the Python package pypdf)
```

The LaTeX source is not in this repository because its pictures are as large as the PDFs; `MAD1_SOURCE` names its folder (default `../.mad1-audit/r2`). A new or edited question makes the check stop and print its week, exam and fingerprint: add or update its entry in `source/topics.json`. The build writes `output/pdf/topics/` and `data/topics.json`, which both the filter and the analysis read, so no count is stored anywhere else. The weekly PDFs are never changed.

## Shared design

`styles.css`, `analysis.css`, `analysis.js`, `site.js`, `theme.js`, `moved.js` are the same in all nine week-wise portals and follow the design of IITM Scholar Hub. Copy a change in one of them to the other portals. Scholar Hub also serves this portal at `/notes/`; this address keeps working.
