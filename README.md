# Prithivi Raj Mohanta

I build and test AI systems. Below are a live API that reads Japanese meeting notes, a shared task on AI-agent safety, and a measured retrieval evaluation. Each entry has its numbers and its limits.

**Currently (2026-12-07):** Japanese meeting-notes API released as `v1.1.0` and live on AWS Lambda (`ap-south-1`); registered for SemEval-2027 Task 10 (AgentRisk), official evaluation 10–31 Jan 2027.

**Japanese:** JLPT N2 exam taken in December 2026, waiting for the result.

日本語の商談メモからCRMの5項目（会社名、相手、次アクション、期限、リスク）を抽出するAPIを、AWS Lambda（`ap-south-1`）上で公開しています（`v1.1.0` 稼働中）。AIの精度と安全性を実測した数値で示す評価にも取り組んでおり、SemEval-2027 Task 10（AgentRisk）に登録済みです（公式評価：2027年1月10日〜31日）。日本語：2026年12月にJLPT N2を受験済み、結果待ち。

## Experience

- **AI Engineer: LLM Evaluation & Safety**, Outlier (Scale AI) — contract, remote — Jun 2024–present
- **Software Engineer**, self-employed — Jul 2023–May 2024
- **Game Developer and Tester**, GodSpeed Games — Jun 2022–Jun 2023 — Unreal Engine 4 / C++; Bunny Park on Xbox, PS4 and PC

## Projects

| Project | What it does | Numbers |
|---|---|---|
| [jp-meeting-to-crm-fields (live API)](https://github.com/Retro099/jp-meeting-to-crm-fields) | A live API on AWS Lambda (`v1.1.0`) that turns free-text Japanese sales-meeting notes into five CRM fields (company, contact, next action, deadline, risk), for sales teams who re-type notes into a CRM. The running service is [jp-meeting-extraction-service](https://github.com/Retro099/jp-meeting-extraction-service). | Strict exact match **62.9%** (3-run mean, 150 fields; company **100%**, contact **100%**, deadline **95.6%** — **98.5%** on structured entities). Held-out prompt-injection attacks succeeded: **0 of 60** (3 runs on 20 attacks; down from 8.3% in `v1.0.0` and 30% with defences off). Frozen-test-set CI gate; deploys to Lambda through GitHub OIDC pinned to immutable GitHub account/repo IDs, with no AWS keys stored in CI. Combined cross-model semantic completeness **94.0%** (`gemini-2.5-flash-lite`, **100%** source-grounded). Tested on 30 synthetic notes and 20 held-out attacks. |
| [SemEval-2027 Task 10 (AgentRisk)](https://agentrisk-semeval.lovable.app/) | Judges how risky an AI agent's actions are. Private repository, in development. Registered as team Retro, solo, all four subtasks. Submission in the official window, 10–31 Jan 2027. | Internal 5-fold CV on 568 training rows, not official: MAE **0.327** (Qwen3.8-27B) vs **0.426** (TF-IDF), **23%** lower. Official scores are not out yet. |
| [japanese-rag-eval](https://github.com/Retro099/japanese-rag-eval) | Compares keyword search (BM25) and dense search (bge-m3) on a Japanese government white paper, so a team can see which retriever finds the right page. | Dense search hit@5 **0.98** / MRR **0.87** on 42 questions; on 12 harder paraphrased questions, dense hit@1 **0.83** vs BM25 0.50–0.67. The 42 questions were AI-drafted (15 of 42 hand-checked, all 15 correct); gold questions reuse source wording, so 0.98 is optimistic; one run, 33-page corpus. |

**Skills:** LLM evaluation, Japanese retrieval (BM25, bge-m3), AWS Lambda, Python, Unreal Engine 4 / C++, fraud detection.

**Website:** [retro099.github.io/preview-yl8ksvu5](https://retro099.github.io/preview-yl8ksvu5/en/) — Astro, TypeScript/JavaScript, HTML/CSS, EN/JA/FR/RU, deployed with GitHub Actions to GitHub Pages. Japanese text and layout were checked by native Japanese speakers; non-technical readers could follow the site.
