# Prior art: verifying SBOM, CBOM and AI-BOM against evidence

Fetched 2026-12-10. Confidence key: **P** = primary, read directly (repo README / code); **S** = secondary,
from search-result snippets or abstracts only (re-read the paper before citing numbers in ours).
"Cannot check" lines are our reading of each item's stated scope, not the authors' words.

## Past SafeIoT hackathon winners

**None found.** This appears to be the **first edition**: the site repo (`systemsecurity-uiuc/safeiot-website`)
history starts 2026-06-15 and shows no results page. The landing page says "we host a series of online
competitions" but lists no past events or winners. A web search for SafeIoT hackathon results returned nothing
relevant. (P for the repo history, S for the search.)

The closest thing to "prior winners" is the **set of tools the organizers already deploy** (landing page, P):

| Tool | One line (landing page, verbatim) | Link |
|---|---|---|
| UMCCI Checker | "Automatically identifies security vulnerabilities in IoT vendors' Matter SDK integrations." | https://github.com/systemsecurity-uiuc/safeiot-vuln-pipeline/tree/main/pipeline_harness/umcci-checker |
| VerioT | "Formally verifies the design of standard IoT protocols via automated model checking." | https://github.com/VerioT/VerioT |
| P-Verifier | "Formally verifies IoT access control policies." | https://github.com/P-Verifier/P-Verifier |
| Lalaine | "Verifies cybersecurity labels of mobile apps." | https://github.com/xiaoyue10131748/Lalaine |
| **JBomAudit** (Track 2 pipeline example) | Java SBOM completeness and accuracy vs JAR | https://github.com/systemsecurity-uiuc/safeiot-supply-chain-pipeline |

Pattern: every tool **checks a declared artifact (spec, policy, label, SBOM) against ground truth**, and each
has a top-venue paper. Lalaine (label vs app behaviour) is structurally the closest analogue to "BOM vs
firmware".

## BOM verification against evidence

| Name | One line | Tech | Cannot check | Link | Conf. |
|---|---|---|---|---|---|
| **JBomAudit** (NDSS 2025; Xiao, Kirat, Schales, Jang, Xing, Liao) | Compares a Java SBOM's declared dependency tree with packages actually inside the JAR and its resolved deps; findings M1–M3 (missing) and N1–N3 (incorrect) with binary `proof` | Python; jarpkginfo (IBM); Maven Central | Non-Java ecosystems, firmware, native binaries; CBOM; AI-BOM; field-level compliance | https://www.ndss-symposium.org/ndss-paper/jbomaudit-assessing-the-landscape-compliance-and-security-implications-of-java-sboms/ · code: https://github.com/code-genome/jbomaudit | P |
| **sbomqs** (Interlynk) | SBOM quality score 0–10 and compliance (BSI TR-03183-2, FSCT v3, OpenChain Telco, NTIA) | Go | Whether the listed components are actually in the artifact | https://github.com/interlynk-io/sbomqs | P |
| **ntia-conformance-checker** (SPDX) | Minimum-element field presence for SPDX 2 and 3 (NTIA, FSCT3-min, BSI) | Python | CycloneDX; truth of the content | https://github.com/spdx/ntia-conformance-checker | P |
| **cdxgen `--evidence` / `cdx-audit` / `--bom-audit`** | Adds identity and occurrence evidence to generated BOMs; rule-based BOM audits | Node.js | Verifying a **third party's** declared BOM against a binary image | https://github.com/cdxgen/cdxgen | P |
| **EMBA** | Firmware extraction, static and dynamic analysis, SBOM generation, vuln report | Bash + many tools; GPL-3.0 | Takes no declared BOM as input to verify (generates rather than verifies, per README); no CBOM or AI-BOM cross-check stated | https://github.com/e-m-b-a/emba | P |
| **cve-bin-tool** (OpenSSF) | Version detection in binaries via 458 checkers; scans SBOMs for CVEs | Python; GPL-3.0 | Components outside its checker set; crypto algorithms; AI models | https://github.com/ossf/cve-bin-tool | P |
| **FirmSec** ("One Bad Apple Spoils the Barrel", IEEE TDSC 21(3), 2024) | Identifies third-party components and versions in IoT firmware via syntactic and CFG features; reported ~90% precision / 80% recall with CFG-only features | binary similarity | Declared-BOM comparison; crypto; AI | (via UVSCAN, arXiv 2306.11206) | S |
| **UVSCAN** (arXiv 2306.11206) | Detects third-party component usage violations in IoT firmware | binary analysis | BOM formats | https://arxiv.org/pdf/2306.11206 | S |
| **AutoFirm** (arXiv 2406.12947) | Large-scale reused-library and version identification in IoT firmware; 6,901 images | CFG + binary similarity | BOM verification and reporting | https://arxiv.org/html/2406.12947v1 | S |
| **UniBOM** (Oxford ORA, IoT 2025) | SBOM tool combining binary, filesystem and source analysis; Binwalk → Syft → Grype | Python pipeline | (not read) | https://ora.ox.ac.uk/objects/uuid:003eb0e1-5e6c-404e-b484-33358e8d7bb7/files/rmw22v7436 | S |
| **RelicBOM** (arXiv 2611.41599) | Recovers SBOM components from ELF binaries under incomplete reference coverage | binary analysis | (not read) | https://arxiv.org/pdf/2611.41599 | S |
| Automated firmware SBOM pipeline (arXiv 2601.01308) | Architecture-stage firmware SBOM pipeline | — | (early) | https://arxiv.org/pdf/2601.01308 | S |

