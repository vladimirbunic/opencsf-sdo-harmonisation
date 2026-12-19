# OpenCSF-SDO-Harmonisation (StandICT.eu 2029 · Grant Ref: `SICT_OC4-1033`)

[![Concept DOI](https://zenodo.org/badge/github/1503044690.svg)](https://doi.org/10.5281/zenodo.25412171)
[![Phase 1 DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25412172.svg)](https://doi.org/10.5281/zenodo.25412172)
[![Documentation & Ontology License: CC BY 4.0](https://img.shields.io/badge/Docs%20%26%20Ontology-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![SHACL License: Apache 2.0](https://img.shields.io/badge/SHACL%20Shapes-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

**Version:** `1.0.2-D2-50Controls-v2.5`  
**Release Date:** `2026-12-19`  
**Principal Fellow:** Prof. Dr. Vladimir Bunic (D.Sc., Ph.D., CCISO)  
**Host & Statutory Authority:** Global Converged Security Board Ltd (`gcsb.uk` · UK Co. No. `17523759` · UKPRN `10102888` · EU PIC `859449974`)  
**Canonical Namespace:** `https://gcsb.uk/ns/csf#`  
**Repository:** [https://github.com/vladimirbunic/opencsf-sdo-harmonisation](https://github.com/vladimirbunic/opencsf-sdo-harmonisation)  
**Concept DOI (All Versions):** [`10.5281/zenodo.25412171`](https://doi.org/10.5281/zenodo.25412171)  
**Phase 1 Historical DOI (Deliverable D1 / `v0.1.0-phase1-baseline`):** [`10.5281/zenodo.25412172`](https://doi.org/10.5281/zenodo.25412172)  

---

## Overview

This repository hosts the open, machine-readable JSON-LD / OWL 2 ontology, W3C SHACL validation shapes, 50-control semantic cross-walk matrices, and release verification documentation developed under **EU Horizon Europe StandICT.eu 2029 Open Call 4 Fellowship `SICT_OC4-1033`** (*Harmonising Converged Cyber-Physical and AI Security Controls in European ICT Standardisation*).

Deliverable **D2 v2.5** (`1.0.2-D2-50Controls-v2.5`) expands the Phase 1 baseline (`v0.1.0-phase1-baseline`) into a complete **50-control cross-framework harmonisation architecture** (`CSF-CTRL-001` through `CSF-CTRL-050`) across five security domains (`DOM-01` to `DOM-05`), bridging IT cybersecurity, Operational Technology / Industrial Control Systems (OT/ICS), physical perimeter/access security, and Artificial Intelligence (AI) governance with European Union legislation.

---

## Regulatory & Standards Scope

### European Union Legislative Instruments (EUR-Lex Verified)
- **NIS2 Directive** — Directive (EU) 2022/2555 (`Art. 20, 21(2)(a)–(j), 23, 24, 32(2)(g), 33(2)(f)`)
- **Cyber Resilience Act (CRA)** — Regulation (EU) 2024/2847 (`Art. 13, 14, 31, 32 Scope Boundary, Annex I Part I & Part II`)
- **Digital Operational Resilience Act (DORA)** — Regulation (EU) 2022/2554 (`Art. 5, 6, 9, 10, 12, 15, 17, 19, 24–26 TLPT, 28`) & Commission Delegated Regulation (EU) 2024/1774 (`Art. 12`)
- **EU AI Act** — Regulation (EU) 2024/1689 (`Art. 4, 4a, 6, 9, 10, 11, 12, 13, 14, 15, 17, 27 FRIA, 43, 49, 50, 53, 72, 73 & Annex IV`)
- **Critical Entities Resilience (CER) Directive** — Directive (EU) 2022/2557 (`Art. 13 & 13(1)(b)`)
- **General Data Protection Regulation (GDPR)** — Regulation (EU) 2016/679 (`Art. 5, 17, 22, 25, 32, 33`)
- **eIDAS 2.0** — Regulation (EU) 2024/1183 (European Digital Identity Framework & federated credentials in `CSF-CTRL-011`)

### International & European Standards Development Organisations (SDOs)
- **ISO/IEC JTC 1/SC 27 & SC 42:** `ISO/IEC 27001:2022`, `ISO/IEC 27002:2022`, `ISO/IEC 42001:2023`, `ISO/IEC 27005`, `ISO/IEC 27031`, `ISO/IEC 27035`, `ISO/IEC 27037/27042`, `ISO/IEC 27040`, `ISO/IEC 27701`, `ISO/IEC 23894`, `ISO/IEC 24029`, `ISO 22301:2019`
- **IEC TC 65 / WG 10:** `IEC 62443-2-1:2010` (2024 edition crosswalk noted), `IEC 62443-2-4`, `IEC 62443-3-2:2020`, `IEC 62443-3-3:2013`, `IEC 62443-4-1:2018`, `IEC 62443-4-2:2019`
- **Conformity & Competence:** `ISO/IEC 17024:2012` & `ISO/IEC 17065:2012`
- **CEN-CENELEC, ETSI & W3C:** `CEN/CLC JTC 13 & JTC 21`, `ETSI EN 303 645`, `ETSI TC CYBER & TC DATA`, `ETSI SAI`, `W3C DID / VC 2.0`, `W3C WebAuthn`, `W3C DPV (DPVCG)`, `W3C PROV-O`, `W3C DCAT`, `W3C SSN/SOSA`, `W3C JSON-LD 1.1 / SHACL / RDFC-1.0`

---

## Normative Verification Governance Note

> **Verification Status at D2 Release (`2026-12-19`):**  
> Structural SHACL conformance (`sh:conforms = True`) and EU legislative citations (EUR-Lex) are verified at Deliverable D2 release; clause-level SDO committee verification against licensed ISO/IEC and IEC working drafts is scheduled for **Phase 3 (Months 6–7, 2027)** via **BSI IST/33**, **ART/1**, and **GEL/65/1**.

---

## Repository Structure & File Manifest

```text
opencsf-sdo-harmonisation/
├── README.md                                                              # Repository overview, regulatory scope & validation quickstart
├── CITATION.cff                                                           # Standard GitHub citation metadata (CFF 1.2.0)
├── .zenodo.json                                                           # Zenodo open-science indexing & grant metadata
├── LICENSE                                                                # Creative Commons Attribution 4.0 International (CC-BY-4.0)
├── LICENSE-APACHE-2.0                                                     # Apache License 2.0 (for SHACL validation shapes)
├── SICT_OC4-1033_D1_Baseline_Gap_Analysis_Report_v2.0.pdf                 # Phase 1 Deliverable D1 (preserved immutable Milestone M1 record)
├── SICT_OC4-1033_Phase1_Baseline_Ontology.jsonld                          # Phase 1 Baseline JSON-LD / OWL ontology (v0.1.0-phase1-baseline)
├── docs/
│   ├── OpenCSF_SDO_Harmonisation_Technical_Manual_v2.5.pdf                # Deliverable D2 v2.5 Technical Manual & 50-Control Specification
│   └── SICT_OC4-1033_D2_Verification_Manifest_v2.5.pdf                    # Deliverable D2 v2.5 Release Verification & SHA-256 Audit Manifest
├── ontology/
│   └── SICT_OC4-1033_D2_Complete_50Control_Ontology_v2.5.jsonld           # Complete 50-control JSON-LD / OWL 2 graph (1.0.2-D2-50Controls-v2.5)
├── shacl/
│   └── SICT_OC4-1033_D2_Validation_Shapes_v2.5.shacl.ttl                  # W3C SHACL shapes (HarmonisedControlShape & ComplianceAttestationShape)
└── matrix/
    ├── SICT_OC4-1033_D2_50Control_Semantic_Mapping_Matrix_v2.5.xlsx       # Deliverable D2 v2.5 50-control cross-walk workbook (.xlsx)
    └── SICT_OC4-1033_D2_50Control_Semantic_Mapping_Matrix_v2.5.pdf        # Deliverable D2 v2.5 50-control cross-walk matrix (.pdf)
```

---

## Validation Quickstart (`pyshacl`)

Verify structural conformance (`sh:conforms = True`) of the D2 v2.5 50-control JSON-LD ontology against the W3C SHACL shapes locally:

```bash
pip install rdflib pyshacl
pyshacl -s shacl/SICT_OC4-1033_D2_Validation_Shapes_v2.5.shacl.ttl \
        -df json-ld \
        -sf turtle \
        ontology/SICT_OC4-1033_D2_Complete_50Control_Ontology_v2.5.jsonld
```

Every `csf:ComplianceAttestation` bundle requires `csf:verifiesControl` (`sh:IRI`), `csf:evidenceDigestSha256` (64-character hex SHA-256 digest of a W3C RDFC-1.0 canonicalised bundle), and `csf:assessedAt` (`xsd:dateTime`).

---

## Licensing & Impartiality Governance

- **Documentation, Ontology, and Cross-Walk Matrices** (`docs/`, `ontology/`, `matrix/`, and Phase 1 deliverables): Licensed under **Creative Commons Attribution 4.0 International (`CC-BY-4.0`)**.
- **SHACL Validation Shapes** (`shacl/*.shacl.ttl`): Licensed under the **Apache License, Version 2.0 (`Apache-2.0`)**.
- **Statutory Impartiality Firewall:** In accordance with `ISO/IEC 17024 Cl. 4.3 & 5.2` and `ISO/IEC 17065 Cl. 4.2`, Global Converged Security Board Ltd maintains strict separation between standards development/certification decisions and commercial training or consulting. The GCSB Organisational Trustmark (`CSF-CTRL-050`) concerns organisational governance assurance (`NIS2 Art. 24`) and does not constitute statutory product conformity assessment under `CRA Art. 32`.

---

## Citation

If you use these artefacts in research, compliance tooling, or standardisation workflows, please cite the Zenodo Concept DOI [`10.5281/zenodo.25412171`](https://doi.org/10.5281/zenodo.25412171) or use the metadata in `CITATION.cff`.
