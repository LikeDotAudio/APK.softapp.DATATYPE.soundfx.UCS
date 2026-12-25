# Contracts: DATATYPE.soundfx.UCS

## Category files, `categories/<CATEGORY>.json`

| Field | Content | Kept by |
|---|---|---|
| `version`, `category`, `emoji`, `subcategories[]` | `8.2.1` published UCS, `8.2.APK` APK instrument categories | `category.schema.json:8` |
| `subcategory`, `category_id`, `explanation[]`, `synonyms[]` | the UCS entry | `category.schema.json:34` |
| `acoustic_signature` | `morphology`, `separability`, `gates[]`, `priors[]` | `category.schema.json:71` |
| `priors[]` | `feature`, `mean`, `deviation`, `transform` (`log`/`linear`), `weight`, `provenance` | `category.schema.json:192` |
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
| `index.html` | reads `categories/index.json`, then every file | `index.html:91` |
| `display.json` | tile `UCS_Taxonomy`, group Scanalyzer, class artifact, not auto started | `display.json:2` |
| `describe()` problem codes | `fetch_failed`, `http_not_found`, `bad_json`, `bad_input`, `sdk_missing` | `index.html:71` |

## Outside standards

The Universal Category System version 8.2.1. The published spreadsheet is in the repository. FSD50K labels map to UCS identifiers in `fsd50k_crosswalk.json`.

## More contracts

| Item | Contract | Kept by |
|---|---|---|
| Optional category fields | `matchable` on a category; `category_short`, `emoji` on a subcategory | `category.schema.json:8`, `:34` |
| `signature_vocabulary.json` keys | `morphology`, `separability`, `features_available`, `features_proposed`, `log_required`, `log_axis`, `bounded_0_1`, `censored.bounds`, `peak_blocks`; no name may occur twice | `ucs_vocab.py:30`, `:41` |
| `flatten_peak` derived feature | `onset_rate_per_second` = `transient_count` / `length_seconds`; booleans and non-numbers are dropped | `ucs_vocab.py:66` |
| Gate rules | unknown feature, no `min` and no `max`, or `min` >= `max` is an error; a prior needs numeric `mean`, `deviation`, `weight` | `validate_signatures.py` |
| Calibration corpus | a folder of `.PEAK` sidecars named `Label-Label-..._[freesound_id].PEAK`; at least 30 clips per subcategory; `fsd50k` deviations only widen | `fsd50k_calibrate.py:8`, `:74` |
| `fsd50k_calibrate.py` exit | 2 on a wrong mode or argument count; a message when the corpus is not a folder | `fsd50k_calibrate.py:663` |
| `fsd50k_calibration.json` | `schema` `fsd50k-calibration/2`, `dataset`, `analyzer_version`, `date`, clip counts, `selection`, `policy` | `fsd50k_calibrate.py:450` |
| `fsd50k_crosswalk.json` | `schema` `fsd50k-to-ucs-crosswalk/1`; confidence `high`, `medium`, `low`, `refused`; only high and medium calibrate | `fsd50k_crosswalk.json` |
| `fsd50k_separability.json` | list of `{category, pair[2], tier[2], clips[2], accuracy, baseline, lift_over_chance}` | `fsd50k_calibrate.py:648` |
| `producer_synonyms.json` | `{version: 1, note, additions: {<category_id>: [word]}}` | `producer_synonyms.json` |
| `music_calibrate.py` input | labels from `classification.group`; group names from the sibling `PROCESSOR.SampleAnalyzer/src/NameSorting/music_names.json` | `music_calibrate.py:246` |
| Table id | `ucs-<category>` in lower case; `APKTable.get(id)`; page globals `ucsTableId`, `ucsRows`, `ucsCategoryTable` | `js/taxonomy-table.js` |
| Page styles | `/FrontEnd/shared/apk-palette.css`, `/APK:OS/vendor/apk-contracts/apk-tokens.css`; fallbacks when absent | `index.html:14` |
| Cargo package contents | `categories/**`, `producer_synonyms.json`, `signature_vocabulary.json`, `category.schema.json` | `Cargo.toml` |
| `npm test` | `node --test tests/*.test.mjs` | `package.json` |

## Audit coverage

Audit of 2026-12-24.

Read in full: `index.html` (head and script; the middle of the style block was skipped), `js/taxonomy-table.js`, `ucs_vocab.py`, `src/lib.rs`, `build.rs`, `Cargo.toml`, `display.json`, `package.json`, `.gitignore`, `categories/.gitignore`.

Read in part or as a sample: `category.schema.json` (first 80 lines and key lines), `validate_signatures.py` (first 80 lines and input and exit lines), `fsd50k_calibrate.py` (first 75 lines and input and output lines), `music_calibrate.py` (first 50 lines and input and output lines), one category file and `categories/index.json` (heads, one sample per format), the heads of the five other JSON data files.

Not read: the other 93 category files (bulk data), the `.xlsx` sheet, `Cargo.lock`, `test_ucs_vocab.py`, `tests/`, `README.md`, `vendor/`.
