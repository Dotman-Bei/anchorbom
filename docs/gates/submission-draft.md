# Submission draft — AnchorBOM, SafeIoT Hackathon 2026 (HotCRP)

Written by the architect at Stage 4 (2026-12-12) from the brief, the spec and the resource pack
(`docs/resources/2026-12-10-safeiot-hackathon/event.md`). The Step-3 gate-concierge resolves every
`TBD-post-build:` line at the closing pass and pastes this into the portal. Demo-studio (Step 2.5) fills the video
URL. Every sentence follows the spec's wording rules (§1.1): no absolute claims about other tools, never a bare
"verified", four formats only, and the demo device called a constructed case.

## Where and when

- **Portal:** HotCRP, https://hotcrp.safe-iot.com/ ("Projects are submitted through our HotCRP portal.")
- **Deadline:** "December 13th, 2026, 11:59 PM (Anywhere on Earth)" = 2026-12-14 11:59 UTC = 2026-12-14 12:59 WAT.
  The runsheet target is 2026-12-13 20:00 WAT. Check Discord before submitting: the deadline has moved three times.
- **Review:** single-blind ("authors can include their names and affiliations (the author list) in the PDF").
- **Form fields:** not known yet. The new-submission form is behind sign-in (pack gap G2). The fields below are
  the ones the event's rules require. The concierge maps them onto the real form once it is visible.
TBD-post-build:hotcrp-form-fields

## Required parts (event.md, verbatim)

> "A complete submission has three parts: a scientific paper, a public code repository, and a pitch video. All
> three are required to be considered for an award."

| Part | Rule (verbatim) | Source in this repo | Status |
|---|---|---|---|
| Paper | "up to 5 pages — a PDF in double-column ACM format … plus up to 2 additional pages for references and appendices" | `paper/build/main.pdf`, built by `bash paper/build.sh` (checks body at most 5 pages and total at most 7) | TBD-post-build:paper-pdf |
| Code repository | "publicly accessible by the deadline, with setup, usage, and reproducibility instructions … a permissive open-source license (MIT, Apache 2.0, or BSD)" | `Dotman-Bei/anchorbom` (private now), MIT licence, README in the R3-cli-tool schema | TBD-post-build:public-repo-url |
| Pitch video | "max 5 minutes — using the official slides template" | Step 2.5 (demo-studio) | TBD-post-build:demo-video-url |

## Fields

