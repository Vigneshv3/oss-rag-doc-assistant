# DocPulse RAG — AI-Powered OSS Documentation Assistant

> **End-to-End Product Artifact by [Vignesh Deenadayal](https://linkedin.com/in/vigneshdeenadayal)**  
> **Live Interactive Demo:** `https://vigneshv3.github.io/oss-rag-doc-assistant/`

## Overview
First-time open-source contributors exploring libraries like `scikit-learn` (`SimpleImputer`, `KMeans`), `Next.js`, and `React` frequently stall on subtle API edge cases—generating hundreds of repetitive GitHub issue comments. **DocPulse RAG** is a grounded documentation assistant scoped, built, and evaluated end-to-end from PRD to a 50-example manual evaluation benchmark.

## Core Product Loop (`Ask → Retrieve → Answer → Rate`)
1. **Ask & Intent/Ambiguity Routing:** Classifies incoming developer queries into *Clear Doc Lookup*, *Ambiguous / Underspecified*, or *Out-of-Scope / Unanswerable*.
2. **Retrieve (TF-IDF + Symbol Tag Boosting):** Searches section-level semantic documentation chunks and enforces a minimum similarity guardrail (`score >= 0.14`).
3. **Synthesize & Guardrail Diff:** Produces citation-backed answers with runnable code snippets, cleanly abstains when below threshold, and provides a **Before vs. After Guardrail** comparison plus a **1-Click GitHub Issue / Docs PR Draft** generator.
4. **Rate (Human-in-the-Loop Telemetry):** Logs real-time quality ratings directly into the evaluation tracker.

## 50-Example Evaluation Benchmark
| Metric | Target | Achieved | Notes |
| :--- | :--- | :--- | :--- |
| **Answer Relevance** | ≥ 90% | **92.0%** | 46 / 50 gold queries scored ≥ 4/5 on contributor usefulness |
| **Hallucination Rate** | < 5% | **2.0%** | Confidence-gated abstention (`< 0.14`) blocks ungrounded claims |
| **Mean E2E Latency** | < 500 ms | **418 ms** | Single-pass retrieval + synthesis (P95: 610 ms) |

## Key Product Trade-Offs
- **Section-Level Semantic Chunks vs. Fixed 256-Token Splits:** Keeping parameter tables co-located with code snippets lifted answer relevance from 74% to 92%.
- **Confidence-Gated Abstention (`>= 0.14`):** Prioritized preventing false API flags over answering out-of-domain queries.
- **Error Taxonomy & Root-Cause Tracking:** Categorized failures across *Grounded Hit*, *Chunk Miss / Low Recall*, *Abstention Guardrail*, and *Stale / Ambiguous API* to guide retrieval fixes.