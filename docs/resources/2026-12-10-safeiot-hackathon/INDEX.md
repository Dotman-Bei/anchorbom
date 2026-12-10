# Resource pack: SafeIoT Hackathon 2026 (Step 0a)

Extracted 2026-12-10, roughly 17:20–19:00 UTC, by the resource-extractor seat (`claude-opus-5-5`, effort high).
Scope: Track 2 deep, Track 1 shallow. Extraction only: no logins, no form submissions, no registrations.
Campaign tollgate: `docs/tollgate/2026-12-10-tollgate.md` (all planned steps CLEAR).

## Read first (for idea-forge)

1. **Deadline 2026-12-13 23:59 AoE = 2026-12-14 11:59:59 UTC (HotCRP) = 12:59 WAT.** Three sources agree. It
   has moved three times already.
2. **Five criteria, no weights published:** Problem Definition, Technical Innovation, Methodological Rigor,
   Impact Potential, Clarity and Presentation. Track 2's Innovation bullets name the wanted novelty outright:
   unified, cross-BOM (SBOM ↔ CBOM ↔ AI-BOM) verification against device-level evidence.
3. **Winning requires** agreeing to deploy into **`systemsecurity-uiuc/safeiot-supply-chain-pipeline`** (the
   Track 2 repo, not `safeiot-vuln-pipeline`): a four-stage folder layout plus a runnable `pipeline_harness/<tool>/run.sh`.
   The existing example tool is **JBomAudit** (NDSS 2025, co-authored by three organizers/judges).
4. **Evaluation data exists:** every OpenWrt release target publishes the firmware image together with its own
   CycloneDX 1.4 SBOM, a `.manifest` and signed `sha256sums`. That SBOM lacks purl, producer, hashes and
   dependencies. The ImageBuilder allows controlled ground truth.
5. **Compliance baseline is new:** the 2026 Minimum Elements (CISA + 17 partners) replace NTIA 2021 and add
   hash, licence, tool, generation-context and signature fields. Three judges are NIST staff.

## Files

