# AnchorBOM design spec

**Status:** design approved in dialogue on 2026-12-10 (architect, Step 1); written spec reviewed and approved by the
user on 2026-12-10 with six changes, folded in.
**Source brief:** `docs/idea-forge/2026-12-10-anchorbom-brief.md`. **Pack:** `docs/resources/2026-12-10-safeiot-hackathon/`.
**Runsheet:** `docs/guide/2026-12-10-safeiot-hackathon-runsheet.md`. **Tollgate:** `docs/tollgate/2026-12-10-tollgate.md`.

## 0. Fixed constraints (verbatim from the kickoff, confirmed by the user)

- **Target:** SafeIoT Hackathon 2026, Track 2 (IoT SBOM, CBOM, and AI-BOM Verification), submitted on HotCRP.
  Offline analysis of public IoT firmware images on a Windows host; all Linux tooling in WSL2 Ubuntu-24.04; no
  Docker, no physical devices. The workspace path contains a space ("VIBE CODE").
- **Runtime:** Python 3.12 core; AnchorBOM's own code runs on Python 3.9+ (the pipeline floor); bash harness. The
  evaluation tooling may need newer Python (imgtool 2.5.2, esptool 5.7.0 and pytest 9.2.0 need 3.10+).
- **Pipeline fit:** `systemsecurity-uiuc/safeiot-supply-chain-pipeline`: `anchorbom/` under `1_analysis_object/`,
  `2_preprocess/`, `3_security_analysis/`, `4_analysis_output/`, plus `pipeline_harness/anchorbom/run.sh` taking a
  clean checkout to a result.
- **Licence:** MIT. No secrets or private keys in git (sample keys: public halves or fingerprints only).
- **Deadline:** hard 2026-12-14 12:59 WAT (2026-12-13 23:59 AoE = 2026-12-14 11:59 UTC). Numbers frozen by end of
  2026-12-12; submit by 2026-12-13 20:00 WAT. Team: solo + AI.
- **Deliverables:** ACM sigconf paper (5 pages + 2), every number from committed evaluation scripts; public repo with
  reproducibility; pitch video of at most 5 minutes on the official slide template; `docs/gates/submission-draft.md`.
- **Out of scope:** package-level SBOM verification, firmware execution or emulation and live probing, CVE matching
  and VEX, UEFI/PKfail, decryption or hardware fuse readout, performing PQC migration, ML or LLM components, hosted
  dashboard, blockchain.

## 1. What AnchorBOM is, and the claim it makes

AnchorBOM extracts an IoT firmware image's own signing chain (scheme, signer key, verifying stage, mutability) into
an evidence-backed CycloneDX CBOM, verifies declared SBOM/CBOM/AI-BOM claims against it, flags sample-key
signatures and components outside signature coverage, and dates each device's quantum expiry.

**The paper's central claim (exact wording, approved):**

> The BOM tools we compare against check what a firmware image contains, or what a BOM declares, but do not check
> the signing chain that decides which bytes the device will run. AnchorBOM extracts that chain from the image across
> four boot and update formats and, on cases labelled with each format's official verifier, detects signatures made
> with catalogued public sample keys, false signing claims, and components outside signature coverage.

The quantum-expiry analysis is the demo's closing beat and the paper's discussion, not the central claim.

### 1.1 Wording rules (paper, README, video, report)

1. No "no tool does this", "cannot express" or similar. Every comparison is scoped to the named tools and versions.
2. State how AnchorBOM differs from each official verifier (imgtool, espsecure, mkimage/fit_check_sign, rauc): they
   check a signature against a key you supply; they do not tell you the key is a public sample key or compare the
   result with a BOM's claims. Each such statement is confirmed against that tool's own documentation first, with the
   doc URL recorded in `paper/notes/verifier-docs.md`.
3. "Sample key" always means a key in AnchorBOM's catalog; every use states the catalog's size and sources.
4. Never print a bare "verified". Signature status and trust are separate (§4.2) and are always named as such.
5. Four formats only (MCUboot, ESP-IDF Secure Boot v2, U-Boot FIT, RAUC). No claim of router package-key checking
   unless the stretch item S-OWRT is built and evaluated. OpenWrt FIT sweep results are described exactly as observed.
6. FIT wording depends on the configuration-signature outcome (§5.3).
7. Constructed and synthetic cases are labelled as such. Mutability, fuse state and support periods that come from a
   declaration or documentation are labelled with that source, never as read from the image.
8. Constructed-case precision and recall show correctness on constructed cases, not field detection rates. Labels for
   injected claim faults come from the injector, not from the oracle. The official verifiers are ground-truth oracles,
   not expert review; no independent expert review was done.
9. Unsigned images from open-source projects are observed facts, not vulnerabilities, and each is shown next to that
   project's own documentation on how it expects signing or update verification to work.

## 2. Scope

### 2.1 Must-haves (all four formats, built in this order)

1. **MCUboot** end to end first (extract, verify claims, report, evaluate, harness) so a submittable slice exists early.
2. **ESP-IDF** app images with Secure Boot v2 signature blocks and the partition table.
3. **U-Boot FIT** signature and hash nodes (configuration-signature verification is a required attempt, §5.3).
4. **RAUC** bundles (CMS signature, plain and verity formats).

Plus: claim verification across SBOM, CBOM and AI-BOM; the sample-key catalog; the root-of-trust knowledge base;
mutability-aware quantum expiry with the timeline; the static HTML report; the evaluation; the paper; the harness.

### 2.2 Stretch (built last, each droppable without breaking anything)

| Id | Item |
|---|---|
| S-ESP | Case B: an ESP32-S3 edge-AI camera case (ROM verifier from documentation, a model in an unsigned data partition), second case study for the paper and video |
| S-OWRT | OpenWrt package-signing trust keys (`/etc/opkg/keys/` usign; `apk` keys on 25.12) as the router case |
| S-PQC | A PQC-signed positive control (if any of the four formats can carry one with the installed tools) |
| S-BASE | The droppable baselines: sbomqs, cdxgen, binwalk + keyword scan |

**Deliberate change from the brief:** the brief's must-have 1 lists OpenWrt's package-signing keys as the router
case. The user moved it to stretch (S-OWRT) on 2026-12-10. Until S-OWRT is built and evaluated, no deliverable claims
router package-key checking.

### 2.3 The demo money shot (about 15 seconds; lands at the end of slice 1)

1. One command runs on the demo case (`./pipeline_harness/anchorbom/run.sh`).
2. The vendor CBOM says "firmware signing: ECDSA-P256, crypto-agile" and declares the signing key as secured by an
   HSM (approved by the user). What `cyclonedx validate` and `sbom-tools` do with it is stated **only as observed
   in a real run** of the pinned versions on the committed demo BOM, with the command and its output saved under
   `eval/results/baselines/demo/`. The expected behaviour is that `cyclonedx validate` accepts the BOM and
   `sbom-tools` schedules P-256 for migration. If either behaves differently, the task that runs them stops BLOCKED,
   the user is told, and the demo and paper wording follows what was observed.
