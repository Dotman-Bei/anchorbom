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
`Dotman-Bei/safeiot-hackathon-2026` (private), created by the guide 2026-12-10. Local clone:
`C:\Users\bamig\Documents\VIBE CODE\Hackathons\safeiot-hackathon-2026` (sibling of the kit).

## Tollgate
No report yet: Step 0a's Stage 0 creates `docs/tollgate/<date>-tollgate.md`. Guide pre-check 2026-12-10
(not a substitute for the report): git, gh (Dotman-Bei), kit not behind origin, repo, Chrome extension
all responded. Seen on this machine: Python 3.12, uv, Node 22, ffmpeg 9, WSL2 Ubuntu-24.04, 38.8 GB free;
**no Docker, no LaTeX**.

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

## Step status
| Step | Status | Artifact | Seat settings |
|---|---|---|---|
| guide | in progress | this file | claude-sonnet-5-5, high |
| 0a | pending (kickoff handed over 2026-12-10) | `docs/resources/` | opus, high |
| 0 | pending | `docs/idea-forge/` | |
| 1 | pending | `docs/superpowers/` | |
| 2 | pending | task commits | |
| 2.5 | pending | `docs/demo/` | |
| 3 | pending | `docs/gates/` | |

## Next action
User: run the Step 0a kickoff in a new chat tab on the project repo, then return here.

## Open blockers / to confirm
- User: join the Discord; create a HotCRP account early and check whether an abstract must be registered
  before the deadline.
- User: ask the organizers whether a winner based outside the US can receive the cash prize, and whether
  there are rules on AI-assisted work (none are published).
- Needed before submission: author name(s) and affiliation for the PDF.
