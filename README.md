<a id="top"></a>

# SIH26188 — AI-Based Fake Identity & Document Screening Research Material (TrustLens)

![SIH Problem](https://img.shields.io/badge/SIH_2026-SIH26188-1f6feb?style=flat-square)
![Track](https://img.shields.io/badge/Track-Software_%7C_Smart_Automation-2ea44f?style=flat-square)
![Sponsor](https://img.shields.io/badge/Sponsoring_Ministry-MHA%2C_Gov._of_India-8957e5?style=flat-square)
![Stack](https://img.shields.io/badge/Prototype-FastAPI_%2B_React_19_%2B_OpenCV-0969da?style=flat-square)

> **Research & Prototype Repository** — Academic literature (`3` full papers + `2` synthesized reviews), architectural planning specifications (`TrustLens`), synthetic/test fixtures, an expanded `v4.0` Python forensic engine (`15` modules), and a `v2.0` full-stack React + FastAPI verification prototype for Smart India Hackathon 2026 Problem Statement **SIH26188**.

---

## Table of Contents

**Part I — Research Foundation & Literature**
1. [Project Introduction](#1-project-introduction)
2. [Research Overview](#2-research-overview)
3. [Background and Problem Context](#3-background-and-problem-context)
4. [Research Objectives and Hypotheses](#4-research-objectives-and-hypotheses)
5. [Research Questions](#5-research-questions)
6. [Research Scope and Non-Goals](#6-research-scope-and-non-goals)
7. [Research and Experimental Methodology](#7-research-and-experimental-methodology)
8. [Literature Review](#8-literature-review) ([Ruiz 2025](#81-ruiz-tapia-soto--busch-2025--identity-card-pad-systematic-review-p5) · [Baweja 2020](#82-baweja-oza-perera--patel-2020--anomaly-based-unknown-face-pad-p3) · [Tian 2020](#83-tian-zhang-wang--sun-2020--polarization-cue-face-anti-spoofing-p4) · [Secondary](#84-secondary-literature-synthesized-in-project-planning-documents) · [Matrix](#85-comparative-research-matrix))
9. [Attack Taxonomy and Threat Coverage](#9-attack-taxonomy-and-threat-coverage)
10. [Related Work and Commercial Landscape](#10-related-work-and-commercial-landscape)
11. [Research Findings and Insights](#11-research-findings-and-insights)
12. [Public Benchmark Datasets in Literature](#12-public-benchmark-datasets-in-literature)
13. [Research Limitations and Open Gaps](#13-research-limitations-and-open-gaps)
14. [Research Roadmap and Planning Corpus](#14-research-roadmap-and-planning-corpus)

**Part II — Architecture, Forensic Engine & Prototype**
15. [Planned Architecture vs. Implemented Codebase](#15-planned-architecture-vs-implemented-codebase)
16. [Implemented Forensic Engine and Web Application](#16-implemented-forensic-engine-and-web-application) ([v4.0 Modules](#161-root-forensic-engine-modules-forensics) · [Web App](#162-full-stack-web-application-identity-screening-app-completedidentity-screening-app) · [Risk & XAI](#163-risk-scoring-weights-thresholds-and-xai-output) · [OCR/MRZ/QR](#164-ocr-icao-9303-mrz-aadhaar-verhoeff-and-barcode-verification) · [Biometrics](#165-biometric-face-matching-active-liveness-and-bundled-models) · [Reporting](#166-cybercrime-case-reporting--chain-of-custody-dossiers))
17. [Datasets, Models, and Duplicate Artifact Analysis](#17-datasets-models-and-duplicate-artifact-analysis)
18. [Visual Evidence and Verification Workflow](#18-visual-evidence-and-verification-workflow)
19. [Repository Structure and Navigation Index](#19-repository-structure-and-navigation-index)
20. [Prototype Setup, API Reference, and Missing Assets](#20-prototype-setup-api-reference-and-missing-assets)

**Part III — References, Glossary & Governance**
21. [Technical References and Citations](#21-technical-references-and-citations)
22. [Glossary and Abbreviations](#22-glossary-and-abbreviations)
23. [Assumptions, Ethics, and Future Research Directions](#23-assumptions-ethics-and-future-research-directions)
24. [Team Structure, Acknowledgements, and Maintenance](#24-team-structure-acknowledgements-and-maintenance)

---

## 1. Project Introduction

**SIH_Research_Material** is the centralized research, architectural planning, and prototype-implementation repository for Smart India Hackathon 2026 problem statement **SIH26188** (*AI-Based Fake Identity & Document Screening System*), developed under the **TrustLens** / **Multi-Modal Forensic Identity Screening** initiative.

Rather than serving as a single-purpose code drop, this repository preserves the complete lifecycle of an evidence-driven student engineering project across four distinct artifact categories:

| Artifact Category | What It Represents | Repository Locations |
|---|---|---|
| **Primary Academic Papers** | Peer-reviewed and preprint research papers in document presentation attack detection (PAD) and face anti-spoofing (fPAD) | [`Real_one_fake_Detection.pdf`](Real_one_fake_Detection.pdf), [`Anomaly Detection-Based Unknown Face Presentation Attack Detection.pdf`](Anomaly%20Detection-Based%20Unknown%20Face%20Presentation%20Attack%20Detection.pdf), [`Face Anti-Spoofing by Learning Polarization.pdf`](Face%20Anti-Spoofing%20by%20Learning%20Polarization.pdf) |
| **Planning & Literature Syntheses** | Working research roadmaps, gap reports, and architectural specifications (planning drafts, not empirical experimental results) | [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md), [`SIH26188_Research_Roadmap.pdf`](SIH26188_Research_Roadmap.pdf), [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md), [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf) |
| **Full-Stack Prototype (v2.0)** | Self-contained React 19 + TypeScript + Vite frontend and FastAPI backend with ELA, RapidOCR, ICAO MRZ, zxing-cpp QR/barcode, and ReportLab PDF/JSON reporting | [`identity-screening-app/`](identity-screening-app-completed/identity-screening-app/) |
| **Expanded Forensic Engine (v4.0)** | Root-level Python forensic modules adding YuNet/SFace biometric face matching, active 3D liveness, Aadhaar Verhoeff/QR validation, source-aware quality gating, and multi-tenant auth | [`forensics/`](forensics/), [`models/`](models/), [`public/`](public/), [`data/`](data/), [`faces/`](faces/) |

> [!IMPORTANT]
> Throughout this documentation, **primary research findings**, **LLM-assisted planning drafts**, and **actually implemented software modules** are explicitly separated so readers can verify exactly what is proven in literature, what is proposed as future architecture, and what is running in code today.

[Back to Contents](#top)

---

## 2. Research Overview

Modern remote identity verification workflows—spanning digital banking KYC, immigration checkpoints, and law-enforcement verification desks—face two converging threats:

1. **Identity Document Presentation Attacks & Forgeries (Document PAD):** Printed copies, screen-replayed photos, digital copy-move tampering, character imitation, splicing/portrait swaps, and AI-generated synthetic IDs.
2. **Biometric Face Presentation Attacks (fPAD):** Printed selfie photos, video/screen replay attacks, 3D masks, and deepfake spoofs submitted during live selfie capture.

A central finding across the collected literature is that **document forensics** and **face anti-spoofing** have evolved largely as separate research communities with minimal cross-pollination. Meanwhile, deployed verification systems frequently reduce heterogeneous signals to opaque confidence percentages or naive score averages without telling a human reviewer *why* a case was flagged.

This repository documents the investigation and prototyping of a **multi-modal, explainable identity screening system** that brings together:
- **Document Forensics:** Source classification, quality gating, Error Level Analysis (ELA), and local texture/edge anomaly localization.
- **Document Intelligence:** Local ONNX OCR field extraction, ICAO Doc 9303 MRZ check-digit validation, UIDAI Aadhaar Verhoeff checksum verification, and 1D/2D barcode/QR cross-matching.
- **Biometric & Liveness Verification:** YuNet/SFace 128-dimensional face matching paired with active blink/head-pose liveness checks and MediaPipe FaceLandmarker WASM runtime assets.
- **Explainable Risk Fusion & Audit Reporting:** Weighted multi-modal scoring producing human-readable Reason Cards, visual heatmaps, and SHA-256-hashed PDF/JSON dossiers aligned with Indian National Cyber Crime Reporting Portal workflows.

[Back to Contents](#top)

---

## 3. Background and Problem Context

### Official Problem Statement Metadata

Per [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md), the repository targets **SIH26188** from **Smart India Hackathon 2026**:

| Attribute | Value | Verification Status |
|---|---|---|
| **Problem Statement Code** | `SIH26188` | Confirmed in planning docs (`[SIH-CONFIRMED]` tag in architecture spec) |
| **Title** | AI-Based Fake Identity & Document Screening System | Confirmed in planning docs |
| **Track / Theme** | Software / Smart Automation | Confirmed in planning docs |
| **Sponsoring Ministry** | Ministry of Home Affairs (MHA), Government of India | Confirmed in planning docs |

### Confirmed vs. Inferred Operational Problem Statement

[`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md#L42-L52) explicitly notes that the verbatim portal *Background / Description / Expected Solution* paragraphs could not be retrieved from public mirrors at the time of authoring. Accordingly, the working operational context is documented transparently as an **inferred scope** based on the MHA internal-security, immigration, and field-verification domain:

- **Operational Setting:** Verification officers, police verification desks, border/immigration checkpoints, and institutional KYC desks reviewing identity documents (passports, national IDs such as Aadhaar/PAN, driving licences) alongside a live selfie.
- **Core Failure Mode Addressed:** Attackers combine altered/forged documents with spoofed selfies, while conventional binary classifiers fail on *unseen* forgery techniques and opaque risk scores give human officers no inspectable evidence trail.
- **Human-in-the-Loop Constraint:** Both the architecture specification and the implemented Cybercrime Reporting Engine enforce **decision-support** rather than autonomous accusation—flagging anomalies for authorized human review without automated submission to law-enforcement databases.

[Back to Contents](#top)

---

## 4. Research Objectives and Hypotheses

Across [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf), [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md), and [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md), the research agenda is anchored around two complementary formulations:

### Primary Research Problem Statement (Architecture Spec)
> *"How do we screen an identity document + face pair for authenticity in a way that (a) still works against forgery/spoof types the system was never trained on, and (b) tells a human officer exactly why—using evidence a court or supervisor could actually inspect—rather than a bare probability score?"*

### Core Experimental Objective (Gap Report)
> *"Can an existing AI-based identity-document forgery detector be made more robust to previously unseen manipulations and real-world capture/domain changes?"*

### Working Hypotheses ([`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf), Page 4)
- **Hypothesis H1 (Generalization Failure):** A strong detector trained on closed, known attack species will lose measurable performance when evaluated on unseen manipulation types, unseen document templates, or shifted capture conditions (camera sensor, lighting, compression, screen/print recapture).
- **Hypothesis H2 (Evidence-Driven Resilience):** Incorporating generalizable forensic signals—specifically one-class/open-set anomaly scoring, multi-scale forensic micro-artifact checks, cross-field consistency rules, and multi-modal evidence fusion—reduces cross-domain degradation while producing inspectable explanations.

### Concrete Engineering Objectives
1. **Local, Offline-Capable Screening:** Run OCR, checksum validation, barcode decoding, ELA tampering detection, and biometric verification locally without paid cloud APIs.
2. **Multi-Modal Signal Integration:** Fuse document pixel forensics, structured identifier checksums (ICAO 9303 MRZ, UIDAI Verhoeff, QR/PDF417), face similarity, and liveness.
3. **Audit-Grade Explainability:** Surface localized visual overlays, per-module reason cards, SHA-256 chain-of-custody hashes, and exportable PDF/JSON incident dossiers.

[Back to Contents](#top)

---

## 5. Research Questions

The literature synthesis and architectural design documents investigate five specific research questions:

1. **RQ1 — Open-Set Attack Generalization:** Can one-class/anomaly-detection framing—proven in face PAD (Baweja et al., 2020) to generalize better to unseen spoofs—be transferred effectively to identity-document screening using lightweight statistical distance models over frozen foundation embeddings and forensic features?
2. **RQ2 — Bridging Separate Modalities:** Why do document-forgery systems and face anti-spoofing pipelines rarely share reasoning, and how can document authenticity, live selfie presentation checks, 1:1 biometric matching, and cross-field consistency be unified into a single risk assessment?
3. **RQ3 — Learned vs. Naive Risk Fusion:** How does calibrated/learned risk aggregation compare against the naive score-averaging limitation explicitly acknowledged in deployed systems such as Dai et al. (2025)?
4. **RQ4 — Forensically-Aware Explainability (XAI):** Beyond generic saliency maps or a single opaque percentage, what combination of region localization (ELA heatmaps, bounding boxes), mathematical checksum breakdowns, and natural-language reason cards makes automated screening actionable for human compliance officers?
5. **RQ5 — Privacy-Constrained Evaluation:** Given GDPR and national privacy constraints that restrict public release of real government IDs, how can a student team rigorously evaluate robustness using mock-up benchmarks, synthetic tampering, and strictly separated unseen-attack test splits without exaggerating real-world claims?

[Back to Contents](#top)

---

## 6. Research Scope and Non-Goals

Both [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) and [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md) enforce strict scope discipline matched to a 6-member undergraduate engineering team and local CPU/browser hardware.

| Dimension | In Scope | Explicitly Out of Scope (Non-Goals) |
|---|---|---|
| **Model Training** | Frozen pretrained models (ONNX OCR, YuNet, SFace, MediaPipe; planned DINOv2) + classical CV / lightweight fitting | Training deep CNN/ViT backbones from scratch or GAN-based synthetic data generation at scale |
| **Capture Hardware** | Standard smartphone cameras, flatbed scans, digital PDFs/e-cards, and browser webcams | Specialized hardware sensors such as polarization cameras (Tian et al., 2020) or NFC e-Passport chip readers |
| **Identity Verification** | Algorithmic document forensics, checksum/QR validation, 1:1 face matching, and active motion liveness | Live queries against restricted government identity registries (UIDAI, passport databases, police records) |
| **Attack Coverage** | Digital tampering/splicing (ELA), MRZ/Verhoeff/QR manipulation, face mismatch, basic photo/replay liveness | Production-grade detection of high-PPI screen recapture, face morphing, adversarial noise, or full synthetic identities |
| **Operational Decision** | Decision-support risk tiers (`VERIFIED`, `SUSPICIOUS`, `HIGH RISK`, `RECAPTURE REQUIRED`) and investigator dossiers | Autonomous legal accusations or automated submissions to law-enforcement APIs |
| **Dataset Ethics** | Synthetic test cards, public mock-up benchmarks, and consented internal test fixtures | Scraping or redistributing real citizens' government ID documents |

[Back to Contents](#top)

---

## 7. Research and Experimental Methodology

The repository follows a structured **Evidence -> Gap -> Baseline -> Prototype** research methodology documented across [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf) and [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md):

### 1. Systematic Literature Synthesis (PRISMA-Grounded)
- Anchored on Ruiz et al. (2025), which follows the **PRISMA** systematic review protocol across 29 primary ID-PAD studies (2020–2025), combined with face-PAD and broader identity-fraud surveys.
- Claims in the architecture spec are explicitly tagged by provenance (`[SIH-CONFIRMED]`, `[SIH-INFERRED]`, `[PAPER-n]`, `[WEB]`, `[OUR DESIGN]`) to prevent mixing verified findings with design assumptions.

### 2. Evaluation Metrics (ISO/IEC 30107-3 Standard)
Rather than relying solely on raw accuracy (which obscures asymmetric false-accept vs. false-reject errors), the research plan adopts standard Presentation Attack Detection metrics:
- **APCER** (*Attack Presentation Classification Error Rate*): Share of spoof/forged presentations falsely accepted as bona fide.
- **BPCER** (*Bona Fide Presentation Classification Error Rate*): Share of genuine presentations falsely rejected as attacks.
- **ACER** (*Average Classification Error Rate*): Mean of APCER and BPCER.
- **EER** (*Equal Error Rate*): Operating threshold where false acceptance equals false rejection.
- **FAR / FRR / ROC-AUC** for 1:1 biometric face verification, and **Precision / Recall / F1** for region-level tampering localization.

### 3. Planned Generalization & Ablation Protocol
To prevent dataset leakage and memorization, [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md#L436-L458) specifies:
- **Document-Level Stratification:** Splitting by physical/mock document ID rather than frame/image level so no document appears in both calibration and test splits.
- **Held-Out Unseen-Attack Split:** Holding out at least one manipulation family during threshold tuning to measure true open-set generalization.
- **Held-Out Document-Template / Domain-Shift Split:** Evaluating across unseen document templates, lighting, blur, and compression conditions.
- **Baseline Ladder:** Comparing (B1) OCR+MRZ rules, (B2) binary CNN classifier, (B3) OCR+CNN, and (B4) naive-average multimodal fusion against learned/calibrated fusion.

[Back to Contents](#top)

---

## 8. Literature Review

### Corpus Scope and Source Provenance

Five core papers form the primary analytical backbone of [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) and [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md), supplemented by an extended 10-paper reading matrix in [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf).

> [!NOTE]
> **Provenance Transparency:** Of the 5 core papers analyzed in the project roadmaps, **3 full PDFs are stored directly in this repository**, while **2 core papers** (Dai et al., 2025 and Zhang et al., 2025) are documented via detailed summaries in the roadmap files because their standalone PDFs are not present (note the 2-byte placeholder [`ML ForgeryDetection`](ML%20ForgeryDetection)). Only 2 of the 5 core papers directly study *identity-document* forgery; the remaining 3 cover *face* presentation attacks or general identity-fraud taxonomies.

| Ref ID | Authors & Year | Title | Domain | Repo File Status |
|---|---|---|---|---|
| **P1** | Zhang, Gill, Liu, & Anwar (Jan 2025) | *AI-Based Identity Fraud Detection: A Systematic Review* | General Identity Fraud SLR (43 papers) | Summarized in roadmap; PDF not in repo (`arXiv:2501.09239`) |
| **P2** | Dai, Alonso, & Gutiérrez-Meana (2025) | *A Machine Learning Framework for Forgery Detection in Digital ID Documents* | Deployed Digital ID Forgery Pipeline (IMPULSE) | Summarized in roadmap; [`ML ForgeryDetection`](ML%20ForgeryDetection) is 2-byte placeholder |
| **P3** | Baweja, Oza, Perera, & Patel (2020) | *Anomaly Detection-Based Unknown Face Presentation Attack Detection* | Face PAD (One-Class Anomaly Detection) | **Full PDF in repo** ([9 pp.](Anomaly%20Detection-Based%20Unknown%20Face%20Presentation%20Attack%20Detection.pdf)) |
| **P4** | Tian, Zhang, Wang, & Sun (2020) | *Face Anti-Spoofing by Learning Polarization Cues in a Real-World Scenario* | Face PAD (Polarization Hardware Sensor) | **Full PDF in repo** ([7 pp.](Face%20Anti-Spoofing%20by%20Learning%20Polarization.pdf)) |
| **P5** | Ruiz, Tapia, Soto, & Busch (Nov 2025) | *Identity Card Presentation Attack Detection: A Systematic Review* | ID Card PAD PRISMA SLR (29 studies) | **Full PDF in repo** ([22 pp.](Real_one_fake_Detection.pdf)) |

### 8.1 Ruiz, Tapia, Soto, & Busch (2025) — Identity Card PAD Systematic Review (`P5`)

- **Source File:** [`Real_one_fake_Detection.pdf`](Real_one_fake_Detection.pdf) (22 pages, 67 references, `arXiv:2511.06056`)
- **Methodology:** PRISMA-compliant Systematic Literature Review covering **29 primary studies** (16 methodology papers and 13 dataset papers) published between 2020 and 2025.
- **Methodological Evolution Traced:**
  1. **Generic CNN Classifiers & Multi-Stage Hybrids:** MobileNetV2/CNN pipelines separating composite attacks from physical print/screen attacks (e.g., two-stage Chilean ID card systems).
  2. **Forensic Micro-Artefact & Texture Disentanglement:** Frequency-domain analysis (DCT/DFT), moiré/halftone detection, pixel-wise supervision, and multi-modal trace disentanglement (MMDT with ViT-B16).
  3. **Foundation Models & Privacy-Preserving Patch Learning:** Frozen/adapted **DINOv2** and **CLIP** backbones achieving strong cross-domain generalization (reported EERs of **1.3%–4.3%** when fine-tuned), alongside **FakeIDet** (0% ID-level EER on 48,400 anonymized patches from 30 bona fide Spanish IDs vs. 33.3% EER on whole images).
- **Competition Benchmarks Cited:**
  - *IJCB PAD-ID-card 2024:* Best team EER **21.87%**.
  - *IJCB PAD-ID-card 2025:* Best Track 1 (private/closed data) EER **11.34%**; Track 2 (open-set generalization) EER **6.36%**.
- **Three Named Field Paradoxes (Section VII):**
  - **The Reality Gap:** Over 60% of methodology papers evaluate on private in-house datasets, creating an "abyssal performance divide" relative to public mock-up benchmarks.
  - **The Synthetic Utility Gap:** Perceptual image realism metrics (e.g., FID) fail to predict downstream forensic utility; models trained on synthetic GAN outputs risk overfitting to generator artifacts rather than real attack cues.
  - **The Paradigm & XAI Gap:** Foundation models generalize better than scratch-trained CNNs, yet forensically-aware XAI (attributing pixel-level artifacts rather than generic heatmaps) remains largely unsolved.

### 8.2 Baweja, Oza, Perera, & Patel (2020) — Anomaly-Based Unknown Face PAD (`P3`)

- **Source File:** [`Anomaly Detection-Based Unknown Face Presentation Attack Detection.pdf`](Anomaly%20Detection-Based%20Unknown%20Face%20Presentation%20Attack%20Detection.pdf) (9 pages, IJCB 2020, `arXiv:2007.05856`, reference code: `https://github.com/yashasvi97/IJCB2020_anomaly`)
- **Core Problem:** Binary two-class face anti-spoofing classifiers overfit to known spoof types and degrade when confronted with *unseen* presentation attacks.
- **Proposed Method:** End-to-end one-class anomaly detection trained **exclusively on bona fide (real) face images** using a VGGFace (`fc6`, 4096-D) backbone, a **pseudo-negative Gaussian class** centered on a weighted adaptive running mean of genuine features, and **Pairwise Confusion (PC) loss** to suppress identity-specific variance.
- **Reported Protocol 1 Results (ACER %, lower is better; Table 1 of the paper):**

| Dataset | Best One-Class Baseline | Proposed Method (ACER %) | Proposed (APCER %, BPCER %) |
|---|---|---|---|
| **Replay-Attack** (1,300 videos, 50 IDs) | 30.096 (OC-GMM) | **20.739** | (25.047, 16.539) |
| **Rose-Youtu** (3,350 videos, 20 IDs) | 35.808 (OC-CNN) | **31.623** | (35.573, 27.673) |
| **OULU-NPU** (4,950 videos, 55 IDs) | 45.185 (MD) | **30.242** | (38.632, 21.852) |
| **Spoof in Wild (SiW)** (4,478 videos, 165 IDs) | 36.994 (OC-CNN) | **23.335** | (23.482, 23.187) |

- **Relevance & Caveat:** Validates the core principle that *training on bona fide distributions generalizes better to unseen attacks* than enumerating attack classes. However, all experiments evaluate webcam/mobile face videos rather than identity documents.

### 8.3 Tian, Zhang, Wang, & Sun (2020) — Polarization-Cue Face Anti-Spoofing (`P4`)

- **Source File:** [`Face Anti-Spoofing by Learning Polarization.pdf`](Face%20Anti-Spoofing%20by%20Learning%20Polarization.pdf) (7 pages, CASIA, `arXiv:2003.08024`)
- **Core Problem:** RGB and grayscale face liveness models struggle across changing lighting and unseen spoofs because 2D appearance cues miss underlying physical material differences.
- **Proposed Method:** Capture full-Stokes polarization imagery to derive **Degree of Linear Polarization (DOLP)** images ($\text{DOLP} = \sqrt{Q^2 + U^2} / I$), then train a **MobileNetV2** classifier to distinguish real human skin from spoof substrates (paper, screen, mask).
- **Reported Results on Private `Face-DOLP` Dataset (Table 1 of the paper):**

| Input Modality | EER | TPR @ FPR = 1e-2 | TPR @ FPR = 1e-3 |
|---|---|---|---|
| RGB | 28.48% | 0.2837 | 0.0186 |
| Grayscale | 25.88% | 0.4744 | 0.2674 |
| **DOLP (Polarization)** | **0.0%** | **1.0** | **1.0** |

- **Critical Operational Takeaway:** As documented in [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md#L104-L106) and [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md#L24), this approach requires specialized polarization camera hardware absent on standard smartphones, and the 0.0% EER on an unspecified-size, non-public dataset cannot be assumed reproducible without cross-dataset evaluation. Consequently, it serves as an explicit *what-not-to-build* boundary for this software-track project.

### 8.4 Secondary Literature Synthesized in Project Planning Documents

In addition to the three academic PDFs stored directly in the repository, the planning corpus ([`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) and [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf)) synthesizes two further core papers (`P1`, `P2`) and several priority follow-up works:

1. **Dai, Alonso, & Gutiérrez-Meana (2025) — IMPULSE Digital ID Forgery Framework (`P2`, Secondary Summary):**
   - *Context:* Deployed EU Horizon 2020 IMPULSE system (Grant `101004459`, *Journal of Innovation Management*, Vol. 13(2)), evaluated on 104 genuine consortium-donated documents (72 ID cards, 32 passports; 174 genuine images) plus 348 simulated forged images.
   - *Pipeline Reported in Roadmap:* LSTM-based OCR (Tesseract/EasyOCR), ICAO 9303 MRZ checksums (**98.41%** on 103 images), SIFT + DBSCAN copy-move detection (**92%** on 348 images), one-class SVM character-morphology forgery detection (**89.04%** on 209 images), and visual "forgery proof image" overlays.
   - *Admitted Gap:* Uses a **naive average** for global risk scoring and explicitly flags gradient-descent weight optimization as future work; lacks face presentation-attack detection.
   - *Repository Note:* [`ML ForgeryDetection`](ML%20ForgeryDetection) appears to be an empty 2-byte placeholder where this paper was intended to be uploaded.

2. **Zhang, Gill, Liu, & Anwar (Jan 2025) — AI-Based Identity Fraud Detection SLR (`P1`, Secondary Summary):**
   - *Context:* Systematic review of 43 papers (2020–2024) across IEEE, ACM, ScienceDirect, and Scopus (`arXiv:2501.09239`).
   - *Contribution:* Distinguishes initial *authentication* (biometric recognition and visual anomaly detection) from *continuous authentication* (UEBA), noting limited transferability and lack of diverse public data across 33–47% of reviewed visual-anomaly papers.

3. **Additional Priority Works Catalogued in [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf) (Pages 3 & 8–9):**
   - **FakeIDet2 (2025/2026)** (`arXiv:2508.11716`): Patch embedding extractor + fusion on >900K real/fake ID patches with an unseen-attack protocol.
   - **EdgeDoc (2025)** (`George_Idiap-RR-08-2025.pdf`): Hybrid CNN-Transformer + NoisePrint auxiliary features for ID forgery detection and localization.
   - **Improving PAD for ID Cards (2023)** (`arXiv:2301.09542`): Two-stage MobileNetV2 baseline for remote ID verification.
   - **Guilloche Pattern Authentication (2022)** (`arXiv:2206.10989`) and **Open Set Face Anti-Spoofing (2021)** (`MM '21`).

### 8.5 Comparative Research Matrix

| Source | Year | Doc Forgery | OCR / MRZ | Face Liveness | Multimodal Fusion | Explainability | Dataset Base | Key Limitation |
|---|---|---|---|---|---|---|---|---|
| **Zhang et al. (`P1`)** | 2025 | Reviews | No | Reviews | Notes gap | No | N/A (43-paper SLR) | Second-hand review; separates biometric vs. document tracks |
| **Dai et al. (`P2`)** | 2025 | **Core** (copy-move, char SVM) | **Yes** | No | Naive average | **Forgery proof image** | 104 real EU docs + 348 sim. forgeries | No real forged docs; naive fusion; no liveness layer |
| **Baweja et al. (`P3`)** | 2020 | No | No | **Core** (one-class fPAD) | No | No | 4 public face-PAD sets | Face videos only; not tested on ID documents |
| **Tian et al. (`P4`)** | 2020 | No | No | **Core** (DOLP hardware) | No | No | Private `Face-DOLP` (size omitted) | Polarization camera unavailable on phones |
| **Ruiz et al. (`P5`)** | 2025 | **Core** (PRISMA SLR) | Mentions | No (doc PAD) | Reviews multi-stage | Calls for pixel XAI | Reviews 9 doc datasets | Documents Reality Gap & Synthetic Utility Gap |

[Back to Contents](#top)

---

## 9. Attack Taxonomy and Threat Coverage

Synthesizing the presentation-attack taxonomy in [`Real_one_fake_Detection.pdf`](Real_one_fake_Detection.pdf) (Bona fide, Printed, Screen, Composite-Border, Simulated bona fide) with [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) (Part 4) and [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md) (Part 10) yields the following threat matrix:

| Attack Vector | Literature Coverage | Implemented Code Coverage (`forensics/` + App) | Remaining Vulnerability |
|---|---|---|---|
| **Copy-Move / Photo Splicing** | Dai et al. (`P2`: SIFT+DBSCAN, 92%); Ruiz et al. (`P5`) | **ELA + local texture/Sobel anomaly regions** (`analyzer.py`, `visualizer.py`) | High-skill edits recompressed uniformly may attenuate ELA residuals |
| **Character Imitation / Text Tampering** | Dai et al. (`P2`: One-class SVM, 89.04%) | **ELA text-region spikes + OCR/checksum mismatch** | No standalone per-character morphology SVM yet |
| **MRZ / Identifier Tampering** | Dai et al. (`P2`: 98.41% MRZ read) | **ICAO 9303 `[7,3,1]` checksums (TD1/TD2/TD3) + UIDAI Verhoeff** | Non-MRZ/non-Aadhaar templates without barcodes fall back to ELA + OCR |
| **QR / Barcode Payload Spoofing** | Mentioned in architecture specs | **`zxing-cpp` decode + OCR cross-match** (Aadhaar XML, PDF417, QR) | Absence (`NOT_FOUND`) cannot penalize non-barcode IDs |
| **Printed Copy / Photocopy** | Ruiz et al. (`P5`: DLC2021, KID34K) | Quality gate + ELA + source classification (`document_source.py`) | High-DPI physical reprints remain challenging without DFT/moiré branch |
| **Screen Replay / Recapture** | Ruiz et al. (`P5`: named hardest field-wide attack) | Source-aware screenshot/white-flatness heuristics | High-PPI display moiré suppression; planned DFT detector not yet built |
| **Stolen Genuine ID (Wrong Holder)** | Standard 1:1 biometric verification | **YuNet + SFace 128-D cosine similarity** (`face_engine.py`) | Requires bundled SFace ONNX weights at runtime |
| **Selfie Presentation Attack (Print/Screen)** | Baweja et al. (`P3`: 20.7–31.6% ACER); Tian et al. (`P4`) | **Active EAR blink + head-pose yaw** (`liveness_engine.py`) + MediaPipe WASM | Static deepfakes/3D masks remain out of scope for MVP |
| **Cross-Field Inconsistency** | Identified as unaddressed gap in Zhang et al. (`P1`) | Partial (QR/barcode vs. OCR cross-match; MRZ/Aadhaar checksums) | Full semantic rule graph (DOB vs. estimated age, issue vs. expiry) planned |
| **AI-Generated Synthetic / Morphed IDs** | Ruiz et al. (`P5`: IDNet, FantasyID) | Not specifically targeted | Flagged as open research frontier |

[Back to Contents](#top)

---

## 10. Related Work and Commercial Landscape

[`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md) (Parts 3 & 24–25) conducts an explicit **novelty stress-test** against commercial eKYC vendors and academic multi-stage architectures so the team avoids claiming already-solved engineering as novel research:

### Commercial & Academic Benchmark Context

| System / Category | Documented Capabilities | Limitation Relative to SIH26188 Focus |
|---|---|---|
| **IMPULSE eID (`P2`, Dai et al., 2025)** | Deployed across 5 EU countries; combines OCR, ICAO MRZ, SIFT copy-move, character one-class SVM, and face score | Uses naive score averaging; lacks face liveness and cross-field semantic checks |
| **Enterprise KYC Platforms (e.g., Signzy-class, Sumsub)** | Sub-5s OCR across thousands of templates, pixel/MRZ forensics, biometric match, liveness, AML screening | Commercial black-box scoring optimized for known attack types; limited per-decision forensic transparency |
| **Deepfake / GenAI ID Detectors (e.g., Shufti Pro, TrueDoc)** | Pixel/MRZ/font forensics and per-field trust indicators targeting GenAI fake IDs | Proprietary commercial products without open-set anomaly distance attribution |
| **Academic Multi-Stage Hybrids (`P5`, Ruiz et al.)** | Two-stage MobileNetV2, MMDT trace disentanglement, DINOv2/CLIP fine-tuning | Best public IJCB 2025 benchmarks still show 6.36%–11.34% EER; heavy compute/data requirements |

### Honest Novelty Assessment (from Architecture Spec)
- **Non-Novel ("RED"):** Bare multimodal integration of OCR + MRZ + ELA/copy-move + face match + liveness is an established engineering pattern, not a research invention.
- **Defensible Contribution ("YELLOW"):** Framing whole-document + biometric screening around **transparent, evidence-first decision support** (Reason Cards, localized heatmaps, checksum breakdowns, and planned open-set anomaly distance scoring) that routes ambiguous cases to human reviewers rather than emitting opaque pass/fail probabilities.

[Back to Contents](#top)

---

## 11. Research Findings and Insights

Synthesizing across [`Real_one_fake_Detection.pdf`](Real_one_fake_Detection.pdf), [`Anomaly Detection-Based Unknown Face Presentation Attack Detection.pdf`](Anomaly%20Detection-Based%20Unknown%20Face%20Presentation%20Attack%20Detection.pdf), [`Face Anti-Spoofing by Learning Polarization.pdf`](Face%20Anti-Spoofing%20by%20Learning%20Polarization.pdf), [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf), and [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) yields five core research insights:

1. **Siloed Research Communities:** Document forgery/PAD (`P2`, `P5`) and face anti-spoofing (`P3`, `P4`) operate as disconnected literatures. Even when systems mention both (as in `P2`), biometric liveness is omitted or treated as an uncoupled score.
2. **One-Class Anomaly Framing Improves Unseen-Attack Resilience:** `P3` (Baweja et al.) demonstrates ~6% ACER improvements over prior one-class baselines (`OC-GMM` / `OC-CNN`) when modeling only bona fide distributions—supporting anomaly-based screening over closed-set binary classification when attack variants cannot all be enumerated.
3. **Foundation Models Outperform Scratch CNNs Under Domain Shift:** `P5` (Ruiz et al.) documents a clear shift toward frozen/adapted foundation models (DINOv2, CLIP) and patch-based privacy-preserving methods (`FakeIDet`), which generalize better across unseen document templates than task-specific CNNs trained from scratch.
4. **Naive Fusion Masks Critical Single-Modality Flags:** Averaging heterogeneous confidence scores allows a high score in one clean channel (e.g., valid OCR confidence) to dilute a critical failure in another (e.g., failed MRZ or Verhoeff checksum). Escalation rules and learned fusion weights are necessary.
5. **Forensically-Aware Explainability Is Essential for Trust:** Human officers and legal audit trails require *artifact attribution* (which pixels, which checksum digit, which QR field mismatched) rather than ungrounded heatmaps or percentages.

[Back to Contents](#top)

---

## 12. Public Benchmark Datasets in Literature

Per Table III of [`Real_one_fake_Detection.pdf`](Real_one_fake_Detection.pdf) (p. 19) and Section 7 of [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf) (p. 7), **no large-scale public dataset of real, diverse government-issued documents exists** due to GDPR and identity-privacy restrictions. The field relies on mock-ups, synthetic generators, or anonymized patches:

| Dataset | Document / Modality | Real vs. Mock / Synthetic | Attack Types Covered | Reported Scale |
|---|---|---|---|---|
| **MIDV Family** (`MIDV-500`, `2020`, `Holo`) | 50+ ID / passport types (multi-script) | Laminated paper mock-ups | Print copies, pseudo-holograms | ~1.9K docs, 76K images/clips (`MIDV-2020`: 1K clips, 2K scans, 1K photos) |
| **DLC2021** | 10 European ID & passport types | Laminated mock-ups (from MIDV-2020) | Unlaminated print (color/gray), screen recapture | 1,424 video clips (290 bona fide, 1,134 attack) |
| **KID34K** | 2 South Korean card types | Custom physical plastic cards | Print (7.2K), screen recapture (13.7K) | 34,662 images (13.7K bona fide) |
| **SIDTD** | 10 European types (from MIDV-2020) | Digital mock-up templates | Digital composite (crop-replace, inpainting) | 1K bona fide templates / 68K clips; 1.2K attack templates / 7.2K clips |
| **IDNet** | 20 types (10 U.S. states, 10 EU countries) | AI-generated synthetic templates | Composite, face morph, portrait swap, text replace, mixed | 837,060 images (119.5K bona fide + 717K attack) |
| **Syn-IDPASS** | 3 European passport types (ICAO-9303) | Synthetic digital templates | Print (3K), screen recapture (3K) | 9,000 images |
| **RSCID** | Student ID cards (BID recaptured) | Real student cards (non-ICAO) + plastic | Print, screen, plastic substrate | 132 genuine captured images listed in `P5` Table III (1,104 total images cited in `SIH26188_Research_Roadmap`) |
| **FantasyID** | Multiple IDs + resident permit | Synthetic digital templates + real faces | Print, capture, digital face-swap & text inpainting | 1,086 bona fide/synthetic images |
| **FakeIDet / FakeIDet2** | Spanish ID cards | **Real document patches** (anonymized) | Print (laminated), screen, composite | FakeIDet: 48,400 patches (30 docs); FakeIDet2: >900K patches (2,000 IDs) |
| **Face-PAD Benchmarks (`P3`)** | Webcam/mobile facial videos | Real human subjects | Print, video replay, 3D mask | Replay-Attack (1,300), Rose-Youtu (3,350), OULU-NPU (4,950), SiW (4,478) |

> [!NOTE]
> None of the external benchmark datasets above are redistributed inside this repository; only local test fixtures (`data/`, `faces/`, `tampered_test.jpg`, `test_doc.jpg`) are stored here.

[Back to Contents](#top)

---

## 13. Research Limitations and Open Gaps

Across the literature corpus and the current prototype state, six structural gaps define the boundaries of this work:

1. **The Reality Gap (`P5`):** Models validated on private industry corpora achieve far lower error rates than models tested on public mock-ups, limiting academic reproducibility.
2. **The Synthetic Utility Gap (`P5`):** Optimizing synthetic generator realism (e.g., FID) does not guarantee downstream forensic transfer; detectors can overfit to synthetic generation noise instead of real tampering artifacts.
3. **Unseen-Attack & Cross-Domain Generalization (`P1`, `P3`, `P5`):** Changing camera sensors, lighting, JPEG compression, or document layouts remains the most frequently cited failure mode (33–47% of visual-anomaly studies in `P1`).
4. **Screen-Replay & High-PPI Recapture Detection (`P5`):** Explicitly identified as the most persistently difficult presentation attack as high-resolution displays suppress classical moiré patterns.
5. **Absence of Public Unseen-Attack Evaluation on Implemented Engine:** While [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) and [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md) design rigorous ISO/IEC 30107-3 held-out splits, **no quantitative APCER/BPCER/EER benchmark table has been executed or recorded in the repository yet**.
6. **Hardware & Biometric Spoof Constraints:** Deepfake video injection, 3D silicone masks, and physical substrate spectroscopy (e.g., `P4` polarization sensors) cannot be solved reliably using standard RGB webcam captures alone.

[Back to Contents](#top)

---

## 14. Research Roadmap and Planning Corpus

Four planning documents in the repository root capture the progression from raw literature review to system design:

| File | Format / Size | Role in Repository | Key Contents |
|---|---|---|---|
| [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf) | PDF, 10 pages (44.9 KB) | Early Research & Model-Gap Report | 10-paper review matrix, Hypotheses H1–H2, baseline-and-gap experimental pipeline, open-access paper URLs |
| [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) | Markdown, 668 lines (72.4 KB) | 24-Part Research Analysis & Build Roadmap | Paper-by-paper critique (`P1`–`P5`), attack taxonomy, 9-module pipeline, LogReg/RF fusion plan, 20-case red-team matrix, 4-phase roadmap |
| [`SIH26188_Research_Roadmap.pdf`](SIH26188_Research_Roadmap.pdf) | PDF, 31 pages (158.3 KB) | Formatted PDF export of the roadmap | Identical text content to `SIH26188_Research_Roadmap(Claude AI).md` exported with paginated table of contents |
| [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md) | Markdown, 740 lines (58.6 KB) | Master Architecture & Product Strategy | 30-part spec defining **TrustLens**, 8 Mermaid flowcharts, commercial novelty audit, 2-day MVP vs. 4-day prototype, fallback matrix, privacy/API/DB design |

### Documented 4-Phase Execution Plan (Roadmap Part 18)
1. **Phase 1 — Research & Baseline:** Complete literature synthesis and build OCR + MRZ + naive scoring baseline.
2. **Phase 2 — Core AI Modules:** Implement document forensics, biometric face matching, and liveness verification.
3. **Phase 3 — Innovation Layer:** Add learned risk fusion, cross-field consistency checks, and forensic explainability overlays.
4. **Phase 4 — Integration & Adversarial Evaluation:** End-to-end dashboard, human review workflow, and held-out unseen-attack benchmarking.

[Back to Contents](#top)

---

## 15. Planned Architecture vs. Implemented Codebase

A critical distinction in this repository is the difference between the **planned TrustLens research architecture** (in [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md) and [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md)) and the **currently implemented software modules** in [`forensics/`](forensics/) and [`identity-screening-app-completed/`](identity-screening-app-completed/identity-screening-app/).

| Capability Layer | Planned in TrustLens Architecture Docs | Implemented in Current Repository Code |
|---|---|---|
| **Document Forensics** | SIFT + DBSCAN copy-move, one-class character SVM, DFT frequency-domain recapture | **JPEG Error Level Analysis (ELA)** + 32x32 local texture std-dev & Sobel edge variance (`analyzer.py`); optional `models/trufor.pth` hook |
| **Open-Set Anomaly Scorer** | Frozen DINOv2-small / CLIP embeddings + Mahalanobis distance / One-Class SVM | Not yet implemented; uses deterministic multi-modal heuristics & thresholds in `config.py` |
| **OCR Engine** | EasyOCR primary + Tesseract fallback + MobileNetV2 doc classifier | **RapidOCR (`rapidocr-onnxruntime`)** local ONNX CPU inference + `pypdfium2`/`pypdf` PDF vector extraction |
| **Identifier Validation** | ICAO 9303 MRZ checksums + QR/barcode decode | **ICAO 9303 TD1/TD2/TD3 MRZ** + **UIDAI Aadhaar 12-digit Verhoeff checksum** + **PAN validation** + **`zxing-cpp` Aadhaar XML QR / PDF417** |
| **Face Matching** | RetinaFace + ArcFace (`insightface`) | **OpenCV YuNet (`face_detection_yunet_2023mar.onnx`)** + **SFace 128-D** cosine similarity (`face_engine.py`, Haar fallback) |
| **Liveness Verification** | Passive texture CNN + active blink/head-turn challenge | **Dual-cue EAR blink detection + 3D head-pose yaw** (`liveness_engine.py`) + browser **MediaPipe FaceLandmarker WASM** (`public/`) |
| **Risk Fusion** | Logistic Regression / Random Forest + SHAP | **Calibrated weighted composite risk** (`RISK_CONFIG`: 35% doc, 25% checksums, 25% face, 15% liveness) + override rules (`risk_engine.py`) |
| **Storage & Auth** | PostgreSQL / SQLite relational schema + audit log | File-backed JSON stores ([`data/users.json`](data/users.json), [`data/verifications.json`](data/verifications.json)) + PBKDF2-SHA256 auth (`auth_engine.py`) |
| **Reporting & Escalation** | Exportable PDF verification summary | **ReportLab vector PDF + SHA-256 JSON dossiers** targeting `cybercrime.gov.in` / Helpline `1930` (`reporting_engine.py`) |

[Back to Contents](#top)

---

## 16. Implemented Forensic Engine and Web Application

The repository hosts two code generations: a **v4.0 expanded forensic engine** in root [`forensics/`](forensics/) (15 Python files, 4,386 git insertions in commit `7244261`) and a **v2.0 full-stack web application** in [`identity-screening-app-completed/identity-screening-app/`](identity-screening-app-completed/identity-screening-app/).

### 16.1 Root Forensic Engine Modules (`forensics/`)

| Module | Lines | Core Responsibility & Key Functions |
|---|---|---|
| [`forensics/__init__.py`](forensics/__init__.py) | 1 | Package initialization for forensic engine |
| [`forensics/config.py`](forensics/config.py) | 66 | Centralized v4.0 thresholds: `QUALITY_GATE_CONFIG`, `FORENSIC_CONFIG`, `FACE_CONFIG`, `LIVENESS_CONFIG`, `RISK_CONFIG` |
| [`forensics/validation.py`](forensics/validation.py) | 131 | Upload MIME/extension check (`.jpg`, `.jpeg`, `.png`, `.webp`, `.pdf` up to 30 MB) & `render_pdf_to_image()` via `pypdfium2` + `pypdf` |
| [`forensics/document_source.py`](forensics/document_source.py) | 167 | `classify_document_source()`: distinguishes `PHYSICAL_CAPTURE`, `SCANNED_DOCUMENT`, `DIGITAL_PDF`, `DIGITAL_IMAGE`, `SCREENSHOT` via EXIF & noise-floor cues |
| [`forensics/preprocessor.py`](forensics/preprocessor.py) | 263 | Source-aware `evaluate_image_quality_gate()`, `_detect_physical_camera_glare()`, and `preprocess_document_image()` |
| [`forensics/analyzer.py`](forensics/analyzer.py) | 304 | `_compute_ela_map()` (JPEG quality 90), `_detect_local_texture_anomalies()` (32x32 blocks), `analyze_document_forensics()`, optional `models/trufor.pth` check |
| [`forensics/visualizer.py`](forensics/visualizer.py) | 68 | `generate_forensic_heatmap()`: INFERNO colormap ELA overlay with `[ELA_ARTIFACT]` bounding boxes |
| [`forensics/ocr_engine.py`](forensics/ocr_engine.py) | 728 | `get_ocr_engine()` (`RapidOCR`), `validate_verhoeff_checksum()`, `validate_aadhaar_document()`, `validate_pan_document()`, `_parse_identity_fields()` |
| [`forensics/mrz_engine.py`](forensics/mrz_engine.py) | 396 | ICAO 9303 `_parse_td3_mrz()`, `_parse_td1_mrz()`, `_parse_td2_mrz()`, `calculate_icao_check_digit()` |
| [`forensics/barcode_engine.py`](forensics/barcode_engine.py) | 337 | `parse_aadhaar_qr_payload()` (XML `PrintLetterBarcodeData`), `detect_and_verify_barcodes()` (`zxingcpp` + OpenCV fallback) |
| [`forensics/face_engine.py`](forensics/face_engine.py) | 529 | `detect_faces_in_image()`, `extract_and_save_face_crop()`, `compare_face_features()` (YuNet + SFace 128-D), `process_face_verification()` |
| [`forensics/liveness_engine.py`](forensics/liveness_engine.py) | 410 | `calculate_eye_aperture()` (dual-cue EAR), `calculate_head_pose_yaw()`, `process_liveness_frame()` |
| [`forensics/risk_engine.py`](forensics/risk_engine.py) | 314 | `calculate_composite_risk()`: fuses Step 1–3 outputs into 4 decision tiers and XAI reason cards |
| [`forensics/reporting_engine.py`](forensics/reporting_engine.py) | 423 | `compute_sha256()`, `mask_sensitive_id()`, `create_cybercrime_case_payload()`, `generate_pdf_case_report()` (ReportLab) |
| [`forensics/auth_engine.py`](forensics/auth_engine.py) | 249 | PBKDF2-SHA256 user auth (`register_user()`, `login_user()`) and history persistence against `data/users.json` & `data/verifications.json` |

### 16.2 Full-Stack Web Application (`identity-screening-app-completed/identity-screening-app/`)

Inside [`identity-screening-app-completed/identity-screening-app/`](identity-screening-app-completed/identity-screening-app/) sits a complete React + FastAPI prototype (documented in its own [`README.md`](identity-screening-app-completed/identity-screening-app/README.md)):

- **Frontend Stack ([`package.json`](identity-screening-app-completed/identity-screening-app/package.json)):** React `^19.2.8`, TypeScript `~6.0.2`, Vite `^8.2.2`, Tailwind CSS `^4.3.3`, and `lucide-react`.
  - **Pages (`src/pages/`):** [`UnifiedWorkflow.tsx`](identity-screening-app-completed/identity-screening-app/src/pages/UnifiedWorkflow.tsx) (5-stage wizard), [`DocumentForensics.tsx`](identity-screening-app-completed/identity-screening-app/src/pages/DocumentForensics.tsx), [`FaceVerification.tsx`](identity-screening-app-completed/identity-screening-app/src/pages/FaceVerification.tsx), [`RiskDashboard.tsx`](identity-screening-app-completed/identity-screening-app/src/pages/RiskDashboard.tsx).
  - **UI Components (`src/components/`):** 13 modular components including [`FileUpload.tsx`](identity-screening-app-completed/identity-screening-app/src/components/FileUpload.tsx), [`HeatmapViewer.tsx`](identity-screening-app-completed/identity-screening-app/src/components/HeatmapViewer.tsx), [`OcrResultCard.tsx`](identity-screening-app-completed/identity-screening-app/src/components/OcrResultCard.tsx), [`MrzValidationCard.tsx`](identity-screening-app-completed/identity-screening-app/src/components/MrzValidationCard.tsx), [`BarcodeVerificationCard.tsx`](identity-screening-app-completed/identity-screening-app/src/components/BarcodeVerificationCard.tsx), [`LivenessChallenge.tsx`](identity-screening-app-completed/identity-screening-app/src/components/LivenessChallenge.tsx), [`WebcamCapture.tsx`](identity-screening-app-completed/identity-screening-app/src/components/WebcamCapture.tsx), [`RiskCard.tsx`](identity-screening-app-completed/identity-screening-app/src/components/RiskCard.tsx), [`ReasonCard.tsx`](identity-screening-app-completed/identity-screening-app/src/components/ReasonCard.tsx), and [`CybercrimeReportModal.tsx`](identity-screening-app-completed/identity-screening-app/src/components/CybercrimeReportModal.tsx).
  - **Offline Demo Fixtures ([`mockData.ts`](identity-screening-app-completed/identity-screening-app/src/data/mockData.ts)):** Embedded inline SVG mock documents (e.g., *Republic of Cyberia* passport) for reliable client-side walkthroughs.
- **Backend Stack ([`backend/main.py`](identity-screening-app-completed/identity-screening-app/backend/main.py)):** FastAPI `2.0.0` service with CORS middleware, static serving (`/static/heatmaps`, `/static/reports`), 9 modules in `backend/forensics/`, unit tests ([`test_pipeline.py`](identity-screening-app-completed/identity-screening-app/backend/test_pipeline.py)), and E2E integration tests ([`test_e2e.py`](identity-screening-app-completed/identity-screening-app/backend/test_e2e.py)).

### 16.3 Risk Scoring Weights, Thresholds, and XAI Output

Defined in [`forensics/config.py`](forensics/config.py) and executed in [`forensics/risk_engine.py`](forensics/risk_engine.py), the v4.0 composite risk engine aggregates four weighted dimensions on a **0–100 risk scale** (higher = more suspicious):

| Risk Dimension | Weight (`RISK_CONFIG`) | Primary Inputs | Escalation / Override Conditions |
|---|---|---|---|
| **Document Authenticity (ELA)** | `35%` | JPEG quality-90 ELA std-dev (`42.0` threshold), 32x32 texture variance (`32.0`), Sobel edges (`80.0`) | High tampering score feeds directly into composite risk |
| **Data Consistency & Checksums** | `25%` | Aadhaar Verhoeff checksum, ICAO 9303 MRZ status, `zxing-cpp` QR/barcode match, OCR readability | Verhoeff failure (`90.0`), MRZ `FAILED` (`85.0`), Barcode `MISMATCH` (`80.0`), unreadable OCR (`40.0`) |
| **Biometric Face Match** | `25%` | YuNet detection + SFace 128-D cosine similarity (`>= 70.0%` pass, `60.0%–69.9%` warn) | Similarity `< 70.0%` or `FAILED` forces `face_risk >= 75.0` |
| **Active 3D Liveness** | `15%` | EAR blink count (`required_blinks: 2`, threshold `0.20`) & head yaw (`14.0°`, 30s timeout) | Failed liveness forces `liveness_risk = 88.0` |

- **Decision Tiers (`RISK_CONFIG`):**
  - `0.0 – 28.0`: **`VERIFIED`** (`LOW` risk)
  - `28.1 – 58.0`: **`SUSPICIOUS`** (`MEDIUM` risk — routed for manual review)
  - `> 58.0`: **`HIGH RISK`** (recommended rejection / escalation)
  - **Quality Gate Short-Circuit:** If [`preprocessor.py`](forensics/preprocessor.py) returns `RECAPTURE_REQUIRED` (e.g., severe blur `< 45.0` Laplacian variance or >20% camera glare on physical captures), `calculate_composite_risk()` immediately returns `RECAPTURE REQUIRED` with `R-QG` guidance instead of misclassifying low-quality captures as fraud.
- **Explainable Output:** Every assessment emits structured `reasons` objects (`id`, `title`, `category`, `severity`, `impactScore`, `featureWeight`, `description`, `evidence`, `sourceModule`) rendered by [`ReasonCard.tsx`](identity-screening-app-completed/identity-screening-app/src/components/ReasonCard.tsx).

### 16.4 OCR, ICAO 9303 MRZ, Aadhaar Verhoeff, and Barcode Verification

- **Local CPU OCR ([`ocr_engine.py`](forensics/ocr_engine.py)):** Uses `RapidOCR` (`rapidocr-onnxruntime`) to extract Name, DOB, Document/ID Number, Expiry Date, Issue Date, Address, Gender, and Document Type without cloud API keys. Includes contrast normalization fallbacks and noise-line rejection (`_is_rejected_name_line()`).
- **Indian National ID Checksums (v4.0 [`ocr_engine.py`](forensics/ocr_engine.py)):**
  - **UIDAI Aadhaar:** Implements the full **Verhoeff dihedral-group ($D_5$) checksum** (`_VERHOEFF_D`, `_VERHOEFF_P`, `_VERHOEFF_INV`) via `validate_verhoeff_checksum()` on 12-digit numbers.
  - **PAN Card:** Structural and entity-type validation via `validate_pan_document()`.
- **ICAO Doc 9303 MRZ Engine ([`mrz_engine.py`](forensics/mrz_engine.py)):** Computes modulo-10 check digits with repeating weights `[7, 3, 1]` across **TD3** (Passports: 2 lines x 44 chars), **TD1** (National IDs: 3 lines x 30 chars), and **TD2** (IDs/Visas: 2 lines x 36 chars). Returns `VERIFIED`, `FAILED`, `INVALID`, or `NOT_APPLICABLE` (non-MRZ IDs are *not* penalized).
- **1D/2D Barcode & Aadhaar QR ([`barcode_engine.py`](forensics/barcode_engine.py)):** Uses `zxing-cpp` and OpenCV to decode QR, PDF417, DataMatrix, Aztec, Code 128, Code 39, and EAN-13. In v4.0, `parse_aadhaar_qr_payload()` parses UIDAI `<PrintLetterBarcodeData ... />` XML attributes (masked UID, name, DOB/YOB, gender, address) and cross-matches decoded payloads against OCR fields (`MATCH`, `MISMATCH`, `INVALID`, `NOT_FOUND`).

### 16.5 Biometric Face Matching, Active Liveness, and Bundled Models

- **1:1 Face Verification ([`face_engine.py`](forensics/face_engine.py)):**
  - Detects and crops facial regions from both the uploaded document and live selfie using **OpenCV YuNet** (`face_detection_yunet_2023mar.onnx`), with lighting normalization and crop quality checks (`min_face_crop_size: 64`, `min_selfie_blur_laplacian: 20.0`).
  - Compares 128-dimensional facial embeddings via **OpenCV SFace** (`face_recognition_sface_2021dec.onnx` expected in `models/`), classifying cosine similarity `>= 70.0%` as pass and `60.0%–69.9%` as manual review.
- **Active 3D Liveness ([`liveness_engine.py`](forensics/liveness_engine.py)):**
  - Backend session tracker computing a **dual-cue Eye Aspect Ratio (EAR) proxy** (`calculate_eye_aperture()` combining vertical Sobel gradient variance, Otsu dark-iris span, and skin-pupil contrast; blink threshold `< 0.20` for `2+` consecutive frames) and **3D head-pose yaw** (`calculate_head_pose_yaw()`, `>= 14.0°`).
- **Bundled Model & WASM Runtime Assets:**
  - [`models/face_detection_yunet_2023mar.onnx`](models/face_detection_yunet_2023mar.onnx) (232.6 KB) — YuNet ONNX face detector.
  - [`public/models/face_landmarker.task`](public/models/face_landmarker.task) (3.76 MB) — MediaPipe FaceLandmarker model bundle.
  - [`public/wasm/`](public/wasm/) — MediaPipe Vision WASM binaries (`vision_wasm_internal.js/.wasm`, `vision_wasm_module_internal.js/.wasm`, `vision_wasm_nosimd_internal.js/.wasm`) for client-side landmark inference.

### 16.6 Cybercrime Case Reporting & Chain-of-Custody Dossiers

Implemented in [`forensics/reporting_engine.py`](forensics/reporting_engine.py) (and [`backend/forensics/reporting_engine.py`](identity-screening-app-completed/identity-screening-app/backend/forensics/reporting_engine.py)) and surfaced via [`CybercrimeReportModal.tsx`](identity-screening-app-completed/identity-screening-app/src/components/CybercrimeReportModal.tsx):

- **Cryptographic Evidence Integrity:** Computes the **SHA-256 digest** (`compute_sha256()`) of the raw uploaded evidence bytes and masks national ID numbers (`mask_sensitive_id()` -> `XXXX-XXXX-1234` in v4.0).
- **Dual Export Formats:** Generates a structured JSON dossier (`create_cybercrime_case_payload()`) and a formatted vector PDF report (`generate_pdf_case_report()` via ReportLab).
- **Official Portal Reference:** Targets the **Indian National Cyber Crime Reporting Portal** (`https://www.cybercrime.gov.in/`, 24x7 Toll-Free Helpline **1930**) while explicitly stating that *no automated submission to police databases occurs*—dossiers are prepared strictly for authorized human review.
- **Generated Sample Artifacts (`backend/static/reports/`):**
  - [`report_CYBER-2026-E2E-999.pdf`](identity-screening-app-completed/identity-screening-app/backend/static/reports/report_CYBER-2026-E2E-999.pdf) & [`report_CYBER-2026-E2E-999.json`](identity-screening-app-completed/identity-screening-app/backend/static/reports/report_CYBER-2026-E2E-999.json) — E2E test output on synthetic `driver_license_marcus.jpg` (`HIGH RISK`, composite `33.4/100`, tamper `83.1%`, 4 ELA anomalies, SHA-256 `05da83d7...`).
  - [`test_report.pdf`](identity-screening-app-completed/identity-screening-app/backend/static/reports/test_report.pdf) — Pipeline unit-test output `CYBER-2026-TEST-001` (`test_passport_tampered.jpg`, `HIGH RISK`, composite `82.0/100`, MRZ TD3 `FAILED`).

[Back to Contents](#top)

---

## 17. Datasets, Models, and Duplicate Artifact Analysis

### 17.1 Local Operational Data & Extracted Face Crops

| Path | Count / Structure | Observed Contents |
|---|---|---|
| [`data/users.json`](data/users.json) | 20 user records (`9.9 KB`) | `2` `INDIVIDUAL` and `18` `ORGANISATION` accounts (demo accounts `user@sentinel.ai`, `bank@sentinel.ai`, plus E2E/test accounts) with PBKDF2-SHA256 `password_hash` and `salt` |
| [`data/verifications.json`](data/verifications.json) | 14 verification records (`16.2 KB`) | `10` `VERIFIED` and `4` `HIGH RISK` case records (`11` `NATIONAL_ID (AADHAAR)`, `3` `NATIONAL_ID`; `13` Document, `1` Physical Camera Capture) containing `case_id`, `evidence_sha256`, `reasons`, `liveness_passed`, `face_similarity`, and `ocr_fields` |
| [`faces/`](faces/) | 98 JPEG images | **65** `doc_face_<hex>.jpg` crops extracted from documents and **33** `selfie_face_<hex>.jpg` crops saved during verification runs |

> [!CAUTION]
> [`data/users.json`](data/users.json), [`data/verifications.json`](data/verifications.json), and [`faces/`](faces/) represent local runtime test state persisted by [`forensics/auth_engine.py`](forensics/auth_engine.py) and [`forensics/face_engine.py`](forensics/face_engine.py). Treat these artifacts strictly as non-public test/verification fixtures and do not redistribute facial crops.

### 17.2 Duplicate Files and Structural Relationships

A full SHA-256 content audit across all **199 tracked files** identified **14 exact duplicate groups** plus several evolved module pairs. In accordance with repository preservation rules, no files have been deleted; their exact relationships are documented below:

#### Exact Byte-Identical Duplicate Groups (SHA-256 Verified)
- **Repeated Document Face Crops (`faces/`):** Because test runs re-uploaded the same test documents repeatedly with UUID-suffixed filenames (`doc_face_<10-hex>.jpg`), **9 duplicate hash clusters** account for 60 of the 65 `doc_face_*.jpg` files (e.g., two clusters of `15` identical copies at `4,065 B` and `9,023 B`, one cluster of `10` copies at `20,816 B`, and smaller clusters of `7`, `5`, `3`, `3`, `2`, `2` copies). All `33` `selfie_face_*.jpg` files are unique.
- **Repeated E2E Heatmap Artifacts (`backend/static/heatmaps/`):** `6` heatmap files (`heatmap_301d43c456.jpg`, `393023d36d.jpg`, `8b9583a45d.jpg`, `9a4d2afec6.jpg`, `ea9ff95a82.jpg`, `f77e1c7d5d.jpg`) share the exact same SHA-256 (`798,172 B`), produced by repeated runs on the same test document.
- **Identical Shared Modules & Icons:**
  - [`forensics/__init__.py`](forensics/__init__.py) == [`backend/forensics/__init__.py`](identity-screening-app-completed/identity-screening-app/backend/forensics/__init__.py) (`36 B`)
  - [`forensics/visualizer.py`](forensics/visualizer.py) == [`backend/forensics/visualizer.py`](identity-screening-app-completed/identity-screening-app/backend/forensics/visualizer.py) (`2,197 B`)
  - [`public/favicon.svg`](public/favicon.svg) == [`app/public/favicon.svg`](identity-screening-app-completed/identity-screening-app/public/favicon.svg) (`9,522 B`)
  - [`public/icons.svg`](public/icons.svg) == [`app/public/icons.svg`](identity-screening-app-completed/identity-screening-app/public/icons.svg) (`5,055 B`)

#### Evolved / Divergent File Pairs
- **v2.0 vs. v4.0 Forensic Modules:** Seven modules (`analyzer.py`, `barcode_engine.py`, `mrz_engine.py`, `ocr_engine.py`, `preprocessor.py`, `reporting_engine.py`, `validation.py`) exist in both [`backend/forensics/`](identity-screening-app-completed/identity-screening-app/backend/forensics/) (v2.0 app baseline) and root [`forensics/`](forensics/) (v4.0 expanded engine adding Aadhaar Verhoeff/QR, PDF rendering, source classification, and ID masking).
- **Roadmap Markdown vs. PDF Export:** [`SIH26188_Research_Roadmap.pdf`](SIH26188_Research_Roadmap.pdf) (31 pages) is a paginated PDF rendering of [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) (668 lines).

[Back to Contents](#top)

---

## 18. Visual Evidence and Verification Workflow

### 18.1 Synthetic Test Images and ELA Heatmap Outputs

The repository includes synthetic verification images and generated Error Level Analysis (ELA) heatmaps produced by [`test_e2e.py`](identity-screening-app-completed/identity-screening-app/backend/test_e2e.py):

| Artifact | Dimensions | Purpose |
|---|---|---|
| [`tampered_test.jpg`](identity-screening-app-completed/identity-screening-app/tampered_test.jpg) | `600 x 400` RGB | Synthetic gray image with an embedded high-noise square patch used to verify ELA tampering localization |
| [`test_doc.jpg`](identity-screening-app-completed/identity-screening-app/test_doc.jpg) | `600 x 400` RGB | Minimal black baseline test image for negative/quality checks |
| [`heatmap_1dbdca301d.jpg`](identity-screening-app-completed/identity-screening-app/backend/static/heatmaps/heatmap_1dbdca301d.jpg) | `900 x 600` RGB | E2E synthetic passport (*Republic of Cyberia*) ELA thermal overlay highlighting `[ELA_ARTIFACT]` zones over text & MRZ |
| [`heatmap_bde4b29abb.jpg`](identity-screening-app-completed/identity-screening-app/backend/static/heatmaps/heatmap_bde4b29abb.jpg) | `800 x 500` RGB | E2E synthetic driver license (*State of Pacifica*) ELA overlay flagging spliced noisy photo & field boxes |
| [`hero.png`](identity-screening-app-completed/identity-screening-app/src/assets/hero.png) | `343 x 361` PNG | Frontend layered illustration asset (`src/assets/`) |

<p align="center">
  <img src="identity-screening-app-completed/identity-screening-app/backend/static/heatmaps/heatmap_1dbdca301d.jpg" alt="Synthetic Passport ELA Heatmap" width="47%" />
  <img src="identity-screening-app-completed/identity-screening-app/backend/static/heatmaps/heatmap_bde4b29abb.jpg" alt="Synthetic Driver License ELA Heatmap" width="47%" />
</p>
<p align="center"><em>Left: Synthetic passport ELA overlay (<code>heatmap_1dbdca301d.jpg</code>). Right: Synthetic driver license ELA overlay flagging spliced photo region (<code>heatmap_bde4b29abb.jpg</code>).</em></p>

### 18.2 End-to-End Screening Pipeline Workflow

The diagram below illustrates the implemented **v4.0 multi-modal screening pipeline** across [`forensics/`](forensics/), showing how quality gating, document forensics, biometric verification, and cybercrime escalation connect:

```mermaid
flowchart TD
    A["Document Upload / Capture (.jpg, .png, .webp, .pdf)"] --> B["validation.py: MIME Check + PDF Render + SHA-256"]
    B --> C["document_source.py: Physical / Scan / PDF / Screenshot"]
    C --> D["preprocessor.py: Source-Aware Quality Gate"]
    D -->|Fail| R["RECAPTURE REQUIRED (Early Exit)"]
    D -->|Pass| E["ocr_engine.py: RapidOCR + Verhoeff / PAN Parse"]
    D -->|Pass| F["mrz_engine.py: ICAO 9303 TD1/TD2/TD3 Checksums"]
    D -->|Pass| G["barcode_engine.py: zxing-cpp QR / PDF417 Cross-Match"]
    D -->|Pass| H["analyzer.py + visualizer.py: ELA + Texture Heatmap"]
    L["Live Selfie / Video Frames"] --> M["liveness_engine.py: EAR Blink + Yaw Pose"]
    L --> N["face_engine.py: YuNet Crop + SFace 128-D Match"]
    E --> N
    E --> K["risk_engine.py: Weighted Composite Risk (35/25/25/15)"]
    F --> K
    G --> K
    H --> K
    M --> K
    N --> K
    K --> T1["VERIFIED (0 - 28.0)"]
    K --> T2["SUSPICIOUS (28.1 - 58.0 -> Human Review)"]
    K --> T3["HIGH RISK (> 58.0 -> Escalate)"]
    T2 --> P["reporting_engine.py: ReportLab PDF + JSON Dossier"]
    T3 --> P
```

[Back to Contents](#top)

---

## 19. Repository Structure and Navigation Index

### 19.1 Directory Layout

```text
SIH_Research_Material/
├── Anomaly Detection-Based Unknown Face Presentation Attack Detection.pdf  # Baweja et al. (2020)
├── Chatgpt_Summarization.pdf                                               # 10-paper gap report
├── Face Anti-Spoofing by Learning Polarization.pdf                         # Tian et al. (2020)
├── ML ForgeryDetection                                                     # 2-byte empty placeholder
├── Real_one_fake_Detection.pdf                                             # Ruiz et al. (2025) SLR
├── SIH26188_Research_Roadmap(Claude AI).md                                 # 24-part roadmap (MD)
├── SIH26188_Research_Roadmap.pdf                                           # 31-page PDF export
├── TrustLens_SIH26188_Architecture (1).md                                  # 30-part architecture spec
├── README.md                                                               # Comprehensive repo guide
├── data/
│   ├── users.json                                                          # 20 demo/test user records
│   └── verifications.json                                                  # 14 verification case records
├── faces/                                                                  # 65 doc_face_* + 33 selfie_face_* JPGs
├── forensics/                                                              # v4.0 Python forensic engine (15 files)
│   ├── __init__.py, config.py, validation.py, document_source.py
│   ├── preprocessor.py, analyzer.py, visualizer.py
│   ├── ocr_engine.py, mrz_engine.py, barcode_engine.py
│   ├── face_engine.py, liveness_engine.py, risk_engine.py
│   └── reporting_engine.py, auth_engine.py
├── models/
│   └── face_detection_yunet_2023mar.onnx                                   # YuNet face detector ONNX
├── public/
│   ├── favicon.svg, icons.svg
│   ├── models/face_landmarker.task                                         # MediaPipe FaceLandmarker bundle
│   └── wasm/                                                               # MediaPipe WASM binaries (6 files)
└── identity-screening-app-completed/
    └── identity-screening-app/                                             # v2.0 full-stack React + FastAPI app
        ├── README.md, package.json, package-lock.json, package_zip.py
        ├── tampered_test.jpg, test_doc.jpg
        ├── backend/
        │   ├── main.py, requirements.txt, test_pipeline.py, test_e2e.py
        │   ├── forensics/                                                  # v2.0 9-module backend package
        │   └── static/{heatmaps,reports}/                                  # Sample ELA heatmaps & PDF/JSON reports
        ├── public/                                                         # App icons (favicon.svg, icons.svg)
        └── src/                                                            # React 19 + TS frontend (pages, components, types)
```

### 19.2 Document & Module Navigation Index

| Path | Kind | Size / Count | Primary Purpose |
|---|---|---|---|
| [`Real_one_fake_Detection.pdf`](Real_one_fake_Detection.pdf) | Primary Paper (PDF) | 22 pp. (3.72 MB) | Ruiz et al. (2025) PRISMA SLR on ID Card PAD |
| [`Anomaly Detection-Based Unknown Face Presentation Attack Detection.pdf`](Anomaly%20Detection-Based%20Unknown%20Face%20Presentation%20Attack%20Detection.pdf) | Primary Paper (PDF) | 9 pp. (10.46 MB) | Baweja et al. (2020) one-class fPAD paper |
| [`Face Anti-Spoofing by Learning Polarization.pdf`](Face%20Anti-Spoofing%20by%20Learning%20Polarization.pdf) | Primary Paper (PDF) | 7 pp. (1.26 MB) | Tian et al. (2020) DOLP polarization anti-spoofing |
| [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf) | Gap Report (PDF) | 10 pp. (44.9 KB) | 10-paper gap matrix & generalization hypotheses |
| [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) | Roadmap (Markdown) | 668 lines (72.4 KB) | 24-part paper analysis, pipeline & build roadmap |
| [`SIH26188_Research_Roadmap.pdf`](SIH26188_Research_Roadmap.pdf) | Roadmap (PDF) | 31 pp. (158.3 KB) | Paginated PDF export of the Markdown roadmap |
| [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md) | Architecture Spec (MD) | 740 lines (58.6 KB) | 30-part TrustLens strategy, threat model & API spec |
| [`ML ForgeryDetection`](ML%20ForgeryDetection) | Placeholder | 2 bytes (`CRLF`) | Empty upload stub (likely intended for Dai et al. PDF) |
| [`forensics/`](forensics/) | Python Package | 15 files | v4.0 forensic, biometric, liveness, risk & auth engine |
| [`identity-screening-app/`](identity-screening-app-completed/identity-screening-app/) | Full-Stack App | 66 files | React 19 + FastAPI v2.0 document screening platform |
| [`data/`](data/) | JSON Store | 2 files (`users.json`, `verifications.json`) | Runtime test accounts & 14 verification case records |
| [`faces/`](faces/) | Image Crops | 98 JPGs | Extracted document (`65`) & selfie (`33`) face crops |
| [`models/`](models/) & [`public/`](public/) | Model & WASM Assets | 10 files (`1` in `models/`, `9` in `public/`) | YuNet ONNX (`232.6 KB`), MediaPipe `face_landmarker.task` & 6 WASM files, 2 SVGs |

[Back to Contents](#top)

---

## 20. Prototype Setup, API Reference, and Missing Assets

### 20.1 Running the Full-Stack Prototype (`identity-screening-app-completed`)

Per [`identity-screening-app/README.md`](identity-screening-app-completed/identity-screening-app/README.md), [`requirements.txt`](identity-screening-app-completed/identity-screening-app/backend/requirements.txt), and [`package.json`](identity-screening-app-completed/identity-screening-app/package.json):

#### Prerequisites
- **Python 3.10+** (tested on Python 3.12)
- **Node.js 18+** (tested on Node v24)

#### Backend (FastAPI v2.0)
```bash
cd identity-screening-app-completed/identity-screening-app/backend
pip install -r requirements.txt
python main.py
```
- API server runs on `http://localhost:8000` (interactive OpenAPI docs at `http://localhost:8000/docs`).
- Run unit and E2E tests:
```bash
python test_pipeline.py
python test_e2e.py
```

#### Frontend (React 19 + Vite 8 + Tailwind v4)
```bash
cd identity-screening-app-completed/identity-screening-app
npm install
npm run dev
```
- Development UI runs on `http://localhost:5173`. Production build: `npm run build` (`tsc -b && vite build`).

> [!NOTE]
> The root [`forensics/`](forensics/) v4.0 modules additionally import `pypdfium2` and `pypdf` for PDF rendering (`validation.py`), which are not listed in the v2.0 `backend/requirements.txt`. Install `pypdfium2` and `pypdf` if running the v4.0 root engine directly.

### 20.2 Backend REST API Endpoints (`backend/main.py`)

| Method | Endpoint | Purpose | Output Highlights |
|---|---|---|---|
| `GET` | `/` | Health check & capability discovery | Engine status, active OCR/MRZ/QR/ELA/Report capabilities |
| `POST` | `/forensics/analyze` | Multi-modal document screening (`multipart/form-data` `file`) | `tampering_score`, `composite_risk_score`, `risk_level`, `final_decision`, `evidence_sha256`, `heatmap_url`, `suspicious_regions`, `reasons`, `ocr`, `mrz`, `barcode` |
| `POST` | `/forensics/report/generate` | Generate cybercrime incident dossier | `case_id`, JSON dossier payload, downloadable PDF & JSON URLs |
| `GET` | `/forensics/report/pdf/{report_id}` | Download ReportLab vector PDF case report | `application/pdf` attachment |
| `GET` | `/forensics/report/json/{report_id}` | Download structured JSON evidence dossier | `application/json` attachment |

### 20.3 Missing, Placeholder, and Unbundled Assets

To maintain strict factual accuracy, the following referenced materials are **not** physically present in the repository:

1. **Empty Placeholder File — [`ML ForgeryDetection`](ML%20ForgeryDetection):** Contains only 2 bytes (`\r\n`). Based on the roadmap citations, this slot was likely intended for Dai et al. (2025), *"A Machine Learning Framework for Forgery Detection in Digital ID Documents"*.
2. **Unbundled Literature PDFs:** Full PDFs for **Dai et al. (2025)** and **Zhang et al. (2025, `arXiv:2501.09239`)**, as well as the additional benchmark papers linked in [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf) (`FakeIDet2`, `EdgeDoc`, `MIDV-2020`, `IDNet`), are not stored in the repo; only their roadmap/report syntheses are present.
3. **Unbundled Optional Model Weights Referenced in Code:**
   - `models/face_recognition_sface_2021dec.onnx` and `models/haarcascade_frontalface_default.xml` (referenced in [`forensics/face_engine.py`](forensics/face_engine.py) & [`forensics/liveness_engine.py`](forensics/liveness_engine.py); only `face_detection_yunet_2023mar.onnx` is committed under [`models/`](models/)).
   - `models/trufor.pth` (optionally checked in [`forensics/analyzer.py`](forensics/analyzer.py#L9-L15); falls back gracefully to ELA + local texture analysis when absent).
4. **Root `main.py` / `requirements.txt` for v4.0 Engine:** The expanded 15-module [`forensics/`](forensics/) package at root does not include a separate root FastAPI entrypoint or `requirements.txt`.

[Back to Contents](#top)

---

## 21. Technical References and Citations

### Primary Literature & Synthesized Core Sources

1. **Ruiz, E. M., Tapia, J. E., Soto, R. T., & Busch, C. (2025).** *Identity Card Presentation Attack Detection: A Systematic Review.* `arXiv:2511.06056` (22 pp., PRISMA SLR covering 2020–2025).
2. **Baweja, Y., Oza, P., Perera, P., & Patel, V. M. (2020).** *Anomaly Detection-Based Unknown Face Presentation Attack Detection.* IEEE/IAPR International Joint Conference on Biometrics (IJCB 2020), `arXiv:2007.05856` (9 pp.).
3. **Tian, Y., Zhang, K., Wang, L., & Sun, Z. (2020).** *Face Anti-Spoofing by Learning Polarization Cues in a Real-World Scenario.* CASIA / `arXiv:2003.08024` (7 pp.).
4. **Dai, Alonso, & Gutiérrez-Meana (2025).** *A Machine Learning Framework for Forgery Detection in Digital ID Documents.* *Journal of Innovation Management*, Vol. 13(2), EU Horizon 2020 IMPULSE Project (Grant 101004459). *(Synthesized in roadmap; PDF not bundled).*
5. **Zhang, Gill, Liu, & Anwar (2025).** *AI-Based Identity Fraud Detection: A Systematic Review.* UTS / `arXiv:2501.09239` (43-paper SLR). *(Synthesized in roadmap; PDF not bundled).*

### Additional Literature Catalogued in `Chatgpt_Summarization.pdf`
6. **FakeIDet2 (2025/2026):** *Privacy-aware detection of fake identity documents: methodology, benchmark, and improved algorithms* (`arXiv:2508.11716`).
7. **EdgeDoc (2025):** *Hybrid CNN-Transformer Model for Accurate Forgery Detection and Localization in ID Documents* (Idiap Research Report `RR-08-2025`).
8. **Improving Presentation Attack Detection for ID Cards on Remote Verification Systems (2023)** (`arXiv:2301.09542`).
9. **MIDV-2020 (2021/2022):** *A Comprehensive Benchmark Dataset for Identity Document Analysis* (`arXiv:2107.00396`).
10. **IDNet (2024):** *A Novel Dataset for Identity Document Analysis and Fraud Detection* (`arXiv:2408.01690`).
11. **Guilloche Pattern Authentication (2022)** (`arXiv:2206.10989`), **Open Set Face Anti-Spoofing (2021)** (ACM MM '21), and **Deep Transfer Learning for Face PAD (2022)** (`doi:10.1007/s12559-022-10037-z`).

### Technical Standards Referenced in Code & Architecture
- **ICAO Doc 9303** (*Machine Readable Travel Documents*, TD1/TD2/TD3 check-digit specification).
- **ISO/IEC 30107-3** (*Information Technology — Biometric Presentation Attack Detection — Part 3: Testing and Reporting*).
- **UIDAI Verhoeff Checksum** (12-digit Aadhaar validation dihedral algorithm).

### Direct Source Access Links

| Resource | Local Repository Path | External Canonical Link |
|---|---|---|
| Ruiz et al. (2025) SLR | [`Real_one_fake_Detection.pdf`](Real_one_fake_Detection.pdf) | https://arxiv.org/abs/2511.06056 |
| Baweja et al. (2020) fPAD | [`Anomaly Detection-Based Unknown Face Presentation Attack Detection.pdf`](Anomaly%20Detection-Based%20Unknown%20Face%20Presentation%20Attack%20Detection.pdf) | https://arxiv.org/abs/2007.05856 |
| Baweja et al. Reference Code | — | https://github.com/yashasvi97/IJCB2020_anomaly |
| Tian et al. (2020) Polarization | [`Face Anti-Spoofing by Learning Polarization.pdf`](Face%20Anti-Spoofing%20by%20Learning%20Polarization.pdf) | https://arxiv.org/abs/2003.08024 |
| Zhang et al. (2025) SLR | Synthesized in [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) | https://arxiv.org/abs/2501.09239 |
| FakeIDet2 / EdgeDoc / MIDV / IDNet | Linked in [`Chatgpt_Summarization.pdf`](Chatgpt_Summarization.pdf) (pp. 8–9) | https://arxiv.org/abs/2508.11716 |
| Indian Cyber Crime Portal | Referenced in [`reporting_engine.py`](forensics/reporting_engine.py) | https://www.cybercrime.gov.in/ |

[Back to Contents](#top)

---

## 22. Glossary and Abbreviations

### 22.1 Domain Glossary

| Term | Definition |
|---|---|
| **Bona Fide Presentation** | A genuine, unaltered identity document or live human face presented normally to a capture sensor |
| **Presentation Attack (PA)** | A physical or digital spoof (printout, screen replay, mask, composite/forged ID) intended to subvert verification |
| **Error Level Analysis (ELA)** | Forensic image method that recompresses an image at a fixed JPEG quality (90 in `analyzer.py`) and inspects residual pixel error differences to highlight spliced or edited regions |
| **Copy-Move Forgery** | Cloning pixels from one region of a document onto another (e.g., duplicating digits or masking text) |
| **Machine Readable Zone (MRZ)** | Standardized OCR-readable lines on passports/IDs (TD1, TD2, TD3) protected by ICAO Doc 9303 modulo-10 check digits |
| **Verhoeff Checksum** | Error-detecting dihedral ($D_5$) checksum algorithm used by UIDAI on 12-digit Aadhaar numbers to catch single-digit and transposition errors |
| **Degree of Linear Polarization (DOLP)** | Polarization imaging metric computed from Stokes parameters ($I, Q, U$) used in hardware-assisted face anti-spoofing (`P4`) |
| **Reality Gap** | Performance divide between models trained on large private industry datasets vs. limited public mock-up benchmarks (`P5`) |
| **Synthetic Utility Gap** | Disconnect where high visual realism (low FID) of synthetic/GAN documents fails to yield effective real-world forgery detection (`P5`) |
| **Forensically-Aware XAI** | Explainability that attributes decisions to specific physical/digital artifacts and field contradictions rather than opaque probabilities (`P5`) |

### 22.2 Abbreviations Reference

| Acronym | Meaning |
|---|---|
| **ACER** | Average Classification Error Rate (`(APCER + BPCER) / 2`) |
| **APCER** | Attack Presentation Classification Error Rate |
| **BPCER** | Bona Fide Presentation Classification Error Rate |
| **EAR** | Eye Aspect Ratio (blink-detection metric in `liveness_engine.py`) |
| **EER** | Equal Error Rate (operating point where FAR equals FRR) |
| **ELA** | Error Level Analysis |
| **fPAD** | Face Presentation Attack Detection |
| **ICAO** | International Civil Aviation Organization (Doc 9303 MRZ standard) |
| **MHA** | Ministry of Home Affairs, Government of India |
| **MRZ** | Machine Readable Zone |
| **OCR** | Optical Character Recognition |
| **ONNX** | Open Neural Network Exchange |
| **PAD** | Presentation Attack Detection |
| **PRISMA** | Preferred Reporting Items for Systematic Reviews and Meta-Analyses |
| **SIH** | Smart India Hackathon |
| **SLR** | Systematic Literature Review |
| **UIDAI** | Unique Identification Authority of India |
| **WASM** | WebAssembly (MediaPipe browser vision runtime) |
| **XAI** | Explainable Artificial Intelligence |

[Back to Contents](#top)

---

## 23. Assumptions, Ethics, and Future Research Directions

### 23.1 Research Assumptions, Privacy Boundaries, and Evaluation Caveats

- **Decision-Support Only:** Both [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md) and [`forensics/reporting_engine.py`](forensics/reporting_engine.py) enforce human-in-the-loop review (`SUSPICIOUS` / `HIGH RISK` escalation) rather than autonomous legal accusations.
- **Privacy-by-Design Caveat:** While the architecture plan recommends short-lived in-memory image processing and strict data minimization, the repository itself currently contains runtime fixture files ([`data/users.json`](data/users.json), [`data/verifications.json`](data/verifications.json), [`faces/`](faces/)) plus seeded demo credentials (`user@sentinel.ai`, `bank@sentinel.ai`) in [`forensics/auth_engine.py`](forensics/auth_engine.py). Formal GDPR or DPDP Act compliance is explicitly *not* claimed.
- **Synthetic & Demo Evaluation Limits:** Existing E2E test suites ([`test_pipeline.py`](identity-screening-app-completed/identity-screening-app/backend/test_pipeline.py), [`test_e2e.py`](identity-screening-app-completed/identity-screening-app/backend/test_e2e.py)) validate functional correctness on synthetic OpenCV-generated passport and driver-license images rather than measuring field-wide APCER/BPCER/EER.
- **OCR Cascade Sensitivity:** Downstream MRZ, Verhoeff, and barcode cross-matching depend on OCR legibility; severely blurred or skewed inputs are intentionally intercepted by the Quality Gate (`RECAPTURE REQUIRED`) before scoring.

### 23.2 Future Research and Engineering Directions

Grounded in Section VIII of [`Real_one_fake_Detection.pdf`](Real_one_fake_Detection.pdf) and the open gaps in [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md):

1. **Learned Multimodal Risk Fusion:** Replace static weights in [`forensics/config.py`](forensics/config.py) (`35/25/25/15`) with Logistic Regression or Random Forest calibration + SHAP feature attributions benchmarked against naive averaging (`P2` future work).
2. **Open-Set Anomaly Scoring on Frozen Foundation Embeddings:** Integrate frozen **DINOv2-small** or **CLIP** embeddings with Mahalanobis distance / One-Class SVM scoring on bona fide samples to improve unseen-attack detection (`P3` + `P5`).
3. **Copy-Move & Frequency-Domain Recapture Modules:** Implement SIFT + DBSCAN copy-move clustering (`P2`), one-class character morphology SVMs, and DFT/DCT moiré spectrum checks for screen-replay detection (`P5`).
4. **Cross-Field Semantic Consistency Graph:** Expand beyond MRZ/QR/OCR matching to verify age-vs.-DOB plausibility, issue/expiry chronology, and country/template identifier formats (`P1` open gap).
5. **ISO/IEC 30107-3 Benchmark Suite:** Execute document-stratified evaluations on public mock benchmarks (MIDV-2020, DLC2021, SIDTD) with held-out attack families and report APCER, BPCER, and EER.
6. **Privacy-Preserving Patch Training & Model Packaging:** Explore FakeIDet-style anonymized patch training and bundle missing optional weights (`face_recognition_sface_2021dec.onnx`, `trufor.pth`) via reproducible download scripts.

[Back to Contents](#top)

---

## 24. Team Structure, Acknowledgements, and Maintenance

### 24.1 Repository Maintainer and Documented Team Role Structure

- **Repository Owner & Git Author:** `Symbiote X` (`SymbioteX01`)
- **Documented 6-Member Role Allocation:** Individual teammate names are not recorded in the repository; [`SIH26188_Research_Roadmap(Claude AI).md`](SIH26188_Research_Roadmap%28Claude%20AI%29.md) (Part 16) and [`TrustLens_SIH26188_Architecture (1).md`](TrustLens_SIH26188_Architecture%20%281%29.md) (Part 14) specify a 6-role division for a 2nd-year engineering team:

| Role ID | Focus Area (Architecture Spec) | Primary Technologies |
|---|---|---|
| **M1** | Document Forensics & Computer Vision | OpenCV, ELA / SIFT-DBSCAN, frequency analysis |
| **M2** | Document Intelligence (OCR, MRZ, QR) | RapidOCR / EasyOCR, ICAO 9303, `zxing-cpp` |
| **M3** | Biometrics & Liveness | YuNet / SFace / MediaPipe, EAR & head-pose liveness |
| **M4** | Backend API, Anomaly Scoring & Risk Engine | FastAPI, Python, composite risk fusion |
| **M5** | Frontend Dashboard & Explainability UI | React 19, TypeScript, Tailwind CSS, Vite |
| **M6** | Synthetic Data, QA, Integration & Demo | E2E test suites, mock templates, reporting validation |

### 24.2 Acknowledgements and Open-Source Credits

- **Academic & Research Communities:** Authors of the primary papers included and cited in this repository—Ruiz, Tapia, Soto, & Busch (2025); Baweja, Oza, Perera, & Patel (2020); Tian, Zhang, Wang, & Sun (2020); Dai, Alonso, & Gutiérrez-Meana (2025, EU IMPULSE); and Zhang, Gill, Liu, & Anwar (2025).
- **Problem Context:** Smart India Hackathon 2026 (`SIH26188`) and the Ministry of Home Affairs (MHA), Government of India problem framing.
- **Open-Source Libraries & Models Used in Code:** FastAPI, Uvicorn, Pydantic, OpenCV (`YuNet` ONNX), `rapidocr-onnxruntime`, `zxing-cpp`, `mrz`, `ReportLab`, `pypdfium2`, `pypdf`, MediaPipe FaceLandmarker WASM, React 19, TypeScript, Vite, Tailwind CSS, and `lucide-react`.

### 24.3 Documentation & Contribution Guidelines

1. **Preserve Research Artifacts:** Do not overwrite, truncate, or modify primary PDFs or planning snapshots when updating documentation.
2. **Separate Fact from Plan:** Clearly distinguish peer-reviewed results, planning hypotheses, and implemented code behavior whenever adding new findings.
3. **Never Commit Real PII:** Use synthetic test templates (e.g., *Republic of Cyberia* / *State of Pacifica*) or approved public mock benchmarks (`MIDV-2020`, `DLC2021`, `SIDTD`) rather than real citizens' identity documents.
4. **Keep Inventory & Links Synchronized:** When adding new papers, models, or backend modules, update Sections [16](#16-implemented-forensic-engine-and-web-application), [19](#19-repository-structure-and-navigation-index), and [20.3](#203-missing-placeholder-and-unbundled-assets).

### 24.4 Repository Maintenance & Commit Lineage

| Milestone Window | Original Commits | Artifacts Added |
|---|---|---|
| **Nov 24, 2026** | `dab2734` | Runtime data fixtures ([`data/users.json`](data/users.json), [`data/verifications.json`](data/verifications.json)) and 98 face crops ([`faces/`](faces/)) |
| **Dec 3–4, 2026** | `7244261` – `39a819b` | Root v4.0 [`forensics/`](forensics/) engine (15 files), v2.0 [`identity-screening-app-completed/`](identity-screening-app-completed/identity-screening-app/) (66 files), YuNet ONNX model, and MediaPipe WASM runtime |
| **Dec 10, 2026** | `f316548` – `7252f2f` | Architecture spec, Claude/PDF roadmaps, ChatGPT gap report, 3 academic PDFs, and [`ML ForgeryDetection`](ML%20ForgeryDetection) stub |
| **Dec 11, 2026** | Feature branch `docs/comprehensive-readme-documentation` | Incremental 50-commit documentation sprint building this repository `README.md` |

---

<p align="center">
  <a href="#top">Back to Top</a> ·
  <a href="#8-literature-review">Literature Review</a> ·
  <a href="#16-implemented-forensic-engine-and-web-application">Forensic Engine</a> ·
  <a href="#19-repository-structure-and-navigation-index">Repository Index</a> ·
  <a href="#20-prototype-setup-api-reference-and-missing-assets">Setup &amp; API</a>
</p>
