---
name: via54-medit
description: Use when performing evidence-based medicine (EBM) literature retrieval, PICO extraction, GRADE quality appraisal, and multi-source clinical search across PubMed, OpenAlex, and Semantic Scholar.
license: MIT
metadata:
  author: veawho
  version: 2.0.0
  tags: medical ebm pubmed openalex pico grade literature
---

# via54-medit — Multi-Source Evidence-Based Medicine Literature Router

> **中文摘要**: via54-medit — 多源循证医学文献语义路由器。Use when performing evidence-based medicine (EBM) literature retrieval, PICO extraction, GRADE quality appraisal, and multi-source clinical search across PubMed, OpenAlex, and Semantic Scholar.

## When to Use

- Clinical questions requiring PICO extraction, concurrent PubMed/OpenAlex/S2 retrieval, deduplication, and GRADE quality grading.
- Building, debugging, or extending the `via54Medit` Go CLI + MCP 5-layer architecture.
- Classifying EBM queries across treatment, diagnosis, prognosis, etiology, prevention, and health economics.

## When NOT to Use

- Do NOT use for PPTX citation-to-PDF bbox verification or slide layout audits (use `via54-evidence-slide-audit`).
- Do NOT use for general autonomous simulation/algorithm evolution workflows (use `via54-sciforge`).
- Do NOT use for marketing/social ROI forecasting (use `via54-socialroi`).

## 5-Layer Architecture

1. **Entry**: Go CLI (`medit`) and stdio/HTTP MCP server (`ask`, `search`, `list`, `persist_qa`).
2. **Router**: EBM 6-class intent classifier + PICO extractor.
3. **Source**: Concurrent adapters for PubMed, OpenAlex, Semantic Scholar, and configured clinical feeds.
4. **Enrich**: Pluggable FWCI, TLDR, and MeSH enrichers.
5. **Foundation**: 4-tier ranking, deduplication, and reproducible evidence-pack output.

> **中文注释**: 本技能聚焦**单点循证检索与临床证据评级**；端到端仿真、进化与写作编排请转 `via54-sciforge`，PPT 引文应证请转 `via54-evidence-slide-audit`。

## Command Cheat Sheet

```bash
medit ask "<clinical question>"
medit search "<keywords>" --sources pubmed,openalex
medit pico "<clinical question>"
medit systematic "<topic>" --out ./evidence_pack
medit grade ./evidence_pack
```

See `references/ebm-architecture.md` for full layer contracts and ranking weights.
