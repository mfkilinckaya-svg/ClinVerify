# Changelog

All notable changes to ClinVerify are recorded here. Versions follow semantic
versioning. Each release is archived on Zenodo and carries its own version DOI.

## [1.2.3] — 2026-12-28

Statistical results (Passing-Bablok, Bland-Altman) are unchanged.

### Fixed

- **Biological variation of another analyte could stay in the form.** The lookup
  runs on every keystroke, so typing *Calprotectin* passed through *Ca* and
  filled the calcium values (CVI 1.8 %, CVG 2.2 %, desirable bias 0.71 %). They
  were not cleared when the finished name had no EFLM entry, and the EP09c report
  then showed "EFLM Desirable (0.71%): FAIL". Values filled by the lookup are now
  cleared in all modules; values typed by the user are kept.
- **A manual allowable bias could be overwritten.** Editing the analyte name in
  Manual mode replaced the entered limit with the EFLM value.
- **Data points were missing from the EP09c plots.** The coordinates were joined
  as text instead of added, which placed every point outside the plot.
- The box labelled "Bias at mean X" shows the Bland-Altman mean difference and is
  now labelled so.
- **The Passing-Bablok line could be drawn with the wrong slope.** When the line
  left the plot, its end point was moved to the border instead of cutting the line
  there. The printed slope and intercept were correct.
- Parentheses inside the source of a manual limit were removed ("56(11)" became
  "5611").
- **"Approved (auto)" was printed even when the verdict was FAIL.** The method
  comparison reports (EP09c, Mentor, Inter-Instrument) now follow the verdict of
  the analysis. Manual approval still overrides it.

- **Bulk paste in the between-day module could mix the levels.** A block with one
  row per day was read as one column per level when it had 20 rows or fewer (for
  example 10 days x 2 replicates x 2 levels). The layout is now chosen from the
  number of rows and columns, and the page states how the block was read. An
  empty cell no longer moves the later results to another day.
- The IQC bias module showed `__other__` instead of the instrument name, and the
  between-day report showed "Other" when the name was typed in the within-run
  module.

### Changed

- EP09c asks for an allowable bias when none is given, instead of silently using 5 %.
- The combined method comparison report states the ClinVerify version.

## [1.2.2] — 2026-09-29

Corrects the biological variation lookup. Results produced with 1.2.1 for the
creatinine demonstration dataset, and every number reported in the manuscript,
are unchanged: creatinine resolved to the correct entry in both versions.

### Fixed

- **Biological variation followed the analyte name only, not the sample type.**
  `resolveEFLMKey()` chose the EFLM entry from the name and unit; the sample
  type selected in the module was used for the manufacturer claims but never
  reached the biological variation lookup. Selecting *Urine* therefore still
  returned the serum entry, and the urine entries could be reached only by
  typing their key (`Kreatinin_Urin`). The sample type is now passed to all
  nine lookups: *Urine* returns the urine entry (`Albümin_Urin`,
  `Kreatinin_Urin`, … eleven analytes), blood sample types return the serum
  entry, and a sample type with no entry (urine ALT, CSF, body fluids) returns
  none — the module says so and clears the previous values instead of leaving
  a serum specification in place.
- **Three English serum names carried urine values.** The entries `Albumin`,
  `Cl` and `Phosphorus` held the urine CVI/CVG (35/55, 37/52, 56.7/75.8)
  instead of the serum values (2.3/4.3, 1.0/1.3, 7.7/10.7). Anyone entering
  *Albumin*, *Chloride*, *Cl*, *Klor* or *Phosphorus* received a desirable
  imprecision specification of 17.5 %, 18.5 % or 28.4 % in place of 1.15 %,
  0.5 % or 3.85 %. The entries now hold the serum values.

### Added

- **Self-check of the lookup** (About → self-checks): 80 lookups verifying
  that alternative names of one analyte carry identical values and that
  each serum/urine pair resolves to the entry of the selected sample type.
- Analyte names ending in *Urin*, *Urine* or *Idrar* ("Albumin Urin") resolve
  to the urine entry.

### Unchanged

A regression run over every analyte name and synonym in the databases × eight
units (5 016 lookups) with the serum sample type differs from 1.2.1 only for
the three corrected analytes.

## [1.2.0] — 2026-08-31

The release the manuscript is pinned to. It corrects three defects that affected
reported numbers, removes two transcribed guideline tables from the computation
path, and adds a set of checks that run against the published tables every time
the application is opened.

### Fixed

- **Chi-square quantile.** `regularizedGammaInc()` used only the series
  expansion, which converges too slowly once *x* > *a* + 1 — the region every
  quantile at *p* = 0.95 or 0.975 falls in. The inverse built on it drifted with
  the degrees of freedom: 0.07 % low at df = 8 and 7.9 % low at df = 50. That
  value sets the 95 % confidence interval of every CV% the program prints.
  Replaced with the series-plus-continued-fraction form and a bracketed Newton
  iteration; agreement with the exact quantile is now better than 1 × 10⁻⁹
  relative.
