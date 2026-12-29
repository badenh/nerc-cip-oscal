# NERC CIP in OSCAL Format

_Last updated: 2026-12-29_

## Introduction

The **NERC Critical Infrastructure Protection (CIP) Reliability Standards**
are the mandatory cyber and physical security requirements for the North
American bulk electric system, developed and maintained by the
[North American Electric Reliability Corporation (NERC)](https://www.nerc.com/)
and approved by the U.S. Federal Energy Regulatory Commission (FERC) and
Canadian provincial authorities.

The authoritative source for the NERC CIP standards is:

https://www.nerc.com/standards/reliability-standards/cip

The [Open Security Controls Assessment Language (OSCAL)](https://pages.nist.gov/OSCAL/)
is a standardized machine-readable format developed by NIST to enable
automation of risk management and compliance workflows based on security
controls and functional requirements. OSCAL is used to represent
frameworks such as FedRAMP, NIST SP 800-53, ISO 27001, PCI DSS, SOC 2,
and others.

NERC does not publish an OSCAL version of the CIP standards. They publish
the framework as a PDF per standard, plus supporting Implementation Plans
and Reliability Standard Audit Worksheets (RSAWs).

This repository provides an OSCAL 1.1.2 representation of the NERC CIP
standards currently listed on the NERC CIP Standards page, generated
deterministically (no LLM, no hand-editing) by the companion repository
[nerc-cip-oscal-builder](https://github.com/badenh/nerc-cip-oscal-builder).

## Scope

Only standards currently listed on the NERC CIP Standards page are
included. In status terms:

- **Mandatory Subject to Enforcement** — 13 standards (CIP-002 through
  CIP-014 at their presently-enforced versions)
- **Subject to Future Enforcement** — 16 standards (upcoming versions
  not yet in force, including CIP-015)

Retired or lifecycled-out CIP versions are **not** included. They are
not published on the NERC CIP Standards page and this project does not
backtrack beyond the authoritative current listing. If a future
authoritative source for retired standards becomes available, a retired
baseline will be added.

## Contents

```
catalogs/   29 OSCAL catalogs — one per CIP standard
profiles/   32 OSCAL profiles:
            - 29 per-standard profiles (profile-cip-xxx-y.json)
            - profile-cip-enforced.json  (union of 13 enforced standards)
            - profile-cip-future.json    (union of 16 future-enforced standards)
            - profile-cip-all.json       (union of all 29)
resolved/   32 resolved profile catalogs (profile resolution applied)
MANIFEST.json   provenance: builder commit, source PDF SHA256s, file sizes
```

### What's in each catalog

Each per-standard catalog contains:

- One OSCAL group for the standard, with a Purpose part and Status/
  Effective-date metadata
- One OSCAL control per requirement (R1, R2, ...) with
  `violation-risk-factor` and `time-horizon` properties
- Requirement parts (R1.1, R1.1.1, ...) and Measures (M1, M2, ...)
- For standards with content-bearing attachments, additional
  structured controls:
    - **CIP-002**: sibling group `cip-002-N-criteria` with High/Medium/
      Low impact rating criteria (23 criteria total)
    - **CIP-003**: child controls under R2, one per Required Section of
      Attachment 1; Attachment 2 evidence examples attached as
      `assessment-objective` parts
    - **CIP-010**: child controls under R4, one per Required Section of
      Attachment 1 (TCA & Removable Media)
    - **CIP-014-4**: sibling group `cip-014-4-applicability` with
      Attachment 1 Applicability Criteria
- Back-matter resources linking to the source NERC PDF, implementation
  plan, RSAW, and compliance guidance, each identified by SHA256

### Resolved catalogs

`resolved/` contains profile-resolution output. These are consolidated
catalogs produced by applying each profile's imports (all currently use
`include-all` + `merge: as-is`). Use these when a downstream tool
expects a single catalog rather than a profile + imports chain.

Three union resolved catalogs are published:

- `resolved-cip-enforced.json` — 14 groups / 49 controls
- `resolved-cip-future.json`   — 19 groups / 68 controls
- `resolved-cip-all.json`      — 33 groups / 117 controls

## Validation

Every file in this repository validates against the NIST OSCAL 1.1.2
JSON schemas. The builder's CI runs validation on every push.

To re-validate locally:

```bash
pip install jsonschema
curl -sL -o oscal_catalog_schema.json \
  https://github.com/usnistgov/OSCAL/releases/download/v1.1.2/oscal_catalog_schema.json
curl -sL -o oscal_profile_schema.json \
  https://github.com/usnistgov/OSCAL/releases/download/v1.1.2/oscal_profile_schema.json
# then run a JSON Schema validator over catalogs/, resolved/, profiles/
```

For end-to-end OSCAL tooling, see
[compliance-trestle](https://github.com/IBM/compliance-trestle) or
[oscal-cli](https://github.com/metaschema-framework/oscal-cli).

## Usage

```python
import json

catalog = json.load(open("catalogs/catalog-cip-005-8.json"))
for group in catalog["catalog"]["groups"]:
    for control in group.get("controls", []):
        print(control["id"], control["title"])
```

```bash
# with trestle (requires a trestle workspace):
trestle validate -f catalogs/catalog-cip-005-8.json
```

## Provenance

`MANIFEST.json` records for each build:

- The builder repository commit SHA used to produce the artifacts
- The generation timestamp
- For each source PDF: URL and SHA256
- For each emitted file: SHA256 and size

If you need to reproduce or audit a given publication of this
repository, the builder commit + manifest together pin the exact
inputs and outputs.

## Known limitations

- **CIP-003 Attachments 1 & 2**: Attachment 1 (Required Sections for
  low-impact Cyber Security Plans) is emitted as sub-controls under R2
  of each CIP-003 version. Attachment 2 (Evidence Examples) prose is
  attached but its bullet lists are not individually enumerated.
- **CIP-014-3 Applicability Criteria**: inlined in A.4.1.1 of the PDF
  (not a separate Attachment). Not emitted as a dedicated applicability
  control. CIP-014-4 is emitted normally.
- **CIP-011-3 / CIP-011-4.1**: NERC's PDF labels the Compliance section
  "B. Compliance" instead of "C.". Parser tolerates this; requirements
  and measures extract cleanly.
- **Violation Severity Levels (VSLs)**: not emitted as OSCAL controls.
  They encode compliance-penalty schedules rather than security
  requirements.

## Companion repository

Source code, parser, and build pipeline:
https://github.com/badenh/nerc-cip-oscal-builder

## License

See [LICENSE](LICENSE). Code is MIT-licensed; the underlying NERC CIP
Reliability Standards are the intellectual property of NERC and remain
subject to NERC's terms of use.
