# CycloneDX: SBOM, CBOM, ML-BOM (AI-BOM)

Fetched 2026-12-10 via `gh api` against `CycloneDX/specification` (schema files read directly). Licence of the
spec repo: Apache-2.0.

## Versions (from GitHub releases)

| Tag | Published |
|---|---|
| **1.7.2** (latest) | 2026-09-17 |
| 1.7.1 / 1.6.2 / 1.5.1 | 2026-06-02 |
| **1.7** | 2025-10-21 |
| 1.6.1 | 2024-11-07 |
| 1.6 (CBOM first appeared) | 2024-04-09 |
| 1.5 (ML-BOM / modelCard first appeared) | 2023-06-26 |

- Schemas (repo `schema/`): `bom-1.7.schema.json`, `bom-1.7.xsd`, `bom-1.7.proto` (also 1.2–1.6), plus
  `cryptography-defs.json` with its schema, and `spdx.schema.json` (licence IDs).
- Schema `$id`: `http://cyclonedx.org/schema/bom-1.7.schema.json`.
- cdxgen reports targeting "CycloneDX specification versions 1.6, 1.7, and 2.0". **CycloneDX 2.0 is not a
  published release**; treat it as in development (gap).
- Spec overview: https://cyclonedx.org/specification/overview/ · CBOM: https://cyclonedx.org/capabilities/cbom/ ·
  ML-BOM: https://cyclonedx.org/capabilities/mlbom/

## One BOM, three views (why CycloneDX suits "unified" verification)

`component.type` enum (1.7, verbatim): `application, framework, library, container, platform, operating-system,
device, device-driver, firmware, file, machine-learning-model, data, cryptographic-asset`.

So SBOM components, `cryptographic-asset` (CBOM) and `machine-learning-model` / `data` (ML-BOM) can live in
**one** document and reference each other through `bom-ref` and `dependencies`. That is the hook for the
"cross-BOM consistency checking" Track 2's innovation criterion asks for.

## CBOM structure (`cryptoProperties`, 1.7)

- `assetType` enum: `algorithm, certificate, protocol, related-crypto-material`.
- `algorithmProperties`: `primitive, algorithmFamily, parameterSetIdentifier, curve, ellipticCurve,
  executionEnvironment, implementationPlatform, certificationLevel, mode, padding, cryptoFunctions,
  classicalSecurityLevel, nistQuantumSecurityLevel`.
- `certificateProperties`: `serialNumber, subjectName, issuerName, notValidBefore, notValidAfter,
  signatureAlgorithmRef, subjectPublicKeyRef, certificateFormat, certificateExtension, certificateFileExtension,
  fingerprint, certificateState, creationDate, activationDate, deactivationDate, revocationDate, destructionDate,
  certificateExtensions, relatedCryptographicAssets`. This directly supports the taxonomy item "expired or
  self-signed certificate" (compare `notValidAfter` and `issuerName == subjectName` against the extracted cert).
- `relatedCryptoMaterialProperties`: `type, id, state, algorithmRef, creationDate, activationDate, updateDate,
  expirationDate, value, size, format, securedBy, fingerprint, relatedCryptographicAssets`. `size` supports
  "weak key size".
- `protocolProperties`: `type, version, cipherSuites, ikev2TransformTypes, cryptoRefArray,
  relatedCryptographicAssets`.
- Plus `oid`.
- **`cryptography-defs.json`** (`lastUpdated` 2026-02-24): a registry of 104 algorithm families with naming
  patterns, e.g. `RSASSA-PKCS1` → pattern `RSA-PKCS1-1.5[-{hashAlgorithm}][-{keyLength}]`, primitive
  `signature`; families include RSA variants, EdDSA, ECDSA, ECDH, DSA, SHA-1, SHA-2, SHA-3, AES, HMAC, ChaCha20,
  RC4, 3DES, DES, ML-DSA, SLH-DSA, Falcon, XMSS, LMS, ML-KEM; plus 15 elliptic-curve entries. Usable as the
  normalization dictionary for crypto evidence.

## ML-BOM structure (`modelCard`, 1.7)

- `modelCard`: `bom-ref, modelParameters, quantitativeAnalysis, considerations, properties`.
- `modelParameters`: `approach, task, architectureFamily, modelArchitecture, datasets, inputs, outputs`.
- Supports the taxonomy items "missing AI model metadata" and "inconsistent AI model/runtime dependency" (model
  component ↔ runtime library component, e.g. a TFLite model with no TFLite runtime declared).

## Evidence model (what "evidence-backed" means in CycloneDX)

`componentEvidence` properties: `identity, occurrences, callstack, licenses, copyright`.
`componentIdentityEvidence` properties: `field, confidence, concludedValue, methods, tools`.
- `field` enum: `group, name, version, purl, cpe, omniborId, swhid, swid, hash`.
- `methods[].technique` enum: `source-code-analysis, binary-analysis, manifest-analysis, ast-fingerprint,
  hash-comparison, instrumentation, dynamic-analysis, filename, attestation, other`.
- Identity as an array of objects is recommended ("It is recommended that all implementations use arrays").

These are the native slots for "verified automatically (technique + confidence)" vs "manual review" vs
"unverifiable".

## Examples (CC0-1.0, `CycloneDX/bom-examples`)

- CBOM: `CBOM/Algorithm/bom.json`, `CBOM/Certificate/bom.json`, `CBOM/Key/bom.json`, `CBOM/Protocol/bom.json`,
  `CBOM/Example-With-Dependencies/bom.json` (each with a README).
- SBOM: juice-shop, keycloak-10.0.2, dropwizard-1.3.15, laravel-7.12.0, proton-bridge, and others.
- Also HBOM, OBOM, MBOM, SaaSBOM, VDR, VEX folders. **No ML-BOM folder** in bom-examples (gap; cdxgen's
  `aibom` output or a hand-written example will be needed).
- Repo last push 2025-10-21; no releases.

## Validators and libraries

| Tool | Version (latest release) | Licence | Use |
|---|---|---|---|
| `CycloneDX/cyclonedx-cli` | v0.33.1 (2026-07-23) | Apache-2.0 | `validate`, `diff <from> <to>`, `convert` (`--output-version v1_0 … v1_7`; supports `spdxjson`). Note: "Converting between SPDX and CycloneDX formats can result in the loss of some" data. |
| `CycloneDX/sbom-utility` | v0.19.2 (2026-06-25) | Apache-2.0 | Schema validation (CycloneDX 1.2–1.7, SPDX 2.1–2.3) with **custom JSON schema variants** for extra compliance rules. Old `IBM/sbom-utility` is archived. |
| `CycloneDX/cyclonedx-python-lib` | v11.14.0 (2026-11-30) | Apache-2.0 | Python data model, serialization and validation. |
| `cdxgen` `cdx-validate` binary | cdxgen v13.9.0 | Apache-2.0 | Bundled validator (see `baseline-tools.md`). |

## Gotchas

- The pipeline repo's reference README still says "current version 1.6". Use 1.7 (CBOMkit-theia defaults to
  1.7) and state the version explicitly.
- OpenWrt's official per-image SBOMs are **specVersion 1.4** (see `evaluation-data.md`), so a verifier must
  accept older versions.
