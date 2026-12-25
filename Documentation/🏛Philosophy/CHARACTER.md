# Character: DATATYPE.soundfx.UCS

This data is strict about what it claims. Each number says where it came from, or says that it was reasoned and never measured.

## One vocabulary, after three drifted
"on 2026-10-30 three hand-written copies disagreed" (`ucs_vocab.py:13`). Now one JSON file and one loader feed the validator and both calibrators.

## It doubts the outside corpus
FSD50K is recorded elsewhere, so its calibration "may only widen" (see `NEVER` and the widen rule at `fsd50k_calibrate.py:42`).

## It refuses a claim the signal cannot keep
A tier of `signal_separable` that the probe measures at chance is a validator error. `WATRBubl` and `WATRDrip` were demoted for it (2026-10-30, `validate_signatures.py`).

## It keeps the standard pristine
Producer words sit in `producer_synonyms.json`, an overlay merged at build time. The UCS text stays as published.
