# Tracks

Fetched 2026-12-10. The text below is **verbatim** from the organizers' Google Docs; nothing is paraphrased
inside the quoted blocks. Raw copies: `sources/track2-requirements.txt`, `sources/track1-requirements.txt`.

There are **two tracks and no sponsor bounties**. Prizes are pooled across both tracks (see `event.md`), so
neither track pays more.

| | Track 2 (primary) | Track 1 (fallback, shallow) |
|---|---|---|
| Name (landing page) | "IoT SBOM, CBOM, and AI-BOM Verification" | "IoT Vulnerability Detection" |
| Requirements doc | https://docs.google.com/document/d/1XnCAlX3qjhVQM1xQTWx8th_L-iPoZyyqnb_N_99s_3Y/ | https://docs.google.com/document/d/1zkFsbM5YDCZ058SIRBHKXqxlLd_yzl20QCciHur_C1M/ |
| Pipeline repo to deploy into | `systemsecurity-uiuc/safeiot-supply-chain-pipeline` | `systemsecurity-uiuc/safeiot-vuln-pipeline` |
| Example tool already in that repo | JBomAudit (NDSS 2025): Java SBOM vs JAR | UMCCI Checker (NDSS 2025): Matter controller flaw |
| Minimum bar | paper + public permissively licensed repo + ≤5-min video on the official template; fits the pipeline | same |

Landing-page one-liners (https://safe-iot.com/#hackathon):

> Track 2 — "Tools and systems that identify security, privacy and compliance issues related to Software Bills
> of Materials (SBOMs), Cryptographic Bills of Materials (CBOMs), and AI Bills of Materials (AI-BOMs) for IoT
> systems, products, or open-source projects."

> Track 1 — "Tools and systems that identify vulnerabilities from IoT standards and implementations of those
> standards, including open-source projects and commodity IoT products such as Google Home, Apple Home, and
> SmartThings."

---

## Track 2, verbatim (full document)

Source: https://docs.google.com/document/d/1XnCAlX3qjhVQM1xQTWx8th_L-iPoZyyqnb_N_99s_3Y/ (read in Chrome via
`/mobilebasic`; the `export?format=txt` URL returned a 307 redirect loop to curl).

