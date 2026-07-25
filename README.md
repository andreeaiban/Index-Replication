# Index-Replication

[Project Presentation](https://www.youtube.com/watch?v=UPEgEBO-7gY&t=538s&ab_channel=BreakThroughTechAI-NewYork)

# Index Replication — NLP-Driven Portfolio Optimizer

Final project for **BreakThrough Tech AI Studio**, built in partnership with **JPMorgan Chase (JPMC)**. Takes a natural-language investment request and returns an optimized stock portfolio designed to replicate S&P 500 (SPY) performance — combining NLP request parsing, unsupervised ML clustering, and quantitative correlation analysis, all surfaced through an interactive dashboard.

A project presentation video is linked from the BreakThrough Tech AI New York YouTube channel (starting around the 9-minute mark) — pull the actual link from your current README.md and drop it in here.

---

## How it works

### 1. Parsing a plain-English request (NLP)
A user can type something like *"I want at least 10 tech stocks"* instead of specifying structured parameters. `CLASS.py`'s `IndexReplication` class breaks that down with a chain of NLP methods:
- **`extract_number()`** — pulls numeric constraints out of free text using regex combined with `word2number`, so it handles both digits ("10") and spelled-out numbers ("ten")
- **`extract_mathematical()`** — maps natural phrasing ("at least," "exceeds," "no more than") to actual comparison operators (`>=`, `<=`, `>`, `<`, `=`)
- **`extract_cat()`** — uses part-of-speech tagging (via `nltk`) to detect sector keywords (Technology, Healthcare, Financials, etc.)
- **`extraction()`** — combines all three into one structured constraint tuple the rest of the pipeline can act on

### 2. Selecting stocks via correlation clustering (ML)
- **`create_matrix()`** builds a correlation matrix from log returns for stocks within the requested sector
- **`optimization()`** runs **K-Means clustering** over that correlation matrix to group stocks that move similarly, then picks the highest-market-cap stock from each cluster as its representative

The result is a portfolio that isn't just "the biggest N stocks in a sector" — it's a diversified set chosen to collectively track the sector/index's actual behavior, with redundant, highly-correlated picks avoided.

### 3. Evaluating performance
- **`compound_timeseries()`** computes average percentage change across the selected stocks over time
- The resulting portfolio's cumulative returns are compared directly against the SPY (S&P 500) benchmark
- A correlation coefficient to SPY is reported as a fit-quality metric alongside total portfolio return vs. total S&P 500 return

### 4. Interactive dashboard (`simple_app.py`)
Built with **Dash + Plotly + Flask** (per `requirements.txt`: Dash 2.6.2, Flask 2.2.2, Plotly 5.11.0, `dash-bootstrap-components`, plus `pandas`/`numpy`/`scikit-learn`/`nltk` for the analysis layer):
- Text input for the natural-language request, with a "Generate Solution" button wired to `index_replicationV2()`
- An interactive line chart plotting the generated portfolio's cumulative returns against the S&P 500 benchmark
- Summary metrics: correlation coefficient to SPY, total portfolio return %, total S&P 500 return %
- A "Proposed Allocation" table listing the selected stocks with equal-weighted position sizing
- Branded "JPMC Index Replication" banner header

---

## Repo structure

- **`CLASS.py`** — the core `IndexReplication` class: all NLP extraction, correlation/clustering, and return-calculation logic
- **`simple_app.py`** — the Dash web app tying the class to an interactive UI
- **`data/data.csv`** — the underlying stock dataset the analysis runs against
- **`assets/`** — Dash styling (`base-styles.css`, `custom-styles.css`) and logos for the dashboard UI
- **`unused/`** — earlier iterations kept for history (`NLP.py`, `OPTIMIZATION.py`, `app.py`, `main.py`, `test.py`) before the logic was consolidated into the final `CLASS.py` + `simple_app.py`
- **`JPMC #2 - Final Presentation.pdf`** — the team's final presentation deck

---

## What this repo demonstrates

- An end-to-end applied ML/NLP pipeline: unstructured text → structured constraints → quantitative stock selection → visualized comparative performance
- Practical NLP: tokenization and POS tagging via `nltk`, combined with custom regex and word-to-number extraction for handling free-form user input
- Unsupervised learning applied to a real quantitative finance problem — K-Means clustering over a stock correlation matrix, rather than a toy dataset
- Core quantitative finance concepts: log returns, correlation matrices, and cumulative return comparison against a benchmark index
- Full-stack interactive dashboard development (Dash/Plotly/Flask) turning a backend analysis pipeline into a usable tool, not just a script
- Built for and evaluated by a real industry sponsor (JPMorgan Chase) through a structured AI Studio program, rather than a self-directed classroom assignment
