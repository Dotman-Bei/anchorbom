# Baseline tools: SBOM generators and validators, vulnerability, crypto and firmware scanners

Fetched 2026-12-10. Versions, licences and release assets come from the GitHub API (`gh api repos/<r>` and
`releases/latest`); capabilities and install lines are quoted from each README (fetched the same day). Target
platform for runs: **WSL2 Ubuntu-24.04** (tollgate row C1). **No Docker on this machine** (row C3), so prefer
`.deb` packages, static binaries or pip.

Track 2 names the baseline classes judges expect: "existing SBOM validators, firmware analysis tools,
vulnerability scanners, crypto scanners, and manual expert review".

## Summary table

| Tool | Class | Latest release | Licence | Ubuntu install (no Docker) | Output |
|---|---|---|---|---|---|
| **Syft** (anchore/syft) | SBOM generator (images, dirs, archives) | v1.57.2 (2026-11-16) | Apache-2.0 | `curl -sSfL https://get.anchore.io/syft \| sudo sh -s -- -b /usr/local/bin`, or `syft_1.57.2_linux_amd64.deb` | CycloneDX, SPDX, Syft JSON (`-o cyclonedx-json`, `-o spdx-json=./spdx.json`) |
| **Grype** (anchore/grype) | vuln scanner (images, dirs, SBOMs) | v0.122.1 (2026-11-18) | Apache-2.0 | `curl -sSfL https://get.anchore.io/grype \| sudo sh -s -- -b /usr/local/bin`, or `.deb` | table / JSON / CycloneDX |
| **Trivy** (aquasecurity/trivy) | vuln + misconfig + secrets + SBOM | v0.77.0 (2026-12-01) | Apache-2.0 | `trivy_0.77.0_Linux-64bit.deb` (sigstore-signed) | CycloneDX, SPDX, JSON |
| **cdxgen** (cdxgen/cdxgen; moved from CycloneDX org) | SBOM / CBOM / AI-BOM / OBOM generator + validator | v13.9.0 (2026-11-27) | Apache-2.0 | `npm install -g @cdxgen/cdxgen --ignore-scripts --min-release-age=2` (Node 22 is present), or standalone `cdxgen`, `aibom`, `cbom`, `cdx-validate`, `cdx-audit` Linux binaries | CycloneDX 1.6 / 1.7 (and "2.0"), SPDX 3.0.1 JSON-LD export |
| **OSV-Scanner** (google/osv-scanner) | vuln scanner (OSV.dev data) + licence scan | v2.7.1 (2026-11-09) | Apache-2.0 | prebuilt `osv-scanner_linux_amd64` | table / JSON / SARIF |
| **CBOMkit-theia** (cbomkit/cbomkit-theia; formerly IBM, now PQCA) | **crypto scanner** for dirs and images → CBOM | v1.3.0 (2026-12-09) | Apache-2.0 | `go build -o cbomkit-theia .` (Go ≥ 1.26.8 per go.mod; **no Linux binary asset** in the release; Docker image exists) | CycloneDX 1.7 default (`--spec-version 1.6`) |
| **CBOMkit** (cbomkit/cbomkit) | CBOM toolset (source analysis via Sonar Cryptography Plugin, viewer, compliance) | 2.5.0 (2026-12-08) | Apache-2.0 | service-oriented (not evaluated) | CycloneDX CBOM |
| **sbomqs** (interlynk-io/sbomqs) | SBOM quality score + compliance | v2.1.4 (2026-11-27) | Apache-2.0 | `sbomqs_2.1.4_amd64.deb` or tarball | score 0–10; JSON (`--json`) |
| **ntia-conformance-checker** (spdx) | minimum-elements checker (SPDX 2 and 3 only) | v6.1.0 (2026-11-27) | Apache-2.0 | `pip install ntia-conformance-checker` | CLI `sbomcheck`, JSON / HTML |
| **cyclonedx-cli** | schema validate / diff / convert | v0.33.1 (2026-07-23) | Apache-2.0 | `cyclonedx-linux-x64` binary | — |
| **sbom-utility** (CycloneDX) | schema validation + custom schema variants | v0.19.2 (2026-06-25) | Apache-2.0 | release binary | — |
| **EMBA** (e-m-b-a/emba) | firmware analyzer + **firmware SBOM** + vuln report | v2.0.5-ice-edt (2026-11-03) | **GPL-3.0** | `sudo ./installer.sh -d` (the `-d` default mode targets EMBA's Docker setup, which is **unavailable here**; check the wiki for a non-Docker mode, gap G10) | web report; SBOM via `-p ./scan-profiles/default-sbom.emba` |
| **cve-bin-tool** (ossf/cve-bin-tool) | binary component detection (458 checkers) + SBOM scan / generation | v3.4 (2024-09-17; repo active 2026-12-10) | **GPL-3.0** | `pip install cve-bin-tool` | CycloneDX / SPDX / SWID in and out |
| **microsoft/sbom-tool** | SBOM generator | v4.1.5 (2025-12-15) | MIT | release binary | SPDX 2.2 |
| eBay/sbom-scorecard | SBOM score | 0.0.7 (2023-04-10) | Apache-2.0 | — | stale; not recommended |

GPL-3.0 tools (EMBA, cve-bin-tool) are fine to **run as baselines**. Don't vendor or link their code into an
MIT, Apache or BSD repo.

## Key capability quotes

**Syft:** "Generates SBOMs for **container images**, **filesystems**, **archives**"; "Multiple output formats
(**CycloneDX**, **SPDX**, **Syft JSON** …)". Scanning an unpacked firmware rootfs = `syft dir:<rootfs>`
(directory target; the exact syntax is in Syft's scan-targets docs, not re-read).

**cdxgen:** "Cryptography (CBOM) - For Java keystores and certificates, plus JavaScript and TypeScript
source-level algorithm inventory." AI-BOM: "the `aibom` command or the `-t ai` project type aliases (`ai`,
`aibom`, `ai-bom`). This emits AI service/model evidence". "`--profile appsec --evidence --bom-audit`" enriches
BOMs with evidence. `tracebom` captures "negotiated TLS cipher suites, protocols, cryptographic libraries" at
runtime (dynamic; needs an executable workload).
**Implication:** cdxgen's CBOM is source/keystore-oriented, not firmware-binary-oriented.

**CBOMkit-theia** (verbatim features): "Discover X.509 certificates, cryptographic keys, and secrets in files.";
"Extract configured TLS versions and cipher suites from OpenSSL configuration files."; "Check algorithms in an
existing CBOM against Java security settings."; plugins `certificates`, `secrets` (Gitleaks rules),
`opensslconf`, `javasecurity`. Enrich mode: `./cbomkit-theia dir ./my-project --bom input.cbom.json >
enriched.cbom.json`. **Implication:** it finds certs, keys and OpenSSL config in a filesystem (usable on an
unpacked firmware rootfs) but does **not** detect algorithms compiled into binaries (e.g. mbedTLS or wolfSSL
cipher support in a stripped ELF). That gap is one a CBOM verifier could fill.

**sbomqs:** "Compliance Validation: BSI TR-03183-2 (v2.1.0, v2.0 & v1.1), FSCT v3, OpenChain Telco, NTIA";
commands `sbomqs score`, `sbomqs compliance --bsi-v2|--fsct|--oct`, `sbomqs list --feature comp_with_supplier
--missing`. It checks a BOM's **fields**, not its **truth**.

**ntia-conformance-checker:** "Validate the SPDX SBOM against NTIA, CISA, and other minimum element
requirements."; usage `sbomcheck -s {spdx2,spdx3} -c {bsi,fsct3-min,ntia} PATH`; web version at
https://tools.spdx.org/app/ntia_checker/. **SPDX only** (no CycloneDX).

**EMBA:** "designed as the central firmware analysis and SBOM tool … starting with *firmware extraction*, doing
*static analysis* and *dynamic analysis* via emulation, building the SBOM and finally generating a web based
vulnerability report." Quick start: `sudo ./emba -l ~/log -f ~/firmware -p ./scan-profiles/default-sbom.emba`.
The closest existing "firmware → SBOM" baseline. GPL-3.0.

**cve-bin-tool:** "A binary scanner which helps you determine which packages may have been included as part of a
piece of software. There are 458 checkers." Reads SBOMs: `cve-bin-tool --sbom <type> --sbom-file <file>`; can
generate SBOMs. Version-from-binary signatures make it the natural baseline for "incorrect component version".

**cyclonedx-cli:** `validate`, `diff <from-file> <to-file>`, `convert` (incl. `spdxjson`, `--output-version
v1_0 … v1_7`).

## Where each baseline stops (for the "what existing tools cannot verify" argument; inference from the capability text above)

| Check | Who does it today | Who doesn't |
|---|---|---|
| Schema validity | cyclonedx-cli, sbom-utility, spdx3-validate, cdx-validate | — |
| Field completeness vs minimum elements | sbomqs, ntia-conformance-checker (SPDX only) | No tool found that names the 2026 CISA elements |
| BOM ↔ artifact truth (missing or extra components) | JBomAudit (Java only); generator-vs-generator diffs (cyclonedx-cli diff) | Nothing for firmware BOM ↔ firmware image found in tool READMEs |
| Crypto in firmware filesystem (certs, keys, TLS config) | CBOMkit-theia | Algorithms in compiled binaries |
| AI model metadata | cdxgen `aibom` (source repos) | Models embedded in firmware (e.g. `.tflite`, `.onnx` files in a rootfs) |
| Cross-BOM consistency (crypto lib in SBOM ↔ algorithms in CBOM ↔ model runtime in AI-BOM) | none found | — |

The last two rows are claims to re-verify in idea-forge's white-space step. They are based on the READMEs
fetched here, not an exhaustive search.
