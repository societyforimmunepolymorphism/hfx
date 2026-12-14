# HFX schema review: dataset licensing support (issue #12)

Status: accepted by the maintainer on 2026-12-14 and implemented in schema 0.2.0 (unreleased, not tagged).
Policy reviewed: SIP Open Science and Licensing Policy, `policies/LICENSING.md` in the
organization `.github` repository (1.0-draft, proposed, not approved, not in force).
Schema reviewed: `hfx.schema.json` (identical to `schema/0_1_1/hfx.schema.json`, version 0.1.1).

## What the schema has today

`metadata.license` is an optional object (`$defs/license`) with three optional strings:

| Field | Description in schema |
| --- | --- |
| `name` | "Name" |
| `identifier` | "SPDX identifier" |
| `licenseDescription` | "Description of the license, if different from SPDX" |

Facts about its behavior:

- Nothing in `license` is required, so `"license": {}` is valid.
- `identifier` is a free string. No pattern, no enum, so `cc by nc`, `CC-BY-4.0` and
  `cc-by-4.0` all validate. Zenodo reports lower-case ids (`cc-by-nc-nd-4.0`), so the same
  license already appears in two spellings across HFX and Zenodo.
- `$defs/license` has no `additionalProperties: false`, so unknown keys inside `license`
  are accepted silently and unvalidated. `metadata` itself does set
  `additionalProperties: false`, so any new top-level metadata field needs a schema change.
- `license` is not required in `metadata`. The five required fields are
  `outputResolution`, `hfeMethod`, `cohortDescription`, `nomenclatureUsed`, `frequencyLocation`.
- No example under `examples/` declares a license, and no test exercises the field.
- README and `hfx.schema.md` list the three fields and say nothing about what the license
  covers.

## Gaps against the policy

| # | Policy requirement | Gap in 0.1.1 | Severity |
| --- | --- | --- | --- |
| 1 | 5.1: acceptance list keyed by SPDX id; "No explicit license" means not eligible for SIP curation | A missing, empty or misspelled license is schema-valid. Absence cannot be told from "none". No way to say `custom` (needs a `LicenseRef-` style id). | High |
| 2 | 7: four independent license layers (data, HFX metadata document, catalog, software) | One `license` field with no stated scope. It most likely means the frequency data, but nothing says so, and the metadata document's own license (SIP default CC0-1.0) cannot be recorded. | High |
| 3 | 5.4: license conditions and access conditions are separate and both recorded | No access-rights field. Registration, DUA, embargo and controlled access have no place. | High |
| 4 | 8.1: derived resources carry source identifier, source license, transformation, tool and version, date | No provenance field. `hfx-tools` currently stores this as `hfeMethod.parameters` entries (`derivation.*`). This works but is unstructured and invisible to schema consumers. | High |
| 5 | 6, 5.1 (CC BY): attribution and provenance | `producer` is the submitter, required fields `name`, `organisation`, `email`. It is not the rights holder and has no required-attribution text. No copyright holder field. | Medium |
| 6 | 3, 5.3: link to license text; wording rule for NC/ND | No license URL. `licenseDescription` is free text, so a custom institutional license cannot point to its terms. | Medium |
| 7 | 14: HFX archive, Zenodo record and PHYCUS entry show the same identifier | Case and spelling differences are not constrained; a checker must normalize. | Medium |
| 8 | 7: cited facts recorded as stated by the source | `hfxID` and `producer.publication.doi` exist, but there is no field for the DOI/URL of the dataset record the license belongs to. | Low |

Notes on what is fine: the `identifier` description already points to SPDX, `name` and
`licenseDescription` can carry a custom license in human terms, and an optional `license`
keeps existing documents valid.

## Proposal (accepted, implemented in 0.2.0)

All changes are additive and optional, so documents valid under 0.1.1 stay valid. Suggested
for the next minor schema version (0.1.2 or 0.2.0, maintainers' call).

1. Tighten `license`:
   - `identifier`: pattern `^(LicenseRef-[A-Za-z0-9.-]+|[A-Za-z0-9][A-Za-z0-9.+-]*)$`
     (SPDX id or `LicenseRef-...`). Do not use an enum; the SPDX list changes. Keep the
     SIP acceptance list in tools, not in the schema.
   - `url` (`format: uri`): link to the license text.
   - `anyOf: [{required: [identifier]}, {required: [name]}]`, so `{}` is rejected.
   - `additionalProperties: false`.
   - Document that `license` applies to the frequency data, and tools compare identifiers
     case-insensitively.
2. `metadataLicense`: same shape as `license`, for the HFX metadata document itself.
3. `accessRights`: object with `condition` (enum `open`, `registration`, `agreement`,
   `embargoed`, `controlled`), optional `notes` and `url`.
4. `attribution`: object with optional `copyrightHolder` and `requiredCitation` strings.
5. `derivedFrom`: array of `{identifier, license, transformation, tool, toolVersion, date}`.
   Gives `hfx-tools` a structured replacement for the `derivation.*` parameters.

Sketch (non-normative):

```json
"license": {"identifier": "CC-BY-NC-ND-4.0", "url": "https://creativecommons.org/licenses/by-nc-nd/4.0/"},
"metadataLicense": {"identifier": "CC0-1.0"},
"accessRights": {"condition": "open"},
"derivedFrom": [{"identifier": "doi:10.5281/zenodo.25205224", "license": "CC-BY-NC-ND-4.0",
                 "transformation": "locus-projection", "tool": "hfx-tools", "date": "2026-12-14"}]
```

Also: add `license` to at least one valid example and a failing example (`{}`), with tests
in `tests/`; update README and `hfx.schema.md`.

## What the schema should not do

- Decide whether a use is allowed. The policy says tools warn and do not make legal
  determinations. NC/ND and compatibility checks belong in `hfx-tools` (issue
  societyforimmunepolymorphism/hfx-tools#25), not in JSON Schema.
- Force a single license. The data owner chooses it (policy 5, 6).
- Rewrite existing documents. Present documents keep working.

## Open questions

1. Does `license` mean the data license? The review assumes yes. Maintainers should confirm
   and say so in the schema description.
2. Should absence of `license` stay valid in the schema (tools warn) or become required
   for published datasets (breaking, so a major version)? The proposal keeps it optional.
3. Is `additionalProperties: false` on `license` acceptable, given any existing document
   with extra keys would break? No such document was found in this repo.
4. Which version number carries this, and which release (R2, provisional)?
5. Is `accessRights.condition` enum right, or should it follow an existing vocabulary
   (for example the COAR access rights vocabulary)? Needs a decision from the Board or
   maintainers.
6. Policy is still a draft. Field names should be revisited when the Board decides.

## Verification

Read the schema and policy only. No validators or Zenodo calls were run; the sketch above
has not been validated against a candidate schema.