- **Upper verification limit factor.** `calcUVLfactor()` did not use the
  quantile function at all: it carried its own Wilson–Hilferty approximation,
  which missed 12 of the 180 entries of EP15-A3 Table 7 at the printed two
  decimals and gave 1.3915 where the guideline and the CLSIEP15 R package give
  1.392269 for the worked example. It now uses the exact quantile and reproduces
  all 180 published entries.
- **Confidence interval of the reported statistic.** For a multi-replicate
  between-day design the program reported the within-laboratory CV% but computed
  its interval from the pooled SD on *N* − 1 degrees of freedom, while labelling
  it with df_WL. The interval is now built from s_WL on df_WL.
- **Printable verification record.** The report recomputed a plain pooled CV%
  from the raw values instead of carrying the statistic the analysis produced; a
  between-day record printed 0.68 % where the screen showed 0.72 %, and the
  verdict rows were judged against the wrong number. The analysis now publishes
  its result and the report reads it.
- **EP15-A3 Table 6, seven-run column.** The row (ρ = 1.14, df_WL = 26) was
  missing, so every entry below it was one degree of freedom low and the
  verification limit 0.30–0.39 % too permissive for 7 × 5 designs with
  ρ ≤ 1.13. The table was transcribed twice and the copy feeding the
  verification limit still carried the error. Both copies have been removed from
  the computation path (see below).
- **Goal inputs were silently discarded.** `refreshGoalInputs()` rebuilt the
  goal fields whenever a level was added, removed or re-dimensioned, wiping the
  manufacturer override, the long-term CV% and the manually entered goal. Only
  the EFLM goal survived, because it is recomputed from the CVI field. Entered
  values are now preserved across the rebuild.
- **Approval followed a fixed priority** — manufacturer, then EFLM, then
  laboratory, then manual — so a laboratory that selected a goal source still
  had its verdict decided by the EFLM specification whenever a CVI had been
  filled in automatically. Approval now follows the selected source, and says so
  on the page and in the report.
- Selecting a between-day goal source cleared the active state of the per-level
  tabs in the within-run module.
- The interpolation trace printed a template placeholder instead of the lower
  package-insert concentration.
- The Mentor demonstration data set loaded three replicates per level instead of
  the ten used for the published example.

### Changed

- **Degrees of freedom for the within-laboratory SD are computed from CLSI
  EP15-A3 Appendix B rather than read from a transcribed Table 6.** Appendix B4
  gives the Satterthwaite expression; the note "The Calculations Underlying
  Table 6" gives the back-calculation from the claims ratio. Together they
  reproduce all 72 published entries exactly, so the table is no longer embedded,
  the risk of a transcription error is gone, and the guideline's restriction to
  designs of five, six or seven runs with five replicates no longer applies.
- The report now carries s_R, s_B, s_WL, df_WL and the 95 % confidence interval
  of the CV%, and lists every goal that was entered — manufacturer, EFLM,
  laboratory long-term and manual — each with the limit applied and a marker
  showing which one the approval state was taken from.
- Comparison sections are numbered in the order they are produced, and the
  overall verdict states how many of the active criteria were met rather than
  assuming two.
- All remaining Turkish interface strings translated to English.

### Added

- **Built-in checks against the guidelines**, shown in About & Guide and run at
  every page load: all 72 entries of EP15-A3 Table 6, all 180 entries of
  Table 7, the Satterthwaite worked example of Appendix B4 (df_WL = 11.46), and
  the multiplicity-adjusted Z of EP06-Ed2 Table 21 (2.311 and 2.378). The
  published tables are kept as test fixtures only; nothing computes from them.
- **A fourth goal source, "Manual / Published"**, for a specification that comes
  neither from the package insert nor from the EFLM database — a professional
  body or programme criterion, for example the ADA/NGSP imprecision goal for
  HbA1c. The source is entered as free text and is carried into the report, with
  an optional switch to apply the EP15-A3 verification limit to it. The
  within-run module's "Other" target gained the same source field.
- Linearity (CLSI EP06-Ed2): a combined allowable deviation from linearity
  expressed as a percentage, a fixed value, or the larger of the two; a two-step
  derivation of the ADL from the allowable total error with both fractions
  declared and editable; the replicate-adequacy check of Appendix D, eq. (D1);
  the constant-SD precondition of subchapter 4.1.2; a warning on non-monotonic
  fitted sigma; and the verified interval, narrowed where an end level fails.
- The creatinine demonstration data set can be downloaded as an import-ready CSV
  that reproduces the demonstration exactly on re-import.

## [1.1.0] — 2026-07

Archived on Zenodo. Nine verification modules; reference databases for
manufacturer precision claims, biological variation and reference intervals;
four selectable sources of total allowable error.
