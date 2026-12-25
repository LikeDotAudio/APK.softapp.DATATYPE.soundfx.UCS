# Contracts: DATATYPE.soundfx.UCS

## Category files, `categories/<CATEGORY>.json`

| Field | Content | Kept by |
|---|---|---|
| `version`, `category`, `emoji`, `subcategories[]` | `8.2.1` published UCS, `8.2.APK` APK instrument categories | `category.schema.json:3` |
| `subcategory`, `category_id`, `explanation[]`, `synonyms[]` | the UCS entry | `category.schema.json:38` |
| `acoustic_signature` | `morphology`, `separability`, `gates[]`, `priors[]` | `category.schema.json:41` |
| `priors[]` | `feature`, `mean`, `deviation`, `transform` (`log`/`linear`), `weight`, `provenance` | `category.schema.json:5` |
| `categories/index.json` | `version`, `category_count`, per category file and count | `categories/index.json:3` |

The count is 94 categories and 828 subcategories.

## Vocabulary and `.PEAK` reader

| Item | Contract | Kept by |
|---|---|---|
| `signature_vocabulary.json` | the one list of enums and feature names, version 1.0.0 | `signature_vocabulary.json:3` |
| `ucs_vocab.flatten_peak(record)` | a `.PEAK` sidecar to `{feature: number}` | `ucs_vocab.py:66` |
| `ucs_vocab.consistency_errors()` | faults in the vocabulary file | `ucs_vocab.py:41` |
| `validate_signatures.py` | exit 1 on any error | `validate_signatures.py:267` |

## Command line

| Command | Modes | Kept by |
|---|---|---|
| `fsd50k_calibrate.py <mode> <FSD50K>` | `calibrate`, `evaluate`, `separability` | `fsd50k_calibrate.py:6` |
| `music_calibrate.py <mode> [library]` | `map`, `measure`, `calibrate` | `music_calibrate.py:5` |

## Cargo package

`apk-ucs-bundle` 8.2.1-apk.1 has `links = "apk_ucs"` (`Cargo.toml:6`). Its build script prints the data folder, so a consumer reads `DEP_APK_UCS_DIR` (`build.rs:7`).

## Web page and manifest

| Item | Contract | Kept by |
|---|---|---|
| `index.html` | reads `categories/index.json`, then every file | `index.html:6` |
| `display.json` | tile `UCS_Taxonomy`, group Scanalyzer, class artifact, not auto started | `display.json:2` |
| `describe()` problem codes | `fetch_failed`, `http_not_found`, `bad_json`, `bad_input`, `sdk_missing` | `index.html:71` |

## Outside standards

The Universal Category System version 8.2.1. The published spreadsheet is in the repository. FSD50K labels map to UCS identifiers in `fsd50k_crosswalk.json`.
