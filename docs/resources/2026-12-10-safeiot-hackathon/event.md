# SafeIoT Hackathon: event essentials

Fetched 2026-12-10. Quotes are verbatim. Full captures are in `sources/`.
Primary: https://safe-iot.com/#hackathon (S1), both track docs (S2, S3), https://hotcrp.safe-iot.com/ (S4).

## Organizer

> "SafeIoT is a non-profit funded by NSF to advance security and privacy assurance for IoT standards and
> their real-world implementations, through open-source tools and community-driven research." (S1)

> "SafeIoT Center is supported by NSF, UIUC, UNC Charlotte, and Indiana University." (S1)

The NSF award linked from the page is https://www.nsf.gov/awardsearch/show-award?AWD_ID=2604255 (not fetched).

## Deadline (absolute, with timezone)

| Source | Verbatim |
|---|---|
| S1 landing page | "~~December 10th, 2026~~ December 13th, 2026 — 11:59pm (AoE)" and "Your submission is on time as long as it is still December 13th somewhere in the world (UTC−12)." (December 10th is struck through in the HTML.) |
| S2 Track 2 doc, S3 Track 1 doc | "📅 Deadline: December 13th, 2026, 11:59 PM (Anywhere on Earth)" |
| S4 HotCRP (`/` and `/deadlines.php`) | "Deadline: Monday Dec 14, 2026, 11:59:59 AM UTC"; "Submissions must be completed by this deadline to be reviewed." |

**Converted:** 2026-12-13 23:59 AoE (UTC−12) = **2026-12-14 11:59 UTC = 2026-12-14 12:59 WAT**. All three sources
agree. Site commit history (`systemsecurity-uiuc/safeiot-website`) shows the deadline has moved three times:
2026-09-01 "Move the submission deadline to November 30th, 2026", 2026-11-17 "Extend the deadline to December
10th", 2026-12-09 "Extend the submission deadline to December 13th AoE". **Watch Discord for further changes.**

- Winner notification: "Winners will be notified by January 30th, 2027 (tentative)." (S1)
- HotCRP shows no separate abstract-registration deadline on its public `/deadlines.php` (the only listed
  deadline is the submission deadline). What fields the submission form contains is **unknown**: it is behind
  sign-in (gap G2).

## Eligibility

> "Who can participate? Anyone with an interest in IoT security — students, professionals, and researchers." (S1, FAQ)
> "Is it free to enter? Yes, participation is completely free." (S1)
> "Do I need a team? You can apply solo or as a team of up to 4." (S1)
> "Who Should Join: Students, security researchers, software engineers, and IoT developers." (S1)

> "The hackathon is a project competition. Any open-source software related to security and privacy in IoT
> standards and systems is eligible. Your submission must align with one of the two tracks above and show how
> the tool or approach could fit into the SafeIoT pipeline — see each track for its detailed requirements." (S1)

**Not published (gaps):** no geographic or residency restriction, no rule on AI-assisted work, no rule on
pre-existing code. Prize payout is "subject to final security and compliance checks" (see Prizes). Ask the
organizers (sdiotsec@gmail.com or Discord).

## Submission format

> "A complete submission has three parts: a scientific paper, a public code repository, and a pitch video. All
> three are required to be considered for an award." (S1)

> "Scientific paper, up to 5 pages — a PDF in double-column ACM format presenting your work as a research
> contribution, plus up to 2 additional pages for references and appendices." (S1)

> "Code repository — publicly accessible by the deadline, with setup, usage, and reproducibility instructions.
> It should carry a permissive open-source license (MIT, Apache 2.0, or BSD)." (S1)

> "Pitch video, max 5 minutes — using the official slides template." (S1)

Track docs (S2/S3) add: "The main body of the paper must not exceed 5 pages. Including references and
appendices, the complete submission must not exceed 7 pages. Submissions must be a PDF file in double-column ACM
format, using the specified font size, margins, and bibliography style — see
https://www.acm.org/publications/proceedings-template, with a simpler version at https://github.com/acmccs/format."

> "Projects are submitted through our HotCRP portal." (S1) → https://hotcrp.safe-iot.com/

> "Single-blind review: authors can include their names and affiliations (the author list) in the PDF. Judges
> will see who the authors are; authors will not see who the judges are." (S1)

> "PC conflicts: when you submit on HotCRP, please specify your PC conflicts carefully, such as judges who are
> your advisors, advisees, collaborators, or colleagues at your institution, so they are kept away from your
> submission." (S1)

> "To qualify for an award, the paper will be made public by the hackathon organizers." (S2, S3)

### Official pitch slide template

