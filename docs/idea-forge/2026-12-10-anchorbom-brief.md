# Idea Forge Brief — AnchorBOM: verifying the trust anchors behind IoT SBOM, CBOM and AI-BOM claims

> "AnchorBOM" is the working name and the repo slug; the builder may rename it. This brief is the single
> source of truth handed to the architect (Step 1). It fixes *what* and *why*, not *how*.

## Event + constraints

- **Date written:** 2026-12-10 (idea-forge, Step 0; seat `claude-opus-5-5`, effort max as attested by the user).
- **Hackathon:** SafeIoT Hackathon 2026 (SafeIoT Center, NSF-funded; first edition, no past winners):
  https://safe-iot.com/#hackathon. Primary source: the resource pack `docs/resources/2026-12-10-safeiot-hackathon/`
  (start at `INDEX.md`).
- **Track:** Track 2 only, "IoT SBOM, CBOM, and AI-BOM Verification". Prizes ($2,500 / $1,000 / $800) are pooled
  across both tracks.
- **Hard deadline (calendar fact; idea-forge did not gate on it):** 2026-12-13 23:59 AoE = 2026-12-14 11:59 UTC =
  2026-12-14 12:59 WAT, submitted on HotCRP (https://hotcrp.safe-iot.com/). The deadline has moved three times, so
  watch Discord. Runsheet target: submit by 2026-12-13 20:00 WAT.
- **Deliverables (all three required):** an ACM double-column paper (5 pages, plus up to 2 for references and
  appendices); a public, permissively licensed repo with setup and reproducibility instructions; a pitch video of
  at most 5 minutes on the official slide template. Winning also requires agreeing to deploy the tool into
  `systemsecurity-uiuc/safeiot-supply-chain-pipeline`.
- **Team / build:** a solo builder plus an autonomous agent pool (architect, executor pool, reviewer). Builder
  skills: Python/ML and TypeScript/React. Solidity is not used here.
- **Risk posture:** safe-feasible, with one sharp novel claim.
- **Platform:** Windows host. All Linux tooling runs in WSL2 Ubuntu-24.04: Python 3.12.3, passwordless sudo, Node 24
  and cargo present, Go not installed. No Docker and no physical devices. The workspace path contains a space
  ("VIBE CODE").

## Judging criteria (published, verbatim; no weights published anywhere)

- **Problem Definition:** "A clearly defined threat — security, privacy, or conformance — and what the best
  existing defenses do about it today, including where they fall short."
- **Technical Innovation:** "How novel the approach is, and what it can verify that existing tools cannot."
- **Methodological Rigor:** "Clear rules and ground truth, representative data, comparison against baselines, and
  quantitative results."
- **Impact Potential:** "Usefulness to manufacturers, auditors, regulators, and buyers — and how well it scales
  across IoT domains."
- **Clarity and Presentation:** "A clear end-to-end pipeline, and honesty about what is automated, what needs
  manual review, and what stays unverifiable."

Track 2's own bullets (verbatim in `tracks.md`) add the following:
- unified SBOM, CBOM and AI-BOM verification with cross-BOM consistency checks;
- evidence from "firmware, binaries, configuration files, certificates, model files, and documentation";
- baselines named as "existing SBOM validators, firmware analysis tools, vulnerability scanners, crypto scanners,
  and manual expert review";
- metrics named as "precision, recall, coverage, false-positive rate, false-negative rate, and runtime";
- a video that shows one device's SBOM, CBOM and AI-BOM checked against extracted evidence.

The judges include three NIST staff (one is the technical lead of NIST's Cybersecurity for IoT program), the Linux
Foundation's director of license scanning, cryptographer Brian LaMacchia (industry mentor), and three authors of
JBomAudit (pack `event.md`).

## Problem

Every SBOM, CBOM and AI-BOM claim about an IoT device is only as trustworthy as the signing chain that decides
which bytes the device will run. Yet CBOM generators (CBOMkit-theia, cdxgen), CBOM graders (sbomqs, sbom-tools) and
the eleven Track 2 verifiers already public all inventory the cryptography *inside* the firmware, and none inventory
the firmware's *own* boot and update signing chain. So manufacturers, auditors and buyers cannot see devices whose
firmware is unsigned, is signed with a publicly known SDK sample key, or is anchored in a ROM or OTP verifier whose
RSA or ECDSA algorithm can never be migrated. This matters because NIST IR 8547 (final, 2026) deprecates RSA and ECC
after 2030 and disallows them after 2035, and NSA's CNSA 2.0 wants firmware signing to be post-quantum only by 2030.

## Solution (one line)

AnchorBOM extracts an IoT firmware image's own signing chain (scheme, signer key, verifying stage, mutability) into
an evidence-backed CycloneDX CBOM, verifies declared SBOM/CBOM/AI-BOM claims against it, flags sample-key signatures
and unprotected components, and dates each device's quantum expiry.

## Must-have demo features (the minimum that makes the money shot land)

1. **Trust-chain extraction into an evidence-backed CBOM.** AnchorBOM parses the image's own boot and update
   signing formats into CycloneDX 1.7 `cryptographic-asset` components. Each component carries the algorithm, key
   size, signer-key fingerprint and certificate fields, plus `evidence` giving the offset and technique.
   - **Formats, at minimum:** MCUboot TLVs, ESP-IDF app images with Secure Boot v2 signature blocks and the
     partition table, U-Boot FIT signature nodes, and RAUC bundles (CMS). OpenWrt's package-signing trust keys
     cover the router case.
   - **Cross-check:** every extraction is compared with the format's official verifier.
2. **Claim verification across the three BOMs.** Every finding gets one verdict with its evidence: supported,
   contradicted, undeclared, needs review, or unverifiable. Three things are checked:
   - declared CBOM signing claims: algorithm, key size, key identity, certificate validity,
     `executionEnvironment`, and "crypto-agile" or "PQC-ready" statements;
   - signatures made with publicly known sample or test keys, matched against a catalog of public keys harvested
     from SDK repos (e.g. MCUboot's `root-*.pem`);
   - every declared SBOM component and AI-BOM model, mapped to the signature (if any) that covers its bytes.
3. **Mutability-aware quantum-expiry report.** A cited platform root-of-trust knowledge base records which stage
   verifies (ROM, OTP or eFuse, versus an updatable bootloader or OS) and whether its algorithm can change; this is
   documentation used as evidence. From that, the NIST IR 8547 dates and the device's declared support period, the
   report gives each device:
   - a verdict, "migratable by update" or "locked";
   - a quantum-expiry date;
   - a timeline chart, which is the money shot.
   The worked example in the video is one edge-AI device whose SBOM (boot-chain components), CBOM (signing chain)
   and AI-BOM (model coverage) are checked in a single run.

## Target track

**Track 2: IoT SBOM, CBOM, and AI-BOM Verification.** The project lands three of its four named categories:
- **BOM Verification:** CBOM signing claims and integrity coverage, checked against device evidence.
- **BOM Analysis:** "cryptographic risk assessment", here mutability-aware PQC exposure.
- **Credible BOM Generation:** an evidence-backed CBOM of the trust chain.

It covers these items from the Track 2 taxonomy:
- deprecated cryptographic primitive;
- weak key size;
- expired or self-signed certificate (for signer certificates);
- unverifiable provenance claim;
- missing component (undeclared signing assets and boot-chain components);
- incorrect component version (boot-chain components).

It also contributes three finding classes:
- signature made with a sample key;
- component outside integrity coverage;
- immutable quantum-vulnerable root.

## Why it wins

**The white space.** Unlike the eleven Track 2 entries already public, which check what an image contains, and
unlike CBOMkit-theia, cdxgen and sbom-tools, which read files or source or grade only what a CBOM declares,
AnchorBOM verifies the cryptography that decides whether any BOM claim about those bytes can be trusted. It is also
mutability-aware: an RSA-2048 key in a TLS config is a config change, while the same algorithm in a ROM verifier is
permanent.

**The head-to-head edge.** Against bomcheck-iot, the strongest entry, AnchorBOM wins on Technical Innovation. On the
same signed images it reports the signature scheme, signer key, verifying stage and coverage. bomcheck-iot's
documented CBOM evidence sources (symbols, protocol suites, constant tables, kernel crypto modules, certificates,
private keys) do not include these, which can be shown by running both tools on one corpus.

Supporting evidence for the architect, verified 2026-12-10 in one bounded pass of web search, GitHub search and a
README grep:

- **The competing field.** These public Track 2 entries are all MIT-licensed and were created between 2026-11-19
  and 2026-12-09:
  - swiftbotlabs/bomcheck-iot
  - awinton64/bomwitness
  - ssophiz/bomtrace-iot-bom-verifier
  - Thanushreesridhara/unibom-verify
  - khanglvm/iot-bom-guard
  - ByKite/firmbom-verify
  - Nocha12/tribom-verify
  - vigohan95/fwbomcheck
  - Aqaboos/safeiot-firmware-bom-verifier
  - engr-dr-ammad/SafeIoT-Track-2 (CryptoClaim, which does live TLS probing)
  - boyridingpig/SBOMCheck (checks CISA 2026 minimum elements)

  More entries may stay private until the deadline. Most of these cluster on one idea: verifying package, crypto
  and model claims against OpenWrt or ESP32 image contents with self-built fault-injection benchmarks. Several have
  already shipped their paper and video. Do not drift into that space.
- **What nobody covers.** None of these READMEs mentions secure boot, bootloaders, MCUboot, eFuse or OTP, sample
  keys, or verifier mutability. No open-source tool found inventories an IoT firmware's own signing chain or its
  migratability. PKfail-style test-key checkers exist only for UEFI PCs.
- **Partial overlaps to respect.** Claim novelty only for four things: extraction of the boot and update chain,
  sample-key detection, mutability, and per-component coverage. The overlaps are:
  - Aqaboos links AI models to a signer certificate in synthetic fixtures;
  - tribom-verify lists "CBOM↔AI-BOM signature/trust-anchor gaps";
  - several entries flag quantum-vulnerable algorithms in certificates and configs;
  - sbom-tools grades *declared* CBOM algorithms against IR 8547 and CNSA 2.0 deadlines.
- **The kickoff's named prior art.**

  | Tool | What it does | Edge for AnchorBOM |
  |---|---|---|
  | JBomAudit | The organizers' Track 2 template: Java SBOM against a JAR | Different object of analysis; mirror its keyed-JSON-plus-`proof` output style |
  | sbomqs | Scores SBOM fields, not their truth | Cannot see a signing chain at all |
  | CBOMkit-theia | Finds certificates, keys, secrets and OpenSSL configuration in files | Does not detect signature schemes inside images |
  | cdxgen | Builds CBOMs from source code and keystores | Does not analyse firmware images |
  | EMBA | Generates firmware BOMs and verifies no declared ones | Its installer is Docker-first, so it cannot be run as a baseline here (tollgate C3); say so in the paper |

- **The bar to match.** On Rigor and Impact, the target is at least a tie with bomcheck-iot. That means:
  - official-tool oracles;
  - rules frozen before a held-out split;
  - clean controls;
  - confidence intervals;
  - no self-graded fixtures presented as detection power.

## Demo money shot (~15 seconds)

1. One command runs on a shipped image.
2. The vendor's CBOM says "firmware signing: ECDSA-P256, crypto-agile". Schema validation accepts it, and a PQC
   grader merely schedules P-256 for migration.
3. AnchorBOM's report flips the claim to **CONTRADICTED**, for two reasons:
   - The image is signed with MCUboot's published sample key, so anyone can sign firmware for this device.
   - The key chains to an immutable first-stage verifier, so the algorithm can never change.
4. On the timeline, the device's bar turns red where NIST's 2035 disallowance cuts through its declared support
   period.

If the public-image sweep finds a real sample-key-signed release, use it. Otherwise use a constructed image and
label it as one.

## Out of scope (explicit)

- **Package-level SBOM verification** (missing, phantom or mis-versioned packages against a package database or
  publisher packages). This is the crowded space. SBOM components enter only through integrity coverage and the
  boot-chain components themselves (bootloader, update agent).
- **Running the firmware:** no execution, emulation, or live TLS/SSH probing (that is CryptoClaim's ground).
- **Vulnerability work:** no CVE matching and no VEX generation.
- **PC/UEFI Secure Boot and PKfail**, which are already served.
- **Opaque images and hardware fuses.** AnchorBOM does not decrypt encrypted images and does not read eFuse or OTP
  from hardware, since there are no devices. Fuse state, key digests and support periods come from declarations,
  documentation or controlled builds. Encrypted or opaque content is reported as unverifiable.
- **Doing the migration:** no PQC migration or PQC signing. The tool assesses only; a PQC-signed positive control
  is a stretch goal.
- **Extras:** no ML or LLM components, no hosted service or web dashboard (a static report with one timeline chart
  is enough), and no blockchain angle.

## Feasibility notes for the architect (primitives, not design)

**Pipeline fit (pack `sponsors/safeiot-pipeline.md`, verbatim rules).**
- The tool's name is its subdirectory under `1_analysis_object/`, `2_preprocess/`, `3_security_analysis/`,
  `4_analysis_output/` and `pipeline_harness/`.
- "Every stage directory you use gets a README."
- "The harness must run": `pipeline_harness/<tool>/run.sh`. The existing harnesses are bash scripts that create a
  venv; the stated prerequisite is "Python 3.9+".
- "Commit one example output."
- "Keep large artifacts out of git": put firmware behind a fetch script or a manifest pinned by sha256.
- The house output style is JBomAudit's: keyed findings, a `proof` field, and buckets for undetermined results.
- `1_analysis_object/general/regulations/README.md` still lists IR 8547 as a draft and does not list CNSA 2.0 or the
  2026 CISA minimum elements. Contributing them there is a cheap, visible Impact item.

**CBOM fields (pack `sponsors/cyclonedx.md`, from the CycloneDX 1.7 schema).**
- `component.type` includes `cryptographic-asset`.
- `cryptoProperties.assetType` is one of `algorithm, certificate, protocol, related-crypto-material`.
- `algorithmProperties` has `primitive, algorithmFamily, parameterSetIdentifier, curve, ellipticCurve,
  executionEnvironment, implementationPlatform, certificationLevel, mode, padding, cryptoFunctions,
  classicalSecurityLevel, nistQuantumSecurityLevel`. Confirm the `executionEnvironment` enum (believed to include
  `hardware`) in `bom-1.7.schema.json`.
- `relatedCryptoMaterialProperties` includes `size` and `fingerprint`.
- `certificateProperties` includes `notValidAfter`, `issuerName`, `subjectName` and `signatureAlgorithmRef`.
- Evidence uses `componentIdentityEvidence.methods[].technique`, which includes `binary-analysis`,
  `hash-comparison` and `attestation`.
- `cryptography-defs.json` (104 algorithm families) can serve as the naming dictionary.
- CycloneDX has no field for mutability, so record it as namespaced `properties`.
- OpenWrt publishes CycloneDX 1.4 SBOMs, so older spec versions must be accepted.

**Formats and their official oracles (verified 2026-12-10 against upstream sources).**

- **MCUboot** (`mcu-tools/mcuboot` v2.4.0, 2026-04-23; `boot/bootutil/include/bootutil/image.h`).
  - Magic values: `IMAGE_MAGIC 0x96f3b83d`; TLV info magic `0x6907` (unprotected) and `0x6908` (protected).
  - TLVs: `KEYHASH 0x01`, `PUBKEY 0x02`, `SHA256 0x10`, `SHA384 0x11`, `SHA512 0x12`, `RSA2048_PSS 0x20`,
    `ECDSA_SIG 0x22`, `RSA3072_PSS 0x23`, `ED25519 0x24`, `SIG_PURE 0x25`, `ENC_*` from `0x30` to `0x34`,
    `SEC_CNT 0x50`, `BOOT_RECORD 0x60`.
  - Oracle: `imgtool` (PyPI 2.5.2, Apache-2.0), with `keygen`, `sign`, `verify`, `dumpinfo`, `getpub` and
    `getpubhash`.
  - The repo root ships sample keys whose private halves are public: `root-rsa-2048.pem`, `root-rsa-3072.pem`,
    `root-ec-p256.pem`, `root-ec-p384.pem` and `root-ed25519.pem` (plus `-pkcs8` and `-2` variants), and
    `enc-*.pem`. Nordic's and Foundries.io's documentation says not to use them in production.
- **ESP-IDF Secure Boot v2** (`espressif/esp-idf` `docs/en/security/secure-boot-v2.rst`).
  - "The ROM code verifies the bootloader's signature block."
  - The scheme is fixed per chip. The default is RSA-PSS with RSA-3072. ECDSA is used on esp32c2, c61 and h4.
    RSA-PSS or ECDSA is available on esp32c6, h2, p4 and c5. Keys are RSA-3072, ECDSA-256, and ECDSA-384 on c5 and
    h4.
  - Public-key digests live in eFuse. On SoCs that support it, individual keys can be revoked permanently.
  - Oracle: `esptool` 5.7.0. Its `espsecure` tool provides `sign-data`, `verify-signature`, `signature-info-v2`,
    `digest-sbv2-public-key` and `generate-signing-key`; version 5 uses hyphenated subcommands.
- **U-Boot FIT** (`u-boot-tools` 2025.10, available through apt in WSL).
  - Tools: `mkimage -f <its> -k <keydir> [-K <dtb>] -r <itb>`, `fit_check_sign`, and `dumpimage -l`.
  - Signature nodes carry `algo` (e.g. `sha256,rsa2048`) and `key-name-hint`.
  - FDT parsing: PyPI `fdt` 0.3.3.
- **RAUC** (`rauc` 1.11.3, available through apt in WSL).
  - Tools: `rauc bundle --cert --key` and `rauc info --keyring`.
  - A bundle is a SquashFS image with a CMS signature appended.
  - Real signed bundles: Home Assistant OS 18.5 (2026-11-06) publishes
    `haos_{rpi3-64,rpi4-64,rpi5-64,yellow}-18.5.raucb` (about 180–200 MB each) on its GitHub releases.
- **Raspberry Pi** (`raspberrypi/rpi-eeprom`).
  - Signed boot uses RSA PKCS#1 v1.5 signatures (`rpi-eeprom-digest -k`).
  - BCM2711 uses RSA-2048 public keys. BCM2712 uses customer counter-signing (`tools/rpi-sign-bootcode`). Key
    material is held in OTP.
  - EEPROM images are under `firmware-2711/` and `firmware-2712/`.
  - This is a candidate case study: verify the ROM and OTP specifics before claiming them.
- **nRF Connect SDK NSIB and Matter device attestation.** These are candidate case studies for an immutable
  first-stage verifier and a factory-provisioned identity key (believed ECDSA-P256 in both). Verify both in the
  Nordic documentation and the Matter specification before using them.
- **OpenWrt** (pack `sponsors/evaluation-data.md`).
  - Release directories carry signed `sha256sums` (`.sig` signed with usign Ed25519, `.asc` with GPG).
  - Root filesystems hold package-signing trust keys: `/etc/opkg/keys/` (usign) on opkg releases. 25.12 uses apk,
    so confirm its key type.
  - downloads.openwrt.org has refused connections intermittently. Use retries, the archive mirror and sha256 pins.
- **X.509 and CMS parsing:** PyPI `cryptography` 51.0.1 and `asn1crypto` 1.5.1.

**Policy anchors.** Cite primary sources before quoting numbers.
- **NIST IR 8547, final.** The pack locates the PDF at `nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf`.
  Secondary sources date it 2026-10-27. They say the final version deprecates RSA, ECDSA, EdDSA and DH at all
  approved strengths after 2030 and disallows them after 2035, where the draft deprecated only 112-bit parameter
  sets. Read the §4 tables (pack gap G7).
- **NSA CNSA 2.0** (secondary sources). For software and firmware signing: "exclusively use CNSA 2.0 by 2030", with
  LMS or XMSS per SP 800-208, or ML-DSA-87.
- **CBOM as a PQC inventory.** The pipeline repo itself frames CBOM this way, citing OMB M-23-02, NSM-10 and IR 8547.
- **Judges' own guidance.** NIST IR 8259A's software-update capability and the EU CRA's support-period obligation
  tie crypto agility in the update path to it. Their bodies were not read (pack gap G8).

**Ground truth and baselines we can produce ourselves (no devices, no Docker).**
- **Construction labels.** Real public binaries can be re-signed under controlled schemes and keys, including sample
  keys: ESPHome, Tasmota and WLED app images; Zephyr payloads under MCUboot; OpenWrt kernels in FIT; RAUC bundles.
  Each label is then cross-checked with the format's official verifier.
- **Fault-injected claims.** Declared SBOM, CBOM and AI-BOM claims can carry wrong algorithms, sizes or keys; false
  agility or PQC claims; omitted signing assets; or models outside coverage.
- **Real-world landscape.** Public images across ecosystems can be surveyed: OpenWrt, Home Assistant OS bundles,
  Raspberry Pi EEPROM images, ESPHome, Tasmota and WLED releases, and public Zephyr and nRF Connect SDK release
  assets swept for sample-key KEYHASHes.
- **AI-BOM cases** are synthetic and must be labelled so (pack gap G12).
- **Baselines that install natively:**
  - CBOMkit-theia (built with Go 1.26.8 or later; Go must be installed);
  - cdxgen (npm);
  - sbomqs (.deb);
  - sbom-tools (cargo);
  - binwalk 2.3.4 (apt);
  - cyclonedx-cli;
  - a keyword scan;
  - optionally bomcheck-iot (MIT, `pip install` from GitHub) on the same corpus.

**Secrets and push protection.** Commit only the public halves or fingerprints (KEYHASH) of sample keys. Fetch the
private sample keys at runtime from their upstream repos, and generate controlled signing keys at build time. The
kit rule is no secrets in the repo, and GitHub push protection may block private-key PEMs.

**Day-1 decisions (no external approvals needed).**
- The paper toolchain (tollgate row C2): Overleaf or a TeX install in WSL. Decide before Step 2.
- Image downloads total roughly 1–2 GB, mostly Home Assistant OS bundles.
- The executor variants must be installed in `.claude/agents/` before the orchestrator runs (runsheet).

## Rubric mapping (why this won, for the record)

The weights mirror the five published criteria, which are unweighted. Buildability stays highest and gets +5 for
the safe-feasible appetite:

| Axis | Weight | What it absorbs |
|---|---|---|
| Buildability and provability | 40 | The feasibility of Methodological Rigor |
| Demo WOW and story | 25 | Problem Definition, Clarity and Presentation |
| Track fit and impact | 20 | Track 2's asks, Impact Potential |
| Novelty | 15 | Technical Innovation, scored against the verified competitor field |

The field was 27 candidates plus 9 bolder rewrites. Four were knocked out at the buildability gate:
- cyber-label claim checking (no firmware for labelled products);
- Matter DCL verification (OTA images mostly unavailable);
- medical-IoT BOMs (no public firmware);
- LLM triage (it would put an API key into the pipeline).

Scores among the survivors:

| Candidate | Score (of 500) | Why |
|---|---|---|
| AnchorBOM | 465 | Buildability 5, WOW 5, fit 4, novelty 4 |
| Rebuild-to-verify provenance | 405 | It is unproven that official binaries reproduce |
| AI-model lineage from weights | 380 | AI-only fit; synthetic derivatives |
| VEX-claim verifier | 380 | Ground truth needs heavy curation |
| Unified OpenWrt verifier | 390, then dropped | Duplicates about eight entries and lost the head-to-head to bomcheck-iot on Rigor |