```text
Track 2 Description
Track 2: Verification in IoT Supply-Chain, SBOM, CBOM, and AI-BOM
Focus

Develop a tool, dataset, or verification framework for IoT supply-chain security, privacy or conformance, such as to check whether IoT devices or software's SBOM, CBOM, or AI-BOM is complete and correct, consistent with technical evidence from firmware, configuration files, cryptographic assets, model metadata, documentation, and/or vulnerability/security databases.

Potential Categories

Potential categories include but are not limited to the following:

Credible BOM Generation — produces trustworthy SBOM, CBOM, and AI-BOM artifacts from IoT firmware, software packages, cryptographic assets, and AI components with evidence-backed component identification.
BOM Verification — checks whether declared BOM entries are complete, accurate, and supported by device-level evidence.
BOM Compliance Check — evaluates BOM artifacts against NIST, CISA, and relevant IoT industry standards or best practices.
BOM Analysis — uses BOM data to support vulnerability detection, risk triage, license review, cryptographic risk assessment, and AI component risk analysis.
Submission Requirements

📅 Deadline: December 13th, 2026, 11:59 PM (Anywhere on Earth)

🔗 Submission Details: For eligibility, prizes, and hackathon details, visit safe-iot.com/#hackathon.

1. Scientific Paper (Up to 5 Pages)
The main body of the paper must not exceed 5 pages. Including references and appendices, the complete submission must not exceed 7 pages. Submissions must be a PDF file in double-column ACM format, using the specified font size, margins, and bibliography style — see https://www.acm.org/publications/proceedings-template, with a simpler version at https://github.com/acmccs/format.
Present the project as a research contribution in IoT supply-chain security verification.
Clearly define the verification problem for SBOM, CBOM, and AI-BOM artifacts.
Describe the proposed verification framework, including:
firmware unpacking and artifact extraction;
software component identification;
cryptographic asset and primitive discovery;
AI model/runtime detection;
cross-checking against declared BOM entries;
structured verification report generation.
Define the verification taxonomy, such as:
missing software component;
incorrect component version;
undeclared dependency;
vulnerable component;
deprecated cryptographic primitive;
weak key size;
expired or self-signed certificate;
missing AI model metadata;
inconsistent AI model/runtime dependency;
unverifiable provenance claim;
wrong or missing license information.
Include an evaluation methodology with datasets, baselines, metrics, and error analysis.
Discuss limitations such as encrypted firmware, proprietary components, stripped binaries, incomplete documentation, and unverifiable claims.
To qualify for an award, the paper will be made public by the hackathon organizers.
2. GitHub Repository
Release the verification tool or framework, scripts, rules, test cases, and documentation.
Include examples of SBOM, CBOM, and AI-BOM artifacts.
Include clear setup, installation, and usage instructions.
Provide reproducibility instructions for running the evaluation and reproducing representative findings.
Include baseline tools, configurations, or scripts used for comparison.
Document how new IoT devices, BOM formats, verification rules, or test cases can be added.
License: You must use a permissive open-source license (e.g., MIT, Apache 2.0, or BSD).
3. Pitch Video Presentation (Maximum 5 Minutes)
Provide a concise presentation of the problem, the proposed verification framework, the technical workflow, the evaluation, and the potential impact.
Show an example workflow where an IoT device's SBOM, CBOM, and AI-BOM are checked against extracted device evidence.
Highlight representative verification findings, such as missing components, incorrect versions, weak cryptography, or undocumented AI models.
Explain why unified BOM verification improves IoT supply-chain transparency, security assurance, and compliance.
You are required to use the slide template at https://docs.google.com/presentation/d/1Spw4jJY4EMfca-S9v5YgR1F6E7alMJ3g0vhYLiVTcyE/
Judging Criteria
Problem Definition

Define the threat (security, privacy or conformance). Describe its state-of-the-art defense or solutions, as well as with major limitations.

Technical Innovation
Emphasize the novelty of unified verification across SBOM, CBOM, and AI-BOM artifacts.
Highlight cross-BOM consistency checking between software, cryptographic, and AI components.
Show how the framework verifies declared BOM claims against device-level evidence from firmware, binaries, configuration files, certificates, model files, and documentation.
Methodological Rigor
Define clear verification rules and ground-truth labels.
Use representative IoT devices, firmware images, documentation, or synthetic benchmark artifacts.
Compare against existing SBOM validators, firmware analysis tools, vulnerability scanners, crypto scanners, and manual expert review where applicable.
Report quantitative metrics such as precision, recall, coverage, false-positive rate, false-negative rate, and runtime.
Include qualitative case studies and error analysis.
Impact Potential
Explain how the framework can help manufacturers, auditors, regulators, and enterprise buyers assess IoT supply-chain risk.
Connect the work to real-world needs in software transparency, cryptographic transparency, AI model transparency, compliance, and procurement security.
Discuss scalability to diverse IoT domains such as routers, cameras, sensors, smart-home devices, medical IoT, industrial IoT, and edge-AI systems.
Explain how the tool can run within or contribute to the SafeIoT continuous pipeline for repeatedly evaluating the security and privacy of consumer IoT products.
Contribute reusable tools, datasets, rules, benchmarks, or test cases to the open-source IoT security ecosystem.
Clarity and Presentation
Present the work as a clear end-to-end pipeline:
collect IoT artifacts;
extract software, cryptographic, and AI evidence;
normalize BOM data;
compare declared claims with extracted evidence;
flag inconsistencies and risks;
generate verification results.
Use diagrams, tables, examples, and case studies to make the verification workflow easy to understand.
Clearly distinguish what is verified automatically, what requires manual review, and what remains unverifiable.
```

### Track 2: what the doc literally asks for (index into the verbatim text above, no new claims)

- **Pipeline stages judges expect** (Clarity): collect artifacts → extract software / crypto / AI evidence →
  normalize BOM data → compare declared vs extracted → flag inconsistencies and risks → generate results.
- **Taxonomy examples given** (paper §1): 11 finding types, from "missing software component" to "wrong or
  missing license information".
- **Innovation is named outright:** "unified verification across SBOM, CBOM, and AI-BOM", "cross-BOM
  consistency checking", "verifies declared BOM claims against device-level evidence".
- **Baselines named:** "existing SBOM validators, firmware analysis tools, vulnerability scanners, crypto
  scanners, and manual expert review".
- **Metrics named:** "precision, recall, coverage, false-positive rate, false-negative rate, and runtime".
- **Repo must include** "examples of SBOM, CBOM, and AI-BOM artifacts" and "baseline tools, configurations, or
  scripts used for comparison".
- **Video must show** "an example workflow where an IoT device's SBOM, CBOM, and AI-BOM are checked against
  extracted device evidence".