https://docs.google.com/presentation/d/1Spw4jJY4EMfca-S9v5YgR1F6E7alMJ3g0vhYLiVTcyE/ (text export:
`sources/pitch-slide-template.txt`). Five layout slides: (1) title: "Presentation title / Short subtitle or
one-sentence value proposition / Team / presenter / date"; (2) "SECTION / CHAPTER: Section title / A short
transition statement"; (3) "Dark content title" with three key points; (4) "Light content title" with three
key points; (5) "Two-column content title" with left and right column headings and supporting points. Colours,
fonts and visual style were **not captured** (text export only; gap G3). Open it in Chrome or make a copy
when building the deck.

## Judging criteria (verbatim; no weights published)

**No weights, scores or ranking formula are published anywhere fetched (S1–S4).** All five criteria appear on
the landing page and in both track docs. The track docs give longer, track-specific bullets (see `tracks.md`).

Landing page (S1), "Evaluation Criteria":

> **Problem Definition**: A clearly defined threat — security, privacy, or conformance — and what the best
> existing defenses do about it today, including where they fall short.
>
> **Technical Innovation**: How novel the approach is, and what it can verify that existing tools cannot.
>
> **Methodological Rigor**: Clear rules and ground truth, representative data, comparison against baselines,
> and quantitative results.
>
> **Impact Potential**: Usefulness to manufacturers, auditors, regulators, and buyers — and how well it scales
> across IoT domains.
>
> **Clarity and Presentation**: A clear end-to-end pipeline, and honesty about what is automated, what needs
> manual review, and what stays unverifiable.

### Judges (S1)

Brian LaMacchia (also Industry Mentor); Bill Newhouse (Cybersecurity Engineer & Project Lead, NIST); Jeffrey
Marron (Security Engineer, U.S. Department of Commerce | NIST); Michael Fagan (Technical Lead, Cybersecurity for
IoT Program, NIST); Jeff Shapiro (Director of License Scanning, The Linux Foundation); Jayati Dev (Researcher,
Comcast); Luyi Xing (Associate Professor, UIUC); Jean Camp (Distinguished Professor, UNC Charlotte); Xiaojing
Liao (Associate Professor, UIUC); Long Cheng (Associate Professor, Clemson University); Yue Xiao (Assistant
Professor, William & Mary); Yifan Zhang (Assistant Professor, San Diego State University).

**Signal for idea-forge (inference, not a published rule):** three judges are from NIST and one leads NIST's
Cybersecurity for IoT program, so NIST IoT and BOM guidance is the judges' own material. One judge runs
license scanning at the Linux Foundation (the SPDX home). Luyi Xing, Xiaojing Liao and Yue Xiao co-authored
JBomAudit (NDSS 2025), the example tool in the Track 2 pipeline (see `prior-art.md`).

### Organizers (S1)

Luyi Xing (UIUC), Jean Camp (UNC Charlotte), Xiaojing Liao (UIUC), Yue Xiao (William & Mary), Long Cheng
(Clemson). Industry mentor: Brian LaMacchia.

## Prizes and winner conditions (verbatim, S1)

> "Prizes are awarded across both hackathon tracks combined, not separately per track: first, second, and third
> place will be selected from all participants. Issuing of the monetary prizes is subject to final security and
> compliance checks, while the certificates for winners will be guaranteed. To qualify for the award, award
> winners should agree to deploy their tool/artifacts as open-source components to the SafeIoT CI/CD pipeline,
> under a permissive open-source license (e.g., MIT, Apache 2.0, or BSD)."

| Place | Cash | Also |
|---|---|---|
| 1st | $2,500 | "Certificate of Excellence + invitation to present at SafeOSE '27 NDSS workshop" |
| 2nd | $1,000 | "Certificate of Excellence + invitation to present at SafeOSE '27 NDSS workshop" |
| 3rd | $800 | "Certificate of Excellence + invitation to present at SafeOSE '27 NDSS workshop" |

SafeOSE workshop site: https://safe-ose.github.io/ (linked, not fetched).

**Winner conditions, in summary:** (1) all three deliverables; (2) agree to deploy the tool into the SafeIoT
CI/CD pipeline under a permissive licence; for Track 2 that means
`systemsecurity-uiuc/safeiot-supply-chain-pipeline` (see `sponsors/safeiot-pipeline.md`); (3) the paper is made
public by the organizers.

No testnet or mainnet rule applies (not a web3 event). No sponsor tracks or bounties.

## Contacts and community

- Discord: https://discord.gg/yKvZVc6zHH ("Join the Discord for all updates, deadline reminders, and
  questions." S1). **Not read** (needs a login; gap G1).
- Email: "Please email sdiotsec@gmail.com with any questions." (S1)
- FAQ: "We will provide onboarding materials and mentor support throughout the event." (S1). No onboarding
  materials were found on the public pages (gap G4). The site history shows an "Info Webinar" card was removed
  2026-11-18; no recording link was found.
