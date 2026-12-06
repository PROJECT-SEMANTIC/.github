<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PROJECT-SEMANTIC/.github/main/design/logo/semantic-wordmark-on-dark.svg">
    <img src="https://raw.githubusercontent.com/PROJECT-SEMANTIC/.github/main/design/logo/semantic-wordmark.svg" alt="SEMANTIC" width="420">
  </picture>
</p>

<p align="center"><b>SE</b>mi-automated <b>M</b>ultimodal <b>AN</b>alysis <b>T</b>oolkit for <b>I</b>ndividualized <b>C</b>haracterization</p>

SEMANTIC is an open-source platform that turns multimodal recordings of therapy and assessment sessions (video, audio, inertial sensors) into clinical behaviours that a practitioner can review and validate. Machine learning pre-annotates; the expert accepts, corrects or rejects. Everything runs on a workstation installed at the clinical centre, and personal data never leave it.

The name comes from the Greek *sēmantikós*, "having meaning": the platform gives clinical meaning to raw signals.

| | |
|---|---|
| **Funding** | Swiss National Science Foundation (SNSF), Project Funding, grant no. 10.008.762 |
| **Host institution** | SUPSI, Switzerland |
| **Duration** | 1 September 2026 to 31 August 2029 |
| **Coordinator and inventor** | Mirko Gelsomini (SUPSI) |
| **Co-applicants** | Michela Papandrea, Angela Pasqualotto (SUPSI) |

> [!NOTE]
> The platform is in active development. Its source code is not public yet; the first open-source release is planned within the project. This page and the [design language](https://github.com/PROJECT-SEMANTIC/.github/tree/main/design) are public.

## Why SEMANTIC

Behavioural observation in therapy and clinical research still relies mostly on manual video coding, which takes 5 to 10 times the length of the video, on fragmented toolchains and on closed commercial suites. SEMANTIC offers an open, modular alternative that keeps the expert in control.

## From sêma to sêmata

- A **sêma** is an elementary signal with a timestamp and a confidence: "the child looks at the ball", "the adult speaks".
- A **sêmata** is a clinical behaviour built from several sêma: "joint attention", "turn-taking".
- **SEMs** (Semantic Expert Modules) wrap machine-learning models and produce sêma. The **SEMANTIC Engine** combines sêma into sêmata, then computes metrics and indicators.
- The **Practitioner** reviews every sêmata on a timeline and accepts, corrects, rejects or adds it. Corrections go back to the SEMANTIC Engine.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PROJECT-SEMANTIC/.github/main/design/images/timeline-dark.svg">
  <img src="https://raw.githubusercontent.com/PROJECT-SEMANTIC/.github/main/design/images/timeline-light.svg" alt="Review timeline: sêmata on top as thick bars, sêma below as thin bars, each coloured by who acted: the Subject, a caregiver, an object, or their mix" width="720">
</picture>

Colour says who acted: the child observed (yellow), a caregiver (blue), an object (red), and the mix of their colours when they act together.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PROJECT-SEMANTIC/.github/main/profile/images/architecture-dark.svg">
  <img src="https://raw.githubusercontent.com/PROJECT-SEMANTIC/.github/main/profile/images/architecture-light.svg" alt="SEMANTIC architecture: in the Room, Nodes, the Controller and the Clock Node record; after the Session the files reach the Workstation, where the Harmonizer, the SEMs, the SEMANTIC Engine and the Practitioner Interface process and validate them, with Planning and Governance across all layers; only anonymised Exports leave, forming FAIR Datasets" width="900">
</picture>

| Layer | What it does |
|---|---|
| **L1 Data Acquisition and Synchronization** | In the Room, each Node (camera, microphone, inertial sensors) records locally. The Controller on the practitioner's tablet starts and stops every Node and marks moments with Flags. LabStreamingLayer and a common Marker keep all streams on one timeline. |
| **L2 Data Harmonization** | After the Session, the Harmonizer aligns the streams, adds common metadata and checks quality against what the SEMs need. |
| **L3 SEM Orchestration and Processing** | The Orchestration Engine runs the Pipeline of SEMs that produce the sêma required by the session's Checklist. A Scheduler queues the work by the centre's rules. |
| **L4 SEMANTIC Engine** | Combines sêma into sêmata, then computes metrics and clinical indicators. Rule-based first, adaptive learning later. |
| **L5 Human-in-the-Loop** | The Practitioner Interface: Review, Session Dashboard, Longitudinal Dashboard and Report. |
| **Planning** (across layers) | Before the Session the practitioner chooses its purpose and the Checklist of behaviours to track, from a Library. |
| **Governance** (across layers) | Isolated Workspaces per group, roles and access rules decided with each centre, anonymised Exports and FAIR Datasets. |

Modalities in the first version: video, audio and inertial. Physiological signals, eye-tracking and EEG come later.

## Research questions

- **RQ1** Validity of semi-automated annotations compared with expert coding.
- **RQ2** Added value of multimodal over unimodal models.
- **RQ3** Sensitivity to within-subject change over time.
- **RQ4** Transferability of models across clinical sites.

## Work packages

| WP | Topic | Months |
|---|---|---|
| WP0 | Project management and coordination | 1-36 |
| WP1 | Data acquisition and synchronization | 1-12 |
| WP2 | SEM SDK and orchestration engine | 6-24 |
| WP3 | Practitioner interface and human-in-the-loop | 9-30 |
| WP4 | SEMANTIC Engine: integration and learning | 18-36 |
| WP5 | Dissemination, open science, sustainability | 24-36 |

## Open by design

| Artifact | License |
|---|---|
| Source code | Apache License 2.0 |
| Documentation and design language | CC BY 4.0 (proposed) |
| Publications | Open access, CC BY 4.0 |
| Anonymised datasets | CC BY 4.0 (proposed), FAIR repositories |
| Trained models | Defined case by case |
| Third-party SEMs and models | Their own license, declared in each SEM's manifest |

- The core depends only on permissive libraries. Models are optional plug-ins, so a copyleft or non-commercial model never changes the license of the core.
- Raw recordings of identifiable people are never released.
- The work complies with the Swiss FADP and the EU GDPR: informed consent, ethics approval, local-only processing and pseudonymisation are part of the design.
- The names SEMANTIC and SENSEi and the logo are not covered by these licenses.

## Design language

Colours, type, logo and components for everything SEMANTIC makes, in light and dark theme: [`design/`](https://github.com/PROJECT-SEMANTIC/.github/tree/main/design).

---

<sub>Funded by the Swiss National Science Foundation (SNSF), grant no. 10.008.762. Hosted by SUPSI.</sub>
