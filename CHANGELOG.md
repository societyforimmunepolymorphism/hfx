# Changelog

All notable changes to the HFX schema are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added (0.2.0, unreleased; not tagged)

- Licensing fields from issue #12, all optional under `metadata`:
  `metadataLicense` (license of the HFX document itself), `accessRights`
  (`condition`: `open`, `registration`, `agreement`, `embargoed`, `controlled`; plus `notes`, `url`),
  `attribution` (`copyrightHolder`, `requiredCitation`) and `derivedFrom`
  (array of `identifier`, `license`, `transformation`, `tool`, `toolVersion`, `date`).
- `license.url`. `license` now documents that it applies to the frequency data.
- Example `examples/csv-frequency/HEGL_CAU_licensed.hfx-metadata.json` declaring `CC-BY-NC-ND-4.0`.
- Frozen copy of the schema at `schema/0_2_0/hfx.schema.json`.

### Changed (0.2.0, unreleased)

- `version` const is now `"0.2.0"`. Documents declaring `"0.1.1"` validate against
  `schema/0_1_1/hfx.schema.json`, not the root schema. Tests pick the schema by the
  document's declared version.
- `license` is stricter: `identifier` must match an SPDX-style id or `LicenseRef-...`,
  at least one of `identifier` or `name` is required (so `{}` is rejected), and unknown
  keys are rejected. Existing documents with a conforming `license` need only a version bump.

### Fixed

- **`frequencyLocation` / `frequencyDataLocation` `oneOf` bug.** A valid HFX
  document using inline frequency data (`"frequencyLocation": "inline"`) failed
  schema validation under a spec-compliant JSON Schema Draft 2020-12 validator.

  Root cause: `$defs/frequencyDataLocation` was defined as a `oneOf` of two
  string alternatives — `{ "type": "string", "format": "uri" }` and
  `{ "type": "string", "enum": ["inline"] }`. Because `format` is an annotation
  (not an assertion) by default in Draft 2020-12, the first branch reduces to
  "any string", so `"inline"` matched *both* branches. `oneOf` requires exactly
  one match, so the document was rejected.

  Fix: the two alternatives are now mutually exclusive and no longer depend on
  `format` being asserted:
  - Branch 1 is `{ "const": "inline" }` — the reserved literal.
  - Branch 2 is `{ "type": "string", "pattern": "^(https?|ftps?|file)://.+", "format": "uri" }`
    — an external reference that must carry a supported URI scheme
    (`http`, `https`, `ftp`, `ftps`, `file`). `format: uri` is retained as a
    documentation annotation only.

  Consumers no longer need to rewrite the schema in memory (e.g. swapping
  `oneOf` for `anyOf`) to validate conforming HFX documents. `"inline"`,
  `file://…`, `https://…` (etc.) all validate; arbitrary strings without a
  supported scheme are rejected.

### Changed

- Corrected repository example documents that unintentionally violated the
  v0.1.1 schema:
  - Added the required top-level `version` field to all example
    `*.hfx-metadata.json` files.
  - Removed the stale `checkSum` property from the `csv-frequency` examples
    (`checkSum` was dropped from the schema in the 0.1.1 series; `metadata`
    uses `additionalProperties: false`).
  - `examples/inline-frequency/invalid-cau.hfx-metadata.json` remains
    deliberately invalid (its `outputRResolution` typo is intentional for
    negative-test purposes).

### Added

- A Node-based regression test suite (`tests/`) that validates HFX documents
  against the authoritative `hfx.schema.json` using a standard Draft 2020-12
  validator (ajv), with no in-memory schema modification. Run with `npm test`.

### Versioning note

Superseded by 0.2.0: the root schema's `version` const is now `0.2.0`, and 0.1.1
documents validate against the frozen `schema/0_1_1/hfx.schema.json`.

Original note: the schema `version` constant was intentionally left at `0.1.1`. Because
`properties.version` is a strict `const`, bumping it to `0.1.2` would cause the
new schema to *reject* every existing document that declares
`"version": "0.1.1"`. This correction is backward-compatible — it only makes
previously intended-valid documents validate and does not change the data
model — so bumping the `const` is deferred to a maintainer decision. See the
pull request discussion for details.
