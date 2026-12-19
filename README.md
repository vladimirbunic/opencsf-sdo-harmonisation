# OpenCSF SDO Harmonisation (`opencsf-sdo-harmonisation`)
[![DOI](https://zenodo.org/badge/github/1503044690.svg)](https://doi.org/10.5281/zenodo.25412171)

**Harmonising Converged Cyber-Physical and AI Security Controls in European ICT Standardisation**  
*EU Horizon Europe StandICT.eu 2029 Fellowship — Open Call 4 (`SICT_OC4-1033`)*

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Grant: StandICT.eu 2029](https://img.shields.io/badge/EU%20Horizon%20Europe-StandICT.eu%202029%20(SICT__OC4--1033)-0f2942.svg)](https://www.standict.eu/)

---

## 1. Overview & Purpose

This repository hosts the open, machine-readable semantic vocabularies, control cross-walk matrices, SHACL validation shapes, and anonymised SDO technical contributions developed under **StandICT.eu 2029 Fellowship `SICT_OC4-1033`** (08 January 2027 – 07 October 2027) by **Prof. Dr. Vladimir Bunic** ([Global Converged Security Board Ltd](https://gcsb.uk), UKPRN `10102888` | EU PIC `859449974`).

The project bridges siloed international and European ICT standards across **IT cybersecurity**, **Operational Technology / Industrial Control Systems (OT/ICS)**, **physical perimeter/access security**, and **Artificial Intelligence (AI) governance** to support automated compliance evidence exchange under:
* **NIS2 Directive** (`EU 2022/2555` — Article 21 all-hazards risk management)
* **Cyber Resilience Act (CRA)** (`EU 2024/2847` — Annex I essential cybersecurity requirements)
* **Digital Operational Resilience Act (DORA)** (`EU 2022/2554`)
* **EU AI Act** (`EU 2024/1689` — Articles 9, 14, 15 & harmonised trustworthiness standards)

---

## 2. Target Standardisation Bodies & Committees

| Domain | International / European SDO & Committee | UK National Mirror / Liaison Channel |
| :--- | :--- | :--- |
| **Information Security & Privacy** | ISO/IEC JTC 1/SC 27 (WG 1 & WG 4), CEN/CLC JTC 13 | BSI `IST/33`, `IST/33/1`, `IST/33/4` |
| **Industrial Automation & OT/ICS** | IEC TC 65 / WG 10 (IEC 62443 series) | BSI `GEL/65/1` |
| **Artificial Intelligence** | ISO/IEC JTC 1/SC 42 (WG 3 & JWG 4), CEN/CLC JTC 21 | BSI `ART/1` |
| **IoT & Semantic Context** | ETSI TC CYBER (EN 303 645), ETSI TC DATA / ISG CIM | Invited Expert / Specialist Liaison |
| **Verifiable Credentials & Privacy** | W3C Credentials CG (CCG) & Data Privacy Vocabularies CG (DPVCG) | W3C Community Group Participant (`vbunic`) |

---

## 3. Repository Structure

```text
opencsf-sdo-harmonisation/
├── ontology/                  # JSON-LD 1.1 & OWL semantic vocabularies (v0.1.0 -> v1.0.0)
│   └── SICT_OC4-1033_Phase1_Baseline_Ontology.jsonld
├── shacl/                     # W3C SHACL validation shapes for machine-verifiable evidence
├── mappings/                  # 50-control cross-walk matrices (CSV, JSON-LD, Turtle)
├── deliverables/              # Public Milestone reports (Deliverables D1–D4)
├── ballot-inputs/             # Public/anonymised SDO technical inputs & resolution logs
├── .zenodo.json               # Zenodo DOI metadata configuration
├── CITATION.cff               # Standard software/dataset citation metadata
└── LICENSE                    # Creative Commons Attribution 4.0 International (CC BY 4.0)
```

---

## 4. Citation & Licensing

* **License:** All ontologies, schemas, and documentation in this repository are licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** unless explicitly noted otherwise.
* **Funding Acknowledgement:** This work is supported by the European Union's Horizon Europe research and innovation programme under the **StandICT.eu 2029** grant agreement (Fellowship Application ID: `SICT_OC4-1033`).
