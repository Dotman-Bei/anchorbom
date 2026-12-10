# BOM compliance sources: CISA, NTIA, NIST (SBOM minimum elements, crypto transition, IoT guidance)

Fetched 2026-12-10. Track 2 category "BOM Compliance Check" says: "evaluates BOM artifacts against NIST, CISA,
and relevant IoT industry standards or best practices." Three judges are NIST staff (see `event.md`).

## 1. 2026 Minimum Elements for a Software Bill of Materials (CISA + partners): the current baseline

- **Read in full** (Chrome) at the joint-publication mirror:
  https://www.cyber.gov.au/publication/2026-minimum-elements-for-a-software-bill-of-materials-sbom (page shows
  "Published 08 Sep 2026"). The CISA page
  https://www.cisa.gov/resources-tools/resources/2025-minimum-elements-software-bill-materials-sbom rendered only
  a sidebar in Chrome (gap G5). Help Net Security (secondary, 2026-07-30) dates CISA's release to 2026-07-29.
- History: the 2025 draft (CISA, 2025-08-22; comments to 2025-10-03) was **replaced** by this 2026 version. It
  "updates and replaces the Minimum Elements for a Software Bill of Materials published by the National
  Telecommunications and Information Administration (NTIA)."
- Authors: CISA with NSA, FBI, ASD's ACSC, Canada's Cyber Centre, NÚKIB, ANSSI, BSI, CERT-In, ACN, METI, NCO
  (Japan), NIS/NCSC and KISA (Korea), NCSC-NL, NCSC-NZ, NASK, NBU.
- Scope (verbatim): "The minimum elements outlined in this document apply to SBOMs for all software, including
  open source software, AI software, and SaaS." And: "Components can include traditional software, firmware, AI
  systems, and SaaS."

### Data fields (17; definitions verbatim)

**SBOM metadata**
| Element | Status vs 2021 | Definition |
|---|---|---|
| SBOM Author | major update | "The name of the entity that creates the SBOM data for the target component." |
| SBOM Author Signature | new | "A digital signature attributable to the SBOM author." |
| SBOM Data Format Name | new | "The name of the data format used to represent the SBOM data." |
| SBOM Data Format Version | new | "Identifier designated by the SBOM data format to specify the version of the data format." ("Versions declared to be deprecated by the organizations maintaining the data format should not be used.") |
| SBOM Generation Context | new | "The relative software lifecycle phase and data available at the time the SBOM author generated the SBOM." (e.g. "before build," "build," "after build"; "binary analysis tools can generate an SBOM 'after build.'") |
| SBOM Timestamp | minor update | "Record of the date and time of the most recent update to the SBOM data." (RFC 9557) |
| SBOM Tool Name | new | "The name of the tool used by the SBOM author to generate or amend the SBOM." |
| SBOM Tool Version | new | "Identifier for the version of the tool identified in the SBOM Tool Name element." |
| SBOM Version | new | "Identifier designated by the SBOM author to specify a change in the SBOM document from a previously identified version or to indicate that it is the first version." |

**Component data**
| Element | Status vs 2021 | Definition |
|---|---|---|
| Component Producer | major update (replaces Supplier Name) | "The name of an entity that creates, defines, and identifies components." "If there is no clear indication of component producer, the SBOM author should explicitly indicate that the component is of unknown provenance" |
| Component Dependency Relationship | minor update | "The relationship between two components, where one component is necessary for the operation of the other." |
| Component Hash Value | new | "The output generated from applying a cryptographic hash algorithm to an executable component artifact." |
| Component Hash Algorithm | new | "The cryptographic algorithm used to compute the Component Hash Value of the software component." ("The algorithm should be approved by a relevant authority, such as NIST.") |
| Component Identifiers | major update | "Identifiers used to identify a component or serve as a look-up key for relevant databases." (CPE, PURL; may include OmniBOR, SWHID) |
| Component License | new | "The identifier(s) for the license(s) under which the software component is available." (SPDX license identifiers preferred) |
| Component Name | minor update | "The name assigned by the component producer to a software component." |
| Component Version | major update | "Identifier used by the component producer to specify a change in a software component from a previously identified version or to indicate that it is the first version." |

### Practices and processes

Accommodation of Updates to SBOM Data (major); **Coverage** (major): "An SBOM should include information for all
components that make up the target software, including transitive dependencies. There is no minimum depth." and
"the recipient of an SBOM should be able to conclude that a newly reported vulnerability does not affect them if
the SBOM does not list the component associated with the vulnerability."; Distribution and Delivery (minor);
**Explicitly Identifying Unknown Information** (major): "the SBOM author should explicitly state whether the
information is unknown to the SBOM author or whether the SBOM author is withholding the information"; Frequency
(minor); Machine-Processable Data (major): "The two data formats currently widely used … are SPDX and
CycloneDX." The 2021 "Access Controls" element is removed.