3. AnchorBOM's report shows the claim **Contradicted**, with two labelled reasons:
   - the image is signed with a catalogued public sample key (MCUboot `root-ec-p256.pem`): **from image bytes**;
   - the key sits in a verifier declared write-protected with no update path: **from declaration**.
4. On the timeline, the device's bar turns red where the IR 8547 (final) disallowance date, read from the primary
   source (§7.3), cuts through its declared support period (support declared until 2037-12-31).

If the real-image sweep finds a real sample-key-signed release, the user decides whether and how it appears (§9.3);
until then the demo uses the constructed case, labelled "constructed".

### 2.4 The demo case (D20, as approved with the payload change)

Case id `demo-edge-sensor` (fictional device "Demo edge sensor (constructed)", firmware 1.0.0). Committed under
`1_analysis_object/anchorbom/samples/demo-edge-sensor/`:

- **Payload:** the real Zephyr sample `samples/modules/tflite-micro/hello_world`, built for `nrf52840dk/nrf52840` at
  Zephyr commit `fbe7a22abedfb04820714736a8038bb6af8c9751` by the Renode Zephyr dashboard (public CI), fetched from
  `https://zephyr-dashboard.renode.io/zephyr/fbe7a22abedfb04820714736a8038bb6af8c9751/nrf52840dk_nrf52840/tensorflow_lite_micro/tensorflow_lite_micro.bin`
  (59,880 bytes, sha256 `83c6fee198776c3b6c12747a5f0583d3eec8907859c78f22bdf9d15c25a0c812`). Built with picolibc. It
  embeds the sample's TFLite model (2,488 bytes, sha256
  `b8ba5f16b2427f043058c4ee9d22558dc31a7f162a0e2f053712118088d524dc`) at byte offset 46392, byte-identical to the
  `g_model` array in Zephyr's `samples/modules/tflite-micro/hello_world/src/model.cpp` at that commit (Apache-2.0,
  The TensorFlow Authors).
- **Licence:** the binary's licence follows its sources: Zephyr (Apache-2.0), TensorFlow Lite Micro (Apache-2.0),
  CMSIS (Apache-2.0), nrfx (BSD-3-Clause), picolibc (BSD-style). All permit redistribution with notices, so the
  binary is committed with `PROVENANCE.md` and `NOTICE` beside it. The hosting site states no separate terms; this is
  recorded.
- **Signed image** `artifacts/app.signed.bin`: the payload signed with `imgtool` 2.5.2, key MCUboot `root-ec-p256.pem`
  (private half fetched at build time from `mcu-tools/mcuboot` at a pinned commit into a temporary folder, deleted
  after, never committed), `--header-size 0x200 --pad-header --align 4 --version 1.0.0 --slot-size 0x76000` (slot0
  size from the board's own devicetree, `nrf52840_partition.dtsi`), default KEYHASH TLV. Labelled constructed: the
  payload is real; the signing is ours; the image is only parsed, never executed.
- **Not bootable as built (checked 2026-12-10):** the dashboard build is not configured for MCUboot chain-loading
  (`# CONFIG_BOOTLOADER_MCUBOOT is not set`, `CONFIG_FLASH_LOAD_OFFSET=0`, `# CONFIG_USE_DT_CODE_PARTITION is not
  set` in its published `-config`), and its vector table puts the reset handler at `0x1f71`, linked at flash address
  0 rather than in slot 0 at `0xc000`. The signed image is a valid MCUboot image for static analysis; MCUboot would
  not boot it as built. `PROVENANCE.md`, the paper and the video script say so in those words.
- **Model partition** `artifacts/model.bin`: the same 2,488 model bytes as a separate, unsigned partition file.
- **Declared BOM** `declared/vendor.cdx.json` (CycloneDX 1.6): SBOM components (the Zephyr application 1.0.0, MCUboot
  as bootloader), CBOM (algorithm asset ECDSA-P256 for firmware signing with property `vendor:crypto-agility` =
  `crypto-agile`; key asset with `securedBy.mechanism` = `HSM`), ML-BOM (the model, with its sha256).
- **Device declaration** `device.json`: chip nRF52840, first-stage verifier MCUboot, the MCUboot key hash of the
  public key built into the bootloader (the device-side trust anchor), bootloader flash write-protected, no bootloader
  update path, support end 2037-12-31, each field with a source quote marked "constructed declaration".
- **Trust shown for the demo:** "signature matches key `root-ec-p256` (from image bytes)"; "device trusts this key:
  declared anchor (from declaration)", because the bootloader key hash in `device.json` equals the key's MCUboot key
  hash. The image's own `KEYHASH` TLV only names the key the image claims; it is never a trust anchor.

## 3. Architecture

### 3.1 Repo layout (D1, D2)

```
LICENSE                                   MIT
README.md                                 schema R3-cli-tool v1 (§12)
1_analysis_object/
  general/regulations/README.md           upstream copy + IR 8547 final, CNSA 2.0, CISA 2026 entries (§11.3)
  general/specifications/README.md        upstream copy + CycloneDX 1.7, IR 8547 final
  anchorbom/
    README.md
    samples/<case-id>/                    committed cases (demo-edge-sensor, plus small per-format cases)
    catalog/sample-keys.json              sample-key catalog: public halves + fingerprints only
    kb/root-of-trust.json                 root-of-trust knowledge base, every entry cited
    policy/pqc-dates.json                 IR 8547 final + CNSA 2.0 dates, page-cited (first-wave task)
    schemas/                              CycloneDX 1.4-1.7 JSON schemas, cryptography-defs.json (Apache-2.0), device.schema.json
2_preprocess/anchorbom/README.md          points to the extraction code in stage 3 (JBomAudit precedent)
3_security_analysis/anchorbom/
  README.md
  requirements.txt                        cryptography==51.0.1, asn1crypto==1.5.1
  anchorbom/                              the package (§3.3)
  tests/
4_analysis_output/anchorbom/
  README.md
  example_run/demo-edge-sensor/           committed example: cbom.cdx.json, findings.json, report.html
pipeline_harness/anchorbom/
  README.md
  run.sh
eval/                                     evaluation (not part of the pipeline PR); own venv eval/.venv
  requirements-eval.txt
  catalog/  construct/  inject/  sweep/  baselines/  metrics/  results/
  FREEZE.json                             written at the freeze (§9.5)
  .cache/   .private/                     gitignored
paper/                                    acmart sigconf source; generated/ holds number macros and figures
docs/                                     spec, plans, manifest, gates, tollgate, guide, resources
```

### 3.2 Stages (Track 2's pipeline, one run per case folder)

| Track 2 stage | Where | What happens |
|---|---|---|
| collect | `1_analysis_object/anchorbom/samples/<case>/` | `case.json` (schema below) lists the artifacts (images, partitions, release-package files), the declared BOMs, `device.json`, optional public keys or keyrings |
| extract, normalise | code in `3_security_analysis/anchorbom/anchorbom/formats/` (documented by `2_preprocess/anchorbom/README.md`) | detect each artifact's format; parse it; list signing assets, artifacts with sha256, AI model occurrences; normalise algorithm names to `cryptography-defs` naming; fingerprint keys |
| compare, flag | `anchorbom/cbom.py`, `rules/`, `catalog.py`, `rot.py`, `expiry.py` | generate the evidence-backed CBOM; run the finding rules; match keys against the catalog; resolve mutability and expiry |
| results | `4_analysis_output/anchorbom/` | `cbom.cdx.json`, `findings.json`, `report.html` |

**`case.json`** (JSON Schema committed as `schemas/case.schema.json`): `id` (folder name), `title`, `constructed`
(bool; constructed cases are labelled in every output), `artifacts` (list of `{"path", "role", "name"}`, optional
`"format"` hint and `"partition"` `{"offset", "size"}`), `declared` (list of BOM paths), `device` (path to
`device.json` or null), `pubkeys` (list of PEM paths, optional), `keyring` (PEM bundle path or null). Every path is
relative to the case folder and must resolve inside it.

**Data root:** the package finds `catalog/`, `kb/`, `policy/` and `schemas/` under
`1_analysis_object/anchorbom/`, located from the package's own path (`Path(__file__).resolve().parents[3]` is the
repo root, the same in this repo and in the pipeline repo after the PR). `--data-root PATH` overrides it.
`4_analysis_output/anchorbom/latest/` is gitignored; `example_run/` is committed.

