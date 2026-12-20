# AstroOS Archival Astronomical Data Release (`v1.0.2`)

**Author:** Sean Kenneth Doherty (`seandohertyphotos@gmail.com`) · Austin, TX  
**Web Atlas:** [seankennethdoherty.com/astronomy](https://seankennethdoherty.com/astronomy)  
**License:** CC-BY-4.0 (see `LICENSE` & `CITATION.cff`)

This repository archives moving-object astrometry submitted to the IAU Minor Planet Center (MPC) and cross-checked multi-domain candidate samples produced with the **AstroOS** archival pipeline. Submitted ADES 2022 XML files and MPC batch receipts are archived verbatim as filed.

---

## 1. IAU Minor Planet Center (MPC) Tracklet Catalog

| Metric | Value |
|---|---|
| **Moving-Object Tracklets Submitted to the MPC** | **124** (`AHT0001`–`AHT0123`, `CF15A`) |
| **Total Native-Pixel Observations** | **1,417** (1,402 Gaia DR3, 15 Gaia DR2) |
| **Observatories** | Cerro Tololo DECam (`W84`: 83) · Maunakea CFHT (`T14`: 40, `568`: 1) |
| **MPC Submission Batches / Faults** | **19 batches · 0 faults** (`accepted: true` on all 19) |
| **MPC WAMO Status (as of 2026-12-20)** | **122 awaiting identification · 1 near-duplicate (`AHT0120`) · 1 deleted by the MPC (`CF15A`) · 0 provisional designations yet** |
| **Combined Median Radial RMS (DE440s)** | **0.112″** (`W84`: 0.101″ · `T14`: 0.137″) |
| **Indicative Short-Arc Orbit Regimes** | Main belt, outer main belt, Jupiter-crossing, Jupiter Trojan region, and near-Earth (short-arc fits; see web atlas for per-object elements) |

- **AAS / CDS Machine-Readable Table:** [`tables/mpc_accepted_minor_planets.mrt`](tables/mpc_accepted_minor_planets.mrt)
- **CSV Catalog:** [`tables/mpc_accepted_minor_planets.csv`](tables/mpc_accepted_minor_planets.csv)
- **MPC Submission Batch Receipts:** [`mpc/receipts/mpc_submission_batches.csv`](mpc/receipts/mpc_submission_batches.csv)
- **All 124 ADES 2022 XML Records (verbatim as submitted):** [`mpc/ades_xml/`](mpc/ades_xml/)

> *Per IAU / MPC policy (MPEC 2010-U20), original survey PIs are credited as observers on every ADES 2022 record. Acceptance means the MPC accepted the submitted files for processing with 0 errors; provisional designations and formal numbering are assigned solely by the MPC upon orbit linkage.*
>
> *Status changes since filing: the MPC marked `AHT0120` (9 observations) as a near-duplicate of measurements already on file, and deleted `CF15A` (9 observations), which was reported under the generic Maunakea code `568`; the MPC has since deprecated `568`, and CFHT MegaPrime observations are reported under `T14`. The files above stay exactly as submitted. A public status snapshot and the command to recheck it live in the [Science Engine MPC status audit](https://github.com/seankd3/science-engine/tree/main/audits/mpc-status).*

---

## 2. Cross-Checked Multi-Domain Candidate Samples

Each candidate sample below was cross-checked against live Harvard CfA VizieR (`B/vsx/vsx`, `I/355/gaiadr3`, `IV/39/tic82`, Prša+2022 TESS-EB `J/ApJS/258/16`), live NASA ExoFOP-TESS TOI/CTOI tables, and live SIMBAD CfA TAP:

- **AAVSO VSX Variable Star Sample (11 stars):** [`gold_samples/aavso_vsx_gold_verified.csv`](gold_samples/aavso_vsx_gold_verified.csv) + ZTF proof figures in [`gold_samples/vsx_proofs/`](gold_samples/vsx_proofs/) *(0 matches within 15″ in live VizieR `B/vsx/vsx`; 1 known star rejected during check)*.
- **ExoFOP-TESS CTOI Sample (4 candidates):** [`gold_samples/exofop_ctoi_gold_verified.csv`](gold_samples/exofop_ctoi_gold_verified.csv) *(0 matches in live ExoFOP TOI/CTOI, Prša+2022 TESS-EB, or VSX; 10 known TOIs/EBs/VSX stars rejected during check)*.
- **Multi-Mission X-Ray Flux Swings (30 sources):** [`gold_samples/xray_swings_gold_verified.csv`](gold_samples/xray_swings_gold_verified.csv) *(Swift 2SXPS × eRASS1 × 5XMM × Chandra CSC 2.1; empirical null-sky FAR 95% upper limits 1.6%–4.4% + live 10″ SIMBAD host attribution)*.

---

## 3. Research Notes of the AAS (RNAAS) Draft Manuscripts & Figures

Draft AASTeX 6.3.1 manuscripts + 300-DPI figures:
1. [`manuscripts/rnaas_paper1_mpc_minor_planets.tex`](manuscripts/rnaas_paper1_mpc_minor_planets.tex) — *Archival Astrometry and IAU MPC Submission of 124 Moving-Object Tracklets in NOIRLab DECam (W84) and CFHT MegaPrime (T14/568) Exposures* ([Figure 1](manuscripts/figures/fig1_mpc_orbits_and_rms.png))
2. [`manuscripts/rnaas_paper2_xray_swings.tex`](manuscripts/rnaas_paper2_xray_swings.tex) — *Empirical Null-Sky Audited Multi-Mission X-Ray Flux Swings* ([Figure 2](manuscripts/figures/fig2_xray_swings_and_nullfar.png))
3. [`manuscripts/rnaas_paper3_astroos_framework.tex`](manuscripts/rnaas_paper3_astroos_framework.tex) — *AstroOS: A Reproducible Multi-Archive Moving-Object and Cross-Match Pipeline* ([Figure 3](manuscripts/figures/fig3_astroos_multidomain_portfolio.png))

---

## 4. Cryptographic Verification

All files in this release are SHA-256 checksummed in [`SHA256SUMS.txt`](SHA256SUMS.txt). Verify locally with:
```bash
sha256sum -c SHA256SUMS.txt
```
