# SafeIoT CI/CD pipeline: how an outside tool plugs in

Fetched 2026-12-10 via `gh api` (public repos, no auth needed). Full README captures:
`../sources/safeiot-supply-chain-pipeline-docs.md` (Track 2) and `../sources/safeiot-vuln-pipeline-docs.md` (Track 1).

## The key fact

The kickoff named `safeiot-vuln-pipeline`, but that is the **Track 1** repo. Its README says:

> "The SafeIoT pipeline is organized into two complementary tracks, each with its own repository:
> Track 1 — IoT Vulnerability Detection — safeiot-vuln-pipeline (this repository)
> Track 2 — IoT SBOM, CBOM, and AI-BOM Verification — safeiot-supply-chain-pipeline"

**Track 2 target:** https://github.com/systemsecurity-uiuc/safeiot-supply-chain-pipeline

| Repo | Licence | Created | Last push | Description |
|---|---|---|---|---|
| `systemsecurity-uiuc/safeiot-supply-chain-pipeline` | MIT | 2026-07-10 | 2026-08-31 | "For IoT supply-chain BOM verification CI/CD pipeline." |
| `systemsecurity-uiuc/safeiot-vuln-pipeline` | MIT | 2026-03-27 | 2026-08-31 | "For IoT vulnerability detection and analysis CI/CD pipeline." |

## Integration model (Track 2 repo, verbatim)

> "A contribution is a **tool**, and a tool is described by where its parts sit in the four stages."

Layout:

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

How to contribute (verbatim steps):
1. "**Fork** this repository and create a branch for your tool."
2. "**Pick a name** for your tool. It becomes your subdirectory name in every stage. You only ever add files
   under directories named after your tool, so contributions do not collide."
3. "**Add your content stage by stage**, under `<stage>/<your-tool>/`" with this mapping:
   `1_analysis_object/`: "The BOM documents, JARs, firmware, container images, or model files your tool
   analyzes — or instructions for obtaining them"; `2_preprocess/`: "Dependency resolution, unpacking,
   extraction, normalization"; `3_security_analysis/`: "The verification, compliance checks, or risk analysis";
   `4_analysis_output/`: "One representative example run: report, findings, logs, evidence".
4. "**Add a harness** at `pipeline_harness/<your-tool>/` containing a README that describes the flow and a
   runnable entry point that takes a clean checkout to a result."
5. "**Open a pull request** against `main`."

What is expected (verbatim):
- "**Every stage directory you use gets a README.** One or two paragraphs: what this stage does for your tool,
  what it consumes, what it produces."
- "**Skip the stages that do not apply.** … Add a short README in that stage's directory saying it does not
  apply and why."
- "**The harness must run.** A script, a Makefile, or a documented sequence of commands … This doubles as the
  reproducibility instruction your project report needs."
- "**Commit one example output.**"
- "**Keep large artifacts out of git.** Firmware images, container images, and build output belong behind a
  fetch script or a manifest, with the downloads gitignored."

What is **not** required (verbatim): "There is no plugin interface to implement, no base class to subclass, and
no shared output format. Write your tool in whatever language and with whatever dependencies it needs. What you
follow is the structure: the stages, the naming, and a working entry point."

Shared material: "If your tool needs an analysis object or reference material that other tools could reuse — a
BOM format schema, a regulation, a benchmark corpus — put it in `1_analysis_object/general/`".

Prerequisites stated for the repo: "Python 3.9+", "Git". Harness convention: `pipeline_harness/<tool>/README.md`
plus `run.sh` ("A single command that executes the flow"). The example harnesses are bash scripts that create a
venv, `pip install -r requirements.txt`, and run the tool.

## The existing Track 2 tool: JBomAudit (template and prior art)

- Vendored from `code-genome/jbomaudit` (Apache-2.0); NDSS 2025 paper "JBomAudit: Assessing the Landscape,
  Compliance, and Security Implications of Java SBOMs" (Yue Xiao, Dhilung Kirat, Douglas Lee Schales, Jiyong
  Jang, Luyi Xing, Xiaojing Liao). Three of those authors are hackathon judges or organizers.
- **What it checks:** a Java SBOM (CycloneDX JSON) against the JAR it describes. "The SBOM is the claim; the JAR
  is the evidence the claim is checked against."
- **Finding types (output keys, verbatim):** `M1:Missing Direct Dependency`, `M2:Missing Transitive Dependency`,
  `M3: Missing Transitive Relationship`, `N1:Incorrect Direct Dependency`, `N2:Incorrect Transitive Dependency`,
  `N3:Incorrect Transitive Relationship`. Each carries a `proof` field (binary evidence) plus unresolved buckets
  `uncollected_first_level`, `unresolved_first_level`. A count shown as "`Undetermined` … need[s] manual
  verification and should not be read as either a pass or a finding."
- **Modes:** `-m global` (default) and `-m layer`.
- **Samples:** ten `(SBOM, JAR)` pairs laid out as `<groupId>/<artifactId>/<version>/`, with expected results
  listed (e.g. `org.opendaylight.aaa/aaa-cli-jar/0.15.2` → "12 missing direct deps"; five "clean baseline"
  samples). This is a published ground-truth table of the kind judges reward.
- **Entry points:** `./pipeline_harness/jbomaudit/run.sh`; `python3 main.py --sbom_path <cdx.json> --jar_path
  <jar>`; `python3 main.py --samples_dir <dir>`.
- **Scope limits (white space):** Java/Maven only; SBOM only (no CBOM, no AI-BOM); no firmware; needs Maven
  Central network access.

## Shared reference material already in the Track 2 repo

`1_analysis_object/general/specifications/README.md` (link-only) lists CycloneDX ("current version 1.6"; this
is **stale**, since 1.7 shipped 2025-10-21, see `cyclonedx.md`), SPDX ("current version 3.0"), SWID (ISO/IEC
19770-2), CycloneDX CBOM, NIST IR 8547 (listed as "Draft"; the **final** was published 2026, see
`bom-compliance.md`), CycloneDX ML-BOM, and the SPDX AI Profile.

`1_analysis_object/general/regulations/README.md` (link-only) lists NTIA 2021 minimum elements, EO 14028 §4, NIST
SP 800-218 (SSDF), OMB M-22-18, FDA 524B, EU CRA (Regulation (EU) 2024/2847), CISA SBOM resources, OMB M-23-02
and NSM-10 (CBOM), EU AI Act Annex IV (AI-BOM), and a note that the US AI-BOM mandate is in flux. It does **not**
yet list the 2026 CISA Minimum Elements. Contributing these updated references to `general/` would be a cheap,
visible "Impact: reusable contribution".

## Track 1 repo (shallow)

Same four-stage structure and contribution rules. Example tool: UMCCI Checker (Matter "Flaw Type 4 — Untrusted
Fabric Information", NDSS 2025). It needs macOS, an Android phone over ADB, `chip-tool` and `claude_agent_sdk` with
`mobile-mcp`, so it shows how heavy a Track 1 setup can be.

## Gotchas

- Harness scripts are bash (`#!/usr/bin/env bash`); on this machine they run in WSL Ubuntu-24.04.
- "No shared output format". JBomAudit's JSON (keyed findings + `proof` + undetermined buckets) is the house
  style to mirror.
- The deliverable for winning is a PR into the pipeline repo. Opening a PR is an outward-facing action that
  needs user consent at Step 3.
