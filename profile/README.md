# Pollinea — Open-Source Sovereign AI Infrastructure for Academic Research

> **Language / Langue:** **English** · [Français (Québec / Canada)](#français)

**Pollinea** ([pollinea.app](https://pollinea.app)) builds verifiable, ethics-ready, local-first AI tools for university researchers, laboratories, and research centers across psychology, social sciences, humanities, and health research.

> **Every claim has a source. Every sensitive dataset stays under the investigator's control.**

## Open-Source Research Stacks (GNU AGPLv3)

All public repositories below are open source under **GNU AGPLv3** (free for internal academic research and reproducible science) with commercial dual-licensing available via [pollinea.app](https://pollinea.app).

| Repository | Purpose | Core Open-Source Stack |
|---|---|---|
| [**offline-qualitative-station**](https://github.com/pollinea/offline-qualitative-station) | Air-gapped local audio transcription, French-Canadian/English de-identification, encrypted correspondence vault, and REFI-QDA (`.qdpx`) / Pollinea Studio export with SHA-256 IRB/REB audit trail | `WhisperX` · `Presidio` · `Docker` |
| [**local-prisma-kit**](https://github.com/pollinea/local-prisma-kit) | Offline, page-anchored systematic review & meta-analysis pipeline with human-in-the-loop lock, exact Cohen's Kappa inter-rater reliability, and R `metafor` export | `ASReview` · `Docling` · `Ollama` · `R/metafor` |
| [**sovereign-zotero-rag**](https://github.com/pollinea/sovereign-zotero-rag) | Local, page-cited laboratory knowledge base enforcing `[Author, Year, p. X]` citations and explicit refusal below similarity threshold | `Zotero` · `Docling` · `Qdrant` · `Ollama` · `Open WebUI` |
| [**alliance-hpc-ai-bridge**](https://github.com/pollinea/alliance-hpc-ai-bridge) | Offline `Apptainer` recipes and `Slurm` GPU templates for Digital Research Alliance of Canada & Calcul Québec clusters (Narval, Rorqual, Nibi, Fir) | `Apptainer` · `Slurm` · `vLLM` · `Docling` |

## Zero-Install Browser Research Engines (MIT)

Pure TypeScript, zero-runtime-dependency engines powering the free client-side tools of [Pollinea Académie](https://academie.pollinea.app/outils) — fully auditable locally with automated unit tests.

| Repository | Purpose | Live Tools & License |
|---|---|---|
| [**pollinea-research-tools**](https://github.com/pollinea/pollinea-research-tools) | Nine browser-native deterministic engines (**OT01–OT09**): OpenAlex/Crossref reference & retraction audit, 12-word verbatim overlap guard, Cohen's Kappa & Krippendorff's Alpha, bilingual AI disclosure, `< 5` cell suppression & microdata detector, APA 7 number guard, Whisper transcript segmenter, 7-section Alliance/FRQ DMP + SHA-256, and grant alignment pre-audit | `TypeScript` · `0 deps` · `MIT` · [academie.pollinea.app/outils](https://academie.pollinea.app/outils) |

## Turnkey Lab Deployment, IRB/REB Compliance & Pollinea Platform

- **Pollinea Académie** ([academie.pollinea.app](https://academie.pollinea.app)) — Free multidisciplinary courses, companion walkthrough videos, AI research watch, and ready-to-use browser tools.
- **Pollinea SaaS & Pollinea Studio** ([pollinea.app](https://pollinea.app)) — Integrated sourced research dossier, grant proposal workshop, offline qualitative/quantitative companion, and manuscript workshop.
- **Turnkey Lab Infrastructure & Annual SLA** — Need on-site / air-gapped workstation deployment (Mac Studio, Linux GPU, or Alliance HPC), IRB/REB & DMP technical documentation, custom connectors (REDCap, Zotero, NVivo), or annual maintenance? Contact us at [pollinea.app](https://pollinea.app).

---

<a id="français"></a>

# Pollinea — Infrastructures IA souveraines et open source pour la recherche universitaire

**Pollinea** ([pollinea.app](https://pollinea.app)) conçoit des outils IA vérifiables, prêts pour l'éthique de la recherche (CER/Loi 25) et locaux d'abord pour les professeur·es, laboratoires et centres de recherche en psychologie, sciences humaines et sociales et sciences de la santé.

> **Chaque phrase a sa source. Chaque jeu de données sensible demeure sous le contrôle de la direction de recherche.**

## Stacks open source pour laboratoires (GNU AGPLv3)

Tous les dépôts publics ci-dessous sont offerts sous licence **GNU AGPLv3** (gratuits pour la recherche académique interne et la science ouverte), avec double licence commerciale disponible via [pollinea.app](https://pollinea.app).

| Dépôt | Rôle | Briques open source |
|---|---|---|
| [**offline-qualitative-station**](https://github.com/pollinea/offline-qualitative-station/blob/main/README.fr.md) | Transcription audio locale hors ligne, dé-identification FR-CA/EN, coffre-fort chiffré et exports REFI-QDA (`.qdpx`) / Pollinea Studio avec journal d'audit CER SHA-256 | `WhisperX` · `Presidio` · `Docker` |
| [**local-prisma-kit**](https://github.com/pollinea/local-prisma-kit/blob/main/README.fr.md) | Chaîne hors ligne de revues systématiques et méta-analyses ancrées à la page, verrou de validation humaine, Kappa de Cohen exact et export R `metafor` | `ASReview` · `Docling` · `Ollama` · `R/metafor` |
| [**sovereign-zotero-rag**](https://github.com/pollinea/sovereign-zotero-rag/blob/main/README.fr.md) | Base de connaissances locale sourcée à la page imposant les citations `[Auteur, Année, p. X]` et le refus explicite sous le seuil de preuve | `Zotero` · `Docling` · `Qdrant` · `Ollama` · `Open WebUI` |
| [**alliance-hpc-ai-bridge**](https://github.com/pollinea/alliance-hpc-ai-bridge/blob/main/README.fr.md) | Recettes `Apptainer` hors ligne et scripts `Slurm` GPU pour les grappes de Calcul Québec et de l'Alliance de recherche numérique du Canada (Narval, Rorqual, Nibi, Fir) | `Apptainer` · `Slurm` · `vLLM` · `Docling` |

## Micro-outils navigateur zéro installation (MIT)

Moteurs TypeScript purs, sans dépendance d'exécution, propulsant les outils gratuits 100 % locaux de [Pollinea Académie](https://academie.pollinea.app/outils) — vérifiables ligne par ligne et couverts par des tests unitaires automatisés.

| Dépôt | Rôle | Accès & licence |
|---|---|---|
| [**pollinea-research-tools**](https://github.com/pollinea/pollinea-research-tools/blob/main/README.fr.md) | Neuf moteurs déterministes 100 % navigateur (**OT01–OT09**) : audit OpenAlex/Crossref & rétractations, garde-fou verbatim 12 mots, Kappa de Cohen & Alpha de Krippendorff, déclaration transparence IA, pré-masqueur `< 5` & microdonnées, vérificateur APA 7 & nombres, segmenteur Whisper, PGD 7 rubriques Alliance/FRQ + SHA-256 et matrice de pré-audit de subvention | `TypeScript` · `0 dép.` · `MIT` · [academie.pollinea.app/outils](https://academie.pollinea.app/outils) |

## Implantation clé en main, conformité CER/PGD & plateforme Pollinea

- **Pollinea Académie** ([academie.pollinea.app](https://academie.pollinea.app)) — Formations multidisciplinaires gratuites, capsules vidéo, veille IA scientifique et boîte à outils 100 % navigateur.
- **Pollinea SaaS & Pollinea Studio** ([pollinea.app](https://pollinea.app)) — Dossier de recherche sourcé, CV-FRQ, atelier de demandes de subvention, compagnon local d'analyse qualitative/quantitative et atelier d'articles scientifiques.
- **Implantation en laboratoire & maintien annuel (SLA)** — Besoin d'un déploiement clé en main (Mac Studio, station Linux GPU ou Calcul Québec), d'une annexe technique CER/PGD, de connecteurs sur mesure (REDCap, Zotero, NVivo) ou d'un contrat annuel de maintien ? Visitez [pollinea.app](https://pollinea.app).
