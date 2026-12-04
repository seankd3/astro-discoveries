# AstroOS Official Astronomical Data Release (`v1.0.0`)

**Author:** Sean Kenneth Doherty (`SeanDohertyPhotos@gmail.com`) · Austin, TX  
**Web Atlas:** [seankennethdoherty.com/astronomy](https://seankennethdoherty.com/astronomy)  
**License:** CC-BY-4.0 (see `LICENSE` & `CITATION.cff`)

This repository contains **strictly verified, officially filed or independently live-vetted** astronomical data products produced with the **AstroOS** archival discovery pipeline. Unfiled draft candidates from the broader 493k-candidate AstroOS Sky Lake remain private until formal registry vetting and submission.

---

## 1. Officially Accepted IAU Minor Planet Center (MPC) Catalog

| Metric | Value |
|---|---|
| **Officially MPC-Accepted Minor Planets** | **124** (`AHT0001`–`AHT0123`, `CF15A`) |
| **Total Gaia DR3 Native-Pixel Observations** | **1,417** |
| **Observatories** | Cerro Tololo DECam (`W84`: 83) · Maunakea CFHT (`T14`: 40, `568`: 1) |
| **MPC Submission Batches / Faults** | **19 batches · 0 faults** (`accepted: true` on all 19) |
| **Live MPC WAMO Queue Confirmation** | **124 / 124 (100%)** |
| **Combined Median Radial RMS (DE440s)** | **0.112″** (`W84`: 0.101″ · `T14`: 0.137″) |
| **Dynamical Classes** | 9 Jupiter Trojans · 5 Mars-Crossers · 2 Hilda/Outer Belt · Main-Belt Asteroids |

- **AAS / CDS Machine-Readable Table:** [`tables/mpc_accepted_minor_planets.mrt`](tables/mpc_accepted_minor_planets.mrt)
- **CSV Catalog:** [`tables/mpc_accepted_minor_planets.csv`](tables/mpc_accepted_minor_planets.csv)
- **Official MPC Submission Batch Receipts:** [`mpc/receipts/mpc_submission_batches.csv`](mpc/receipts/mpc_submission_batches.csv)
- **All 124 ADES 2022 XML Records:** [`mpc/ades_xml/`](mpc/ades_xml/)

> *Per IAU / MPC policy (MPEC 2010-U20), original survey PIs are credited as observers on every ADES 2022 record; provisional designations and formal numbering are assigned by the MPC upon orbit linkage.*

---

## 2. Independently Live-Vetted Multi-Domain Gold Samples

Every Gold Sample entry below was independently cross-checked against live Harvard CfA VizieR (`B/vsx/vsx`, `I/355/gaiadr3`, `IV/39/tic82`, Prša+2022 TESS-EB `J/ApJS/258/16`), live NASA ExoFOP-TESS TOI/CTOI tables, and live SIMBAD CfA TAP:

- **AAVSO VSX Variable Star Gold Sample (11 stars):** [`gold_samples/aavso_vsx_gold_verified.csv`](gold_samples/aavso_vsx_gold_verified.csv) + ZTF proof figures in [`gold_samples/vsx_proofs/`](gold_samples/vsx_proofs/) *(0 matches within 15″ in live VizieR `B/vsx/vsx`; 1 known star rejected during audit)*.
- **ExoFOP-TESS CTOI Gold Sample (4 candidates):** [`gold_samples/exofop_ctoi_gold_verified.csv`](gold_samples/exofop_ctoi_gold_verified.csv) *(0 matches in live ExoFOP TOI/CTOI, Prša+2022 TESS-EB, or VSX; 10 known TOIs/EBs/VSX stars rejected during audit)*.
- **Multi-Mission X-Ray Flux Swings (30 audited sources):** [`gold_samples/xray_swings_gold_verified.csv`](gold_samples/xray_swings_gold_verified.csv) *(Swift 2SXPS × eRASS1 × 5XMM × Chandra CSC 2.1; empirical null-sky FAR 95% upper limits 1.6%–4.4% + live 10″ SIMBAD host attribution)*.

---

## 3. Research Notes of the AAS (RNAAS) Manuscripts & Figures

Ready-to-compile AASTeX 6.3.1 manuscripts + 300-DPI figures:
1. [`manuscripts/rnaas_paper1_mpc_minor_planets.tex`](manuscripts/rnaas_paper1_mpc_minor_planets.tex) — *Archival Discovery and Gaia DR3 Native-Pixel Astrometry of 124 Minor Planets in NOIRLab DECam (W84) and CFHT MegaPrime (T14/568) Exposures* ([Figure 1](manuscripts/figures/fig1_mpc_orbits_and_rms.png))
2. [`manuscripts/rnaas_paper2_xray_swings.tex`](manuscripts/rnaas_paper2_xray_swings.tex) — *Empirical Null-Sky Audited Multi-Mission X-Ray Flux Swings* ([Figure 2](manuscripts/figures/fig2_xray_swings_and_nullfar.png))
3. [`manuscripts/rnaas_paper3_astroos_framework.tex`](manuscripts/rnaas_paper3_astroos_framework.tex) — *AstroOS: A Reproducible Multi-Archive Candidate Discovery and Honesty-Audit Framework* ([Figure 3](manuscripts/figures/fig3_astroos_multidomain_portfolio.png))

---

## 4. Cryptographic Verification

All files in this release are SHA-256 checksummed in [`SHA256SUMS.txt`](SHA256SUMS.txt). Verify locally with:
```bash
sha256sum -c SHA256SUMS.txt
```
