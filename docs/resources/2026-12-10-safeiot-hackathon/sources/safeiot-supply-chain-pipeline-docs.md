########## README.md
# SafeIoT Supply Chain Pipeline

Part of the **[SafeIoT Center](https://safe-iot.com/)** — the NSF-funded Center for Security and Privacy Assurance and Conformance in IoT Standards and Systems (supported by NSF, UIUC, UNC Charlotte, and Indiana University).

Consumers increasingly rely on IoT products for home safety, health, and everyday convenience, yet popular IoT standards and their implementations lack holistic, rigorous security and privacy verification. SafeIoT addresses this gap with a community-driven, open-source CI/CD infrastructure that continuously verifies IoT standards and vendor implementations.

The SafeIoT pipeline is organized into two complementary tracks, each with its own repository:

- **Track 1 — IoT Vulnerability Detection** — [safeiot-vuln-pipeline](https://github.com/systemsecurity-uiuc/safeiot-vuln-pipeline)
- **Track 2 — IoT SBOM, CBOM, and AI-BOM Verification** — **safeiot-supply-chain-pipeline** (this repository)

---

## Track 2 — IoT SBOM, CBOM, and AI-BOM Verification

Tools that check whether an IoT product's Software, Cryptographic, and AI Bills of Materials are complete, consistent, and supported by technical evidence from the artifacts they describe.

The repository is organized by the stages a verification run passes through, so that each tool's analysis object, preparation, analysis, and results sit in the part of the pipeline they belong to.

## Repository Structure

The four numbered directories are the stages of a verification run. Inside each one,
every tool has a subdirectory named after itself, so a tool's contribution appears in the
stages it actually uses. `pipeline_harness/` is what ties a tool's stages back together
into something runnable.

```
safeiot-supply-chain-pipeline/
├── 1_analysis_object/       # What gets analyzed
│   ├── general/             #   Shared: BOM format specs (CycloneDX, SPDX) and mandates (NTIA, EO 14028, CRA)
│   └── <tool-name>/         #   Objects specific to one tool
├── 2_preprocess/            # Dependency resolution, unpacking, normalization
│   └── <tool-name>/
├── 3_security_analysis/     # The verification logic itself
│   └── <tool-name>/
├── 4_analysis_output/       # Reports, findings, evidence
│   └── <tool-name>/
└── pipeline_harness/        # Per-tool end-to-end flow description and entry point
    └── <tool-name>/
```

The example tool is [JBomAudit](pipeline_harness/jbomaudit/README.md); start at its
harness README to see how one tool spans the stages.

---

## Getting Started

### Prerequisites

- Python 3.9+
- Git

### Clone and Setup

```bash
git clone https://github.com/systemsecurity-uiuc/safeiot-supply-chain-pipeline.git
cd safeiot-supply-chain-pipeline
```

Each tool manages its own dependencies. Pick a tool in
[`pipeline_harness/`](pipeline_harness/) and follow its README — it lists the
prerequisites and the single command that runs the tool end to end. Currently that is
just [JBomAudit](pipeline_harness/jbomaudit/README.md); more tools will land here over
time.

---

## Contribution Guidelines

Tools reach this pipeline through the [SafeIoT Hackathon](https://safe-iot.com/#hackathon)
and through course projects built on it. A contribution is a **tool**, and a tool is
described by where its parts sit in the four stages.

### How to contribute

1. **Fork** this repository and create a branch for your tool.
2. **Pick a name** for your tool. It becomes your subdirectory name in every stage. You only ever
   add files under directories named after your tool, so contributions do not collide.
3. **Add your content stage by stage**, under `<stage>/<your-tool>/`:

   | Stage | What goes here |
   |---|---|
   | `1_analysis_object/` | The BOM documents, JARs, firmware, container images, or model files your tool analyzes — or instructions for obtaining them |
   | `2_preprocess/` | Dependency resolution, unpacking, extraction, normalization |
   | `3_security_analysis/` | The verification, compliance checks, or risk analysis |
   | `4_analysis_output/` | One representative example run: report, findings, logs, evidence |

4. **Add a harness** at `pipeline_harness/<your-tool>/` containing a README that
   describes the flow and a runnable entry point that takes a clean checkout to a result.
5. **Open a pull request** against `main`.

### What is expected

- **Every stage directory you use gets a README.** One or two paragraphs: what this stage
  does for your tool, what it consumes, what it produces.
- **Skip the stages that do not apply.** Plenty of tools have no meaningful preprocessing
  step, and some have no analysis object that can be checked in. Add a short README in
  that stage's directory saying it does not apply and why.
- **The harness must run.** A script, a Makefile, or a documented sequence of commands —
  whatever form fits your tool, as long as someone else can go from a fresh clone to a
  result by following it. This doubles as the reproducibility instruction your project
  report needs.
- **Commit one example output.** Someone should be able to see what your tool produces
  without setting it up.
- **Keep large artifacts out of git.** Firmware images, container images, and build output
  belong behind a fetch script or a manifest, with the downloads gitignored.

### What is not required

There is no plugin interface to implement, no base class to subclass, and no shared
output format. Write your tool in whatever language and with whatever dependencies it
needs. What you follow is the structure: the stages, the naming, and a working entry point.

If your tool needs an analysis object or reference material that other tools could reuse
— a BOM format schema, a regulation, a benchmark corpus — put it in
[`1_analysis_object/general/`](1_analysis_object/general/) rather than under your own
tool directory.

########## 1_analysis_object/README.md
# Stage 1 — Analysis Object

What a tool analyzes: the BOM artifacts and the software they claim to describe —
CycloneDX or SPDX documents, JARs, firmware images, container images, model files — plus
the standards and mandates a compliance check evaluates them against.

Each tool gets a subdirectory named after the tool. Objects that more than one tool can
reuse live in [`general/`](general/) instead of being duplicated per tool.

```
1_analysis_object/
├── general/          # Objects and reference material shared across tools
└── <tool-name>/      # Objects specific to one tool
```

Large binaries should not be committed. Provide a fetch script, a manifest, or
instructions for obtaining the object, and keep the downloads out of git. The JBomAudit samples are an exception: they are small JARs, committed so the tool has
something to run against out of the box.

If a tool has no analysis object that can be checked in, describe what the object
actually is and how it comes into existence.

########## 1_analysis_object/general/README.md
# Shared Analysis Objects

Material that is not tied to a single tool. Anything here is expected to be useful to
more than one tool in the pipeline, so it is maintained once and reused.

| Directory | Contents |
|---|---|
| [`specifications/`](specifications/) | The technical BOM formats — CycloneDX, SPDX, and related schemas — that describe how a BOM is written |
| [`regulations/`](regulations/) | The legal and policy mandates behind those BOMs — NTIA minimum elements, EO 14028, the EU CRA, and others |

`specifications/` describes what a valid BOM looks like; `regulations/` describes what a
vendor is required to produce and disclose. A compliance check usually needs both: the format
to parse against, and the mandate to judge against.

If your tool needs an object that another tool could plausibly reuse, add it here rather
than under your own tool directory, and say in your tool's stage-1 README that you depend
on it.

########## 1_analysis_object/general/regulations/README.md
# SBOM / CBOM / AI-BOM Regulations & Policy

This directory tracks the legal and policy mandates that require producing, disclosing, or verifying Bills of Materials — as opposed to [specifications/](../specifications/), which covers the technical *formats* (CycloneDX, SPDX, etc.) those BOMs are encoded in. Understanding this side matters for the pipeline because tools like JBomAudit ultimately serve **compliance** with these mandates, not just format correctness.

> **Note:** This is a fast-moving policy area (especially AI regulation); entries below reflect our best understanding at time of writing and should be re-verified before being cited. Link-only for now — no documents vendored.

---

## SBOM

- [NTIA — Minimum Elements for a Software Bill of Materials (SBOM)](https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom) (2021) — defines the baseline fields (supplier, component name, version, dependency relationships, etc.) a conformant SBOM must contain; the reference most SBOM tooling (including JBomAudit) is implicitly validated against
- [Executive Order 14028 — Improving the Nation's Cybersecurity](https://www.federalregister.gov/documents/2021/05/17/2021-10460/improving-the-nations-cybersecurity) (2021), §4 — directs NIST/NTIA to define SBOM requirements for software sold to the US federal government
- [NIST SP 800-218 — Secure Software Development Framework (SSDF)](https://csrc.nist.gov/pubs/sp/800/218/final) — practices referenced by EO 14028 self-attestation, includes SBOM production as a recommended practice
- [OMB M-22-18 — Enhancing the Security of the Software Supply Chain](https://www.whitehouse.gov/wp-content/uploads/2022/09/M-22-18.pdf) (2022) — requires federal agencies to collect self-attestations (and SBOMs on request) from software vendors
- [FDA — Cybersecurity in Medical Devices (Section 524B, FD&C Act)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/cybersecurity-medical-devices-quality-system-considerations-and-content-premarket-submissions) (2023) — mandates SBOM as part of premarket submissions for connected medical devices; directly relevant to IoT medical devices
- [EU Cyber Resilience Act (CRA) — Regulation (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj) — requires SBOM (Annex I, Part II) for "products with digital elements" sold in the EU, explicitly covering consumer IoT; obligations phase in through 2027
- [CISA — SBOM Resources](https://www.cisa.gov/sbom) — ongoing US government clearinghouse for SBOM tooling, use cases, and guidance updates

## CBOM

- [OMB M-23-02 — Migrating to Post-Quantum Cryptography](https://www.whitehouse.gov/wp-content/uploads/2022/11/M-23-02-M-Memo-on-Migrating-to-Post-Quantum-Cryptography.pdf) (2022) — requires federal agencies to inventory cryptographic systems, i.e. produce a CBOM, as the first step of PQC migration
- [National Security Memorandum 10 (NSM-10)](https://www.whitehouse.gov/briefing-room/statements-releases/2022/05/04/national-security-memorandum-on-promoting-united-states-leadership-in-quantum-computing-while-mitigating-risks-to-vulnerable-cryptographic-systems/) (2022) — the underlying directive behind M-23-02's cryptographic inventory requirement

## AI-BOM

- [EU AI Act — Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), Annex IV — technical documentation requirements for high-risk AI systems (training data, model architecture, dependencies) that an AI-BOM would help satisfy
- _US AI policy is currently in flux (EO 14110 was rescinded and replaced by EO 14179 in early 2025); no stable US federal AI-BOM mandate exists yet as of this writing — re-check before relying on this._

### Update Instructions

New entries go under the matching BOM-type section — real title, official link, one line on what it requires re: BOMs. This area moves fast (AI policy especially), so call out anything that's likely to be stale soon, the way the AI-BOM note above does.

########## 1_analysis_object/general/specifications/README.md
# SBOM / CBOM / AI-BOM Specifications

This directory contains static specification documents and format references for Bill-of-Materials standards relevant to IoT supply-chain verification: **SBOM**, **CBOM**, and **AI-BOM**. See [regulations/](../regulations/) for the legal/policy mandates that require producing or consuming these BOMs — this directory is only about the technical formats.

> **Note:** These are currently link-only entries (no PDFs vendored yet). When a document is actually downloaded, place it under the matching subdirectory (`specifications/sbom/`, `specifications/cbom/`, `specifications/ai-bom/`) and update the Contents list below.

---

## SBOM (Software Bill of Materials)

The primary focus of the supply-chain pipeline's current verification efforts, and what [JBomAudit](../../../pipeline_harness/jbomaudit/) evaluates.

### Contents

- [CycloneDX Specification](https://cyclonedx.org/specification/overview/) — OWASP-maintained BOM standard (JSON/XML/Protobuf); current version 1.6
- [SPDX Specification](https://spdx.dev/use/specifications/) — Linux Foundation / ISO 5962-standardized BOM format; current version 3.0
- [SWID Tags — ISO/IEC 19770-2](https://www.iso.org/standard/65666.html) — software identification tagging standard referenced by NTIA as an acceptable SBOM format

---

## CBOM (Cryptographic Bill of Materials)

Inventories the cryptographic assets (algorithms, keys, certificates, protocols) used by a piece of software — increasingly important for post-quantum cryptography (PQC) migration planning.

### Contents

- [CycloneDX CBOM](https://cyclonedx.org/capabilities/cbom/) — cryptographic-asset component type added in CycloneDX 1.6, originating from IBM Research's CBOM proposal
- [NIST IR 8547 (Draft) — Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/ipd) — background on why cryptographic inventories (i.e., CBOMs) are needed for PQC migration

---

## AI-BOM (AI/ML Bill of Materials)

Inventories the models, datasets, and dependencies that make up an AI/ML component — relevant as IoT devices increasingly embed on-device ML models.

### Contents

- [CycloneDX ML-BOM](https://cyclonedx.org/capabilities/mlbom/) — AI/ML component profile in CycloneDX 1.5+ (model cards, datasets, training pipeline)
- [SPDX AI Profile](https://spdx.github.io/spdx-spec/v3.0.1/model/AI/) — AI/dataset metadata profile added in SPDX 3.0

### Update Instructions

1. Download the latest specification from the upstream source linked above.
2. Place the file(s) under `specifications/<sbom|cbom|ai-bom>/`.
3. Update the Contents list for that section.
4. Commit with a message referencing the spec version.

########## 1_analysis_object/jbomaudit/README.md
# JBomAudit — Analysis Object

`samples/` holds ten `(SBOM, JAR)` pairs, each laid out as
`<groupId>/<artifactId>/<version>/` with one JAR and one `*-cyclonedx.json` beside it.
The SBOM is the claim; the JAR is the evidence the claim is checked against.

Five come from the paper's artifact-evaluation set. Five were added here: two more real-world
dependency mismatches and a spread of clean baselines, so a run shows both a populated finding
and a clean result.

| Sample | Source | Expected result |
|---|---|---|
| `org.opendaylight.aaa/aaa-cli-jar/0.15.2` | paper's artifact-evaluation set | 12 missing direct deps |
| `com.hack23.sonar/sonar-cloudformation-plugin/3.0.11` | paper's artifact-evaluation set | 13 missing + 5 incorrect direct deps |
| `dev.iabudiab/dependency-track-maven-plugin/2.4.1` | paper's artifact-evaluation set | 3 incorrect direct deps |
| `gov.nist.secauto.oscal/liboscal-java/3.0.3` | paper's artifact-evaluation set | 1 incorrect direct dep |
| `org.apache.hbase/hbase-examples/2.5.3` | paper §VII case study (falsely-listed `zookeeper`) | 1 missing, 2 incorrect direct, 6 incorrect transitive, 21 incorrect transitive-relationship |
| `commons-io/commons-io/2.16.1` | added, clean baseline | clean |
| `org.apache.commons/commons-lang3/3.14.0` | added, clean baseline | clean |
| `org.apache.commons/commons-text/1.12.0` | added, clean baseline | clean |
| `commons-codec/commons-codec/1.17.1` | added, clean baseline | clean |
| `commons-validator/commons-validator/1.9.0` | added, clean baseline with real transitive deps | clean |

The paper's other §VII case study, `flight-sql-jdbc-driver` (missing `logback`), is not
included — it is a 35 MB shaded JAR, too large to vendor for a demo sample.

The BOM format these documents follow is CycloneDX; see
[`../general/specifications/`](../general/specifications/README.md).

## Using your own artifacts

The layout, not the location, is what matters. Any directory of
`<groupId>/<artifactId>/<version>/` subdirectories works:

```bash
python3 main.py --samples_dir /path/to/your/sboms
```

########## 2_preprocess/jbomaudit/README.md
# JBomAudit — Preprocess

Before anything can be compared, JBomAudit has to know two things: what the SBOM *claims*
the dependency tree is, and what packages are *actually* inside the JARs. Building both is
this stage.

The code lives in
[`3_security_analysis/jbomaudit/`](../../3_security_analysis/jbomaudit/README.md): these
modules import each other and share a working directory with the analysis. The steps below run
as the first half of `main.py`.

**Resolving and downloading dependencies** — `crawl_deps.py`, with
`utils_tool/transitive_download.py` and `utils_tool/construct_transitive_deps.py`, walks
the dependency tree declared in the SBOM and fetches each artifact from Maven Central,
pausing briefly between new downloads.

**Extracting package tags** — `generate_jar_pkg_tags.py` opens each JAR and records which
Java packages it actually contains; `add_jar_to_pkg_dic.py` folds those into the lookup
dictionary the analysis queries.

Both write into `metaDB/` under the analysis directory, which is gitignored and shared
across samples in a run — a dependency that appears in several SBOMs is fetched once.
Runtime therefore scales with the number of *distinct* dependencies, and the first run
against a new sample set is much slower than later ones.

The `jarpkginfo` package that does the JAR inspection is vendored at
`3_security_analysis/jbomaudit/vendor/jarpkginfo/` and installed from a local path in
`requirements.txt`, because the upstream `git+https://` URL 404s.

The end-to-end command that runs this stage together with the rest is in
[`pipeline_harness/jbomaudit/`](../../pipeline_harness/jbomaudit/README.md).

########## 3_security_analysis/jbomaudit/README.md
# JBomAudit — Security Analysis

Vendored from [`code-genome/jbomaudit`](https://github.com/code-genome/jbomaudit)
(Apache-2.0), the artifact for the NDSS 2025 paper "JBomAudit: Assessing the Landscape,
Compliance, and Security Implications of Java SBOMs."

JBomAudit evaluates whether a Java SBOM is complete and accurate. It takes the dependency
tree the SBOM declares, takes the packages actually present in the JAR and its resolved
dependencies, and reports where the two disagree. Findings fall into six types: **M1–M3**
for dependencies the SBOM should have declared and did not, and **N1–N3** for
dependencies it declared that are not really there, each split across direct, transitive,
and relationship levels.

## Comparison modes

`-m global` (default) checks the SBOM tree as a whole: a package used by the project but
absent from every level of the tree is missing outright, which is the more serious case.
`-m layer` checks that dependencies are declared at the *right* level — a directly used
package that only appears further down the tree is reported as a missing direct
dependency.

## Files

| File | Purpose |
|---|---|
| `main.py` | Entry point; orchestrates preprocessing and analysis, single-sample or batch |
| `crawl_deps.py` | Resolves and downloads declared dependencies (stage 2) |
| `generate_jar_pkg_tags.py`, `add_jar_to_pkg_dic.py` | Extract package inventories from JARs (stage 2) |
| `analyze_inconsistency.py` | Compares declared against actual and classifies discrepancies |
| `compliance_check.py` | Drives the checks and assembles the report |
| `utils_tool/` | Dependency-tree construction, downloads, shared helpers |
| `vendor/jarpkginfo/` | Vendored IBM Research package-inspection library |

`metaDB/` and `results/` are created at run time and gitignored.

## Running

Use the harness rather than calling this directly, so that samples and output resolve to
their stage directories:

```bash
./pipeline_harness/jbomaudit/run.sh
```

A finding flagged `Undetermined` means the tool could not decide on its own and manual
verification is needed — either a dynamically loaded dependency it could not resolve, or
an artifact it could not retrieve.

########## 4_analysis_output/jbomaudit/README.md
# JBomAudit — Analysis Output

A run produces output in two forms.

**A console table**, one row per finding type, with the counts for each sample and a
consolidated summary at the end of a batch run. A count shown as `Undetermined` means the
tool could not decide by itself: either a dynamically loaded dependency it could not
resolve, or an artifact it could not retrieve from Maven Central. Those rows need manual
verification and should not be read as either a pass or a finding.

**A JSON report** per sample, written to
`3_security_analysis/jbomaudit/results/audit_results/<groupId>/<artifactId>/<version>/compliance_result.json`.
That directory is gitignored, since it is regenerated on every run.

The report is keyed by the six finding types:

| Key | Meaning |
|---|---|
| `M1:Missing Direct Dependency` | Used directly by the project, declared nowhere in the SBOM |
| `M2:Missing Transitive Dependency` | Pulled in transitively, absent from the SBOM |
| `M3: Missing Transitive Relationship` | Present in the SBOM, but an edge in the dependency graph is not recorded |
| `N1:Incorrect Direct Dependency` | Declared as a direct dependency, not actually used |
| `N2:Incorrect Transitive Dependency` | Declared transitively, not actually present |
| `N3:Incorrect Transitive Relationship` | A declared edge that does not exist |

Each entry carries the validated findings plus the cases the tool could not settle
(`uncollected_first_level`, `unresolved_first_level`), and the `proof` field records the
binary evidence a finding was drawn from.

## Committed example

`example_run/com.hack23.sonar/sonar-cloudformation-plugin/3.0.11/compliance_result.json`
is a report for one of the samples in
[stage 1](../../1_analysis_object/jbomaudit/README.md) — the one with both missing and
incorrect direct dependencies, so it shows a populated finding alongside the types that came
back empty.

It was produced by the upstream JBomAudit artifact run against this sample, not by a run of
this repository.

########## pipeline_harness/README.md
# Pipeline Harness

One subdirectory per tool, holding the description of how that tool's four stages fit
together and the entry point that runs them end to end.

```
pipeline_harness/
└── <tool-name>/
    ├── README.md    # The flow: what runs, in what order, what comes out
    └── run.sh       # A single command that executes the flow
```

Every tool needs a runnable entry point here — a script, a Makefile, or a documented
sequence of commands — that takes a reader from a clean checkout to a result in
[`4_analysis_output/`](../4_analysis_output/).

This doubles as the reproducibility instruction your project report needs.

########## pipeline_harness/jbomaudit/README.md
# JBomAudit — Pipeline Harness

**JBomAudit** evaluates the completeness and accuracy of Java SBOMs. It analyzes an SBOM
alongside the JAR it describes and reports the discrepancies, split into dependencies the
SBOM should have declared and did not, and dependencies it declared that are not really
there.

Vendored from [`code-genome/jbomaudit`](https://github.com/code-genome/jbomaudit)
(Apache-2.0), the artifact for the NDSS 2025 paper [JBomAudit: Assessing the Landscape,
Compliance, and Security Implications of Java SBOMs](https://www.ndss-symposium.org/ndss-paper/jbomaudit-assessing-the-landscape-compliance-and-security-implications-of-java-sboms/).

## Flow

| Stage | What happens |
|---|---|
| [1 — Analysis object](../../1_analysis_object/jbomaudit/README.md) | Ten `(SBOM, JAR)` pairs laid out as `<groupId>/<artifactId>/<version>/` |
| [2 — Preprocess](../../2_preprocess/jbomaudit/README.md) | Resolves and downloads declared dependencies from Maven Central, then extracts package inventories from every JAR |
| [3 — Security analysis](../../3_security_analysis/jbomaudit/README.md) | Compares declared against actual and classifies findings into the six M/N types |
| [4 — Analysis output](../../4_analysis_output/jbomaudit/README.md) | Console summary table plus a per-sample `compliance_result.json` |

Stages 2 and 3 run in one invocation of `main.py`: the analysis queries the package
dictionary the preprocessing builds, and both share the same working directory.

## Prerequisites

- Python 3.9+
- Network access to Maven Central — the first run downloads every dependency the sample
  SBOMs declare

## Running

From the repository root:

```bash
./pipeline_harness/jbomaudit/run.sh
```

This creates a virtual environment, installs dependencies including the vendored
`jarpkginfo`, and audits every sample in
[`1_analysis_object/jbomaudit/samples/`](../../1_analysis_object/jbomaudit/samples/),
finishing with a consolidated summary table.

To audit one pair instead of the whole set, or to point at your own artifacts:

```bash
cd 3_security_analysis/jbomaudit
source venv/bin/activate

python3 main.py --sbom_path <path/to/example-cyclonedx.json> --jar_path <path/to/example.jar>
python3 main.py --samples_dir /path/to/your/sboms
python3 main.py -m layer --samples_dir ../../1_analysis_object/jbomaudit/samples
```

`-m global` (the default) reports packages absent from the SBOM entirely; `-m layer`
reports packages declared at the wrong level of the tree.

**On runtime.** The first run against a new sample set is slow — it downloads every
distinct dependency referenced by the SBOMs, with a pause between fetches. Downloads are
cached in `metaDB/` and shared across samples, so later runs are much faster. A sample
that fails, typically because a dependency has disappeared from Maven Central, is
reported inline without aborting the batch.

## Paper

Yue Xiao, Dhilung Kirat, Douglas Lee Schales, Jiyong Jang, Luyi Xing, Xiaojing Liao.
[*JBomAudit: Assessing the Landscape, Compliance, and Security Implications of Java SBOMs*](https://www.ndss-symposium.org/ndss-paper/jbomaudit-assessing-the-landscape-compliance-and-security-implications-of-java-sboms/).
Network and Distributed System Security Symposium (NDSS), 2025.

```bibtex
@inproceedings{jbomaudit,
  title={JBomAudit: Assessing the Landscape, Compliance, and Security Implications of Java SBOMs},
  author={Yue Xiao and Dhilung Kirat and Douglas Lee Schales and Jiyong Jang and Luyi Xing and Xiaojing Liao},
  booktitle={Proceeding of the ISOC Network and Distributed System Security Symposium (NDSS)},
  year={2025}
}
```

########## pipeline_harness/jbomaudit/run.sh
#!/usr/bin/env bash
#
# JBomAudit — end-to-end run.
#
# Drives stages 2 (preprocess) and 3 (security analysis) in a single invocation of
# main.py, against the samples in stage 1. Reports land under the analysis directory's
# results/ (gitignored); see 4_analysis_output/jbomaudit/ for a committed example.
#
# Usage: ./pipeline_harness/jbomaudit/run.sh [args passed to main.py]
#        default: --samples_dir <stage 1 samples>

set -euo pipefail

REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
ANALYSIS_DIR="$REPO_ROOT/3_security_analysis/jbomaudit"
SAMPLES_DIR="$REPO_ROOT/1_analysis_object/jbomaudit/samples"

cd "$ANALYSIS_DIR"

if [ ! -d venv ]; then
  echo "==> Creating virtual environment"
  python3 -m venv venv
fi
# shellcheck disable=SC1091
source venv/bin/activate

echo "==> Installing dependencies (includes the vendored jarpkginfo)"
python3 -m pip install --quiet --upgrade pip
python3 -m pip install --quiet -r requirements.txt

if [ "$#" -gt 0 ]; then
  echo "==> Running JBomAudit (stages 2 and 3): $*"
  python3 main.py "$@"
else
  echo "==> Running JBomAudit (stages 2 and 3) over all stage-1 samples"
  echo "    First run downloads every declared dependency from Maven Central; this is slow."
  python3 main.py --samples_dir "$SAMPLES_DIR"
fi

echo "==> Reports written to 3_security_analysis/jbomaudit/results/audit_results/"

########## 3_security_analysis/jbomaudit/requirements.txt
./vendor/jarpkginfo  # code-genome/jarpkginfo, vendored locally since the git+https URL 404s
beautifulsoup4==4.12.3
certifi==2024.8.30
charset-normalizer==3.3.2
contourpy==1.3.0
cycler==0.12.1
et-xmlfile==1.1.0
fonttools==4.54.1
idna==3.10
kiwisolver==1.4.7
matplotlib==3.9.2
networkx==3.3
numpy==2.1.1
openpyxl==3.1.5
packaging==24.1
pandas==2.2.3
pillow==10.4.0
pyparsing==3.1.4
python-dateutil==2.9.0.post0
pytz==2024.2
requests==2.32.3
seaborn==0.13.2
six==1.16.0
soupsieve==2.6
tabulate==0.9.0
tqdm==4.66.5
tzdata==2024.2
urllib3==2.2.3
xmltodict==0.13.0

