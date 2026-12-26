# Changelog

## 0.3.2 (2026-12-26)

Corrections only. The rows, their order and the 66 variables are the same as in 0.3.1.

- `cm_appres` is filled on 275 opinions by 14 judges. The appointing president was already in
  `appointing_president`, but the code was blank
  ([#3](https://github.com/financeprofessormckee/District-Court-Database/issues/3)). Blank
  `cm_appres` codes fall from 7,129 to 6,854. The 115 opinions with a code and no president's name
  are unchanged.
- The CSV writes `ai_casetype`, `ai_category`, `ai_casetype_era`, `libcon_mechanical` and
  `libcon_super_mechanical` as whole numbers (`9`, where 0.3.1 had `9.0`), so they match the
  dictionary's labels ([#4](https://github.com/financeprofessormckee/District-Court-Database/issues/4)).
  Code that compares these columns with text such as `"1.0"` needs `"1"` now. The values in the
  Stata file were already whole numbers.
- No other value changed.

## 0.3.1 (2026-10-31)

First public release.

- 44,275 records, 66 variables, in CSV and Stata formats, with a PDF codebook and a
  machine-readable dictionary.
- `appointing_president` distinguishes George H. W. Bush from George W. Bush (previously
  "George Bush" for both). 12,474 cells changed; no other values changed.
- Court lookup tables carry readable court names alongside the original codes.

Earlier versions were internal and not distributed.
