# DocPulse RAG — Multi-Repo Developer Onboarding & Docs Intelligence Assistant

> **End-to-End Product & AI Systems Artifact by [Vignesh Deenadayal](https://linkedin.com/in/vigneshdeenadayal)** · **Built & Iterated: May 2026 – November 2026**
>
> **Live Interactive Demo:** `https://vigneshv3.github.io/oss-rag-doc-assistant/`

## Overview

Developers onboarding onto open-source and backend/AI stacks—including `scikit-learn` (`SimpleImputer`, `KMeans`), `FastAPI` (Pydantic v2 validation & async dependencies), `PostgreSQL` (composite & GIN index planning), `LLM SDKs` (JSON Schema structured outputs & abstention guardrails), `Next.js`, and `React`—routinely stall on subtle API edge cases.

**DocPulse RAG (`v1.0 → v1.3`)** is a grounded documentation intelligence and evaluation platform scoped, built, and iteratively benchmarked end-to-end from PRD to a complete **50-example Gold Evaluation Suite**, featuring **Hybrid BM25 + Semantic RRF Retrieval**, **Live Hyperparameter Guardrail Calibration**, **Stage-by-Stage Latency & Token Cost Profiling**, and **"Bring Your Own Docs"** custom ingestion.

## Core Product Loop (`Ask → Retrieve → Answer → Rate`)

1. **Ask, Repo Scoping & Live Custom Doc Ingestion:** Filter across 14 indexed multi-repo documentation chunks or paste any internal API spec / PRD snippet via **+ Bring Your Own Docs** to index and query it live, paired with an **Intent & Ambiguity Router**.
2. **Retrieve (Hybrid BM25 + Semantic RRF + Live Threshold Calibration):** Combines lexical BM25 precision with semantic synonym expansion (`α` tunable in real time) and enforces a live-adjustable similarity abstention floor (`τ = 0.14` default).
3. **Synthesize, Guardrail Diff & PR Triage:** Produces citation-backed answers with runnable code snippets, profiles per-stage latency (`Embed → RRF Search → Synthesis`) and token cost, and includes a **Before vs. After Guardrail** comparison plus a **1-Click GitHub Issue / Docs PR Draft** generator.
4. **Rate & Export Telemetry:** Logs human-in-the-loop quality ratings and exports full JSON evaluation telemetry.

## Iterative Release Changelog (`May 2026 – Nov 2026`)

* **`v1.0` (May–Jun 2026) — Core PRD & OSS Retrieval MVP:** Defined target contributor persona, `Ask → Retrieve → Answer → Rate` loop, and 50-example manual evaluation rubric (74% baseline relevance).
* **`v1.1` (Jul–Aug 2026) — Semantic Chunking & Abstention Guardrail:** Replaced fixed 256-token splits with section-level API chunks and added the `>= 0.14` similarity abstention floor, lifting relevance to 92% and cutting hallucinations to 2%.
* **`v1.2` (Sep–Oct 2026) — Intent Router, Error Lab & PR Draft Engine:** Added ambiguity classification, Before vs. After guardrail diffing, failure-bucket taxonomy filtering, and 1-click maintainer issue drafts.
* **`v1.3` (Nov 2026) — Hybrid BM25+Semantic RRF, Live Hyperparameter Tuning & 50-Case Live Eval:** Expanded corpus to FastAPI, PostgreSQL, and LLM SDKs, added live **Bring Your Own Docs** ingestion, real-time threshold/alpha calibration sliders, stage-by-stage latency/cost profiling, and live execution of all 50 gold evaluation cases.

## 50-Example Evaluation Benchmark

| Metric | Target | Achieved | Notes |
| :--- | :--- | :--- | :--- |
| **Answer Relevance** | ≥ 90% | **92.0%** | 46 / 50 gold queries scored ≥ 4/5 on developer usefulness |
| **Hallucination Rate** | < 5% | **2.0%** | Confidence-gated abstention (`< 0.14`) blocks ungrounded claims |
| **Mean E2E Latency** | < 500 ms | **418 ms** | Single-pass hybrid retrieval + synthesis (P95: 610 ms) |

## Key Product & Systems Trade-Offs

* **Hybrid BM25 + Semantic Fusion (`α = 0.65`) vs. Pure Lexical Search:** Preserves exact API flag precision (`keep_empty_features`, `random_state`) while capturing conceptual phrasing ("reproducible clusters", "data leakage").
* **Section-Level Semantic Chunks vs. Fixed 256-Token Splits:** Keeping parameter tables co-located with code snippets lifted answer relevance from 74% to 92%.
* **Confidence-Gated Abstention (`τ = 0.14`):** Prioritized preventing false API flags over answering out-of-domain queries.