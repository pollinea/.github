# Pollinea — Open-Source Sovereign AI Infrastructure for Academic Research

**Pollinea** ([pollinea.app](https://pollinea.app)) builds verifiable, ethics-ready, local-first AI tools for university researchers, laboratories, and research centers across psychology, social sciences, humanities, and health research.

> **Every claim has a source. Every sensitive dataset stays under the investigator's control.**

---

## Open-Source Research Stacks (GNU AGPLv3)

All public repositories below are open source under **GNU AGPLv3** (free for internal academic research and reproducible science) with commercial dual-licensing available via [pollinea.app](https://pollinea.app).

| Repository | Purpose | Core Open-Source Stack |
|---|---|---|
| [**offline-qualitative-station**](https://github.com/pollinea/offline-qualitative-station) | Air-gapped local audio transcription, French-Canadian/English de-identification, encrypted correspondence vault, and REFI-QDA (`.qdpx`) / Pollinea Studio export with SHA-256 IRB/REB audit trail | `WhisperX` · `Presidio` · `Docker` |
| [**local-prisma-kit**](https://github.com/pollinea/local-prisma-kit) | Offline, page-anchored systematic review & meta-analysis pipeline with human-in-the-loop lock, exact Cohen's Kappa inter-rater reliability, and R `metafor` export | `ASReview` · `Docling` · `Ollama` · `R/metafor` |
| [**sovereign-zotero-rag**](https://github.com/pollinea/sovereign-zotero-rag) | Local, page-cited laboratory knowledge base enforcing `[Author, Year, p. X]` citations and explicit refusal below similarity threshold | `Zotero` · `Docling` · `Qdrant` · `Ollama` · `Open WebUI` |
| [**alliance-hpc-ai-bridge**](https://github.com/pollinea/alliance-hpc-ai-bridge) | Offline `Apptainer` recipes and `Slurm` GPU templates for Digital Research Alliance of Canada & Calcul Québec clusters (Narval, Rorqual, Nibi, Fir) | `Apptainer` · `Slurm` · `vLLM` · `Docling` |

---

## Turnkey Lab Deployment, IRB/REB Compliance & Pollinea Platform

- **Pollinea SaaS & Pollinea Studio** ([pollinea.app](https://pollinea.app)) — Integrated sourced research dossier, grant proposal workshop, offline qualitative/quantitative companion, and manuscript workshop.
- **Turnkey Lab Infrastructure & Annual SLA** — Need on-site / air-gapped workstation deployment (Mac Studio, Linux GPU, or Alliance HPC), IRB/REB & DMP technical documentation, custom connectors (REDCap, Zotero, NVivo), or annual maintenance? Contact us at [pollinea.app](https://pollinea.app).