| File | Contents |
|---|---|
| `event.md` | Deadline, eligibility, submission format, verbatim criteria (no weights), judges, prizes, winner conditions, contacts |
| `tracks.md` | Both track docs **verbatim in full**, plus a Track 2 index and Track 1 differences |
| `sponsors/safeiot-pipeline.md` | How a tool plugs into the SafeIoT pipeline (Track 2 repo); JBomAudit as template |
| `sponsors/cyclonedx.md` | CycloneDX 1.7.x: SBOM, CBOM `cryptoProperties`, ML-BOM `modelCard`, evidence model, examples, validators |
| `sponsors/spdx3.md` | SPDX 3.0.1 (3.1 at RC1), AI profile `AIPackage`, validators and their limits |
| `sponsors/bom-compliance.md` | 2026 Minimum Elements (17 fields verbatim), NTIA 2021, FSCT3/BSI profiles, NIST crypto (800-131A, IR 8547), NIST IoT docs |
| `sponsors/baseline-tools.md` | Syft, Grype, Trivy, cdxgen, OSV-Scanner, CBOMkit(-theia), sbomqs, ntia-checker, cyclonedx-cli, sbom-utility, EMBA, cve-bin-tool: versions, licences, Ubuntu installs, limits |
| `sponsors/evaluation-data.md` | OpenWrt releases (verified), IoTGoat, FirmAE, Yocto/Buildroot, SBOM accuracy benchmarks, AI-BOM data gap |
| `sponsors/firmware-unpackers.md` | unblob (primary), binwalk v3 |
| `prior-art.md` | Deployed SafeIoT tools, BOM/CBOM/AI-BOM verification research and tools, white space; no past winners |
| `sources/` | Raw full-text captures of primary sources (track docs, landing page, HotCRP, slide-template text, both pipeline repos' READMEs) |

## Provenance

Tool key: **curl** = plain HTTP GET; **gh** = `gh api` (GitHub REST, public data); **Chrome** = claude-in-chrome
`get_page_text` / `javascript_tool`; **WS** = WebSearch (snippets only). No WebFetch tool existed in this session;
curl and Chrome covered static pages.

| # | Source | URL | Fetched | Tool | Type | Confidence / gaps |
|---|---|---|---|---|---|---|
| S1 | SafeIoT landing page (hackathon, rules, criteria, prizes, judges, FAQ) | https://safe-iot.com/#hackathon | 2026-12-10 | curl (static Astro HTML, 25.8 KB) | primary | High. Strikethrough on "December 10th" preserved. Capture: `sources/safe-iot-hackathon-page.txt` |
| S2 | Track 2 requirements doc | https://docs.google.com/document/d/1XnCAlX3qjhVQM1xQTWx8th_L-iPoZyyqnb_N_99s_3Y/ | 2026-12-10 | Chrome (`/mobilebasic`); curl `export?format=txt` failed (307 loop) | primary | High; full text. `sources/track2-requirements.txt` |
| S3 | Track 1 requirements doc | https://docs.google.com/document/d/1zkFsbM5YDCZ058SIRBHKXqxlLd_yzl20QCciHur_C1M/ | 2026-12-10 | curl `export?format=txt` (200) | primary | High; full text. `sources/track1-requirements.txt` |
| S4 | HotCRP portal landing + deadlines | https://hotcrp.safe-iot.com/ , `/deadlines.php` | 2026-12-10 | curl | primary | High for the deadline. Submission form fields **not seen** (behind sign-in; G2) |
| S5 | Pitch slide template | https://docs.google.com/presentation/d/1Spw4jJY4EMfca-S9v5YgR1F6E7alMJ3g0vhYLiVTcyE/ | 2026-12-10 | curl `export/txt` | primary | Text only; visual style not captured (G3). `sources/pitch-slide-template.txt` |
| S6 | Track 2 pipeline repo (README, stage READMEs, JBomAudit harness, example output) | https://github.com/systemsecurity-uiuc/safeiot-supply-chain-pipeline | 2026-12-10 | gh | primary | High. `sources/safeiot-supply-chain-pipeline-docs.md` |
| S7 | Track 1 pipeline repo | https://github.com/systemsecurity-uiuc/safeiot-vuln-pipeline | 2026-12-10 | gh | primary | High. `sources/safeiot-vuln-pipeline-docs.md` |
| S8 | Site repo commit history | https://github.com/systemsecurity-uiuc/safeiot-website | 2026-12-10 | gh | primary | High (deadline moves, first edition) |
| S9 | CycloneDX spec repo: releases, `bom-1.7.schema.json`, `cryptography-defs.json` | https://github.com/CycloneDX/specification | 2026-12-10 | gh | primary | High; fields read from the schema itself |
| S10 | CycloneDX bom-examples | https://github.com/CycloneDX/bom-examples | 2026-12-10 | gh | primary | High; no ML-BOM folder |
| S11 | SPDX spec and model repos (`AIPackage.md`, profiles, tags) | https://github.com/spdx/spdx-spec , https://github.com/spdx/spdx-3-model | 2026-12-10 | gh | primary | High; read from `main`, which may include post-3.0.1 edits |
| S12 | Tool repos: metadata, latest releases, READMEs (syft, grype, trivy, cdxgen, osv-scanner, cbomkit, cbomkit-theia, sbomqs, ntia-conformance-checker, cyclonedx-cli, sbom-utility, cyclonedx-python-lib, spdx tools-python, spdx3-validate, spdx-python-model, emba, cve-bin-tool, unblob, binwalk, sbom-tool, sbom-scorecard) | github.com/<owner>/<repo> | 2026-12-10 | gh (+ PyPI JSON for two packages) | primary | High for versions and licences; capability claims are the projects' own |
| S13 | 2026 Minimum Elements for an SBOM (joint CISA et al.) | https://www.cyber.gov.au/publication/2026-minimum-elements-for-a-software-bill-of-materials-sbom | 2026-12-10 | Chrome | primary (joint publication mirror) | High for fields and definitions; CISA's own page did not render (G5) |
| S14 | NIST/NTIA pages (IR 8547 final + PDF, SP 800-131A r2 and r3 ipd, IR 8259A, IR 8259r1 ipd, IR 8425, SP 800-213, NTIA 2021) | csrc.nist.gov, nvlpubs.nist.gov, ntia.gov (exact URLs in `sponsors/bom-compliance.md`) | 2026-12-10 | curl (status + `<title>`) | primary for title and existence | **Bodies not read** (G7, G8); IR 8547 dates from secondary sources |
| S15 | OpenWrt 25.12.6 ramips/mt7621 release dir, `.bom.cdx.json`, `.manifest` | https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/ | 2026-12-10 | curl + local Python profiling | primary | High; one target profiled (others assumed similar, not checked) |
| S16 | OpenWrt SBOM build mechanism | git.openwrt.org commits (via WS) | 2026-12-10 | WS | secondary | Medium |
| S17 | IoTGoat, FirmAE repos | https://github.com/OWASP/IoTGoat , https://github.com/pr0v3rbs/FirmAE | 2026-12-10 | gh | primary (metadata/README) | Medium; image contents not inspected |
| S18 | Yocto SBOM docs | https://docs.yoctoproject.org/dev/dev-manual/sbom.html | 2026-12-10 | curl | primary | Medium; SPDX version not stated in excerpt (G6) |
| S19 | Research papers (arXiv, NDSS, DSN, INL, ORA) | listed in `prior-art.md` | 2026-12-10 | WS | secondary | Abstract or snippet level; re-read before citing numbers |
| S20 | YouTube sign-in check (tollgate row 13 only) | https://www.youtube.com/ | 2026-12-10 | Chrome | n/a | Not pack content |

## Gaps (labelled, not filled)

| ID | Gap | Why | Suggested follow-up |
|---|---|---|---|
| G1 | Discord content (announcements, deadline changes, Q&A) | needs the user's login | User joins and skims #announcements; paste anything rule-relevant |
| G2 | HotCRP submission form fields (abstract, topics, PC conflicts, video/repo fields) | behind sign-in | User creates an account and screenshots the new-submission form (runsheet already lists this) |
| G3 | Slide template visual style | text export only | Open in Chrome or make a copy at Step 2.5 |
| G4 | "Onboarding materials and mentor support" (FAQ) | none found publicly; webinar card removed 2026-11-18 | Ask on Discord |
| G5 | CISA's own 2026 page | Chrome rendered only a sidebar | Use the cyber.gov.au mirror (same joint document) or the CISA PDF |
| G6 | Yocto SPDX version (2.2 vs 3.0) | not in fetched excerpt | Check the Yocto release notes if Yocto is used |
| G7 | NIST IR 8547 final: exact deprecation tables | PDF not parsed | Read §4 tables before writing CBOM rules |
| G8 | NIST IR 8259A / 8425 / SP 800-213 bodies | time box | Extract BOM-relevant capabilities before the compliance mapping (judges are NIST) |
| G9 | Government AI-BOM guidance beyond the CISA scope note | not searched | Optional |
| G10 | EMBA non-Docker install mode on Ubuntu 24.04 | wiki not read; no Docker here | Check the EMBA wiki before choosing it as a baseline |
| G11 | Vendor firmware redistribution terms (FirmAE corpus) | per-vendor | Link, don't re-host |
| G12 | Public IoT firmware with a published AI-BOM or model manifest | none found | Synthetic fixture or edge-AI SDK search |
| G13 | binwalk v3 extraction dependencies on Ubuntu | wiki not read | Only if binwalk is used |
| G14 | Eligibility: residency limits for cash, AI-assistance rules, pre-existing code | not published | Ask organizers (runsheet already lists this) |
| — | Past SafeIoT hackathon winners | none exist (first edition, per site history) | — |

## Skipped by design

Track 1 sources beyond its requirements doc and pipeline README; NSF award page; SafeOSE workshop site; the
EU CRA / AI Act legal texts (listed by the pipeline repo, not needed for ideation).