**Title** (the paper's `\title`):
AnchorBOM: Checking IoT Bill-of-Materials Claims Against the Firmware Signing Chain

**Track:** Track 2. Landing page: "IoT SBOM, CBOM, and AI-BOM Verification". Track document: "Track 2: Verification
in IoT Supply-Chain, SBOM, CBOM, and AI-BOM". Use whichever label the form offers.

**Authors and affiliations:** the user supplies names and affiliations. The same block goes into the paper's
`\author`, which holds the same marker until then. The team is one person working with AI coding agents. How to
describe that, if at all, is the user's choice; the event publishes no rule on AI-assisted work.
TBD-post-build:author-block

**PC conflicts:** the user names them ("judges who are your advisors, advisees, collaborators, or colleagues at
your institution"). The judges are listed in `event.md` § Judges.
TBD-post-build:pc-conflicts

**One-liner:**
AnchorBOM reads an IoT firmware image's own boot and update signing chain into an evidence-backed CycloneDX CBOM,
then checks the device's SBOM, CBOM and AI-BOM claims against it.

**Abstract** (paste the final text of `paper/sections/abstract.tex` once paper Task 2.2 is done. This draft has the
same content without the numbers):

IoT firmware increasingly ships with software, cryptography and AI bills of materials (SBOM, CBOM, AI-BOM). The BOM
tools we compare against check what a firmware image contains, or what a BOM declares. They do not check the signing
chain that decides which bytes the device will run. AnchorBOM extracts that chain from the image across four boot
and update formats into an evidence-backed CycloneDX 1.7 CBOM: MCUboot, ESP-IDF Secure Boot v2, U-Boot FIT and RAUC.
The CBOM records signature status separately from trust in the signer. AnchorBOM then checks three kinds of claim
against the CBOM:
- signing claims in the declared BOMs;
- signatures made with keys in a catalog of public sample keys taken from pinned SDK repositories;
- SBOM components and AI models whose bytes no signature covers.

A cited root-of-trust knowledge base records which boot stage verifies the signature and whether its algorithm can
be changed by an update. From this, each device gets a quantum-expiry date set against its declared support period.
We evaluate on cases labelled with each format's official verifier, against named SBOM and CBOM tools, and on a
sample of public release images.
TBD-post-build:abstract-numbers

**Description** (for a free-text field, or the repo's "About"):
AnchorBOM is an offline analysis stage for the SafeIoT Track 2 supply-chain pipeline. Given a firmware image and the
vendor's declared BOMs, it does four things:
- It parses the image's own signing formats: MCUboot TLVs, ESP-IDF app images with Secure Boot v2 signature blocks
  and the partition table, U-Boot FIT signature and hash nodes, and RAUC bundles (CMS, plain and verity).
- It writes each signing asset as a CycloneDX 1.7 `cryptographic-asset` component, with evidence giving the byte
  offset and technique.
- It gives every finding one verdict (supported, contradicted, undeclared, needs review or unverifiable) with its
  evidence. Signature status and trust in the signer are reported as separate fields.
- It flags signatures made with keys from its sample-key catalog, components and TFLite models that no signature
  covers, and verifiers that are write-protected and quantum-vulnerable. The write-protected state is taken only from
  documentation or a declaration, and is labelled with that source.

Extraction is compared with each format's official verifier: imgtool, espsecure, mkimage and fit_check_sign, and
rauc. These tools check a signature against a key you supply. AnchorBOM adds the catalog match and the comparison
with the BOM's claims.

The demo device is a constructed edge-AI case, labelled as constructed. U-Boot FIT configuration-signature checking
is attempted; the result decides the final wording below.
TBD-post-build:fit-wording

**Keywords / topics:** IoT firmware; SBOM; CBOM; AI-BOM; CycloneDX; secure boot; code signing; sample keys;
post-quantum migration; supply-chain security.

**Tech stack:**
- **Runtime:** Python 3.9.2+ (`cryptography` 51.0.1, `asn1crypto` 1.5.1); development and tests on Python 3.12.
- **Environment:** WSL2 Ubuntu 24.04, with a bash harness at `pipeline_harness/anchorbom/run.sh`.
- **Output:** CycloneDX 1.7 CBOM, `findings.json`, and a static HTML report.
- **Oracles:** imgtool 2.5.2, esptool 5.7.0 (espsecure), U-Boot v2025.10 `mkimage` and `fit_check_sign`, and RAUC
  1.11.3.
- **Baselines:** cyclonedx-cli 0.33.1, sbom-tools 0.4.0, CBOMkit-theia v1.3.0, plus the stretch tools sbomqs 2.1.4,
  cdxgen 13.9.0 and binwalk 2.3.4 if they are built.
- **Paper:** LaTeX `acmart` (sigconf).

**Licence:** MIT.

**Pipeline fit:** the repo follows the layout of `systemsecurity-uiuc/safeiot-supply-chain-pipeline`:
- `1_analysis_object/anchorbom/`
- `2_preprocess/anchorbom/`
- `3_security_analysis/anchorbom/`
- `4_analysis_output/anchorbom/`
- `pipeline_harness/anchorbom/run.sh`

To qualify for a prize, winners must "agree to deploy their tool/artifacts as open-source components to the
SafeIoT CI/CD pipeline". Agreeing, and opening any pull request upstream, are the user's decisions. They are not
build tasks.

## Before pressing submit (concierge checklist)

- Every `TBD-post-build:` line above is resolved, and none is left in the paper PDF or the README.
- The repo is public. Flipping it is the user's consented action at Step 3.
- The video is at most 5 minutes, uses the official slide template, and its URL opens without sign-in.
- The paper's numbers come from the held-out split (`eval/results/heldout-20261212/`), or the narrowed claim the user
  approved if a format missed the freeze.
