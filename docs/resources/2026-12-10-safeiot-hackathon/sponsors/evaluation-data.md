# Evaluation data: public IoT firmware with independently known contents

Fetched 2026-12-10. Track 2 Rigor asks for "clear verification rules and ground-truth labels" and
"representative IoT devices, firmware images, documentation, or synthetic benchmark artifacts".

## 1. OpenWrt official releases: real firmware with a vendor-declared SBOM next to it (verified)

Checked live: https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/ (HTTP 200). Each target
directory contains, side by side:

| File (example) | What it is |
|---|---|
| `openwrt-25.12.6-ramips-mt7621-<device>-squashfs-sysupgrade.bin` (283 sysupgrade images in this one target) | the firmware image (**evidence**) |
| `openwrt-25.12.6-ramips-mt7621.bom.cdx.json` | the project's own **CycloneDX SBOM** (the **claim**) |
| `openwrt-25.12.6-ramips-mt7621.manifest` | package list, `name - version` per line (second declaration) |
| `sha256sums`, `sha256sums.asc`, `sha256sums.sig` | signed integrity of every file |
| `config.buildinfo`, `feeds.buildinfo`, `version.buildinfo`, `profiles.json` | build configuration and per-device profiles |
| `openwrt-imagebuilder-…tar.zst`, `openwrt-sdk-…tar.zst` | tools to **rebuild images with chosen packages**, giving controlled ground truth |

Profile of that SBOM (computed here from the downloaded file):
- `bomFormat: CycloneDX`, **`specVersion: 1.4`**, metadata only `timestamp` (2026-10-18T16:16:50Z).
- **130 components**. Fields present: `name` 130, `version` 130, `licenses` 130, `type` 130, `cpe` 46.
  **Absent:** `purl`, supplier or producer, hashes, `dependencies`, tool name, generation context. Against the
  2026 CISA elements (see `bom-compliance.md`) this already fails Component Producer, Hash, Dependency
  Relationship, Tool Name/Version and Generation Context.
- It includes `kernel 6.12.112` and 32 `kmod-*` entries, and crypto-relevant packages: `libmbedtls 3.6.7`,
  `apk-mbedtls 3.0.5`, `libustream-mbedtls`, `px5g-mbedtls`, `wpad-basic-mbedtls`, 12 `kmod-crypto-*` modules.
  These are concrete SBOM ↔ CBOM cross-check targets (mbedTLS declared, so which algorithms and cert material
  appear in the image?).
- The `.manifest` has 130 lines (e.g. `busybox - 1.37.0-r6`, `kernel -
  6.12.112~aa81475ddbdbcc69877f69037ae40cd8-r1`). The SBOM drops the `-rN` release suffix (`busybox 1.37.0`).
  That's a version-normalization case to handle.
- Generation mechanism (secondary, OpenWrt git via WebSearch): Kconfig `JSON_CYCLONEDX_SBOM` builds
  `*.bom.cdx.json` from the image `.manifest` via `package-metadata.pl imgcyclonedxsbom`, "on by default for
  buildbots", and is also produced by the ImageBuilder. **So the SBOM is derived from build metadata, not from
  inspecting the image.** Independent verification against the unpacked image is therefore meaningful.
- Releases list 25.12.0 to 25.12.6 (plus 24.10.x). 41 target directories under `releases/25.12.6/targets/`.
  Package-level SBOMs also exist (e.g. snapshots `Packages.bom.cdx.json`, secondary).
- **Licence and redistribution:** OpenWrt images are built from GPL-2.0 and other open-source packages (licence
  per component in the SBOM). Redistributing **unmodified** images with a source pointer is normal practice, but
  the pipeline asks for "a fetch script or a manifest" anyway, so **don't commit images**. Fetch by URL plus
  `sha256sums`.
- **Ground-truth construction:** ImageBuilder lets you add or remove known packages and get a fresh `.manifest`
  and SBOM. You can then **inject controlled faults** into a copy of the SBOM (drop components, change versions,
  add fake ones) to get labelled positives with exact counts. JBomAudit's sample table shows the shape judges
  will recognise.

## 2. OWASP IoTGoat: deliberately insecure firmware (verified metadata)