### 3.3 Package modules (one responsibility each)

| Module | Responsibility |
|---|---|
| `anchorbom/model.py` | dataclasses of §4 and their `to_dict()` |
| `anchorbom/caseio.py` | read `case.json`, `device.json`, declared BOM files; sha256 of artifacts |
| `anchorbom/detect.py` | sniff an artifact's format from magic bytes |
| `anchorbom/keys.py` | public-key loading and fingerprints (SPKI SHA-256; format-native digests) |
| `anchorbom/algorithms.py` | scheme names normalised to `cryptography-defs.json` families; classical security bits |
| `anchorbom/formats/mcuboot.py` | MCUboot header and TLV parsing, hash and signature check |
| `anchorbom/formats/espidf.py` | ESP app image, app description, Secure Boot v2 signature blocks |
| `anchorbom/formats/esp_partitions.py` | ESP partition table |
| `anchorbom/formats/fdt.py` | minimal flattened-device-tree reader (D3) |
| `anchorbom/formats/fit.py` | FIT images, hash nodes, signature nodes, image and configuration signature checks |
| `anchorbom/formats/rauc.py` | RAUC bundle trailer, CMS, plain and verity payload checks, manifest |
| `anchorbom/formats/cms.py` | CMS SignedData parsing via asn1crypto |
| `anchorbom/models_ai.py` | TFLite detection, flatbuffer extent, byte-identical occurrence search |
| `anchorbom/catalog.py` | sample-key catalog lookup |
| `anchorbom/rot.py` | root-of-trust KB lookup and mutability resolution |
| `anchorbom/policy.py` | load `pqc-dates.json`; deprecated and disallowed dates per algorithm |
| `anchorbom/expiry.py` | quantum-expiry dating per stage and per device |
| `anchorbom/bomload.py` | load declared CycloneDX 1.4-1.7; extract declared claims |
| `anchorbom/coverage.py` | map artifacts and declared components to signature coverage |
| `anchorbom/rules/*.py` | one module per finding family (§6) |
| `anchorbom/cbom.py` | emit the CycloneDX 1.7 CBOM |
| `anchorbom/findings_json.py` | emit `findings.json` |
| `anchorbom/report/` | the HTML report generator and its templates (§10) |
| `anchorbom/cli.py`, `__main__.py` | `scan` and `run` commands (D12) |

Runtime dependencies are only `cryptography==51.0.1` and `asn1crypto==1.5.1` (D3). No external tool is called at
runtime. Code is Python 3.9-compatible: `from __future__ import annotations`, no `match`, no PEP 604 unions evaluated at
runtime, no `str.removeprefix`-era assumptions beyond 3.9.

## 4. Data model

### 4.1 Types (exact names fixed in the core plan)

- **`Evidence`**: `source` (`image` | `declaration` | `documentation`), `locator` (`{"artifact": path, "offset": int,
  "length": int}` or `{"file": path, "pointer": json-pointer}` or `{"url": str, "section": str}`), `technique`
  (`binary-analysis` | `hash-comparison` | `signature-check` | `manifest-analysis` | `declaration` | `documentation`),
  `proof` (hex digest, short hex excerpt, or quoted text).
- **`Artifact`**: `path`, `role` (`image` | `partition` | `package-file` | `subimage` | `bundle-image`), `name`,
  `sha256`, `size`, `parent` (for sub-artifacts), `offset`.
- **`SigningAsset`**: `id`, `format`, `stage` (verifying-stage id, e.g. `mcuboot`, `esp32-rom`, `uboot`, `rauc`),
  `scheme` (normalised, e.g. `ECDSA-P256-SHA256`), `family`, `key_bits`, `curve`, `hash_alg`, `key_fingerprints`
  (`{"spki-sha256": hex, "mcuboot-keyhash": hex, ...}`), `key_source` (`embedded` | `key-hash-only` | `certificate` |
  `supplied`), `signature` (§4.2), `trust` (§4.2), `catalog_match` (catalog entry id or null: a fact about the key's
  identity, never a trust anchor), `covers` (artifact ids), `certificate` (subject, issuer, not before/after,
  self-signed, serial), `evidence` (list).
- **`ModelOccurrence`**: `format` (`tflite`), `artifact`, `offset`, `length`, `sha256`, `length_method`
  (`byte-identical-match` | `flatbuffer-extent`).
- **`DeclaredClaim`**: `bom_file`, `pointer`, `bom_ref`, `kind`, `value`.
- **`Finding`**: `key` (e.g. `S4:Sample-key signature`), `rule`, `taxonomy`, `verdict` (§4.3), `risk` (bool),
  `policy` (citation or null), `subject` (bom-ref or asset id), `declared`, `observed`, `reasons` (list of `{"text",
  "evidence": Evidence}`).
- **`Expiry`**: `stage`, `scheme`, `quantum_vulnerable`, `deprecated_after`, `disallowed_after`, `policy_citation`,
  `mutability` (`locked` | `migratable` | `unknown`), `mutability_evidence`, `support_end`, `support_evidence`,
  `exposure_years`.

### 4.2 Signature versus trust (user change, section 1)

- `signature` says what the bytes show: `matches-key` (the signature checks against the named public key),
  `does-not-match`, `key-unavailable` (no public key to check against), `not-checked` (format part not checked, with a
  reason).
- `trust` says whether the device trusts that key: `{"anchor": "keyring" | "key-digest" | "documented-anchor" |
  "declared-anchor" | "none", "evidence": Evidence}`. Trust is established only from a supplied keyring, a
  device-side key digest supplied with the case (for example an eFuse key digest or the key hash built into a
  bootloader), or a documented or declared anchor, and is labelled with that evidence source. A digest the image
  carries about itself (MCUboot `KEYHASH`, a FIT `key-name-hint`) only names the key the image claims and never
  establishes trust. With no anchor, `trust.anchor` is `none` and the report says "device trust not established".
