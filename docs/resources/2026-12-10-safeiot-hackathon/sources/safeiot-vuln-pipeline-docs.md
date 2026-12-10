########## README.md
# SafeIoT Vulnerability Detection Pipeline

Part of the **[SafeIoT Center](https://safe-iot.com/)** — the NSF-funded Center for Security and Privacy Assurance and Conformance in IoT Standards and Systems (supported by NSF, UIUC, UNC Charlotte, and Indiana University).

Consumers increasingly rely on IoT products for home safety, health, and everyday convenience, yet popular IoT standards and their implementations lack holistic, rigorous security and privacy verification. SafeIoT addresses this gap with a community-driven, open-source CI/CD infrastructure that continuously verifies IoT standards and vendor implementations.

The SafeIoT pipeline is organized into two complementary tracks, each with its own repository:

- **Track 1 — IoT Vulnerability Detection** — **safeiot-vuln-pipeline** (this repository)
- **Track 2 — IoT SBOM, CBOM, and AI-BOM Verification** — [safeiot-supply-chain-pipeline](https://github.com/systemsecurity-uiuc/safeiot-supply-chain-pipeline)

---

## Track 1 — IoT Vulnerability Detection

Tools that find security and privacy weaknesses in IoT specifications, firmware, software, protocols, configurations, mobile and cloud interfaces, and deployed systems.

The repository is organized by the stages a verification run passes through, so that each tool's analysis object, preparation, analysis, and results sit in the part of the pipeline they belong to.

## Repository Structure

The four numbered directories are the stages of a verification run. Inside each one,
every tool has a subdirectory named after itself, so a tool's contribution appears in the
stages it actually uses. `pipeline_harness/` is what ties a tool's stages back together
into something runnable.

```
safeiot-vuln-pipeline/
├── 1_analysis_object/       # What gets analyzed
│   ├── general/             #   Objects shared across tools (specifications, CHIP SDK, IoT apps)
│   └── <tool-name>/         #   Objects specific to one tool
├── 2_preprocess/            # Unpacking, conversion, environment setup
│   └── <tool-name>/
├── 3_security_analysis/     # The verification logic itself
│   └── <tool-name>/
├── 4_analysis_output/       # Reports, findings, evidence
│   └── <tool-name>/
├── pipeline_harness/        # Per-tool end-to-end flow description and entry point
│   └── <tool-name>/
└── docs/
    └── local-deployment.md
```

The example tool is [UMCCI Checker](pipeline_harness/umcci-checker/README.md); start at
its harness README to see how one tool spans the stages.

---

## Getting Started

### Prerequisites

- Python 3.9+
- Git

### Clone and Setup

```bash
git clone https://github.com/systemsecurity-uiuc/safeiot-vuln-pipeline.git
cd safeiot-vuln-pipeline
```

Each tool manages its own dependencies. Pick a tool in
[`pipeline_harness/`](pipeline_harness/) and follow its README — it lists the
prerequisites and the single command that runs the tool end to end.

---

## Contribution Guidelines

Tools reach this pipeline through the [SafeIoT Hackathon](https://safe-iot.com/#hackathon)
and through course projects built on it. A contribution is a **tool**, and a tool is
described by where its parts sit in the four stages.

### How to contribute

1. **Fork** this repository and create a branch for your tool.
2. **Pick a name** for your tool. It becomes your subdirectory name in every stage. You only ever
   add files under directories named after your tool, so contributions do not collide.
3. **Add your content stage by stage**, under `<stage>/<your-tool>/`:

   | Stage | What goes here |
   |---|---|
   | `1_analysis_object/` | The firmware, app, repository, specification, capture, or device your tool analyzes — or instructions for obtaining it |
   | `2_preprocess/` | Unpacking, decompilation, conversion, normalization, environment setup |
   | `3_security_analysis/` | The checks, models, experiments, or detection logic |
   | `4_analysis_output/` | One representative example run: report, findings, logs, evidence |

4. **Add a harness** at `pipeline_harness/<your-tool>/` containing a README that
   describes the flow and a runnable entry point that takes a clean checkout to a result.
5. **Open a pull request** against `main`.

### What is expected

- **Every stage directory you use gets a README.** One or two paragraphs: what this stage
  does for your tool, what it consumes, what it produces.
- **Skip the stages that do not apply.** Plenty of tools have no meaningful preprocessing
  step, and some have no analysis object that can be checked in. Add a short README in
  that stage's directory saying it does not apply and why.
- **The harness must run.** A script, a Makefile, or a documented sequence of commands —
  whatever form fits your tool, as long as someone else can go from a fresh clone to a
  result by following it. This doubles as the reproducibility instruction your project
  report needs.
- **Commit one example output.** Someone should be able to see what your tool produces
  without setting it up.
- **Keep large artifacts out of git.** Firmware images, APKs, and build output belong
  behind a fetch script or a manifest, with the downloads gitignored.

### What is not required

There is no plugin interface to implement, no base class to subclass, and no shared
output format. Write your tool in whatever language and with whatever dependencies it
needs. What you follow is the structure: the stages, the naming, and a working entry point.

If your tool needs an analysis object that other tools could reuse, put it in
[`1_analysis_object/general/`](1_analysis_object/general/) rather than under your own
tool directory.

<!-- **Contact:** Luyi Xing — lxing2@illinois.edu, Associate Professor of CS, UIUC -->

########## docs/local-deployment.md
# Local Pipeline Deployment

How to run the pipeline on your own machine.

Each tool carries its own prerequisites; there is no single install step for the repository. The per-tool entry points live in
[`pipeline_harness/`](../pipeline_harness/): pick a tool, read its README, and run its
script.

| Tool | Harness |
|---|---|
| UMCCI Checker | [`pipeline_harness/umcci-checker/`](../pipeline_harness/umcci-checker/README.md) |

Shared analysis objects that several tools depend on — protocol specifications, the CHIP
SDK, the IoT companion-app crawler — are set up once under
[`1_analysis_object/general/`](../1_analysis_object/general/README.md).

########## pipeline_harness/README.md
# Pipeline Harness

One subdirectory per tool, holding the description of how that tool's four stages fit
together and the entry point that runs them end to end.

```
pipeline_harness/
└── <tool-name>/
    ├── README.md    # The flow: what runs, in what order, what comes out
    └── run.sh       # A single command that executes the flow
```

Every tool needs a runnable entry point here — a script, a Makefile, or a documented
sequence of commands — that takes a reader from a clean checkout to a result in
[`4_analysis_output/`](../4_analysis_output/).

This doubles as the reproducibility instruction your project report needs.

########## pipeline_harness/umcci-checker/README.md
# UMCCI Checker — Pipeline Harness

UMCCI Checker automatically identifies security vulnerabilities in IoT vendors' Matter
SDK integrations. The flaws it found have been fixed by CSA, Apple, Google, SmartThings,
Comcast, and Tuya. This demo implements **Flaw Type 4 — Untrusted Fabric Information** from
the NDSS 2025 paper [Hidden and Lost Control: on Security Design Risks in IoT User-Facing
Matter Controller](https://www.ndss-symposium.org/ndss-paper/hidden-and-lost-control-on-security-design-risks-in-iot-user-facing-matter-controller/).

The checker pairs a virtual Matter device with Google Home, joins a second fabric using
`chip-tool` with a forged Vendor ID (impersonating SmartThings, VID 4362) and a forged
Label ("SmartThings Hub"), then has an LLM agent navigate the Google Home UI to see
whether that forged identity is shown to the user — demonstrating that Matter's fabric
metadata is entirely unverified.

## Flow

| Stage | What happens |
|---|---|
| [1 — Analysis object](../../1_analysis_object/umcci-checker/README.md) | A live deployment: virtual Matter device, Google Home on a physical Android phone, `chip-tool` as a second controller |
| [2 — Preprocess](../../2_preprocess/umcci-checker/README.md) | Environment checks, then generating, building, and starting the virtual device |
| [3 — Security analysis](../../3_security_analysis/umcci-checker/README.md) | Joining the fabric with forged identity, then agent-driven verification of the Google Home UI |
| [4 — Analysis output](../../4_analysis_output/umcci-checker/README.md) | Flaw Type 4 test report and a screenshot of the forged fabric as displayed |

Stages 2 and 3 run inside the same process: the virtual device has to stay up for the
analysis to attach to it, so `run.sh` drives them as one invocation of
`umcci_checker.py` rather than as separate steps.

## Prerequisites

- macOS host with Python 3.11+
- Node.js and npm — the virtual Matter device is built automatically on first run
- Android phone connected over ADB (`adb devices` must show a live device), with Google
  Home installed and signed in
- `chip-tool` built from the CHIP SDK; point the `CHIP_TOOL` environment variable at your
  build
- `claude_agent_sdk` installed and the `mobile-mcp` MCP server configured in
  `~/.claude/settings.json`

## Running

From the repository root:

```bash
CHIP_TOOL=/path/to/connectedhomeip/out/host/chip-tool \
  ./pipeline_harness/umcci-checker/run.sh
```

This installs the Python dependencies, runs the checker, and writes the console output to
`4_analysis_output/umcci-checker/last_run.log`.

**First run** builds the virtual device, pairs it with forged fabric information, has an
agent complete commissioning in Google Home, and has a second agent capture what the
device-settings screen displays.

**Later runs** reuse the commissioned state in
`3_security_analysis/umcci-checker/storage/` and skip straight to the UI check. To start
over from a fresh device:

```bash
rm -rf 3_security_analysis/umcci-checker/storage/
```

## Why the flaw works

Matter stores controller identity — Vendor ID and Label — inside each fabric entry on the
device. Those values are set by the controller itself and are never cryptographically
verified. Any app or tool that can open a commissioning window can join a device's fabric
with arbitrary values, and the owner's hub app will display whatever is stored,
potentially misleading the owner about which services control their device.

## Paper

Haoqiang Wang, Yiwei Fang, Yichen Liu, Ze Jin, Emma Delph, Xiaojiang Du, Qixu Liu, Luyi Xing.
[*Hidden and Lost Control: on Security Design Risks in IoT User-Facing Matter Controller*](https://www.ndss-symposium.org/ndss-paper/hidden-and-lost-control-on-security-design-risks-in-iot-user-facing-matter-controller/).
Network and Distributed System Security Symposium (NDSS), 2025.

```bibtex
@inproceedings{umcci,
  title={Hidden and Lost Control: on Security Design Risks in IoT User-Facing Matter Controller},
  author={Haoqiang Wang and Yiwei Fang and Yichen Liu and Ze Jin and Emma Delph and Xiaojiang Du and Qixu Liu and Luyi Xing},
  booktitle={Proceedings of the ISOC Network and Distributed System Security Symposium (NDSS)},
  year={2025}
}
```

########## pipeline_harness/umcci-checker/run.sh
#!/usr/bin/env bash
#
# UMCCI Checker — end-to-end run.
#
# Drives stages 2 (preprocess) and 3 (security analysis) in a single invocation, because
# the virtual Matter device built in stage 2 must stay running for stage 3 to attach to
# it. Console output is written to stage 4.
#
# Usage: ./pipeline_harness/umcci-checker/run.sh [args passed to umcci_checker.py]

set -euo pipefail

REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
ANALYSIS_DIR="$REPO_ROOT/3_security_analysis/umcci-checker"
OUTPUT_DIR="$REPO_ROOT/4_analysis_output/umcci-checker"

mkdir -p "$OUTPUT_DIR"

echo "==> Installing Python dependencies"
python3 -m pip install --quiet -r "$ANALYSIS_DIR/requirements.txt"

echo "==> Running UMCCI Checker (stages 2 and 3)"
cd "$ANALYSIS_DIR"
python3 umcci_checker.py "$@" 2>&1 | tee "$OUTPUT_DIR/last_run.log"

echo "==> Report written to 4_analysis_output/umcci-checker/last_run.log"

########## 1_analysis_object/README.md
# Stage 1 — Analysis Object

What a tool analyzes: the firmware image, mobile app, source repository, specification
document, network capture, or live device that the rest of the pipeline operates on.

Each tool gets a subdirectory named after the tool. Objects that more than one tool can
reuse live in [`general/`](general/) instead of being duplicated per tool.

```
1_analysis_object/
├── general/          # Objects shared across tools
└── <tool-name>/      # Objects specific to one tool
```

Large binaries should not be committed. Provide a fetch script, a manifest, or
instructions for obtaining the object, and keep the downloads out of git.

If a tool has no analysis object that can be checked in — for example when the object is
a live device — describe what the object actually is and how it comes into existence.

########## 2_preprocess/README.md
# Stage 2 — Preprocess

Everything that turns a raw analysis object into something the security analysis can run
against: unpacking firmware, decompiling or converting an app, normalizing a
specification, building an emulation target, standing up a test environment.

Each tool gets a subdirectory named after the tool.

```
2_preprocess/
└── <tool-name>/
```

Not every tool needs this stage. If yours does not, add a short README in your tool's
directory saying so and why.

########## 3_security_analysis/README.md
# Stage 3 — Security Analysis

The verification itself: the checks, detection logic, formal models, agents, or
experiments that decide whether the analysis object has the weakness in question.

Each tool gets a subdirectory named after the tool.

```
3_security_analysis/
└── <tool-name>/
```

Every tool has this stage. Keep the analysis logic here; collecting the object,
preparing it, and reporting the results belong to the other stages.

########## 4_analysis_output/README.md
# Stage 4 — Analysis Output

What a run produces: reports, findings, logs, screenshots, traces, and any other evidence
a reader needs to judge the result.

Each tool gets a subdirectory named after the tool.

```
4_analysis_output/
└── <tool-name>/
```

Tools are not required to share an output format. Commit **one representative example
run** so a reader can see what your tool produces without setting it up, and describe in
your tool's README what the output means.

Keep large or per-run artifacts out of git; commit the example, ignore the rest.

########## 4_analysis_output/umcci-checker/README.md
# UMCCI Checker — Analysis Output

A run prints a **Flaw Type 4 Test Report**: what the agent found on Google Home's
device-settings screen, and specifically whether the forged Vendor ID and Label injected
in [stage 3](../../3_security_analysis/umcci-checker/README.md) are displayed to the
user. Seeing the forged identity there confirms the flaw.

## Committed example

| File | What it is |
|---|---|
| `example_run.log` | A full run, from device build through the agent's verification report |
| `flaw4-forged-fabric-evidence.png` | Google Home showing "SmartThings Hub" as a linked service, when no SmartThings hub was ever involved |

The screenshot is the finding: Google Home presents attacker-chosen identity to the owner
with no indication that it is unverified.

Running through the harness also writes `last_run.log` here. That file is gitignored —
`example_run.log` is the version kept as the reference.

########## 3_security_analysis/umcci-checker/README.md
# UMCCI Checker — Security Analysis

Implements **Flaw Type 4 — Untrusted Fabric Information** from the NDSS 2025 paper
"Hidden and Lost Control: on Security Design Risks in IoT User-Facing Matter Controller."

Matter stores controller identity — Vendor ID and Label — inside each fabric entry on the
device. Those values are set by the controller itself and are never cryptographically
verified. Anything that can open a commissioning window can therefore join a device's
fabric under an arbitrary identity, and the owner's hub app will display whatever was
stored.

The analysis has two halves:

**Injecting a forged fabric.** `chip_tool_pair_forged()` pairs `chip-tool` with the
virtual device using **VID 4362** (SmartThings, confirmed in Table II of the paper), and
`chip_tool_set_label()` sets the fabric label to `"SmartThings Hub"`.
`chip_tool_open_commissioning_window()` then opens a window so the real controller can
join as well.

**Checking what the user is shown.** Two Claude agents drive the Google Home UI through
`mobile-mcp`: the first completes commissioning, the second navigates to the device's
linked-services screen and captures what identity is displayed. The tool reports whether
the forged Vendor ID and Label reach the user — if they do, the flaw is confirmed.

On a rerun with existing state in `storage/`, pairing is skipped and only the UI check
runs.

## Files

| File | Purpose |
|---|---|
| `umcci_checker.py` | The whole flow: environment checks, device build and launch, fabric injection, agent-driven verification, report |
| `requirements.txt` | Python dependencies |

## Running

Use the harness rather than calling this directly, so that the output lands in stage 4:

```bash
./pipeline_harness/umcci-checker/run.sh
```

The `CHIP_TOOL` environment variable selects which `chip-tool` build to use; the default at
the top of `umcci_checker.py` points at the original author's checkout.

