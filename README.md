# Nishant Choudhary

**AI Programming Intern @ Mimic Productions** · B.Tech Electronics & Computer Engineering, VIT Chennai (2027)

I build the measurement before I build the optimization. Every performance number
in the repositories below has a committed artifact behind it and a script that
regenerates it — if a figure and its JSON disagree, the figure is wrong.

---

### 🔦 [ClickTutor AI](https://github.com/Nishant8677/ClickTutor_AI)
A desktop tutor that watches your screen, answers a question about it, and
points at what matters — screen capture → OCR → multimodal LLM → animated Qt overlay.

`Python` `PyQt6` `Gemini` `Tesseract` · **6,753 code lines / 73 modules** · **228 tests** · CI: ruff + mypy + pytest

Anchor localization failed on 21% of steps. Prompt-grounding moved it 79% → 82% —
within noise at n=33 — so I built a bounded repair loop instead: **33/33 anchors
across an 8-screen corpus**.

Then the harder finding: that metric measures whether a *lookup resolved*, not
whether the highlight was *right*. Nine boxes sat confidently on the wrong words
and scored as successes. Which of six match passes fired turned out to predict
correctness exactly — **phrase-level 40/0, word-level 0/9** — a signal the locator
already had and wasn't reporting. Routed on it, then validated **25/26 on seven
held-out screens**.

Benchmarking OCR against vision-model localization overturned my own conclusion
twice: OCR wins on readable screens (**97% vs 76%**), the vision model wins on
screens OCR can't read (**96% vs 29%**). So the fix was routing, not replacement.

→ [**The full writeup**](https://github.com/Nishant8677/ClickTutor_AI/blob/main/docs/anchor-repair.md),
including the intermediate that didn't work and three predictions the measurements overturned.

### 📊 [Government Budget Analytics](https://github.com/Nishant8677/Government-Budget-Analytics-Platform)
Normalized MySQL schema, transaction-safe ETL, Streamlit dashboard — and a
performance investigation that went somewhere unexpected.
922K rows, of which 921.5K synthetic.

`MySQL 8` `Python` `ETL` `Streamlit` `pandas`

Default page load went from **3m37s to 30s (7.2×)** — not by adding indexes, but
by profiling what the application actually issued and finding **99.5%** of the
time in two queries no index could reach. The cause came from query plans, not
timings: MySQL won't push a **disjunctive** predicate into a `GROUP BY` view, so
`IN`/`OR` materialise **201,714** rows where a `UNION ALL` of equalities
materialises **80**.

I also benchmarked the covering index the documentation credits with 80–85%.
It delivered **0.8%** — inside run-to-run noise. The real win was server config:
buffer-pool sizing worth **32.7%** at a 100% cache hit rate, mediated entirely by
the adaptive hash index, which MySQL's default sizing makes *net-harmful*.
Negative result published with the method and the standard deviations.

### ⚡ [Fake News Detection API](https://github.com/Nishant8677/fake-news-detection-api) · [▶ live demo](https://fake-news-detection-api-ktb2chsjvps7cqgsmknbcn.streamlit.app/)
FastAPI service around a fine-tuned BERT 6-class claim classifier (LIAR), Dockerized.

`FastAPI` `BERT` `ONNX Runtime` `Docker` `Hugging Face`

**8.5 ms** mean / **12.8 ms** P95 · **396 req/s** batch · 0.67 s cold start.
The model reaches **25.7%** on 6-class LIAR against a 16.7% chance floor — a
dataset-limited ceiling, so the project is about the serving engineering, and the
accuracy is stated up front rather than omitted.

Exported to ONNX and quantized to int8, measured on a separate model-level harness:
adopted **fp32** (predictions identical on all 1,267 test rows) and **rejected int8**
despite 2.7× lower P95 and a 75% size cut. McNemar gave **p=0.38** — the accuracy
drop isn't significant — but only **57% of predictions matched**, so equivalence
couldn't be shown. Not significantly worse is not the same as equivalent.

---

**Working on:** LLM eval harnesses that fail a build on quality regression ·
inference optimization under a latency budget