- https://github.com/OWASP/IoTGoat, MIT, last push 2025-10-05. "IoTGoat is a deliberately insecure firmware
  created to educate software developers and security professionals with testing commonly found
  vulnerabilities in IoT devices."
- Release v1.0 (2020-03-30) assets: `IoTGoat-raspberry-pi2-sysupgrade.img`, `IoTGoat-raspberry-pi2.img`,
  `IoTGoat-x86.img.gz`, `IoTGoat-x86.vdi`, `IoTGoat-x86.vmdk`.
- OpenWrt-based. Its documented weaknesses (hard-coded credentials, outdated components; see the repo wiki, not
  fetched) can act as known-positive labels, e.g. expired or self-signed certs and weak crypto config. Old (2020).

## 3. FirmAE corpus: large, real, unlabelled for BOMs

- https://github.com/pr0v3rbs/FirmAE, MIT. README: "We tested FirmAE on 1,124 wireless-router and IP-camera
  firmware images from top eight vendors." Images are obtained via `./download.sh` (vendor URLs; many may be
  dead; redistribution terms are the vendors', **not** MIT). Release v1.0 includes one sample
  `DIR-868L_fw_revB_2-05b02_eu_multi_20161117.zip`.
- No declared BOMs, so it's useful only for scale and runtime numbers or for "no vendor SBOM exists" case
  studies. Vendor firmware redistribution terms are unclear (gap G11). Link, don't re-host.

## 4. Build systems that emit BOMs (for synthetic but realistic ground truth)

- **Yocto / OpenEmbedded:** SPDX JSON generated by default (`create-spdx`), output
  `tmp/deploy/images/MACHINE/IMAGE-MACHINE.spdx.json` (docs fetched). SPDX version not confirmed (gap G6). A full
  Yocto build takes hours, so it's probably too heavy for this time box.
- **Buildroot:** `make legal-info` produces a package manifest (known feature; **not re-verified** this session).
  `cyclonedx-buildroot` exists on PyPI (secondary, WebSearch).

## 5. Existing benchmarks and studies with ground truth (for baselines and related work; details abstract-level)

| Work | What it offers | Confidence |
|---|---|---|
| JBomAudit samples (in the Track 2 pipeline repo) | 10 `(SBOM, JAR)` pairs with expected finding counts | primary, verified |
| "A Large Scale Empirical Analysis on the Adherence Gap between Standards and Tools in SBOM", arXiv 2601.05622 | six SBOM tools run in Oct 2024 and Oct 2025 against a ground-truth dataset; licence-field accuracy "below 22.04% (achieved by cdxgen)" | secondary (search snippet) |
| "Poking Around in the Dark: Why a Shared Understanding of Components Matters", arXiv 2606.02442 | generators vs ground truth across Python, Java, Go, PHP, Rust, C; generators miss build- and runtime-inclusion mechanisms | secondary |
| SBOM differential analysis, DSN 2024 (UC Riverside), https://cs.ucr.edu/~heng/pubs/sbom-dsn24.pdf | 4 generators × 7,876 OSS projects; released benchmark (source projects, not firmware) | secondary |
| INL firmware SBOM slide deck, https://inldigitallibrary.inl.gov/sites/sti/sti/Sort_135729.pdf | 5 firmware samples through commercial SBOM tools; one tool found 87.5% of components in sample 1, another found none | secondary, non-peer-reviewed |

**No public firmware benchmark with labelled SBOM/CBOM/AI-BOM ground truth was found.** If that holds up, building
one (OpenWrt images + declared SBOMs + injected faults) is itself a reusable contribution. Track 2 explicitly
credits "datasets, rules, benchmarks, or test cases".

## 6. AI-BOM evidence in firmware

**Gap G12:** no public IoT firmware with a published AI-BOM or model manifest was identified in this pass.
Candidates to search in idea-forge or the architect step: edge-AI camera firmware or SDKs shipping `.tflite` or
`.onnx` models; Hugging Face model cards as the "declared" side (see arXiv 2607.17242 in `prior-art.md`).
Otherwise a synthetic fixture: an OpenWrt image or rootfs plus an injected model file and a deliberately wrong
ML-BOM.
