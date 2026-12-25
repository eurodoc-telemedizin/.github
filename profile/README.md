# EURODOC Telemedizin

**Sovereign clinical AI, built in the open. It is designed to run on the clinic's own hardware, and the physician makes every decision.**

> *"If you think you are too small to make a difference, try spending a night with a mosquito."*: African proverb, the motto of [onemosquito.ai](https://onemosquito.ai)

Thirty years ago, our Vienna group achieved two world firsts: augmented reality in a head-mounted display in the operating room, and the first telenavigation surgery, in which stereotactic data was sent live to a remote expert. Today we are building the next instrument on that line: **an open-source, federated clinical decision support system that belongs to the clinicians who use it**. The target design uses open weights on the institution's own hardware and keeps primary patient data in the centre that recorded them. The department that runs the modules can inspect, retrain and switch them off.

We are not trying to build a universal oracle behind someone else's interface. We are building an instrument the clinic owns.

---

## The clinical decision support system

The EURODOC clinical decision support system is research software designed so that an AI agent works towards a goal set by a clinician, reads the patient record and curated guidelines through the Model Context Protocol (MCP), and returns a source-linked draft that a named clinician accepts, changes or rejects.

- **MedLibre Chat**, our fork of [LibreChat](https://github.com/danny-avila/LibreChat), is the clinician's interface.
- **[Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/goals)**, open-source software by Nous Research, runs the goal loop. It plans a step, calls a permitted tool, records the result and checks whether the goal is met.
- **MCP servers** give access to each data source separately: Nextcloud for the patient record, RAGFlow for guidelines and literature, and questionnaires for patient reports. A source can be added, restricted or removed without changing the agent.
- **VP-Orchestrator**, our in-house core, holds the case state and the audit record in PostgreSQL. Ollama serves local models.

Fixed red-flag rules (airway, bleeding, sepsis) run before the language model and alert the clinician directly. The loop ends when a draft with cited sources is ready for review, when a source or consent is missing, or when the turn limit is reached. The agent does not diagnose, change medication or send messages to patients.

```mermaid
flowchart TD
  C[Clinician sets the goal] --> R{Fixed red-flag rules}
  R -->|red flag| A[Alert to the named clinician]
  R -->|no red flag| H[Hermes Agent: plan, act, record, check]
  H <-->|MCP, read only| N[Nextcloud: patient record]
  H <-->|MCP, read only| G[RAGFlow: guidelines and literature]
  H <-->|MCP, read only| F[Questionnaires: patient reports]
  H -->|source or consent missing| A
  H -->|goal met| D[Draft with cited sources]
  D --> V[Clinician accepts, changes or rejects]
  V --> L[Audit record]
```

**This section describes the target architecture as of December 2026.** Individual components run in a development environment. The complete chain has not been tested, and we claim neither clinical efficacy nor safety.

### What sovereign AI means here

| Principle | Design goal |
|---|---|
| **Local first** | The target configuration runs on one on-premises edge workstation at the treating site (NVIDIA GB10 Grace Blackwell, 128 GB unified memory). Development configurations can also use cloud-hosted models and external services. |
| **Open source, open weights** | We build on established open projects (LibreChat, RAGFlow, PrivateGPT, Ollama, Hermes Agent, Nextcloud, PostgreSQL), fork them where clinical use needs changes, and give the changes back. |
| **Physician in command** | The AI drafts, and a named clinician decides on every draft. Red-flag rules and clinician approval sit outside the agent's goal loop. |
| **Verifiable by design** | Selected records are timestamped with OpenTimestamps. A valid timestamp shows that a file existed in this form at a given time. It does not show that the content is correct or complete. |
| **Federated, between equals** | Each site keeps its own data and its own ethics route. Models travel, patients do not. |
| **Modular via MCP** | Each data source has its own MCP server, so components can be swapped or added without changing the core. |

---

## What is already running

- **POSTOP, Vienna (implantology).** Since **April 2024**, patients have been sending structured daily smartphone reports for 7 days after surgery. AI reads the healing trajectory against the anamnesis, the operation report and individual risk factors, drafts a reply, and the practice approves it. Onboarding uses a QR code and a PIN, with no app to install.
- **AIDOC pilot study (EK 1417/2024, Medical University of Vienna).** Early detection of oral malignancies on clinical photographs, with [data statement and materials](https://github.com/eurodoc-telemedizin/aidoc). In a peer-reviewed feasibility study, a **locally hosted LLM matched or exceeded online models**, with no patient data leaving the room ([Oral Oncol Rep 2026](https://doi.org/10.1016/j.oor.2025.100773)).
- **AIDOCVISION REMOTE (EK Nr. 1381/2026).** A prospective, observer-blinded diagnostic pilot study of AI-assisted early detection of oral cancer, run where patients are first seen. It has **validation lines on three continents** and a bilateral cooperation with **Walailak University, Thailand** (signed July 2026) for the betel-quid aetiology of Southeast Asia.
- **Foundation-model transfer with Monash AIM for Health.** In a zero-shot pilot, a dermatology-pretrained vision–language encoder returned a clinically coherent top-three differential for oral squamous cell carcinoma without seeing any oral training data. Next, we will couple that appearance layer with our stereotactic geometry.
- **POSTOP-CLEFT, Lagos University Teaching Hospital (LUTH), Nigeria.** Caregivers of infants after cleft lip and palate repair send a daily 7-item report and a wound photograph for 14 days. A sequential multi-agent pipeline (vision model, then an assessment against the patient's record and the guidelines) drafts a plain-language reply that goes out by SMS, which still works on 2G networks. The named LUTH clinician decides. The pilot was developed with the LUTH cleft team, is validated in silico on synthetic cases, and was presented at the **28th EACMFS Congress, Athens, 15 September 2026** ([project page](https://postop.onemosquito.ai)).

**Status (November 2026): research software.** MedLibre, POSTOP-CLEFT and AIDOCVISION REMOTE are not medical devices for these intended purposes, and we make no claim of clinical efficacy before staged evaluation (retrospective replay → prospective silent mode → blinded three-way comparison, reported per DECIDE-AI / STARD-AI). The target configuration described above runs everything on site. The manuscript (preprint link to follow) sets out what was and was not achieved.

---

## Start here

- **postop-cleft**: architecture, quickstart with a synthetic patient, links to all components *(to be published)*
- [aidoc](https://github.com/eurodoc-telemedizin/aidoc): AIDOC study data statement and conference materials
- [medlibreGPT](https://github.com/eurodoc-telemedizin/medlibreGPT): model gateway and knowledge body (PrivateGPT fork)
- [medlibre-ragflow](https://github.com/eurodoc-telemedizin/medlibre-ragflow): evidence retrieval over curated literature, guidelines and SOPs (RAGFlow fork)
- [hermes-agent](https://github.com/eurodoc-telemedizin/hermes-agent): agent runtime (Hermes fork)
- medlibre-chat, vp-orchestrator, medlibre-service, medlibre-notes, postop-cleft-skills *(to be published)*

---

## Thirty years, one question

Our research line has always pursued the same goal: **putting the right information in front of the clinician at the moment of decision, wherever the patient is.** The tools have changed over time, but the goal has stayed the same.

| Year | Milestone |
|---|---|
| 1988 | Cephalometric outcome research on newborns with cleft lip and palate, the origin of the question POSTOP-CLEFT asks today: *how did the operation turn out?* |
| 1990s | **Interventional Video Tomography (IVT)** calibrates 3D from ordinary video, so the surgeon can navigate what the eye cannot see. |
| 1990s | The **ARTMA Virtual Patient®** becomes one of the first augmented-reality image-guided surgery systems in clinical use. It was **CE-certified as a Class IIa medical device** for intraoperative navigation, tracking every rigid body in metric 3D. |
| 1996 | **The first telenavigation surgery**: stereotactic data from an image-guided procedure at the University Clinic of Oral and Maxillofacial Surgery, Vienna, transmitted in real time for interactive remote expert consultation. |
| 1997 | Augmented reality in a **head-mounted display in the operating room**, merging X-ray, CT and MR into the surgeon's view (Austrian Science Fund, project P 12464). In the same year, the **EURODOC proposal**, *European Initiative for Remote Knowledge Visualization*, set out the principle we still work by: expertise travels to the point of care and the physician stays responsible. |
| 1998 | Prof. Rolf Ewers receives the **W. Harry Archer Award** of the American College of Oral and Maxillofacial Surgeons for the Vienna navigation work. |
| 2005 | A review covers **12 years of research and routine clinical use**, with **158 navigated operations** in tumour, orthognathic, post-traumatic, ENT/endoscopic, implant and remote stereotactic surgery. |
| 2024 | POSTOP AI monitoring goes live in routine practice in Vienna. |
| 2026 | Peer-reviewed proof that local LLM inference works. Cooperations with Lagos, Athens, Walailak and Monash. Sovereign AI presented at EACMFS Athens. |

Back then, we brought patient-specific anatomy into the operating field. Today, MedLibre brings patient records, clinical guidelines and AI-assisted assessment to wherever the patient is, including a mother at home with the phone she already owns. In 1996, telenavigation needed dedicated hardware and a fixed line. Today, the bandwidth sits in almost every pocket, and open-weight models are finally good enough to run on hardware the clinic owns.

- [ARTMA Virtual Patient: Augmented Reality in Medicine](https://artma.com/)
- [Original EURODOC research proposal and technical bibliography (1997)](https://artma.com/eurodoc/EURODOC.html)
- [onemosquito.ai: the story, the projects, the team](https://onemosquito.ai)

*The CE Class IIa certification refers to the historical ARTMA Virtual Patient system. It does not apply to MedLibre, POSTOP-CLEFT or AIDOCVISION REMOTE.*

---

## Publications

**Current AI work**

- Truppe M, Schicho K, Figl M, Holawe S, Perisanidis C. [Artificial intelligence in oral cancer: a feasibility study informed by Freud's case](https://doi.org/10.1016/j.oor.2025.100773). *Oral Oncol Rep.* 2026;17:100773.

**Pioneering image-guided and telepresence surgery**

- Wagner A, Ploder O, Enislidis G, Truppe M, Ewers R. [Virtual image guided navigation in tumor surgery: technical innovation](https://doi.org/10.1016/S1010-5182(05)80155-6). *J Craniomaxillofac Surg.* 1995;23(5):271–273.
- Truppe MJ, Pongracz F, Ploder O, Wagner A, Ewers R. [Interventional Video Tomography](https://doi.org/10.1117/12.209096). *Proc SPIE 2395.* 1995:150–152.
- Wagner A, Ploder O, Enislidis G, Truppe M, Ewers R. [Image-guided surgery](https://doi.org/10.1016/S0901-5027(96)80062-2). *Int J Oral Maxillofac Surg.* 1996;25:147–151.
- Millesi W, Truppe M, Watzinger F, et al. [Remote stereotactic visualization for image-guided surgery: technical innovation](https://doi.org/10.1016/S1010-5182(97)80004-2). *J Craniomaxillofac Surg.* 1997.
- Freysinger W, Truppe MJ, Gunkel AR, et al. [Interactive telepresence and augmented reality in ENT surgery: Interventional Video Tomography](https://doi.org/10.1007/BFb0029308). 1997.
- Ewers R, Schicho K, Undt G, Wanschitz F, Truppe M, Seemann R, Wagner A. [Basic research and 12 years of clinical experience in computer-assisted navigation technology: a review](https://doi.org/10.1016/j.ijom.2004.03.018). *Int J Oral Maxillofac Surg.* 2005;34(1):1–8.

**Historical patent publications**

- [EP0488987B1: Method for representing moving bodies](https://patents.google.com/patent/EP0488987B1/en)
- [WO1994003100A1: Process for imaging the interior of bodies](https://patents.google.com/patent/WO1994003100A1/en)
- [US5823958A: System and method for displaying a structural data image in real-time correlation with moveable body](https://patents.google.com/patent/US5823958A/en)
- [Patent overview and citation history](https://smile.wien/patente/)

*These references document the historical research line. They say nothing about current patent coverage or about MedLibre's regulatory status.*

---

## Build it with us

We are a small team with a long record, and we work in the open. We are looking for:

- **Clinicians and cleft centres** who want to run a sovereign site on their own terms, with their own data, investigators and ethics route.
- **Developers** for MCP connectors, agent skills, local model serving and the orchestrator core.
- **Translators** to bring caregiver questionnaires and SMS replies into the languages patients speak.

Read `CONTRIBUTING.md` in each repository, open a Discussion, or pick an issue labelled `good first issue`. Report security issues privately as described in `SECURITY.md`. Contact: [hello@onemosquito.ai](mailto:hello@onemosquito.ai)

---

EURODOC Telemedizin Forschungsgesellschaft mbH · Albertgasse 3/6 · 1080 Wien · Austria · [onemosquito.ai](https://onemosquito.ai)