- **Honesty requirement** (also on the landing page): "Clearly distinguish what is verified automatically, what
  requires manual review, and what remains unverifiable."

---

## Track 1, verbatim (full document, captured for completeness; extraction depth is shallow)

Source: https://docs.google.com/document/d/1zkFsbM5YDCZ058SIRBHKXqxlLd_yzl20QCciHur_C1M/export?format=txt (curl, HTTP 200).

```text
Track 1: IoT Vulnerability Detection
Focus
Develop a vulnerability detection tool, dataset, or framework for consumer IoT products that continuously identifies security and privacy weaknesses in IoT specifications, firmware, software, protocols, configurations, mobile/cloud interfaces, and deployed systems. The tool should produce technically supported findings that can run within or contribute to the SafeIoT continuous security and privacy evaluation pipeline.
Potential Categories
Potential categories include but are not limited to the following:
1. Specification and Protocol Analysis — identifies security and privacy weaknesses in IoT standards, protocol designs, and security requirements.
2. Firmware and Software Vulnerability Detection — analyzes firmware images, binaries, libraries, services, and dependencies for implementation flaws.
3. Configuration and Deployment Analysis — detects insecure defaults, exposed interfaces, weak permissions, credential problems, and unsafe deployment practices.
4. Cross-Layer IoT Security Analysis — examines interactions among devices, mobile applications, cloud services, hubs, and third-party integrations.
5. Continuous Vulnerability Monitoring — repeatedly evaluates IoT products as firmware, dependencies, configurations, standards, and vulnerability intelligence evolve.
Submission Requirements
📅 Deadline: December 13th, 2026, 11:59 PM (Anywhere on Earth) 
🔗 Submission Details: For eligibility, prizes, and hackathon details, visit safe-iot.com/#hackathon.
1. Scientific Paper (Up to 5 Pages)
* The main body of the paper must not exceed 5 pages. Including references and appendices, the complete submission must not exceed 7 pages. Submissions must be a PDF file in double-column ACM format, using the specified font size, margins, and bibliography style — see https://www.acm.org/publications/proceedings-template, with a simpler version at https://github.com/acmccs/format.
* Present the project as a research contribution in IoT vulnerability detection and security assurance.
* Clearly define the targeted vulnerability detection problem, including the relevant IoT layer, threat model, attacker capabilities, and expected security or privacy impact.
* Describe the proposed detection tool, dataset, or framework, including applicable components such as:
   * IoT artifact collection and preprocessing;
   * firmware unpacking and binary analysis;
   * protocol and specification analysis;
   * static, dynamic, or hybrid program analysis;
   * device, mobile application, and cloud-service interaction analysis;
   * configuration and credential inspection;
   * vulnerability intelligence correlation;
   * exploit validation or evidence generation;
   * structured vulnerability report generation;
   * integration with a continuous evaluation pipeline.
* Define the vulnerability taxonomy addressed by the tool, such as:
   * memory-safety vulnerabilities;
   * command injection;
   * authentication or authorization flaws;
   * hard-coded or default credentials;
   * insecure cryptographic use;
   * exposed services or debugging interfaces;
   * insecure firmware update mechanisms;
   * improper certificate validation;
   * sensitive-data exposure;
   * privacy leakage;
   * protocol state-machine flaws;
   * cross-device or cross-component trust violations;
   * mobile-to-device or cloud-to-device interface vulnerabilities;
   * insecure default configurations;
   * known vulnerable software dependencies;
   * specification–implementation inconsistencies;
   * denial-of-service vulnerabilities;
   * unsafe AI-enabled IoT behavior.
* Include an evaluation methodology with representative datasets, devices, firmware images, implementations, baselines, metrics, and error analysis.
* Where appropriate, validate findings through reproducible proof-of-concept demonstrations, controlled experiments, specification evidence, or manual expert analysis.
* Discuss limitations such as encrypted firmware, proprietary protocols, stripped binaries, unavailable cloud components, hardware dependencies, incomplete documentation, limited ground truth, and risks associated with exploit validation.
* To qualify for an award, the paper will be made public by the hackathon organizers.
2. GitHub Repository
* Release the vulnerability detection tool or framework, scripts, rules, test cases, and documentation.
* Include representative IoT artifacts, synthetic examples, or instructions for obtaining public evaluation datasets where redistribution is restricted.
* Include clear setup, installation, and usage instructions.
* Provide reproducibility instructions for running the evaluation and reproducing representative findings.
* Include baseline tools, configurations, or scripts used for comparison.
* Document how new IoT products, firmware formats, protocols, vulnerability classes, detection rules, or test cases can be added.
* Clearly distinguish confirmed vulnerabilities, potential findings requiring manual validation, and unsupported or unverifiable cases.
* License: You must use a permissive open-source license (e.g., MIT, Apache 2.0, or BSD).
3. Pitch Video Presentation (Maximum 5 Minutes)
* Provide a concise presentation of the problem, the proposed vulnerability detection framework, the technical workflow, the evaluation, and the potential impact.
* Show an example workflow in which the tool analyzes an IoT product, implementation, protocol, configuration, or supporting service.
* Highlight representative findings, such as an authentication bypass, insecure configuration, vulnerable dependency, protocol flaw, privacy leak, or specification–implementation inconsistency.
* Explain how the tool can support continuous evaluation of consumer IoT products and improve security assurance throughout their lifecycle.
* You are required to use the slide template at https://docs.google.com/presentation/d/1Spw4jJY4EMfca-S9v5YgR1F6E7alMJ3g0vhYLiVTcyE/


Judging Criteria
Problem Definition
Define the threat (security, privacy or conformance). Describe its state-of-the-art defense or solutions, as well as with major limitations.
Technical Innovation 
* Emphasize the novelty of the proposed vulnerability detection techniques, system design, analysis methods, or continuous evaluation workflow.
* Show how the approach advances beyond existing firmware scanners, vulnerability databases, protocol analyzers, static or dynamic analysis tools, and manual security testing.
* Highlight capabilities such as cross-layer analysis, specification-aware detection, automated evidence generation, previously unsupported vulnerability classes, or continuous reassessment as IoT products evolve.
* Demonstrate how findings are supported by technical evidence from firmware, binaries, execution traces, network traffic, configurations, specifications, applications, cloud interfaces, or device behavior.
Methodological Rigor
* Define a clear threat model, vulnerability taxonomy, detection rules, and ground-truth methodology.
* Use representative consumer IoT products, firmware images, protocol implementations, applications, cloud components, public datasets, or realistic synthetic benchmarks.
* Compare against existing IoT security scanners, firmware analysis frameworks, static or dynamic analysis tools, vulnerability databases, and manual expert review where applicable.
* Report quantitative metrics such as precision, recall, coverage, false-positive rate, false-negative rate, runtime, scalability, and resource consumption.
* Include qualitative case studies, vulnerability validation, error analysis, and discussion of ethical and responsible testing practices.
Impact Potential
* Explain how the framework can help manufacturers, researchers, auditors, regulators, enterprise buyers, and consumers identify and mitigate IoT security and privacy risks.
* Connect the work to real-world needs in product security testing, vulnerability disclosure, cybersecurity labeling, procurement, compliance, incident response, and lifecycle risk management.
* Discuss scalability to diverse IoT domains such as routers, cameras, sensors, smart-home products, wearables, medical IoT, industrial IoT, connected vehicles, and edge-AI systems.
* Explain how the tool can run within or contribute to the SafeIoT continuous pipeline for repeatedly evaluating the security and privacy of consumer IoT products.
* Contribute reusable tools, datasets, rules, benchmarks, or test cases to the open-source IoT security ecosystem.
Clarity and Presentation
* Present the work as a clear end-to-end pipeline:
   * collect IoT products and related artifacts;
   * extract and normalize relevant technical evidence;
   * analyze specifications, firmware, software, protocols, configurations, and interactions;
   * detect potential security or privacy weaknesses;
   * validate and prioritize findings;
   * generate actionable vulnerability reports;
   * support repeated evaluation as products and dependencies evolve.
* Use diagrams, tables, examples, and case studies to make the detection workflow and technical contributions easy to understand.
* Clearly distinguish automatically confirmed vulnerabilities, findings requiring manual review, suspected weaknesses, and conditions that remain unverifiable.
```

### Track 1 differences worth knowing (from the verbatim text above)

- Same three deliverables, same page limits, same template, same five criterion headings.
- Adds: "Clearly distinguish confirmed vulnerabilities, potential findings requiring manual validation, and
  unsupported or unverifiable cases."; "discussion of ethical and responsible testing practices"; metrics add
  "scalability, and resource consumption".
- Its taxonomy includes "known vulnerable software dependencies" and "insecure cryptographic use", which
  overlap Track 2's BOM Analysis category.
