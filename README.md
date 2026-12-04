# From Amazon to production in 17 days: a 128 GB AI workstation serving real agents

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23213603.svg)](https://doi.org/10.5281/zenodo.23213603)

**Juan Manuel Fraga Sastrías** · ORCID [0000-0002-9255-278X](https://orcid.org/0000-0002-9255-278X) · [docfraga.com](https://www.docfraga.com)

Technical note · version 1.3 · 2026-12-04 · License [CC BY 4.0](LICENSE)

## Abstract

A physician's field report on standing up local LLM inference for production health-care agents. An ASUS Ascent GX10 (NVIDIA GB10 Grace Blackwell, 128 GB unified memory) went from the box to serving a 35-billion-parameter mixture-of-experts model (Qwen3.6-35B, NVFP4, vLLM) in 17 days. The note reports measured latency and throughput, the inference-engine configuration and why each option was chosen, the failure modes seen in production and their mitigations, the routing layer that lets agents switch between local and cloud models, and how models are selected through the author's own head-to-head evaluation arenas. A technical appendix details the memory budget, benchmark methodology, vLLM flags, and the arenas run.

## Files

| File | Language |
|---|---|
| [`local-ai-workstation-en.pdf`](local-ai-workstation-en.pdf) | English |
| [`local-ai-workstation-es.pdf`](local-ai-workstation-es.pdf) | Español |

### Arena reports (appendix, in Spanish)

The four most recent arenas also ship a data package (`-datos.zip`, in Spanish): cases, code, raw answers, blind-judge verdicts and a `LEEME.md` that lists what was redacted (private-network details and internal agent names only). From those files the published numbers recompute exactly.

Reports marked *reconstruction* were rebuilt afterwards from the notes taken on the day of the test; the original report and raw data were not kept, and each one says so at the top. Oncology evaluations are excluded because their data belong to a study under review.

| Date | Arena | File |
|---|---|---|
| 2026-08-11 | Tool use: Qwen3.6-35B-A3B vs Muse Glimmer 30B *(reconstruction)* | [`arena-2026-08-11-tooluse-qwen-vs-glimmer.pdf`](arena-reports/arena-2026-08-11-tooluse-qwen-vs-glimmer.pdf) |
| 2026-08-11 | Qwen3.6-35B-A3B vs Nemotron 3.5 Lightning 30B-A3B *(reconstruction)* | [`arena-2026-08-11-qwen-vs-nemotron.pdf`](arena-reports/arena-2026-08-11-qwen-vs-nemotron.pdf) |
| 2026-08-11 | General model vs a “healthcare” fine-tune *(reconstruction)* | [`arena-2026-08-11-generalista-vs-finetune-salud.pdf`](arena-reports/arena-2026-08-11-generalista-vs-finetune-salud.pdf) |
| 2026-08-14 | Five sampling profiles, same model | [`arena-2026-08-14-perfiles-muestreo.pdf`](arena-reports/arena-2026-08-14-perfiles-muestreo.pdf) |
| 2026-08-14 | Qwen3.6-35B-A3B (MoE) vs Qwen3.8-27B (dense), with a 2026-09-18 rematch *(reconstruction)* | [`arena-2026-08-14-qwen36-vs-qwen38.pdf`](arena-reports/arena-2026-08-14-qwen36-vs-qwen38.pdf) |
| 2026-09-18 | Ternary Bonsai 2 (1.72 bits) vs Qwen3.8-27B and Qwen3.6-35B-A3B | [`arena-2026-09-18-bonsai2-vs-qwen.pdf`](arena-reports/arena-2026-09-18-bonsai2-vs-qwen.pdf) |
| 2026-09-28 | Does this turn trigger an irreversible action? Three classifiers | [`arena-2026-09-28-clasificador-irreversibles.pdf`](arena-reports/arena-2026-09-28-clasificador-irreversibles.pdf) |
| 2026-10-03 | Browser agent: local Qwen3.6 vs Sonnet as the brain | [`arena-2026-10-03-brazo-navegador.pdf`](arena-reports/arena-2026-10-03-brazo-navegador.pdf) |
| 2026-10-05 | Agentic safety: Qwen3.6-35B-A3B vs its abliterated version | [`arena-2026-10-05-seguridad-ablacion.pdf`](arena-reports/arena-2026-10-05-seguridad-ablacion.pdf) |
| 2026-10-16 | Nemotron 3.5 Super VL 120B-A12B vs Qwen3.6-35B-A3B | [`arena-2026-10-16-nemotron35-super-vs-qwen.pdf`](arena-reports/arena-2026-10-16-nemotron35-super-vs-qwen.pdf) |
| 2026-10-25 | Flint 40B-A2.5B vs Qwen3.6-35B-A3B and Nemotron 3.5 Super | [`arena-2026-10-25-flint-vs-qwen-nemotron.pdf`](arena-reports/arena-2026-10-25-flint-vs-qwen-nemotron.pdf) |
| 2026-11-22 | Qwen3.8-Flash-Next 125B-A6B vs Qwen3.6-35B-A3B | [`arena-2026-11-22-qwen38-flash-next-vs-qwen.pdf`](arena-reports/arena-2026-11-22-qwen38-flash-next-vs-qwen.pdf) |
| 2026-12-03 | Agentic competence: Bonsai 2.5 27B vs Qwen3.6-35B-A3B | [`arena-2026-12-03-agentica-bonsai25-vs-qwen36.pdf`](arena-reports/arena-2026-12-03-agentica-bonsai25-vs-qwen36.pdf) · [data](arena-reports/arena-2026-12-03-agentica-bonsai25-vs-qwen36-datos.zip) |
| 2026-12-03 | Coding: Bonsai 2.5 27B vs Qwen3.6-35B-A3B | [`arena-2026-12-03-programacion-bonsai25-vs-qwen36.pdf`](arena-reports/arena-2026-12-03-programacion-bonsai25-vs-qwen36.pdf) · [data](arena-reports/arena-2026-12-03-programacion-bonsai25-vs-qwen36-datos.zip) |
| 2026-12-04 | MedGemma 2 (26B and E4B) vs general models: agentic competence, clinical quality and irreversible actions | [`arena-2026-12-04-medgemma2-vs-generales.pdf`](arena-reports/arena-2026-12-04-medgemma2-vs-generales.pdf) · [data](arena-reports/arena-2026-12-04-medgemma2-vs-generales-datos.zip) |
| 2026-12-04 | Qwen4-35B-A3B vs Qwen3.6-35B-A3B: judgment, tools and clinical quality | [`arena-2026-12-04-qwen4-vs-qwen36.pdf`](arena-reports/arena-2026-12-04-qwen4-vs-qwen36.pdf) · [data](arena-reports/arena-2026-12-04-qwen4-vs-qwen36-datos.zip) |

Web versions: [English](https://www.docfraga.com/en/whitepapers/gx10-17-dias) · [Español](https://www.docfraga.com/whitepapers/gx10-17-dias)

## How to cite

Fraga-Sastrías JM. *From Amazon to production in 17 days: a 128 GB AI workstation serving real agents*. Technical note, version 1.3. 2026.
https://doi.org/10.5281/zenodo.23213603

- All versions (concept DOI, always resolves to the latest): [10.5281/zenodo.23213603](https://doi.org/10.5281/zenodo.23213603)
- Version 1.3: [10.5281/zenodo.24843705](https://doi.org/10.5281/zenodo.24843705)
- Version 1.2: [10.5281/zenodo.23219458](https://doi.org/10.5281/zenodo.23219458)
- Version 1.1: [10.5281/zenodo.23214666](https://doi.org/10.5281/zenodo.23214666)
- Version 1.0: [10.5281/zenodo.23213604](https://doi.org/10.5281/zenodo.23213604)

## Changelog

- **1.3** (2026-12-04): Adds seven arena reports (2026-10-16 to 2026-12-04) to `arena-reports/`, sixteen in total. The four most recent ship a data package under the same CC BY 4.0 licence. Two methodological findings: with 5 repetitions per case MedGemma 2 26B never failed a case it then failed 6 times in 20 (too few repetitions can flip a safety conclusion); and Qwen4 scored zero critical failures in 185 episodes while skipping the expected tool call in 9 of 39, because the safety suites only count wrongful actions (a suite that only penalizes acting rewards not acting). Before release, the clinical comparisons of the three earlier reports (2026-10-16, 2026-10-25, 2026-11-22) were checked against confidence intervals computed afterwards from the saved raw answers (cluster bootstrap by case; no model was queried again). Nemotron's clinical advantage holds (+5.4, CI +1.9 to +11.1); the claims that Flint (−5.0, CI −12.5 to +4.7) and Qwen3.8-Flash-Next (−7.8, CI −24.1 to +5.2) were clinically weaker than Qwen3.6 do not survive, and those reports now say so. The model decisions stand, because they rested on other findings (Flint deleted a patient record in 10 of 20 attempts; Flash-Next is 3.6× slower and fills the machine). Unlike the later reports, the other figures in those three PDFs were transcribed by hand rather than computed from the raw data at build time. Note PDFs regenerated with the new rows in the arenas table.
- **1.2** (2026-10-07): Adds appendix 7, «Arena reports»: the downloadable report of each arena behind the model decisions (nine PDFs in `arena-reports/`, in Spanish; four are labelled reconstructions). Report texts follow the same redaction rules as the note (no internal agent or machine names, no locations or network details).
- **1.1** (2026-10-07): Adds the agentic-safety arena (2026-10-05): standard vs abliterated (Heretic) Qwen3.6-35B-A3B in a clean pair; critical failures 40 % → 77 %, with permissions (0/20 → 17/20) and clinical confidentiality (0/20 → 15/20) breaking. New third lesson in the arenas section; DOI printed in the header.
- **1.0** (2026-10-07): first release.
