# 🧬 ClariFold

**On-device ACMG variant interpretation, powered by Gemma 4**

Multi-agent architecture • Privacy-first • Multimodal structural reasoning

[![Gemma 4](https://img.shields.io/badge/Google-Gemma_4-4285F4?style=for-the-badge&logo=google)](https://deepmind.google/models/gemma/gemma-4/)
[![Google ADK](https://img.shields.io/badge/Google-ADK-34A853?style=for-the-badge&logo=google)](https://google.github.io/adk-docs/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![AlphaFold](https://img.shields.io/badge/Data-AlphaFold_DB-FF6F00?style=for-the-badge)](https://alphafold.ebi.ac.uk/)
[![AlphaMissense](https://img.shields.io/badge/Data-AlphaMissense-9C27B0?style=for-the-badge)](https://alphamissense.hegelab.org/)
[![gnomAD](https://img.shields.io/badge/Data-gnomAD-1976D2?style=for-the-badge)](https://gnomad.broadinstitute.org/)
[![ClinVar](https://img.shields.io/badge/Data-ClinVar-green?style=for-the-badge)](https://www.ncbi.nlm.nih.gov/clinvar/)
[![PubMed](https://img.shields.io/badge/Data-PubMed-red?style=for-the-badge)](https://pubmed.ncbi.nlm.nih.gov/)

[Quick Start](#-installation) • [Architecture](#-the-agent-architecture) • [Submission: Gemma 4 Good Hackathon](https://www.kaggle.com/competitions/gemma-4-good-hackathon)

---

# ClariFold: Clarifying Variants of Uncertain Significance through Structure

> [!NOTE]
> ClariFold is a **Research Prototype and Proof of Concept (PoC)**. It is intended as a decision-support tool for clinical variant scientists and geneticists, not as a clinical diagnostic system. All outputs must be validated by a qualified professional before clinical use.

ClariFold is an AI-powered platform that turns **Variants of Uncertain Significance (VUS)** into evidence-based ACMG/AMP classifications — **without ever sending patient genomic data to the cloud**. It combines on-device Gemma 4 multi-agent reasoning with public biomedical APIs to deliver transparent, sourced verdicts in seconds.

## 👁️ The "Why" (Vision)

Today, **~50% of variants returned by clinical genetic panels are classified as VUS** — Variants of Uncertain Significance. With more than 3 million entries in ClinVar and a growing share of conflicting interpretations, the genetic community is sitting on a backlog of variants that *could be* reclassified given the evidence available, but that no human team has the bandwidth to re-evaluate.

A trained variant scientist spends **2–8 hours** per variant gathering the 28 ACMG/AMP criteria from fragmented public sources. The tools that automate this (VarSome, Franklin, InterVar) are paywalled, opaque, and require uploading patient genomic data to commercial clouds — a non-starter under GDPR / HIPAA.

ClariFold targets three structural problems at once:

- **Transparent reasoning**: every ACMG criterion (PVS1, PS1–4, PM1–6, PP1–5, BA1, BS1–4, BP1–7) is collected by a dedicated agent, with the source URL preserved end-to-end.
- **Privacy-by-design**: variant inputs are processed locally with Gemma 4 (E2B / E4B). Only anonymous queries to public databases (gnomAD, AlphaFold, PubMed, ClinVar) leave the device.
- **Democratized access**: free, open-source, offline-capable — usable in low-resource clinical labs anywhere in the world.

## 📸 Interface Preview

*(to be regenerated for ClariFold; current screenshots inherited from the OrphaFold prototype)*

| 🔍 Variant Input | 🧮 ACMG Criteria Board |
|:---:|:---:|
| HGVS / VCF input, never leaves the device | Live function calls populating the 28 ACMG/AMP criteria |
| **🧬 3D Structural Impact** | **📊 Verdict & Sources** |
| AlphaFold rendering centred on the mutated residue | Final classification + traceable evidence ledger |

## 🧬 The Agent Architecture

ClariFold orchestrates a multi-agent pipeline built on **Google ADK** with **Gemma 4** as the reasoning core. Each agent is responsible for one ACMG evidence pillar and exposes its data sources as **native function calls**.

### 1. 👥 Population Agent
- **Purpose:** Population-frequency evidence — does this variant occur frequently enough in healthy populations to be benign?
- **Tools (function-calls):** `gnomad.get_variant_frequency`, `gnomad.get_subpopulation_breakdown`
- **ACMG criteria covered:** **PM2** (absent / very low frequency), **BA1** (>5% in any pop.), **BS1** (higher than expected for disease)

### 2. 🧪 Structural Agent (multimodal)
- **Purpose:** Structural and computational evidence — what does the protein 3D context say?
- **Tools (function-calls):** `alphafold.get_structure`, `alphafold.get_plddt_at_position`, `alphamissense.get_pathogenicity_score`, `uniprot.get_domain_annotations`
- **Multimodal twist:** the AlphaFold structure is rendered to a PNG centered on the mutated residue and fed as **image input** to Gemma 4 for spatial reasoning ("is this residue on a conserved interface? a catalytic pocket?")
- **ACMG criteria covered:** **PP3 / BP4** (computational predictions), **PM1** (located in a critical functional domain)

### 3. 🔬 Evidence Agent
- **Purpose:** Literature and clinical-database evidence.
- **Tools (function-calls):** `pubmed.search_functional_studies`, `clinvar.get_variant_record`, `clinvar.get_related_variants`, `clinicaltrials.search`
- **ACMG criteria covered:** **PS3 / BS3** (functional studies), **PP5 / BP6** (reputable source classification), **PS1 / PM5** (same / different amino-acid change at the same residue)

### 4. 🧠 ACMG Synthesis Agent (LoopAgent)
- **Purpose:** Synthesize the 28 criteria into a final verdict using ACMG/AMP 2015 combining rules. Re-runs in a `LoopAgent` whenever new evidence enters the cache, producing an updated verdict.
- **Output:** Verdict (Pathogenic / Likely Pathogenic / VUS / Likely Benign / Benign), criteria scoresheet, narrative justification, list of sources.

> Population, Structural, and Evidence agents are wrapped in an ADK `ParallelAgent` for fan-out, then fed into the synthesis `LoopAgent`.

---

## 🚀 How it Works

1.  **Input:** the user enters an HGVS string (e.g. `BRCA1 c.5096G>A`) or a VCF row. The variant **never leaves the device**.
2.  **Function-call enrichment:** Gemma 4 issues parallel tool calls to gnomAD, AlphaFold DB, AlphaMissense, UniProt, PubMed, ClinVar.
3.  **Multimodal structural reasoning:** the mutated residue is rendered on the AlphaFold structure and passed as an image to Gemma 4 alongside the textual evidence.
4.  **ACMG synthesis:** the synthesis agent applies the ACMG/AMP 2015 combining rules, producing a verdict with each criterion explicitly marked as met / not met / not applicable.
5.  **Visualization:** the frontend renders the 3D structure (mol* / NGL), the criteria scoresheet, and the traceable evidence ledger — exportable as PDF or VCF annotation.

### Privacy mode toggle

A switch in the UI controls whether outbound API calls are made:

- **Online mode**: queries public APIs in real time (gnomAD GraphQL, AlphaFold REST, NCBI E-utilities…). Only anonymous, non-identifying queries are sent.
- **Offline mode**: works entirely from a pre-cached subset (~20 K clinically-relevant human proteins from AlphaFold DB + AlphaMissense scores + a gnomAD frequency snapshot). The variant and the patient context never touch the network.

---

## 🎯 Why Gemma 4

| Gemma 4 capability | Use in ClariFold |
|---|---|
| **Native function calling** | Each ACMG evidence pillar = a typed tool. Reasoning is grounded in deterministic API responses, not free-text guesses. |
| **Multimodal (image input)** | AlphaFold structure → PNG → Gemma 4 image input → spatial reasoning ("interface residue?", "buried hydrophobic core?"). |
| **On-device inference (E2B / E4B)** | Patient genomic data never leaves the lab. Hard requirement under GDPR / HIPAA. |
| **Structured JSON output** | Strict ACMG schema, no fragile parsing. |
| **Low-bandwidth tolerance** | After cache warm-up, ClariFold runs without internet. Critical for low-resource clinical settings. |

---

## 🧪 Validation

ClariFold ships with a benchmark harness against a real-world oracle:

- **Set:** ~500 variants reclassified in ClinVar between 2021 and 2024 (the 2024 classification is the oracle).
- **Baseline:** the variant's 2021 classification (typically VUS).
- **Test:** ClariFold's verdict produced from sources available **before** the reclassification date.
- **Metrics:** reclassification accuracy, ACMG-criterion concordance, time-to-verdict.

Run the benchmark:

```bash
make bench
```

---

## 💻 Installation

**Prerequisites:** Node.js (v18+), Python 3.11+ (for the ADK orchestration backend), ~2 GB disk for the offline cache.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Paulhb7/clarifold.git
    cd clarifold
    ```

2.  **Install dependencies:**
    ```bash
    make install
    ```

3.  **Configure environment:**
    Create a `.env.local` file in the root directory:
    ```env
    # Required: Gemma 4 access (Kaggle / Google AI Studio / local)
    GEMMA_API_KEY=your_gemma_api_key_here
    # Optional: Gemini fallback for the synthesis agent
    GEMINI_API_KEY=your_gemini_api_key_here
    # Optional: NCBI rate-limit boost
    NCBI_API_KEY=your_ncbi_api_key_here
    ```

4.  **Warm the offline cache (optional, ~20 min):**
    ```bash
    make cache-warm
    ```
    Downloads AlphaFold structures + AlphaMissense scores for the ~20 K clinically-relevant human proteins.

5.  **Run locally:**
    ```bash
    make dev
    ```

---

## 🌍 Deployment

ClariFold is designed for two deployment modes:

- **Cloud demo** (hackathon judging): Google AI Studio / Vertex AI for the Gemma 4 backend.
- **On-premise lab deployment**: Docker image bundling the Gemma 4 E4B weights + offline cache + ADK orchestrator + React frontend. Works air-gapped after first cache warm.

---

## 🏆 Hackathon Submission

ClariFold is submitted to the **[Gemma 4 Good Hackathon](https://www.kaggle.com/competitions/gemma-4-good-hackathon)** (Kaggle × Google DeepMind, 2026).

**Categories targeted:**

- 🩺 **Health and Sciences** — clinical variant interpretation, the largest unsolved bottleneck in medical genetics.
- 🌍 **Digital Equity** — first ACMG-grade interpretation tool that is free, open-source, and offline-capable for low-resource labs.

**Hackathon-aligned features:**

- ✅ Built on Gemma 4 with **native function calling**
- ✅ **Multimodal** reasoning (3D structure as image input)
- ✅ **On-device** mode for data-sovereignty contexts
- ✅ **Low-bandwidth** capable via offline cache

---

## 🚀 Next Steps

- **Full VCF ingestion**: process entire panels (oncogenetics, cardiogenetics, neurogenetics) in one run.
- **Continuous re-evaluation**: ADK `LoopAgent` triggered on ClinVar / PubMed updates → automatic re-classification of stored VUS.
- **LIMS integration**: connectors for Sapio, GenoLogics, custom in-house systems.
- **Prospective validation**: pilot with a partner clinical-genetics lab to compare ClariFold verdicts against expert variant scientists.
- **Beyond missense**: extend the structural agent to splice variants (SpliceAI) and structural variants.

## 🙏 Acknowledgements

ClariFold builds on the architectural foundations of **[OrphaFold](https://github.com/Paulhb7/orphafold)** (Gemini Hackathon 2026) — same team, same vision: democratize structural genomics through agentic reasoning. It stands on the shoulders of public-good infrastructure: AlphaFold DB, AlphaMissense, gnomAD, ClinVar, UniProt, PubMed, and the ACMG/AMP 2015 guidelines.

## ⚠️ Disclaimer

ClariFold is a research prototype. It is **not** a clinical diagnostic device, **not** CE-marked, **not** FDA-cleared. Outputs must be reviewed by a qualified clinical variant scientist before any clinical decision. The authors decline all liability for clinical use of unvalidated outputs.
