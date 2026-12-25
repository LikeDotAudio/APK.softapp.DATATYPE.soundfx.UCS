# Development ideas: DATATYPE.soundfx.UCS

Planned work lives in the APK.audio roadmap. These are directions that the code shows.

## A taxonomy that can be scored
Each subcategory carries gates and weighted priors (`category.schema.json:41`). The analyzer can score any sound against them. The name of a sound is one witness, and the signal is another.

## Say how far the signal goes
The `separability` tiers name four cases, from signal separable to provenance only (`signature_vocabulary.json:19`). A classifier can then stay quiet where only a file name can tell.

## Calibrate in domain
`music_calibrate.py` uses the file name instrument as the label, never the UCS match (`music_calibrate.py:84`). That rule stops the classifier from grading its own answers.

## Ship data as a crate
The `links` key and the printed directory let a Rust build read the data without a path guess (`build.rs:7`).
