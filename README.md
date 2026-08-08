# Nishant Choudhary

**AI Programming Intern @ Mimic Productions** · B.Tech Electronics & Computer Engineering, VIT Chennai (2027)

I build the measurement before I build the optimization. Every performance number
in the repositories below has a committed artifact behind it and a script that
regenerates it — if a figure and its JSON disagree, the figure is wrong.

---

### 🔦 [ClickTutor AI](https://github.com/Nishant8677/ClickTutor_AI)
A desktop tutor that watches your screen, answers a question about it, and
points at what matters — screen capture → OCR → multimodal LLM → animated Qt overlay.

`Python` `PyQt6` `Gemini` `Tesseract` · **6,835 LOC** · **156 tests** · CI: ruff + mypy + pytest

OCR anchor localization failed on 21% of steps. Prompt-grounding moved it
79% → 82% — within noise at n=33 — so I built a multi-pass repair loop instead:
**33/33 anchors across an 8-screen corpus.** Profiling put **99%** of the 9.7 s
pipeline in OCR and the LLM call, against 15 ms of my own logic.

### 📊 [Government Budget Analytics](https://github.com/Nishant8677/Government-Budget-Analytics-Platform)
Normalized 6-table MySQL schema, transaction-safe ETL, Streamlit dashboard —
and a performance investigation that went somewhere unexpected.

`MySQL` `Python` `ETL` `Streamlit`

I predicted a covering index would cut JOIN latency. It bought **15 ms against a
133 ms standard deviation** — nothing. `EXPLAIN` showed the optimizer never used
it, because a UNIQUE key I'd added for correctness already gave it `eq_ref`.
The real constraint was elsewhere: InnoDB's **adaptive hash index was actively
harmful** below a buffer-pool threshold, and profiling the dashboard's actual
queries cut page load **217 s → 30 s** by fixing predicate pushdown, not indexes.
Negative result published with the method.

### ⚡ [Fake News Detection API](https://github.com/Nishant8677/fake-news-detection-api) · [▶ live demo](https://fake-news-detection-api-ktb2chsjvps7cqgsmknbcn.streamlit.app/)
FastAPI service around a fine-tuned BERT 6-class claim classifier (LIAR), Dockerized.

`FastAPI` `BERT` `Docker` `Hugging Face`

**8.5 ms** mean / **12.8 ms** P95 latency · **396 req/s** batch · 0.67 s cold start.
The model reaches **25.7%** on 6-class LIAR against a 16.7% chance floor — a
dataset-limited ceiling, so the project is about the serving engineering, and the
accuracy is stated up front rather than omitted.

---

**Working on:** LLM eval harnesses that fail a build on quality regression ·
inference optimization under a latency budget

**Reach me:** [LinkedIn](https://www.linkedin.com/in/nishant-choudhary-7a0a97282) ·
[Portfolio](https://nishant8677.github.io) ·
nishantchoudhary8677@gmail.com