## SBOM generator accuracy studies (motivation and baselines)

| Name | One line | Link | Conf. |
|---|---|---|---|
| Adherence gap between standards and tools in SBOM (arXiv 2601.05622) | 6 tools, Oct 2024 and Oct 2025, ground-truth dataset; mediocre package detection, poor field accuracy; licence accuracy < 22.04% | https://arxiv.org/pdf/2601.05622 | S |
| "Poking Around in the Dark" (arXiv 2606.02442) | Generators miss build- and runtime-inclusion mechanisms across 6 languages incl. C | https://arxiv.org/pdf/2606.02442 | S |
| SBOM-based vulnerability management reality check (arXiv 2511.20313) | Syft and Trivy match lock-file ground truth for name and version only | https://arxiv.org/html/2511.20313 | S |
| SBOM generator differential analysis (DSN 2024, UC Riverside) | 4 generators, 7,876 OSS projects, benchmark released | https://cs.ucr.edu/~heng/pubs/sbom-dsn24.pdf | S |
| INL firmware SBOM deck | 5 firmware samples; commercial tools disagree widely (87.5% vs 0% on one sample) | https://inldigitallibrary.inl.gov/sites/sti/sti/Sort_135729.pdf | S |

## CBOM

| Name | One line | Cannot check | Link | Conf. |
|---|---|---|---|---|
| **CBOMkit / CBOMkit-theia** (IBM Research → PQCA) | Finds X.509 certs, keys, secrets, OpenSSL TLS config in dirs and images → CycloneDX CBOM; Java-security policy check | Algorithms compiled into native binaries; consistency with the SBOM's crypto libraries | https://github.com/cbomkit/cbomkit-theia | P |
| cdxgen CBOM / `tracebom` | Java keystores and certs, JS/TS source algorithm inventory; runtime TLS tracing | Firmware binaries | https://github.com/cdxgen/cdxgen | P |
| "Hidden Ciphers and Where to Find Them" (arXiv 2608.04857) | Static discovery and assessment of crypto assets in software; related work surveys binary crypto detectors (Where's Crypto?, Cryp-Tody) | (not read) | https://arxiv.org/pdf/2608.04857 | S |
| Binarly CBOM-from-binaries (US 12,229,279 B1; product docs) | ML to find crypto-primitive functions in binaries, then call-site parameter recovery | Commercial, closed | https://docs.binarly.io/resource-center/cryptographic-detection.md | S |

## AI-BOM

| Name | One line | Link | Conf. |
|---|---|---|---|
| AIBoMGen (arXiv 2601.05703, CAIN 2026) | Generates **signed** AI-BOMs during training; argues model cards are "self-declared statements rather than verifiable evidence" | https://arxiv.org/abs/2601.05703v1 | S |
| TAIBOM (arXiv 2510.02169) | Trust-focused AI-BOM data model and toolkit | https://arxiv.org/html/2510.02169v1 | S |
| AIRS (arXiv 2511.12668) | Evidence-bound AI-BOM verification; per-shard hash checks on a quantized model | https://www.arxiv.org/pdf/2511.12668 | S |
| SPDX AI-BOM profile work (arXiv 2510.07070, ICSE-SEIP 2026) | 90+ contributors; profile and partial automation | https://arxiv.org/pdf/2510.07070v2 | S |
| AI-BOM completeness in Hugging Face (arXiv 2607.17242) | 97,940 HF models (>100 downloads); model-card and metadata fields weakly represented; calls for automated AI-BOM validation | https://www.alphaxiv.org/abs/2607.17242 | S |
| cdxgen `aibom` | AI service and model evidence from source repos | https://github.com/cdxgen/cdxgen | P |

## White space (inference for idea-forge to test; not verified as exhaustive)

1. **Firmware-level declared-BOM verification.** JBomAudit does this for Java JARs. No tool found takes a
   vendor's firmware SBOM plus the firmware image and reports missing, extra or mis-versioned components with
   evidence. OpenWrt gives real declared SBOMs to test on (`sponsors/evaluation-data.md`).
2. **Cross-BOM consistency** (SBOM ↔ CBOM ↔ AI-BOM). The Track 2 doc names this as the innovation; no existing
   tool in this list claims it.
3. **CBOM for compiled crypto in firmware.** CBOMkit-theia stops at files and config; binary detectors are
   closed or research-only.
4. **AI-BOM for on-device models.** All AI-BOM work found targets training pipelines or Hugging Face, not models
   shipped inside IoT firmware.
5. **2026 CISA minimum elements** as a check profile (sbomqs and ntia-checker implement NTIA 2021, FSCT3, BSI).
6. **Labelled firmware BOM benchmark.** None found. Fault-injected OpenWrt SBOMs would be new and reusable.
