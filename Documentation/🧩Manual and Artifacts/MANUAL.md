# Operator manual: UCS taxonomy

## Purpose

This repository holds the Universal Category System (UCS) sound taxonomy. Each subcategory also carries an acoustic signature. A sound analyzer reads the signatures. A browser page shows the taxonomy.

![The UCS taxonomy browser with one category open](../📸Shots/ucs-browser.png)

Figure 1. The browser with the AIR category open, in the dark theme.

## Before you start

- To browse, you need a web server that serves the Softapps folder.
- To check the data, you need Python 3.
- To calibrate, you need a library of `.PEAK` files.

## Browse the taxonomy

1. Open the tile **UCS Taxonomy** in APK.audio.
2. Or open `index.html` from a web server.
3. Type in the filter box to find a word.
4. Open a category to see its subcategories.

## Check the data

1. Run `python3 validate_signatures.py`. The script prints `OK` when every signature conforms.
2. Run `python3 -m unittest test_ucs_vocab`.
3. Run `npm test` for the browser.

## Calibrate the signatures

CAUTION: The calibrate modes rewrite files in `categories/`. Commit your work first.

1. For FSD50K, run `python3 fsd50k_calibrate.py evaluate <FSD50K>`. It writes nothing.
2. Run `python3 fsd50k_calibrate.py calibrate <FSD50K>` to widen priors.
3. For your own library, run `python3 music_calibrate.py measure <library>`. It only reports.
4. Run `python3 music_calibrate.py calibrate <library>` to rewrite the instrument files.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The browser shows a load error. | The server does not serve `categories/`. | Serve the whole repository folder. |
| The table text is very light. | The browser uses a light theme without the OS colours. | Use the dark theme. |
| `music_calibrate.py map` stops with `FileNotFoundError`. | The script reads an old analyzer path. | Use a calibrate or measure mode, or fix the path. |
| The validator reports a `log` error. | A feature must use a log transform. | Change the `transform` value. |

## Limits

- The 13 instrument categories are APK categories with version `8.2.APK`. They are not published UCS.
- FSD50K is not the target domain. Its calibration only widens deviations.
- The signatures do not prove that a sound can be told apart. The `separability` value says how far the signal can go.
