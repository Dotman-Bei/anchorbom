# SPDX 3 (including the AI and Dataset profiles)

Fetched 2026-12-10 via `gh api` (spdx/spdx-spec, spdx/spdx-3-model), PyPI JSON API and WebSearch (secondary,
marked).

## Versions

- **SPDX 3.0.1** is the current final release: `spdx/spdx-spec` release 3.0.1 (2024-12-17); `spdx/spdx-3-model`
  release 3.0.1 (2024-12-12).
- `spdx/spdx-spec` has a tag **`v3.1-RC1`**, so 3.1 is a release candidate, **not final** (as of fetch).
- SPDX 2.3 is still widely produced (e.g. microsoft/sbom-tool emits SPDX 2.2; sbom-utility validates only 2.x).
- Spec site: https://spdx.github.io/spdx-spec/v3.0.1/ · AI profile:
  https://spdx.github.io/spdx-spec/v3.0.1/model/AI/ (linked from the pipeline repo).
- Model profiles in `spdx-3-model/model/` (main branch): `AI, Build, Core, Dataset, ExpandedLicensing,
  Extension, Licensing, Lite, Security, SimpleLicensing, Software`. Branches also show work on
  `profile-hardware`, `profile-operations`, `profile-safety`, `service-profile` (not released).

## AI profile: `AIPackage` (verbatim from `model/AI/Classes/AIPackage.md`, main branch)

- "Specifies an AI package and its associated information." "Metadata information that can be added to a
  package to describe an AI application or trained AI model."
- `SubclassOf: /Software/Package`, Concrete.
- Properties (all `minCount: 0`, i.e. optional): `autonomyType` (PresenceType), `domain`,
  `energyConsumption`, `hyperparameter` (DictionaryEntry), `informationAboutApplication`,
  `informationAboutTraining`, `limitation`, `metric` (DictionaryEntry), `metricDecisionThreshold`,
  `modelDataPreprocessing`, `modelExplainability`, `safetyRiskAssessment` (SafetyRiskAssessmentType),
  `standardCompliance`, `typeOfModel`, `useSensitivePersonalInformation`.
- Other AI classes: `EnergyConsumption`, `EnergyConsumptionDescription`.
- Dataset profile class: `DatasetPackage`.

**Implication for verification:** every AI field is optional in the schema, so a schema-valid AI-BOM can be
empty of substance. "Missing AI model metadata" therefore has to be a **policy** rule (a required-field
profile), not a schema check. The same holds for CycloneDX `modelCard`.

Read from `main`, which may contain post-3.0.1 edits. Confirm against the 3.0.1 HTML before citing exact
cardinalities in the paper (gap, low risk).

## Serialization and validation

- The canonical serialization is **JSON-LD**. Validation has two mechanisms (secondary: SPDX mailing list via
  WebSearch): JSON Schema validation and SHACL validation against the OWL ontology (e.g. with `pyshacl`).

| Tool | Version | Licence | Notes |
|---|---|---|---|
| `spdx3-validate` (JPEWdev/spdx3-validate, PyPI) | 0.0.7 (2026-08-10) | MIT | "Validates SPDX 3 data files". Early version number. |
| `spdx-python-model` (spdx/spdx-python-model, PyPI) | 0.0.6 (2026-06-23) | Apache-2.0 | "Generated Python code for SPDX Spec version 3" (bindings for reading and writing). |
| `spdx-tools` (spdx/tools-python, PyPI) | v0.8.5 (2026-03-13) | Apache-2.0 | Full 2.x parse, validate, convert. SPDX 3 support "experimental"; README: "v0.8 only supports **writing**, not **reading** SPDX 3.0 documents." CLI `pyspdxtools -i <file>`. |
| `ntia-conformance-checker` (spdx, PyPI) | v6.1.0 (2026-11-27) | Apache-2.0 | `sbomcheck -s {spdx2,spdx3} -c {bsi,fsct3-min,ntia} PATH`. Checks SPDX 2 **and 3** against minimum elements (see `bom-compliance.md`). |
| cdxgen | v13.9.0 | Apache-2.0 | "supports SPDX 3.0.1 JSON-LD export" |

## Who produces SPDX 3 in the IoT world

- Yocto Project / OpenEmbedded: docs (https://docs.yoctoproject.org/dev/dev-manual/sbom.html, fetched) say the
  build "generates such information by default (by inheriting the create-spdx class in INHERIT_DISTRO)" and
  writes "`IMAGE-MACHINE.spdx.json` file in `tmp/deploy/images/MACHINE/`". **Which SPDX version** recent Yocto
  releases emit (3.0 vs 2.2) was not confirmed in the fetched text (gap G6).

## Gotchas

- Python reading support for SPDX 3 is thin (tools-python cannot read 3.0; spdx-python-model is at 0.0.x).
  Budget time, or convert to CycloneDX internally and keep SPDX 3 as an output or input adapter.
- `ntia-conformance-checker` notes that SPDX 3 allows multiple SBOMs in one document. Read its README section
  before relying on per-document results.
