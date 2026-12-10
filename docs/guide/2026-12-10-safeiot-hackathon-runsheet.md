# SafeIoT Hackathon runsheet

## Event
- **Name / URL:** SafeIoT Hackathon, https://safe-iot.com/#hackathon (SafeIoT Center, NSF-funded)
- **Deadline:** 2026-12-13 23:59 AoE = **2026-12-14 11:59 UTC = 2026-12-14 12:59 WAT**. The page shows
  December 10 struck through; both track documents say December 13.
- **Our target:** submit by **2026-12-13 20:00 WAT**.
- **Submit at:** https://hotcrp.safe-iot.com/ (single-blind: author names and affiliations go in the PDF)
- **Prizes:** $2,500 / $1,000 / $800, pooled across both tracks. No sponsor tracks. Cash is "subject to
  final security and compliance checks".
- **Deliverables (all three required):** paper (double-column ACM, 5 pages + refs/appendices, 7 max);
  public repo (MIT/Apache/BSD, setup + reproducibility); pitch video (5 min max, official slide template
  https://docs.google.com/presentation/d/1Spw4jJY4EMfca-S9v5YgR1F6E7alMJ3g0vhYLiVTcyE/).
- **Judging (no weights published):** Problem Definition, Technical Innovation, Methodological Rigor,
  Impact Potential, Clarity and Presentation.
- **Winner conditions:** open-source deploy into the SafeIoT CI/CD pipeline; paper made public.
- **Track docs:** T1 https://docs.google.com/document/d/1zkFsbM5YDCZ058SIRBHKXqxlLd_yzl20QCciHur_C1M/ ,
  T2 https://docs.google.com/document/d/1XnCAlX3qjhVQM1xQTWx8th_L-iPoZyyqnb_N_99s_3Y/
- **Contact:** Discord https://discord.gg/yKvZVc6zHH , sdiotsec@gmail.com

## Project repo
**REPO: `Dotman-Bei/anchorbom`** (private). Created by the guide 2026-12-10 as `safeiot-hackathon-2026`,
renamed by idea-forge the same day. Local clone keeps the old folder name:
`C:/Users/bamig/Documents/VIBE CODE/Hackathons/safeiot-hackathon-2026`.

## Tollgate
`docs/tollgate/2026-12-10-tollgate.md` (27e28c6). Verdicts: 0a, 0, 1, 2, 2.5, 3 all **CLEAR**.
Open rows: no LaTeX anywhere (C2: Overleaf or a user-approved TeX install in WSL, decide before Step 1);
no Docker (C3: prefer native baselines); executor variants not yet in `.claude/agents/` (before Step 2);
computer-use absent in VS Code (2.5 stays browser-based). Routing: per-spawn; opus-5-5 / sonnet-5-5 /
haiku-5-5 verified.

## Pack verification (guide, 2026-12-10)
Pack `docs/resources/2026-12-10-safeiot-hackathon/` (33937cb): INDEX, event, tracks, 7 technology files,
prior art, raw captures. Judging criteria match the live page. Spot-checked live: Track 2 pipeline repo
layout; OpenWrt 25.12.6 ramips/mt7621 SBOM (CycloneDX 1.4, 130 components, no purl/hashes/dependencies).
- **Correction to the guide's 0a kickoff:** the Track 2 pipeline is
  `systemsecurity-uiuc/safeiot-supply-chain-pipeline`, not `safeiot-vuln-pipeline` (Track 1).
- downloads.openwrt.org refused connections briefly from this machine, then recovered. Fetch scripts need
  retries, a mirror (archive.openwrt.org) and sha256 pins.
- Research papers in `prior-art.md` are from search summaries: re-read before citing numbers.

## Goal
Place in the top three (the user asked for a sponsor track; the event has none).
User skills: Solidity/DeFi, TypeScript/React, Python/ML.

## Strategy
- **Mode:** guided. **Steps:** 0a (narrow, time-box ~90 min), 0, 1, 2, 2.5, 3.
- **Track:** Track 2 (SBOM / CBOM / AI-BOM verification). Ground truth can be built and scored without
  hardware or live exploitation; Python is the core skill needed; the track doc names the innovation it
  wants (unified, cross-BOM consistency checking against device evidence). Track 1 is the fallback only:
  validating vulnerabilities takes more time and the field includes the organizers' own tools. Prizes are
  pooled, so Track 1 pays no more.
- **Risk appetite:** `safe-feasible`, with one sharp novel claim. About 91 hours from kickoff to deadline,
  a new domain for the user, and rigor (rules, ground truth, baselines, metrics) is a judged criterion.
- **No blockchain angle:** nothing in the criteria rewards it.
- **Extraction depth (no sponsors):** deep on the Track 2 doc, slide template, SafeIoT pipeline repo and
  integration shape, CycloneDX (SBOM/CBOM/ML-BOM) and SPDX 3 AI profile, CISA/NIST BOM minimum elements,
  baseline tools, public firmware with known contents, firmware unpackers. Shallow on Track 1.

## Calendar (WAT)
| When | Work |
|---|---|
| Thu 12-10 evening | Step 0a, Step 0 |
| Fri 12-11 | Step 1 (needs the user's attention), start Step 2 |
| Sat 12-12 | Build, evaluation run, numbers frozen by end of day |
| Sun 12-13 | Paper final, pitch video, public flip, submit by 20:00 |
| Mon 12-14 to 12:59 | Buffer only |

## Carry into later kickoffs
- **Architect:** paper is a planned deliverable (ACM sigconf; no local LaTeX, so pick Overleaf or a local
  compiler); evaluation tasks must produce every number the paper cites; pitch video on the official
  template; permissive LICENSE; `docs/gates/submission-draft.md` with the HotCRP fields; firmware tooling
  runs in WSL Ubuntu-24.04; the workspace path contains a space ("VIBE CODE").
- **Any web UI:** the three FRONTEND SOURCE OF TRUTH lines go verbatim at the top of the architect and
  orchestrator kickoffs; the brand must differ from earlier shipped products.
- **Before the orchestrator:** throwaway-tab prompt copying kit `references/agents/executor-*.md` into
  `.claude/agents/`, commit, push.
- **Demo studio:** deliverable is a 5-minute-max pitch on the official slide template with a live workflow.
- Hand over one paste block per message.

## Brief verification (guide, 2026-12-10 20:00 WAT)
`docs/idea-forge/2026-12-10-anchorbom-brief.md` (452bbf3): pushed, all fields present, feasibility notes
included, rename confirmed. Re-checked: none of the 11 rival READMEs mentions secure boot, bootloader,
MCUboot, eFuse, OTP, sample/test keys or root of trust.

**Pack corrections (per idea-forge):** G9 resolved (CISA + G7 partners, "SBOM for AI - Minimum Elements",
May 2026). G12 partly obsolete (bomcheck-iot found real ESP32 firmware shipping TFLite models). The
white-space list is now mostly occupied.

**Calendar fit: fits, with a build order.** About 89 h left at review. MCUboot end to end first (extract,
verify claim, report, evaluate, harness), then ESP-IDF, U-Boot FIT, RAUC; stretch items last. All four
formats stay must-haves; cutting one needs the user's OK. Risks: no real sample-key-signed public image
turns up (the demo then uses a constructed, labelled one); evaluation and paper time; rivals' papers are
already finished.

**UI:** the HTML report is treated as web UI, so the FRONTEND SOURCE OF TRUTH lines apply. No landing page
(the brief rules out a hosted site).

## Step status
| Step | Status | Artifact | Seat settings |
|---|---|---|---|
| guide | in progress | this file | claude-sonnet-5-5, high |
| 0a | done, verified | `docs/resources/2026-12-10-safeiot-hackathon/` | claude-opus-5-5, high |
| 0 | done, verified | `docs/idea-forge/2026-12-10-anchorbom-brief.md` | claude-opus-5-5, max |
| 1 | spec done and user-approved (f1936d1); plans pending | `docs/superpowers/` | claude-opus-5-5, xhigh |
| 2 | pending | task commits | |
| 2.5 | pending | `docs/demo/` | |
| 3 | pending | `docs/gates/` | |

## Next action
User: run the Step 1 planning kickoff in a NEW chat tab (Opus, xhigh), then return for baton verification.

## Interruptions (2026-12-10)
- The first architect session was stopped twice by safety checks: during a scratch TFLite prototype, then on
  a guide-written block asking it to write out collected facts (flagged as reasoning extraction). Abandon that
  session. Hand off through committed files and short task summaries only; never ask a session to dump its
  context or notes about its own thinking.
- TFLite matching: byte-identical is required and gated on the real Zephyr model; the flatbuffer-extent
  fallback is droppable. No planning-time prototype.

## Open blockers / to confirm
- User: join the Discord; create a HotCRP account early and check whether an abstract must be registered
  before the deadline.
- User: ask the organizers whether a winner based outside the US can receive the cash prize, and whether
  there are rules on AI-assisted work (none are published).
- User: screenshot the HotCRP new-submission form (pack gap G2) and paste any rule posts from Discord (G1).
- Needed before submission: author name(s) and affiliation for the PDF.