**Relevance:** the Coverage text is, in effect, the reason to verify a BOM against evidence. A BOM can pass
every field check and still break Coverage. "Generation Context = after build / binary analysis" is the
natural label for a firmware-derived BOM.

## 2. NTIA 2021 Minimum Elements (superseded, still the tool default)

- https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom (HTTP 200, title verified; body
  not re-read this session).
- Still the default profile of `ntia-conformance-checker` (`-c ntia`) and an `sbomqs` profile.

## 3. Other SBOM compliance profiles that tools implement

- **CISA FSCT3**, "Framing Software Component Transparency" 3rd ed. (2024). `ntia-conformance-checker -c
  fsct3-min`; `sbomqs compliance --fsct`.
- **BSI TR-03183-2** (Germany; SBOM part of the CRA-aligned technical guideline). `sbomqs` supports "v2.1.0,
  v2.0 & v1.1"; `ntia-conformance-checker -c bsi`. (BSI URL guessed by us returned 404; find the official link
  before citing; gap.)
- **OpenChain Telco** (`sbomqs compliance --oct`).
- No tool found that checks the **2026** CISA elements by name (as of these READMEs). That gap is an
  opportunity, but verify before claiming it.

## 4. Cryptography rules (for CBOM checks: "deprecated primitive", "weak key size")

| Document | Status (fetched) | URL | Use |
|---|---|---|---|
| NIST SP 800-131A **Rev. 2**, "Transitioning the Use of Cryptographic Algorithms and Key Lengths" | final (March 2019, per search snippet) | https://csrc.nist.gov/pubs/sp/800/131/a/r2/final | Approved, deprecated or disallowed algorithms and key lengths: the citable source for "weak key size" rules. |
| NIST SP 800-131A **Rev. 3** | **initial public draft** (2024-10-21; comments closed 2024-12-04, per search) | https://csrc.nist.gov/pubs/sp/800/131/a/r3/ipd | Proposes retiring SHA-1, 224-bit hashes, ECB for confidentiality, DSA signature generation; 112→128-bit security strength. Cite as a draft. |
| NIST IR 8547, "Transition to Post-Quantum Cryptography Standards" | **final** (PDF at `nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf`, HTTP 200; NIST news item dated 2026-10) | https://csrc.nist.gov/pubs/ir/8547/final | Quantum-vulnerable public-key algorithms deprecated after 2030 and disallowed after 2035 (**secondary sources**; read the PDF's tables before quoting; gap G7). The pipeline repo still lists the draft. |

## 5. NIST IoT guidance (titles verified on CSRC, HTTP 200)

| Doc | Title | URL |
|---|---|---|
| NIST IR 8259A | "IoT Device Cybersecurity Capability Core Baseline" | https://csrc.nist.gov/pubs/ir/8259/a/final |
| NIST IR 8259 Rev. 1 (initial public draft) | "Foundational Cybersecurity Activities for IoT Product Manufacturers" | https://csrc.nist.gov/pubs/ir/8259/r1/ipd |
| NIST IR 8425 | "Profile of the IoT Core Baseline for Consumer IoT Products" | https://csrc.nist.gov/pubs/ir/8425/final |
| NIST SP 800-213 | "IoT Device Cybersecurity Guidance for the Federal Government: Establishing IoT Device Cybersecurity Requirements" | https://csrc.nist.gov/pubs/sp/800/213/final |

Body text of these was **not extracted** this session (gap G8). Before writing the compliance mapping, pull the
specific capabilities that touch BOMs or component inventory (e.g. IR 8259A's device identification and software
update capabilities; IR 8425 is the profile behind the US Cyber Trust Mark; fcc.gov returned 403 to curl). That
mapping is where a NIST judge will look.

## 6. Mandates already listed in the pipeline repo (link-only there)

EO 14028 §4; NIST SP 800-218 (SSDF); OMB M-22-18; FDA §524B premarket cybersecurity (SBOM for connected medical
devices); EU CRA, Regulation (EU) 2024/2847 (SBOM in Annex I Part II; obligations phase in through 2027); OMB
M-23-02 and NSM-10 (cryptographic inventory, i.e. CBOM); EU AI Act, Regulation (EU) 2024/1689, Annex IV (AI-BOM
adjacent). Source: `../sources/safeiot-supply-chain-pipeline-docs.md`.

## AI-BOM compliance

No mandatory AI-BOM minimum-elements document was found. The 2026 CISA elements say AI software "may require
additional elements" and declares those "out of scope for this document". Government AI-BOM guidance beyond this was not searched (gap
G9). Research on AI-BOM completeness is in `../prior-art.md`.
