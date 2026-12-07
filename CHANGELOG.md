# Changelog

## 1.4.0 (2026-12-07)

**Stochast is now Rangewise.** A new name, logo and look: a tornado chart for a mark, indigo, mist and coral, and the
Sora typeface.

- Worksheet functions start with `RANGEWISE.` instead of `STOCHAST.`. Workbooks that use the old names show
  `#NAME?` until each `STOCHAST.` is replaced with `RANGEWISE.` (Find and Replace in Excel does it in one step).
- Installing 1.4.0 over Stochast replaces it: the old server, files, certificate and Excel entry are removed, and
  models and results saved in workbooks are kept. The uninstaller removes either name.
- Buttons and chips give slightly when pressed, and messages rise into place.

## 1.3.2 (2026-12-06)

Fixes from an independent grading of 1.3.1.

- Worksheet results (`STOCHAST.PERCENTILE`, `STOCHAST.CERTAINTY`, percentiles in `STOCHAST.STAT`) now match the
  pane exactly in the session that ran the simulation; the 201 saved points are used only after reopening a
  workbook. A count forecast had shown 86.00% where the pane showed 86.27%.
- On Excel for Mac 16.50 and 16.51 the tornado uses Simulate's assumptions and Check model says which check it had to
  skip, instead of both stopping with an error (tracing a cell's inputs needs Excel 16.52).
- Regression diagnostics are a checklist: a problem is marked "!", a clean result "✓".
- The search box suggests words that find tools in the tab it is on.
- "What drives it" percentages add up to 100.
- Tables wider than the pane show a shadow on the side that has more columns.
- Charts: the dashed line's legend key is a dash, and only a forecast that runs past the history marks where the
  history ends (the spider chart had a stray mark).
- More room above "Put best values in the sheet", and the "tight" status label is easier to read.
- Compare forecasts: when a forecast had no valid trial, the legend put the other forecasts' names on the wrong lines.
- Releases: the checksum file names only the installer, so `shasum -c` works anywhere. The 1.2.0 and 1.3.0 checksum
  files were replaced on the releases page for the same reason.
- The uninstall steps say that it, too, needs Open Anyway.

## 1.3.1 (2026-12-06)

Fixes from a code review of the fast engine.

- The trials checked against Excel are now the first, middle and last of each batch, so an optimization's check covers
  several candidates rather than three trials of the first one.
- Any fault in the fast engine now hands the run to Excel instead of stopping it.
- A model that reads a cell of a spilled range (dynamic array) is calculated by Excel; such cells look like plain values
  but change with their formula.
- Text that Excel may read as a number using regional settings ("1,000", "50%", "$5", dates) is no longer guessed: the
  run goes to Excel.
- The results say which engine worked out the whole run (and when Excel did part of it), not just the last batch.
- Faster on large models: within a run the model is read and checked once, fixed ranges are gathered once, and a sorted
  lookup table is checked once.

## 1.3.0 (2026-11-21)

**Much faster simulations.** Stochast now works out large batches of trials with its own formula engine instead of
asking Excel to recalculate for every trial. Measured in Excel for Mac: 10,000 trials of the Project cost example took
0.1 s instead of 18.4 s, 100,000 trials 0.4 s, and the Order quantity optimization (71 candidates of 200 trials each)
0.1 s instead of 51.5 s. Before trusting it, Stochast checks every formula against the
value Excel shows and runs the first trials through Excel as well; models it cannot match exactly are calculated by
Excel as before. The results say which engine was used, and why when it was Excel. Simulate > Run has a switch to
turn it off.

- The engine understands arithmetic, comparisons, text joining, SUM/AVERAGE/MIN/MAX/COUNT/PRODUCT/MEDIAN/SUMPRODUCT,
  IF/IFERROR/IFNA/CHOOSE/AND/OR/NOT, the IS functions, the ROUND family, MOD/ABS/SQRT/EXP/LN/LOG/POWER,
  NPV/PMT/PV/FV, COUNTIF/SUMIF/AVERAGEIF and the IFS family (COUNTIFS, SUMIFS, AVERAGEIFS, MAXIFS, MINIFS),
  VLOOKUP/MATCH/INDEX (exact, or approximate on numbers sorted ascending).
- Optimizations that simulate every candidate check a model against Excel once, not on every candidate.
- Sampling PERT inputs is about 20 times faster, so very large runs start sooner.

## 1.2.0 (2026-11-21)

**New look.** Stochast has its own brand: navy, cream and signal orange, a new logo, and the Space Grotesk typeface
(bundled, so it still works offline). Charts use the brand orange by default; other colours remain under each
chart's Colour setting.

**Easier to start.**
- Simulate and Optimize open on **Get started** while a model is empty: what to do in three steps, and ready-made
  example models created in one click.
- Analyze and Forecast tools can be browsed by topic when the search box is empty.

**Optimize, redesigned.**
- Setup and Results views. Setup is numbered: Goal, Decisions, Limits, Run, and the run button says what is
  missing.
- Results show how much better the answer is than the sheet as it stands, where each best value sits in its
  allowed range, and which limits are holding the answer back.

**Installing and support.**
- The installer adds Stochast to Excel during installation (macOS blocks background programs from Excel's
  folder) and keeps working after a reinstall over the same version.
- `Uninstall-Stochast.pkg` removes Stochast without Terminal.
- The pane shows the installed version and a **Help and feedback** link.

## 1.1.0 (2026-11-21)

First version offered as a Mac installer: worksheet functions, a shared runtime, and Office.js bundled so the pane
works with no internet connection.