- The report, paper, README and video never print a bare "verified"; `paper/tools/lint_words.py` runs over the
  generated report text, `paper/`, `README.md` and, at Step 2.5, the video script, and fails on the word "verified"
  outside the phrase "verified boot" (U-Boot's own feature name) and quoted tool output. This spec and the plans are
  internal documents and are not linted; public prose says "primary-source" or "final" for the IR 8547 dates.

### 4.3 Verdicts and risk

Every finding has exactly one verdict, relative to the declared BOMs:

| Verdict | Meaning |
|---|---|
| `supported` | the BOM declares it and the evidence agrees |
| `contradicted` | the BOM declares it and the evidence disagrees |
| `undeclared` | the evidence shows it and the BOM does not declare it |
| `needs-review` | AnchorBOM cannot decide automatically (e.g. mutability unknown, FIT configuration signature not reproduced) |
| `unverifiable` | the evidence is unavailable (encrypted content, missing key, parse failure) |

`risk: true` marks a security-relevant condition independent of the verdict (e.g. a weak key that the BOM declares
truthfully is `supported` and still `risk: true`). Each risk carries its policy citation.

**Claim aggregation for the report:** each declared signing claim group (a CBOM algorithm asset, its key asset and its
agility properties) takes the most severe verdict of its findings, ordered `contradicted` > `undeclared` >
`unverifiable` > `needs-review` > `supported`, and lists every contradicting reason with its evidence source.
A finding belongs to a group only when its `subject` is the bom-ref of that group's algorithm, key or certificate
asset (S1-S7, and P1 on a declared asset). Findings with no declared subject (S8, S9, undeclared C1/C2, Q1, Q2, P1 on an
undeclared asset) belong to no group: they appear in their own report sections and in the device summary counts,
and never change a group's verdict. The hero's device verdict is the most severe group verdict, shown with the
count of findings outside any group.

### 4.4 Date-dependent checks (user change, section 1)

Every date-dependent check (certificate expiry, policy deadlines, the timeline's "today" mark) uses `--as-of
YYYY-MM-DD`. Default is the current UTC date, and the value used is always recorded in `findings.json`. The
evaluation and the committed example use `--as-of 2026-12-12`.

## 5. Formats

Each format has an **oracle** (official tool) used only in the evaluation and its tests, never at runtime.

### 5.1 MCUboot (oracle: imgtool 2.5.2 `dumpinfo`, `verify`, `getpubhash`)

Parse the 32-byte header (`IMAGE_MAGIC 0x96f3b83d`, load address, header size, protected TLV size, image size, flags,
version major.minor.revision+build), the protected TLV area (`0x6908`) and the unprotected TLV area (`0x6907`). TLVs:
`KEYHASH 0x01`, `PUBKEY 0x02`, `SHA256 0x10`, `SHA384 0x11`, `SHA512 0x12`, `RSA2048_PSS 0x20`, `ECDSA_SIG 0x22`,
`RSA3072_PSS 0x23`, `ED25519 0x24`, `SIG_PURE 0x25`, `ENC_*` `0x30`-`0x34`, `SEC_CNT 0x50`, `BOOT_RECORD 0x60`.
Re-compute the image hash over header + payload + protected TLV area; check the signature against: the `PUBKEY` TLV
key, else a catalog key whose MCUboot key hash equals `KEYHASH`, else a key supplied with `--pubkey`. Report version,
security counter, encryption flag (`IMAGE_F_ENCRYPTED`; payload then `unverifiable`). Exact byte semantics come from
`boot/bootutil/include/bootutil/image.h` and `scripts/imgtool/image.py` at pinned `mcu-tools/mcuboot` commit; the
plan pastes them into the tasks.

### 5.2 ESP-IDF (oracle: esptool 5.7.0 `espsecure signature-info-v2`, `verify-signature`, `digest-sbv2-public-key`)

Parse the app image header (magic `0xE9`), segments, checksum and appended SHA-256; the `esp_app_desc_t` (version,
IDF version, project name). Parse Secure Boot v2 signature blocks (magic `0xE7`) after the image at 4 KiB alignment:
RSA-3072-PSS and ECDSA P-256/P-384 variants per `secure-boot-v2.rst`; compute the SBV2 public-key digest; check the
signature over the image digest. Parse the partition table (entries magic `0xAA50`, MD5 entry `0xEBEB`); app
partitions are covered by Secure Boot, data partitions are not (documentation citation). Exact layouts are pasted
from `espsecure` source and the docs at pinned esptool/esp-idf commits in the plan.

### 5.3 U-Boot FIT (oracle: `mkimage`, `dumpimage -l`, `fit_check_sign`, u-boot-tools 2025.10)

A minimal FDT reader (D3) walks the structure block. AnchorBOM lists `/images/*` (data, `hash-*` nodes with `algo` and
`value`), `/configurations/*` and every `signature-*` node (`algo`, `key-name-hint`, `padding`, `sign-images`,
`hashed-nodes`, `value`). It checks every hash node, and checks image-level signatures when a public key is supplied.

**Configuration-level signatures (user change 3):** verification is a **required attempt** inside the FIT slice.
U-Boot's `doc/usage/fit/signature.rst` explains that signing images alone allows a "mix and match attack" and that
signed configurations are the solution; it documents the region list `mkimage` signs (root node, the configuration
node, each signed image node and its hash nodes, and the string table). AnchorBOM implements that region hashing and
is tested against `mkimage` + `fit_check_sign` on signed, tampered and wrong-key cases. If it matches the oracle on
all of them, the claim covers FIT configuration signatures; if not, AnchorBOM ships them as `needs-review`
("signature present; not checked by AnchorBOM") and the paper, README and video narrow the FIT wording to "hash
nodes checked, signature scheme and key hint extracted".

### 5.4 RAUC (oracle: `rauc info`, rauc 1.11.3)

Read the trailer (last 8 bytes: big-endian signature size), split payload and CMS. Parse CMS SignedData via
asn1crypto: signer certificate, chain, signature algorithm, signed attributes. Plain format: the detached signature
covers the SquashFS payload; check digest and signature. Verity format: the attached CMS carries the manifest; check
the signature, parse the manifest (`[bundle] format`, `verity-hash`, `verity-salt`, `verity-size`; `[image.*]`
`sha256`, `filename`, `size`) and re-compute the dm-verity root hash over the payload. The chain to a trusted keyring
is checked only when a keyring is supplied (`trust.anchor` = `keyring`); the HAOS case supplies Home Assistant's
published keyring certificate (`documented-anchor`). Certificate validity uses `--as-of`.

### 5.5 AI models (D13)

TFLite only. Detection by the `TFL3` file identifier at model offset +4. Coverage matching:
1. For each declared ML-BOM model with a sha256, find artifacts whose sha256 equals it (a standalone file or
   partition); take those bytes and search for byte-identical occurrences inside every artifact (`byte-identical-match`).
2. For a declared model with no standalone copy, compute the flatbuffer extent at each `TFL3` occurrence and test the
   sha256 of extent lengths rounded up to 1, 4, 8 and 16 bytes (`flatbuffer-extent`).
3. A detected TFLite model that matches no declared model is `undeclared`.
Other model formats are a stated limitation.

### 5.6 Untrusted input (user security rule)

Downloaded firmware and release archives are untrusted data: only parsed, never executed. Archives (zip, tar) are
unpacked by AnchorBOM's evaluation helpers with path-traversal checks (reject absolute paths, `..` components,
symlinks and hard links pointing outside the target) and size limits (per-member 512 MiB, total 2 GiB, member count
10,000, compression ratio 200). Parsers bound every length field against the artifact size before reading. Python
reading downloads runs with `-I` where it is a standalone script.

## 6. Finding classes

| Key | Rule (one sentence) | Verdict basis | Risk | Track 2 taxonomy / brief class |
|---|---|---|---|---|
| `S1:Signing algorithm mismatch` | declared signing algorithm vs extracted scheme family | supported / contradicted | no | (claim mismatch) |
| `S2:Signing key size mismatch` | declared key size or curve vs extracted | supported / contradicted | no | (claim mismatch) |
| `S3:Signing key identity mismatch` | declared key fingerprint or certificate vs extracted | supported / contradicted | no | (claim mismatch) |
| `P1:Deprecated or weak signing algorithm` | image-only, with or without a claim: at `--as-of`, the extracted scheme is already deprecated or disallowed for signature generation, or its key size or hash is below the SP 800-131A r2 minimum (security strength under 112 bits, e.g. RSA under 2048 bits, SHA-1 signatures) | supported if declared, undeclared if not | yes | deprecated cryptographic primitive; weak key size |
| `S4:Sample-key signature` | the signing key is in the catalog and the signature matches it | contradicted if the BOM claims the key is protected (e.g. `securedBy`) or names a different key; supported if the BOM declares that exact key; undeclared otherwise | yes | new: signature made with a sample key |
| `S5:Signer certificate validity` | signer certificate expired at `--as-of` or self-signed | per declared certificate fields, else undeclared | yes | expired or self-signed certificate |
| `S6:Execution environment claim` | declared `executionEnvironment` vs the verifying stage's location | supported / contradicted / needs-review | no | unverifiable provenance claim |
| `S7:Agility or PQC-readiness claim` | declared "crypto-agile" / "PQC-ready" statements vs mutability and scheme | supported / contradicted / needs-review | no | unverifiable provenance claim |
| `S8:Undeclared signing asset` | a signing asset in the image with no CBOM entry | undeclared | no | missing component |
| `S9:Unsigned image` | a format that supports signing carries no signature (observed fact) | supported if declared unsigned, else undeclared | no | (observed fact) |
| `C1:Component outside signature coverage` | a declared SBOM component, matched by hash to an artifact, that no signature covers | supported / contradicted (vs any integrity claim) / undeclared | yes | new: component outside integrity coverage |
| `C2:AI model outside signature coverage` | the same for declared ML-BOM models, and undeclared detected models | as C1 | yes | new; missing AI model metadata |
| `C3:Boot-chain component version mismatch` | image-header version vs declared SBOM version | supported / contradicted | no | incorrect component version |
| `Q1:Immutable quantum-vulnerable root` | a stage is `locked` and its scheme is quantum-vulnerable | supported if declared, else undeclared | yes | new: immutable quantum-vulnerable root |
| `Q2:Quantum expiry before end of support` | the disallowed-after date falls before the declared support end | undeclared (no BOM field exists) | yes | new (discussion) |

Mutability `locked` requires a documented or declared statement that the verifier or its key cannot change; else
`unknown` and S7/Q1 become `needs-review` (D10). P1 thresholds come from SP 800-131A r2 (RSA below 2048 bits and
equivalent are weak) and the primary-source IR 8547 dates (D11). P1 fires only on what is deprecated or disallowed
**at `--as-of`**; a scheme merely scheduled for deprecation (ECDSA P-256 before 2030, for example) does not fire P1
and is the business of Q1 and Q2 and the expiry timeline.

## 7. Catalog, knowledge base, policy

### 7.1 Sample-key catalog (D9)

Harvested by `eval/catalog/harvest.py` (needs network; not run by `run.sh`) from pinned commits of a fixed source
list: `mcu-tools/mcuboot`, `TrustedFirmware-M/trusted-firmware-m`, `zephyrproject-rtos/zephyr`, `nrfconnect/sdk-nrf`,
`espressif/esp-idf`, `u-boot/u-boot`, `rauc/rauc`. It lists each repo tree at the pinned commit, takes files whose
content contains a PEM private key, keeps signing-capable keys (RSA, EC P-256/P-384, Ed25519), derives the public
half and writes, per key: source repo, commit, path, algorithm, size or curve, SPKI SHA-256, MCUboot key hash, ESP
SBV2 key digest (RSA-3072 and ECDSA keys), and the public key PEM. Private halves never touch git. The catalog's size
and sources are stated wherever "sample key" is used.

### 7.2 Root-of-trust knowledge base

`kb/root-of-trust.json` entries: `id`, `applies_to` (format + chip family or verifier), `verifying_stage`,
`location` (`rom` | `otp-or-efuse-digest` | `flash-bootloader` | `os-userspace`), `algorithm_fixed_by`
(`silicon` | `fuse` | `bootloader-build` | `updatable`), `revocation`, `citations` (URL, section, quoted sentence,
retrieved date). Entries are written only for the platforms the cases use, and every value is `documentation`.

### 7.3 Policy dates (first wave, user condition 1)

Task `core:0.1` downloads NIST IR 8547 (final, 2026) and the NSA CNSA 2.0 primary source, reads the relevant tables,
and writes `policy/pqc-dates.json` with each date, page and quoted line. It compares them with the brief's secondary
values (RSA, ECDSA, EdDSA, DH at all approved strengths: deprecated after 2030, disallowed after 2035; CNSA 2.0:
software and firmware signing exclusively CNSA 2.0 by 2030). **If any value differs, the task stops BLOCKED and the
orchestrator tells the user before any task that depends on the dates runs.** Every rule, the expiry, the report
timeline and the paper read dates only from this file.

## 8. Outputs

- **`cbom.cdx.json`**: CycloneDX 1.7, `cryptographic-asset` components for each algorithm, key and certificate of
  the signing chain, with `evidence.identity[].methods[].technique` and occurrences; namespaced properties
  `anchorbom:evidence-source`, `anchorbom:signature`, `anchorbom:trust-anchor`, `anchorbom:mutability`,
  `anchorbom:mutability-source`, `anchorbom:quantum-expiry`. Validated against `bom-1.7.schema.json` in tests.
- **`findings.json`**: `tool`, `version`, `as_of`, `case`, `inputs` (path + sha256), then keyed buckets per finding key
  (JBomAudit style), each finding with its `proof`; an `undetermined` bucket listing `needs-review` and `unverifiable`
  findings, stated as neither a pass nor a finding; `summary` counts per verdict; `claims` (aggregated, §4.3);
  `expiry` list.
- **`report.html`**: §10.

## 9. Evaluation

### 9.1 Corpora

1. **Constructed benchmark (labelled):** per format, a matrix built with the official tool: schemes × key kinds
   (fresh key, catalogued sample key, wrong key at check time) × carriage (MCUboot PUBKEY/KEYHASH; FIT image or
   configuration signature, signed/tampered/wrong-key; RAUC plain/verity, valid/expired certificate). Payloads are
   real public binaries from the sweep cache or the committed Zephyr payload. Extraction labels come from the oracle.
   On top, **fault-injected declared BOMs**: per image, one clean control plus one variant per fault type (wrong
   algorithm, wrong size, wrong key, false agility or PQC claim, false `securedBy`, omitted signing asset, wrong
   certificate fields, component or model outside coverage, wrong boot-component version), seeded. Fault labels come
   from the injector. About 120 images per split.
2. **Real-image sweep:** §9.3.
3. **Device cases:** `demo-edge-sensor`, and S-ESP if built.

### 9.2 Research questions and metrics

- **RQ1 extraction:** per-field agreement with the oracle (scheme, key size or curve, key fingerprint or key hash,
  covered images, signature status) on constructed and real images where the oracle runs.
- **RQ2 claim verification:** precision, recall, false-positive rate, false-negative rate per finding class on the
  held-out split, including clean controls.
- **RQ3 baselines:** a capability matrix (can the tool express or check this finding class at all, from its docs and
  its run) reported separately from detection metrics, which are computed only for classes a tool claims to cover;
  other cells read "not supported", never "miss". bomcheck-iot and other rival entries are not installed or run; their
  capabilities appear "from its README, not run", with repo commit and date read.
- **RQ4 landscape:** "N of M sampled releases", with the selection method; no generalisation beyond the sample.
- **RQ5 runtime:** per artifact and per MB, with the WSL host stated.
- All proportions with Wilson 95% intervals (computed in-house, D17). Every false positive and false negative is
  listed with its cause (error analysis).

**Label source per finding class (RQ2).** A class gets a held-out precision and recall figure only if its labels come
from somewhere other than AnchorBOM's own rules:

| Classes | Label source |
|---|---|
| S1, S2, S3, S7, C3; S4 and S5 when the fault is a false `securedBy` or wrong certificate fields; S8 (omitted asset); C1, C2 (component or model outside coverage) | the injector (which fault it wrote into the declared BOM or `device.json`), on top of oracle-confirmed extraction |
| S4 (signed with a catalogued sample key) | the constructor (which key it signed with), confirmed by the oracle checking the signature with that key's public half |
| S5 (expired or self-signed signer certificate) | the constructor (certificate dates and issuer it generated), confirmed by `rauc info` |
| S9 (unsigned) | the constructor (unsigned variant), confirmed by the oracle showing no signature |
| P1 | the oracle-reported scheme and key size, looked up in the policy table; constructed positives are FIT `sha1,rsa2048` images if the installed `mkimage` can still produce them, otherwise P1 has no constructed positive and no figure |
| S6, Q1, Q2 | no independent label source (they rest on the knowledge base and declarations): shown on the device cases, reported without a precision and recall figure, and the paper says so |

### 9.3 Real-image sweep (user conditions)

- **Frozen before running:** each sweep part commits its query list, selection rule and the resulting release list
  before any fetch. For the MCUboot-family part, where a sample-key hit could name a vendor, the committed freeze is
  the queries, the selection rule and a sha256 commitment of the candidate list; the list itself stays in
  `eval/.private/` (gitignored) until the user clears publication.
- **Parts and caps:** MCUboot-family public release assets from GitHub (Zephyr and nRF Connect SDK projects; 100 MB
  total, 10 MB per file); ESPHome, Tasmota and WLED release binaries (50 MB); OpenWrt 25.12.6 FIT images (150 MB,
  archive mirror fallback, retries); Home Assistant OS 18.5 `haos_rpi4-64` and `haos_yellow` bundles (pinned sha256).
- **Sample-key hit:** the sweep writes hits only to `eval/.private/hits.json` under anonymous ids (Vendor-1,
  Product-1); the task stops BLOCKED; nothing names the vendor or product until the user decides. Default: anonymised
  until the vendor has been told.
- **No hit, list published:** if the MCUboot-family part finds no sample-key hit, its candidate list moves from
  `eval/.private/` to `eval/sweep/mcuboot/candidates.json` and is committed (its sha256 must equal the frozen
  commitment), so the result can be reproduced.
- **Unsigned images** are reported as observed facts with the project's own documentation cited beside them.
- Results are reported as "N of M sampled releases" with how they were chosen; finding no sample-key release is a
  result and is reported.

### 9.4 Baselines (required first; pinned by version and sha256 in `eval/baselines/manifest.json`)

| Tool | Class | Version | Status |
|---|---|---|---|
| cyclonedx-cli `validate` | schema validator | v0.33.1 | required |
| sbom-tools | SBOM/CBOM grader incl. IR 8547 / CNSA 2.0 PQC deadlines | 0.4.0 | required |
| CBOMkit-theia | crypto scanner | v1.3.0 (commit `387eaa41…`) | required |
| sbomqs | SBOM quality/compliance grader | v2.1.4 | droppable |
| cdxgen | CBOM/SBOM generator | 13.9.0 | droppable |
| binwalk + keyword scan | firmware analysis | 2.3.4 | droppable |
| bomcheck-iot | rival entry | not run | README only |

Runners start once slice 1's cases and findings format exist, in parallel with slices 2 to 4, required ones first.

### 9.5 Freeze and splits (user changes)

- A **dev split** (seed `dev-20261211`) is used while writing rules.
- At the freeze, `eval/FREEZE.json` records the sha256 of every file that can change a result: everything in
  `3_security_analysis/anchorbom/anchorbom/` except `anchorbom/report/` (the report generator and its vendored skill
  files, which only render `findings.json`); `1_analysis_object/anchorbom/catalog/`, `kb/`, `policy/` and
  `schemas/`; `3_security_analysis/anchorbom/requirements.txt`; and `eval/construct/` and `eval/inject/` (the case
  generator).
- **The report exclusion is tested:** `tests/test_report_independence.py` runs the analysis in a subprocess with
  `anchorbom.report` made unimportable and `--no-report`, runs it again normally, and asserts the two `findings.json`
  files are byte-identical.
- Only then is the **held-out split** generated (seed `heldout-20261212`, new payload subset, fresh keys, new device
  names). The held-out task's gate refuses to run if any frozen file's hash differs.
- If anything is fixed after a held-out run, a **new** held-out split is generated (seed suffix incremented), the old
  results are kept in `eval/results/superseded/`, and the paper says so.
- Headline numbers come from held-out only; dev numbers go in the appendix.

### 9.6 Checkpoints during the evaluation

- **After slice 1:** MCUboot-only metrics on the **dev split** flow into a compiling paper that could be submitted as
  it stands. There is no freeze and no held-out split yet, so that paper's results section labels every number
  "dev split, not held-out", and `numbers.tex` carries the split name in each macro's source comment. This is a
  fallback, not the final numbers.
- **At the freeze:** the freeze is always taken over the whole package as it then stands (§9.5). If a later format is
  not finished and evaluated by the freeze, the orchestrator tells the user, the freeze is taken at the narrowed
  scope, the held-out split covers only the finished formats, and the claim narrows to them. Held-out numbers then
  replace the dev-split numbers in the body.

## 10. The report (the only web UI)

- **Source of truth:** design-taste-frontend (`~/.claude/skills/design-taste-frontend/`). Every UI task's executor
  reads its `SKILL.md` in full before writing code. A UI task is accepted only after the skill's `scripts/gate.mjs`
  reaches `GATE: PASS` and its section 5 checklist passes on the committed example report(s); every waiver is listed
  to the user with its reason before acceptance.
- **Kind:** software (developer tool): `page type` software, `site-kind` software. Palette `cool-grey-cobalt` (bg
  `#eef0f3`, surface `#e2e5ea`, ink `#0b0c0e`, accent `#1f2de6`); type pairing `sora` (Sora / Figtree + Martian Mono);
  radius `sharp`. Hero, close, footer, rhythm, buttons, mark and moment are dealt by the skill's own commands when the
  report plan is written, and the dealt results are pasted into the plan.
- **User rules:** cobalt only as a small accent on grey, never a page or section background; every verdict carries a
  text label so the report reads in greyscale print; evidence-source label on every finding; no bare "verified".
- **Screens:** (1) hero: device, aggregated verdict with label, one hard fact, "Download the CBOM", the timeline as the
  product's own UI; (2) signing chain: each stage with signature status and trust anchor shown separately; (3) claims
  checked; (4) coverage of SBOM components and AI models; (5) quantum expiry with citations and mutability source;
  (6) method and limits (automated / declared / documented / unverifiable).
- **Generation:** `string.Template` + `html.escape`, inline SVG timeline drawn in Python; one self-contained HTML per
  case with the approved skill runtime files inlined; fonts from Google Fonts with system fallbacks (D19).
- **Committed skill files (user approval, option A):** only the files the dealt page actually loads, following
  `starter.html`'s list, under `3_security_analysis/anchorbom/anchorbom/report/vendor/taste-skill/` with the upstream
  MIT notice. The frozen list appears in the report plan. Never committed: demo or test pages, `SKILL.md`,
  `references/`, `scripts/`, `library/`.

## 11. Pipeline packaging and harness

### 11.1 `run.sh`

Bash, `set -euo pipefail`, every path quoted. Finds `python3` (or `$PYTHON`), checks version >= 3.9.2 (the floor of
`cryptography` 51.0.1, which excludes 3.9.0 and 3.9.1), creates
`3_security_analysis/anchorbom/.venv` (gitignored), installs `requirements.txt`, runs `python -m anchorbom run
--samples 1_analysis_object/anchorbom/samples --out 4_analysis_output/anchorbom/latest --as-of 2026-12-12`, prints a
per-case verdict table, and states where outputs went. Needs no evaluation tooling, baseline tool or network beyond
pip. README prerequisite: Python 3.9.2+ with its `venv` module (Ubuntu: `python3-venv`).

### 11.2 Python 3.9 proof

The last pipeline task clones the repo into a temporary folder and runs `run.sh` with `PYTHON` set to the uv-managed
CPython 3.9, then compares the produced `findings.json` for `demo-edge-sensor` with the committed example (ignoring
nothing but absolute paths).

### 11.3 Stage READMEs and shared references

One README per stage directory and the harness (one or two paragraphs: what the stage does, what it consumes, what it
produces). `4_analysis_output/anchorbom/example_run/` holds one committed run. The `general/regulations` README
copy gains entries for NIST IR 8547 (final), NSA CNSA 2.0 and the 2026 CISA Minimum Elements; `general/specifications`
gains CycloneDX 1.7 and IR 8547 final (both copied from upstream at a pinned commit, MIT, with the commit recorded).

## 12. README

Schema `R3-cli-tool v1` (D18). Spine: `# AnchorBOM`, `## Demo`, `## What it does`, `## Quickstart`,
`## Built at SafeIoT Hackathon 2026`; middle: `## Install`, `## Usage`, `## Commands / API reference`,
`## How it works`; tail: `## Roadmap`, `## License`. Subsections (`###`) cover reproducing the evaluation, the
baselines and adding a format, rule or device. `TBD-post-build:` lines for the demo video URL and the public repo URL.

## 13. Paper

- `acmart` `sigconf`, `latexmk -pdf` in WSL (TeX Live 2023 from apt).
- Author block is `TBD-post-build:author-block` (clearly marked) until the user supplies it; **it must be resolved
  before Step 2.5 records the video** (the title slide carries it). No name, email, affiliation or location is
  committed until then.
- Numbers: `eval/metrics/emit_tex.py` writes `paper/generated/numbers.tex` (macros only) from `eval/results/*.json`;
  `paper/tools/lint_numbers.py` fails if a digit appears in the results or evaluation prose outside a macro. Its
  allowlist: years, section, table and figure references, and algorithm, standard and version names (for example
  P-256, RSA-2048, SHA-256, Ed25519, IR 8547, SP 800-131A, CNSA 2.0, CycloneDX 1.7, Python 3.9, v2025.10), kept as
  an explicit list of patterns in the script. `paper/tools/lint_words.py` enforces §1.1 (no bare "verified", no
  absolute capability claims).
- Page limits: `\label{body-end}` before the references; `paper/tools/check_pages.py` reads the `.aux` and the log to
  prove body <= 5 pages and total <= 7.
- **Early tasks** (depend only on this spec): problem and threat model, background, related work (rivals "from README,
  not run"), design, taxonomy, evaluation method, limitations, discussion (quantum expiry). **Late tasks:** results,
  tables and figures (TikZ/pgfplots generated from the same data), abstract numbers, conclusion.
- Every §1.1 rule appears in each paper task body.

## 14. Build order and checkpoints

- **Wave 0 (parallel):** policy dates (stops on mismatch); package scaffold and data model; paper skeleton and early
  sections; sweep freezes; sample-key catalog.
- **Slice 1, MCUboot end to end:** parser, signature and trust, CBOM, BOM loader, rules, coverage with TFLite,
  knowledge base and expiry, findings JSON, report, CLI, `run.sh` with READMEs and the example, constructed MCUboot
  cases with oracle labels, metrics pipeline, MCUboot sweep (stops on a sample-key hit), then the **post-slice-1
  checkpoint** (MCUboot-only paper with dev-split numbers, labelled as such, compiles and is submittable; §9.6).
- **Slices 2-4:** ESP-IDF, FIT (configuration-signature attempt), RAUC; each brings its cases, sweep part and paper
  subsection. Baseline runners run in parallel from the end of slice 1, required ones first.
- **Then:** the freeze, held-out generation and final metrics (numbers frozen 2026-12-12 end of day); paper results and
  page gate; README; submission-draft facts.
- **Stretch last:** S-ESP, S-OWRT, S-PQC, S-BASE (droppable). **Stretch versus freeze:** a stretch item that changes
  a frozen file (§9.5) is built before the freeze or dropped. After the freeze, only work that leaves every frozen
  file untouched runs (paper, README, report styling, baselines that read outputs).
- **Human checkpoints:** policy-date mismatch; sample-key hit; every UI gate waiver; a format not finished by the
  freeze; author block before Step 2.5; public flip and submission at Step 3 (outward-facing, user's consent).

## 15. Error handling

Errors never stop a batch. A malformed or truncated artifact yields `unverifiable: parse error at offset X`; a
high-entropy unrecognised artifact yields `unverifiable: possibly encrypted`; an encrypted MCUboot payload keeps its
signing chain but its contents are `unverifiable`; an unparseable declared BOM yields `needs-review`. `run.sh` exits
non-zero only when the tool itself fails, never because a case has findings.

## 16. Testing

pytest (development only, Python 3.12, D14). Unit tests build their fixtures in-test with `cryptography` (no network,
no committed private keys). Oracle agreement is tested in `eval/` with the official tools. CycloneDX output is
validated against the committed 1.7 schema with `jsonschema` (dev only). The 3.9 proof is §11.2.

## 17. Design decisions (approved 2026-12-10)

| # | Decision | Reason |
|---|---|---|
| D1 | Repo root mirrors the pipeline layout; `eval/`, `paper/`, `docs/` live outside the stage folders | the pipeline PR is a copy of five `anchorbom/` folders |
| D2 | The package lives in `3_security_analysis/anchorbom/anchorbom/`; the stage 2 README points there | JBomAudit precedent |
| D3 | Runtime deps pinned to `cryptography` 51.0.1 and `asn1crypto` 1.5.1; in-house FDT reader instead of the `fdt` package | fewer dependencies; FIT region hashing needs exact byte control |
| D4 | Declared BOMs: CycloneDX JSON 1.4-1.7 only; SPDX is a stated limitation | Python SPDX 3 reading is immature; OpenWrt ships CycloneDX 1.4 |
| D5 | `device.json` is AnchorBOM's own small schema with a source quote per field; its JSON Schema is committed | declarations stay explicit and labelled |
| D6 | CycloneDX 1.7 CBOM; mutability, evidence source and trust anchor as `anchorbom:*` properties; validated in tests | CycloneDX has no such fields; the brief prescribes properties |
| D7 | `findings.json` in JBomAudit style plus `as_of`, tool version, input sha256 | house style; reproducible runs |
| D8 | Canonical key fingerprint: SHA-256 over DER SubjectPublicKeyInfo, with format-native digests alongside | one identity across formats |
| D9 | Sample-key catalog from pinned upstream commits; only public halves and fingerprints committed; private halves fetched to a temp folder at build time and deleted | secrets rule; push protection |
| D10 | `locked` only with a documented or declared statement; otherwise `unknown` / needs review | never guessed |
| D11 | P1 thresholds from SP 800-131A r2 and the primary-source IR 8547 dates, applied at `--as-of` | rules cite primary sources |
| D12 | CLI: `python -m anchorbom scan <case> --out <dir> --as-of DATE [--keyring PATH] [--pubkey PATH] [--data-root PATH] [--no-report]` and `run` for a batch | one entry point for harness and evaluation |
| D13 | AI model detection: TFLite only, with byte-identical matching and a flatbuffer-extent fallback | testable against a real model |
| D14 | pytest (dev, 3.12) with in-test fixtures; the 3.9 floor proven by `run.sh` under uv-managed CPython 3.9 from a fresh clone | pytest 9.2 needs 3.10+ |
| D15 | Evaluation venv `eval/.venv`; downloads cached in `eval/.cache/` (gitignored), sha256-pinned, retries and mirror for OpenWrt | keeps `run.sh` free of evaluation tooling |
| D16 | Sweep hits anonymised; identity mapping in gitignored `eval/.private/` | disclosure condition |
| D17 | Wilson intervals in-house; paper numbers and figures generated as LaTeX macros and TikZ | no numeric dependencies |
| D18 | README schema `R3-cli-tool v1` | the product is a CLI tool |
| D19 | Report fonts from Google Fonts with system fallbacks | renders intact offline |
| D20 | Demo case per §2.4 (real Zephyr TFLM sample payload; fictional constructed device; support to 2037-12-31) | approved with the payload change |

## 18. Installs and downloads (approved 2026-12-10)

Required system installs (WSL), run by the architect on approval with sha256 checks and pinned versions:
`python3.12-venv` + `python3-pip`; `uv` 0.13.14 + CPython 3.9 via uv; `u-boot-tools` 2025.10-0ubuntu0.24.04.4 +
`device-tree-compiler` 1.7.0; `rauc` 1.11.3-2; `texlive-publishers`, `texlive-latex-extra`, `latexmk`,
`texlive-fonts-extra` (TeX Live 2023.20240207, about 1.0 GB); Go 1.27.5; `cyclonedx-cli` v0.33.1; `sbom-tools` 0.4.0;
CBOMkit-theia v1.3.0. **Added 2026-12-10 (user approval, option A):** Ubuntu's `u-boot-tools` does not ship
`fit_check_sign`, so it is built from the official U-Boot source (`github.com/u-boot/u-boot`, tag `v2025.10`, commit
`e50b1e8715011def8aff1588081a2649a2c6cd47`, the same version as the installed `mkimage`) with
`make tools-only_defconfig && make tools-only`, and only `fit_check_sign` is installed to `/usr/local/bin`; build
packages `flex`, `bison`, `libssl-dev`, `uuid-dev`, `libgnutls28-dev` (13.7 MB) from the Ubuntu archive. Installed
and working; the shallow clone was 57 MB (estimated 30-40 MB beforehand; reported to the user).
Droppable installs happen when their tasks are reached: `binwalk` 2.3.4, `sbomqs` 2.1.4,
`cdxgen` 13.9.0. Python packages go into project venvs during the build. Data downloads are fetched by build tasks
through pinned fetch scripts (HAOS 18.5 bundles, OpenWrt FIT images, ESP release binaries, MCUboot-family assets,
upstream key files, CycloneDX schemas, the TFLM model, NIST and NSA documents). The install result is recorded in the
tollgate report's Stack requirements section.

## 19. Risks

| Risk | Mitigation |
|---|---|
| IR 8547 final dates differ from secondary sources | first-wave task stops and the user decides before anything depends on them |
| FIT configuration-signature port does not match the oracle | ships as needs-review; FIT wording narrows (§5.3) |
| A later format is not done by the freeze | post-slice-1 checkpoint keeps a submittable paper; claim narrows; user told |
| The skill's gate rejects checks that cannot apply to a generated report | waivers with reasons, each listed to the user before acceptance |
| downloads.openwrt.org refuses connections | retries, archive mirror, sha256 pins |
| A runtime pin fails on Python 3.9 late in the build | PyPI metadata checked at design time (`cryptography` 51.0.1: `>=3.9, !=3.9.0, !=3.9.1`, cp39 wheel; `asn1crypto` 1.5.1: any); the wave-0 scaffold task's gate also installs the pins into uv's CPython 3.9 and imports them |
| No real sample-key-signed release is found | the constructed demo case carries the money shot; "none found in N of M" is reported |
| Evaluation and paper time on Saturday-Sunday | paper early sections drafted in parallel from wave 0; numbers are macros |
