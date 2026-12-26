# BPS Microdata Questionnaires as AI-Friendly CSV

The questionnaires and codebooks of three surveys by BPS (Badan Pusat Statistik, Statistics Indonesia), converted to plain CSV. Each row describes one variable and carries its full list of answer codes, so you, a script or an AI assistant can look a variable up by reading a single line. The repo also has the BPS area codes, from province down to village (desa/kelurahan).

> **Version 1**, last updated 26 December 2026.

This repo has **no microdata**. You need to get the data files from BPS yourself. It is an independent project, not affiliated with or endorsed by BPS.

**Some entries still need checking.** See [What still needs verifying](#what-still-needs-verifying) and [Why your data file may not match exactly](#why-your-data-file-may-not-match-exactly) before you rely on a file, and [Future plans](#future-plans) for what comes next.

## What is available

| Survey | Years | Files | Variables | Status |
|---|---|---:|---:|---|
| **Susenas KOR** (household and individual) | 2012–2025, every year | 14 | 5,696 | Complete, no variables flagged |
| **Susenas KP** (consumption and expenditure) | 2012–2025, every year | 14 | 872 | Nearly complete, 46 variables not checked against a data file |
| **Sakernas** (labour force) | 2000–2025, every year, plus February 2025 | 27 | 3,554 | Nearly complete, 14 variables flagged |
| **Podes** (village census) | 1999, 2003, 2006, 2008, 2011, 2014, 2018, 2019, 2020, 2021, 2024 | 11 | 6,493 | Mostly complete, 64 variables flagged |

Sakernas files describe the August round, except 2005 (November) and the separate February 2025 file. Podes covers the village-level files only.

There is also a list of [BPS area codes](#bps-area-codes) for 2024: 38 provinces, 514 kabupaten/kota, 7,277 kecamatan and 84,085 desa/kelurahan. It has a few gaps, described there.

## Files

```
csv/
  susenas/    kor12 … kor25, kp12 … kp25
              kp_commodity_codes.csv      one row per year and commodity (2015, 2017 … 2025;
                                          2025 is non-food only)
              kp_coicop_crosswalk.csv     matches commodities across years
  sakernas/   sakernas00 … sakernas25, sakernas2025feb
              sakernas_variable_crosswalk.csv
  podes/      podes99 … podes24
              podes_variable_crosswalk.csv
  area_codes/ bps_area_codes_2024.csv     all levels in one file, one row per desa/kelurahan
              provinsi_2024.csv, kabupaten_kota_2024.csv,
              kecamatan_2024.csv, desa_kelurahan_2024.csv
needs_verification.csv                    every flagged variable, and why
```

Dictionary files are named `<survey><2-digit year>_data_dictionary.csv`. The two variable crosswalks show which variable names appear in which years.

## How the CSV is structured

One row is one variable, which is usually one answer box on the questionnaire. For example, question 508 in the Podes 2003 questionnaire looks like this:

```
508  a. Apakah ada sungai yang melintasi
        desa/kelurahan ini                 Ada - 1    Tidak - 2  → P510    [ ]

     b. Jika "Ada", air sungai digunakan untuk
        1) Mandi/cuci                      Ya  - 1    Tidak - 2            [ ]
        2) Minum                           Ya  - 1    Tidak - 2            [ ]
```

In `podes03_data_dictionary.csv`, those three boxes are three rows (`module` and `source` left out here):

| var_name | label | type | values |
|---|---|---|---|
| `v508a` | Sungai melintasi desa/kel | categorical | `1:Ada;2:Tidak` |
| `v508b1` | Air sungai digunakan untuk: cuci/mandi | categorical | `0:[missing/not-applicable];1:Ya;2:Tidak` |
| `v508b2` | Air sungai digunakan untuk: minum | categorical | `0:[missing/not-applicable];1:Ya;2:Tidak` |

So if `v508b1` is `1` in the data, villagers use the river for washing. The `0` is not printed on the form: it appears in the data when the question was skipped, here because the village has no river. Skip instructions such as `→ P510` are not in the CSV.

The columns:

| Column | Meaning |
|---|---|
| `module` | Questionnaire section, here `5:PERUMAHAN DAN LINGKUNGAN HIDUP` |
| `var_name` | Variable name in lowercase, as in the BPS data file |
| `label` | Question or label, in Indonesian. Sometimes shortened by BPS |
| `type` | `categorical`, `numeric` or `string` |
| `values` | Answer codes, written as `code:label;code:label` |
| `source` | Where the row came from (not in the Susenas KOR files) |

Other things you will see in `values`:

- `numeric` or a range such as `0-98`: a number, not a code
- `-`: no codes, for example names and region IDs
- `9:[not explained on the form]`: the data holds this code but the questionnaire does not print it (19 Podes and 51 Sakernas variables)
- `[KBLI 2009 code, 5 digits, leading zero not stored - code list not included]`: a standard BPS industry (KBLI) or occupation (KBJI) code of the edition named. The list is too long for one cell, so look it up in that edition. Add the leading zero first: `1111` is code `01111` (34 Sakernas variables)
- `[a few cells hold a stray character …]`: the BPS file has a few typing errors such as `.` in this column, so it loads as text. Treat them as missing (15 variables in Podes 2003)
- `[INCOMPLETE - VERIFY]`: the codes could not be confirmed, so they were left out rather than guessed

Files are UTF-8. Excel may turn ranges such as `1-12` into dates, so import the `values` column as text.

## BPS area codes

`csv/area_codes/` holds the BPS codes and names of provinces, kabupaten/kota, kecamatan and desa/kelurahan, as of 2024. Use `bps_area_codes_2024.csv` if you want everything in one file. The other four files hold one level each.

Each code contains the codes of the areas above it:

| Level | Column | Digits | Example |
|---|---|---:|---|
| Province | `kodeprov` | 2 | `11` ACEH |
| Kabupaten/kota | `kodekab` | 4 | `1101` KAB. SIMEULUE |
| Kecamatan | `kodekec` | 7 | `1101010` TEUPAH SELATAN |
| Desa/kelurahan | `kodekel` | 10 | `1101010001` LATIUNG |

- **Survey files often store the parts separately.** In Podes 2024, `r101` to `r104` are province (2 digits), kabupaten (2), kecamatan (3) and desa (3). Pad each part with zeros and join them to get the full code: `11`, `01`, `010`, `001` is `1101010001`.
- **These are BPS codes, not Kemendagri codes.** The two systems differ, most visibly in Papua. `provinsi_2024.csv` also gives the Kemendagri province code. There, Papua Barat Daya still has `92`, the code of Papua Barat, which it was split from.
- **Codes change over time.** Areas are split, merged and renumbered, so older survey years will not match this list everywhere. The Papua provinces changed the most.
- **Source.** The list was downloaded from the BPS area service (sig.bps.go.id, period 2024 semester 1). There, 84 desa were listed under a kecamatan that did not match their own code. Here the kecamatan follows the desa code, and the `source` column marks these rows.
- **Known gaps.** The list is not complete:
  - 191 desa that appear in Podes 2024 are missing, mostly in Kabupaten Asmat (135) and Sarmi (49).
  - 13 kecamatan in Asmat have no desa. They are in the combined file with `kodekel` and `namakel` left blank.
  - 4 kecamatan have no name: `7202013`, `7203011`, `8103011` and `9408053`. Their 37 desa are listed with `namakec` blank, and the 4 codes are not in `kecamatan_2024.csv`.

## Using it with an AI assistant

Give the assistant the CSV for your survey and year, then ask. For example, with Sakernas 2023, where `r6a` is highest education completed:

> Using this data dictionary, write Stata code that labels `r6a` and creates a dummy for completing senior high school or above. If a variable says `[INCOMPLETE - VERIFY]`, tell me instead of guessing.

Give it one year at a time. The same variable name can mean something else in another year.

## Check these before combining years

- **Variable names change meaning.** BPS renumbers questions. In Podes, no variable name appears in all 11 waves. Compare the labels, not only the names.
- **Answer codes change too.** In Susenas KOR, Yes/No is `1/2` in 2012–2014 and `1/5` from 2015.
- **Yes/No codes can rotate within one question.** In some Sakernas and Podes years, the first item uses `1/2`, the next `3/4`, and so on. Recoding every item as `1 = yes` gives wrong results.
- **Field of study, country and ministry codes changed several times in Sakernas.** From 2021 one field-of-study code can also mean different things at different levels of education. Those rows name the level in front of each meaning, for example `SMA/MA: … | DIV swasta: …`. In the 2005–2015 lists, two typing errors in the BPS files are corrected here: code 1 is theology (`Ketuhanan`, not `Kehutanan`) and code 43 is commerce (`Tata Niaga`, not `Tata Negara`).
- **Sakernas industry 1–17 and occupation 0–9.** Industry coded 1 to 17 is the grouping of BPS's GDP tables (PDB/PDRB seri 2010). Occupation coded 0 to 9 is the first digit of KBJI 2002 or 2014, and the row says which. Occupation coded 1 to 8 is an older grouping.
- **`0` often means "not asked".** This applies to Sakernas 2012, 2015, 2017, 2018 and 2020, to many Podes variables, and to part of the Susenas KOR 2020 individual file. In a few places `0` is a real answer, so read the row first. In Sakernas occupation columns of 2015, 2017, 2018 and 2020 it is both: armed forces or police if the person was asked, otherwise "not asked". The row names the column that tells them apart.
- **Quantity and value can be separate codes in Susenas KP.** Electricity, water and fuels have one `kode` for the quantity and the next for the rupiah value. The name says which: `banyaknya` is the quantity, `nilai` the value. In 2018–2021 the value row has just the item name, such as `Listrik`.
- **Three Susenas KOR 2019 columns are shifted.** `r2112b`, `r2112b_i` and `r2112c` do not hold what their names suggest. The labels here describe what the columns hold.
- **Susenas KP commodity codes were renumbered in 2022.** Match commodities across years with `kp_coicop_crosswalk.csv`, not with `kode`. COICOP codes are not available for 2012–2014 and 2016.

## Why your data file may not match exactly

1. **Your copy may be a different version.** The CSVs were checked against the author's own data files (`.dta`). Files for the same survey and year can still differ, depending on which release they come from, when they were obtained and where they were sourced. Your copy may have extra, missing or renamed columns, a different column order, or codes that are not listed here.
2. **Some columns were left out on purpose.** A few columns in the author's files were added while the data were being prepared, such as merge markers and row numbers. They are not BPS variables.
3. **Names are in lowercase here.** Your file may have `R101` where the CSV has `r101`.

Before you start, compare the variable names and codes in your file with the CSV. If they differ, follow the questionnaire and documents that came with your data.

## What still needs verifying

[`needs_verification.csv`](needs_verification.csv) lists every flagged variable with its survey, year and reason. A variable can have more than one issue.

| Issue | Meaning | Susenas KOR | Susenas KP | Sakernas | Podes |
|---|---|---:|---:|---:|---:|
| `missing_codes` | Answer codes not confirmed | 0 | 0 | 14 | 63 |
| `missing_label` | No label found | 0 | 0 | 0 | 4 |
| `not_checked_against_data` | Structure taken from BPS documents or a neighbouring year | 0 | 46 | 0 | 0 |

**Podes**, flagged variables per wave:

| 1999 | 2003 | 2006 | 2008 | 2011 | 2014 | 2018 | 2019 | 2020 | 2021 | 2024 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 49 | 7 | 0 | 4 | 1 | 0 | 2 | 0 | 1 | 0 |

Start with 2003. All of its gaps are commodity codes (crops, livestock, timber and so on) whose code list is not printed on the questionnaire. The rows still flagged in 2011 and 2014 are not on the questionnaire at all.

**Sakernas:** 9 of the 14 are field of study codes from 2000–2004 and 2016–2018. The others are three ministry codes in 2024, occupation in 2000 and one nearly empty column in 2025. The KBLI and KBJI editions are printed in BPS code books for 2008, 2021 and 2022; for the other years they were worked out from the codes in the data. Where a code list was taken from another year, the `source` column names it. August 2012 relies partly on the February 2012 questionnaire.

**Susenas:** the 46 unchecked rows are the food section (`module` 41) of 2013 (22) and 2025 (24). All other Susenas files were compared with the data. A few KOR answer codes, mainly tick boxes, are not printed on the form and were worked out from the data.

An unflagged row is not a guarantee. Check the original questionnaire for any variable that matters to your results.

## How the files were made

Variable names come from the BPS data files. Labels and answer codes come from BPS layout files and questionnaire PDFs, partly through text extraction and partly by having an AI model read the scanned pages. For Sakernas and Podes, a list of codes was published only if it was consistent with the codes found in the data; the rest is flagged. Susenas variable names were compared with the data files, except the two food sections above.

## Future plans

- [ ] Add **SI / IBS** (Survei Industri Besar dan Sedang), BPS's survey of large and medium manufacturing firms

## Version history

| Version | Date | Changes |
|---|---|---|
| 1 | 26 December 2026 | First version: Susenas 2012–2025, Sakernas 2000–2025, Podes 1999–2024, and BPS area codes 2024 |

## Corrections

Found a mistake? Please open an issue with the survey, year, variable name and, if you can, the questionnaire page.

## Credit

Compiled by the author of this repo. The surveys and questionnaires are the work of [Badan Pusat Statistik](https://www.bps.go.id). Please cite BPS for the survey itself, and this repo if the CSV files helped you.

## Licence

The compilation and documentation in this repo are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, change and share them, also commercially, as long as you credit this repo, link to the licence and say if you made changes. The full text is in [LICENSE](LICENSE).

The licence does not cover the original questionnaires, survey content and area codes, which belong to BPS (Badan Pusat Statistik).
