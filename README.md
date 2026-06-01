# CHIWORK '26 Workshop — Submission Templates

**Workshop:** Interrogating GenAI Augmentation for CHIworkers: Strategies for Professional Autonomy and Accountability
**Date:** June 22, 2026 (Monday) — CHIWORK 2026, Linz, Austria
**Website:** [chiwork-ai.hauke.haus](https://chiwork-ai.hauke.haus/)
**Workshop DOI:** [10.1145/3805029.3818271](https://doi.org/10.1145/3805029.3818271)

---

## Templates on Overleaf

Easiest path: open the template on Overleaf and copy it into your own project.

**[Open on Overleaf](https://www.overleaf.com/read/hynbqncqcysr#918a80)** — contains both Track 1 and Track 2 templates, pre-configured and ready to use.

---

## Two submission tracks

### Track 1 — Position Papers

For researchers presenting an argument, critique, or finding related to GenAI use in HCI practice.

- **Length:** Up to 4 pages including references
- **Format:** ACM `sigconf` two-column
- **Review:** Light peer review by the organizing committee (not blind)
- **Publication:** Authors upload the camera-ready PDF to **arXiv** after acceptance
- **At the workshop:** 5-minute lightning talk + 3 slides

### Track 2 — AI Disclosure Statements

For practitioners, industry professionals, and researchers who want to share a reflexive account of GenAI use in their daily HCI work. No research contribution required.

- **Length:** A short paragraph up to 2 pages — your choice
- This LaTeX template is optional; any readable format is accepted
- Pseudonymous and "keep private" submissions accepted
- **Encouraged after acceptance:** upload your PDF to a public science repository (OSF, figshare, or GitHub) next to the work you are disclosing about

---

## Camera-ready / arXiv instructions for Track 1

Each Track 1 author is responsible for posting their accepted paper to **arXiv** (this is our open-access proceedings — there is no separate proceedings server).

1. Make any final revisions to your `.tex` source.
2. Compile and check the PDF.
3. Upload the PDF to [arXiv](https://arxiv.org).
4. Email the workshop chairs ([hgs52@cornell.edu](mailto:hgs52@cornell.edu)) with your arXiv link so we list it on the [Papers page](https://chiwork-ai.hauke.haus/papers.html).

The workshop venue (CHIWORK '26 Workshop) and the workshop-proposal citation are already wired into the template — they print in the conference info and in the `\workshopNote` block on the first page.

### Already started from an earlier template version?

We added the official workshop DOI on **2026-05-27**. If you started from an earlier version of this template, please update **two things** before submitting your camera-ready:

1. **`references.bib`** — replace the `sandhaus2026interrogating` entry with the latest from this repo (now includes DOI, ISBN, and the full ACM `booktitle`).
2. **`\workshopNote`** in `track1-position-paper.tex` (or the intro quote in `track2-ai-disclosure.tex`) — replace with the latest definition. The current one is simpler and avoids a column-overflow we had with the inline DOI URL.

Easiest: copy the latest `references.bib` and the `\workshopNote` / intro quote block from this repo (or the Overleaf template) into your project.

---

## Public disclosure recommendation for Track 2

We recommend that accepted disclosure authors upload their final PDF to a public science repository (e.g. [OSF](https://osf.io), [figshare](https://figshare.com), or a GitHub repository). Place it **next to the work you are disclosing about**, so the disclosure is visible to readers of that work. This treats the disclosure as a situated companion document rather than a one-time submission.

Email [hgs52@cornell.edu](mailto:hgs52@cornell.edu) with the link and we will list it on the workshop site (or list it as anonymous / keep it private, per your choice).

---

## Workshop citation

The `references.bib` file includes the workshop proposal entry (with DOI). Cite it as `\cite{sandhaus2026interrogating}`.

### Plain text

> Hauke Sandhaus, Kashif Imteyaz, Mohammed Almutairi, Pooja Prajod, Divya Ramesh, Saiph Savage, Qian Yang, and Michael Muller. 2026. Interrogating GenAI Augmentation for CHIworkers: Strategies for Professional Autonomy and Accountability. In *Adjunct Proceedings of the 5th Annual Symposium on Human-Computer Interaction for Work (CHIWORK '26), June 22–25, 2026, Linz, Austria*. ACM, New York, NY, USA. https://doi.org/10.1145/3805029.3818271

---

## Contact

- General: [hgs52@cornell.edu](mailto:hgs52@cornell.edu) (Hauke Sandhaus, Web/Lead Facilitator)
- Paper review: [Pooja.Prajod@cwi.nl](mailto:Pooja.Prajod@cwi.nl) (Pooja Prajod, Paper Chair)
- Remote/hybrid: [malmutai@nd.edu](mailto:malmutai@nd.edu) (Mohammed Almutairi, Remote Track)
