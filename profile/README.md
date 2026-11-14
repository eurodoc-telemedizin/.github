# EURODOC Telemedizin — open-source clinical AI for postoperative monitoring

We build **MedLibre**, an open-source–based platform for physician-supervised remote monitoring, and its first clinical application **POSTOP-CLEFT**: caregivers of infants after cleft lip and palate repair send a daily questionnaire and a wound photograph; a sequential multi-agent pipeline (vision model → assessment against the patient's record and clinical guidelines) drafts a reply; the named clinician decides.

**Status (November 2026): research software.** Not a medical device for this intended purpose. A first proof-of-concept deployment at Lagos University Teaching Hospital (LUTH), Nigeria, ran its inference on a cloud endpoint and hosted records in Vienna; the target configuration runs every component on one on-premises workstation at the treating site. See the manuscript (preprint link to follow) for what was and was not achieved.

## Start here
- **postop-cleft** — architecture, quickstart with a synthetic patient, links to all components *(to be published)*
- [aidoc](https://github.com/eurodoc-telemedizin/aidoc) — AIDOC study data statement and conference materials
- Components: medlibreGPT (model gateway, PrivateGPT fork), medlibre-ragflow (retrieval, RAGFlow fork), hermes-agent (agent runtime, Hermes fork), medlibre-service, medlibre-notes, vp-orchestrator, postop-cleft-skills *(to be published)*

## Publications
- Truppe M, Schicho K, Figl M, Holawe S, Perisanidis C. Artificial intelligence in oral cancer: a feasibility study informed by Freud's case. *Oral Oncol Rep.* 2026;17:100773. doi:10.1016/j.oor.2025.100773

## Contribute
Clinicians, developers, translators and cleft centres are welcome. Read CONTRIBUTING.md in each repository, open a Discussion, or pick an issue labelled `good first issue`. Security issues: see SECURITY.md (private reporting).

## History
EURODOC builds on augmented-reality image-guided surgery and teleconsultation work at the Medical University of Vienna since the 1990s (Interventional Video Tomography, 1996).

EURODOC Telemedizin Forschungsgesellschaft mbH · Albertgasse 3/6 · 1080 Wien · Austria
