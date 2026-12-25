# Changelog

## 1.7.3 (2026-12-25)

- Fixed: two results where the fast engine differed from Excel, both read from Excel itself. A formula that ends in
  an addition or subtraction which cancels (`=A1-A2-A3` at 1, 0.9 and 0.1) is 0, as in Excel, not -2.78E-17, so an
  `IF` on its sign takes Excel's branch. `INT(4.35*100)` is 435, not 434.

## 1.7.2 (2026-12-24)

- Fixed: a worksheet percentile beyond 99.5% or below 0.5% changed after a workbook was reopened (a 99.9th
  percentile of 43 came back as 131). A saved run now keeps 20 finer points in each tail. Run the simulation once
  more in a workbook saved by an earlier version.
- Faster on larger models: formulas with comparisons (IF, MAX against a limit) run about three times faster on the
  fast engine, and a large model no longer freezes Stop and the progress bar for seconds at a time.
- `INDEX` with row or column 0 (a whole row or column) is sent to Excel with that reason, instead of failing the
  engine's check.
- Figures that sit side by side share their decimals: the results headline, the Statistics card, the tornado
  table, R² beside adjusted R², and skewness and kurtosis in every column.
- Optimize's messages use the words on its screen: goal, decisions and limits (they said objective, decision
  variable and constraint).
- Spanish: simulation trials are "iteraciones" ("pruebas" stays for statistical tests), and the search boxes'
  example words are in Spanish.
- The footer's items no longer break in the middle; a chart's key keeps its distance from a table under it; tables
  that do not scroll no longer show a faint shadow at their edges.
- Much faster exact lookups and conditional sums on numbers: 1,000 exact `VLOOKUP`s on number keys went from about
  3,000 s to 12 s per 10,000 trials, and 20 `SUMIFS` over 1,000 rows from 263 s to 8 s.
- `DATE(1900,2,29)` is day 60, as in Excel. Comparisons that put text with accented letters in order are sent to
  Excel, whose ordering the engine does not reproduce.
- Optimize results, the chart's mean label, the tornado's base label and the time-series smoothing constants share
  their decimals with the figures beside them.
- The forecast's name is plain text until you point at it; the Test button stays level with its box.
- Tool search finds Tornado by "sensitivity", Descriptive statistics by "describe" and the time-series forecast by
  "Holt".
- The installer's welcome page describes the one server and its hidden account, and the update-check exception. A
  user who was signed out during an upgrade gets the new registration at the next login.
- The release now has a checksum for the uninstaller too.
- Documents: the comparison, accuracy and privacy pages match the current version; the download page says that
  nothing is sent unless you turn on update checks.

## 1.7.1 (2026-12-23)

- Fixed: a worksheet function given a distribution's Spanish name (`"Uniforme"`) gave #VALUE! unless the pane was in
  Spanish. Spanish names now work whatever language the pane is in.
- Fixed: the "Automatic" language choice named the language in use, not the one the Mac would give.
- Fixed: in Spanish, a long name in a drop-down gave the pane a sideways scrollbar.

## 1.7.0 (2026-12-20)

- The pane can be in Spanish. It follows the Mac's language, or pick one at the bottom of the pane (Automatic,
  English, Español). All of the pane's text is translated: the tabs, every Analyze and Forecast tool, distribution
  names and their fields, forecasting method names, the example models (their sheets are written in Spanish too),
  charts and error messages. Left in English on purpose: worksheet function names and their help in Excel's formula
  bar, the decision-tree outline keywords (decision:, chance:, end:, p=, value=), option codes you type, and sample
  data. Numbers are still typed and shown the English way (1,234.5).
- Worksheet functions accept a distribution by its English name, its Spanish name or its code.

## 1.6.0 (2026-12-16)

- Analyze has a Simulation table: the whole simulation is run for each value of one input you control (a price, an
  order size), with the same random draws for every value, and the forecast's mean and 5th to 95th percentile are
  tabulated and charted.
- Analyze has Stress analysis: one assumption is drawn only from a slice of its range (say its lowest 10%), the
  others exactly as in the base run, and the forecast's mean, spread and percentiles are compared side by side.
- The download page has a Licences section; the licence says where to buy a commercial licence.
- Update checks, off unless you turn them on (Updates, at the bottom of the pane): Rangewise's server asks GitHub
  once a day for the latest release number, and the pane shows when a newer one is out. The privacy notice says
  exactly what is sent.
- The pane opens on Get started; with only one profile, the profile controls wait closed at the bottom of the model.
- Coral marks only warnings, the main action and the first data series: plain-words notes are grey, and links,
  toggles, checkboxes and selected chips are ink.
- Histograms have a count axis (25, 50, 75 trials), and say what they count in each bar's tooltip.
- Analyze's tornado colours bars as Simulate's drivers do: coral raises the outcome, indigo lowers it.
- The forecast band and its edges are easier to see.
- The website uses the pane's neutral greys.
- One server for the whole Mac, started at startup as a hidden account of its own (`_rangewise`), which is the only
  account that can read the server's private key. Up to 1.5 a server ran in each user's session and the key was
  readable by every local account. The log moves to `/Library/Logs/Rangewise`.
- The fast engine runs models that draw their own random numbers: `RAND()`, `RANDBETWEEN` and formulas such as
  `NORM.INV(RAND(), 10, 2)` are drawn afresh on every trial instead of sending the whole run to Excel. Excel cannot
  repeat a draw, so its check trials read Excel's draws back and check everything after them as usual.
- The fast engine also runs RATE, NPER, NORM.INV, NORM.S.INV, LOGNORM.INV, NORM.DIST, NORM.S.DIST (and their older
  names), DATE, YEAR, MONTH, DAY, EDATE, EOMONTH and DAYS, each checked against Excel for Mac's own answers.
- IRR finds rates that take more than 20 steps, as Excel does: the rental pro forma no longer drops 9 to 25 trials
  in 10,000.
- Trials that end in an error are reported right under the results' headline, with their share, instead of below
  the chart. "1 formulas" now reads "1 formula".

## 1.5.1 (2026-12-16)

- Formulas: an odd root of a negative number works as in Excel: `=(-8)^(1/3)` is −2 (it was #NUM!, and simulation
  trials that reached it were dropped). Other fractional powers of a negative number stay #NUM!, as in Excel.
- Tables write every number in a column with the same decimal places (8,029.0 under 6,288.8, not 8,029), and a chart
  axis uses one unit for all its labels (−5,000 to 10,000 or −5k to 10k, never both).
- Kurtosis is labelled "Excess kurtosis" (0 for a normal curve), and the forecast ranking's columns say they are RMSE.
- With several people signed in to one Mac, the second person's Rangewise server waits quietly for the port instead
  of exiting and being restarted every 30 seconds, and takes over when the first signs out. The server log is
  trimmed past 1 MB.
- Download page: current screenshots and the licence terms; COMPARISON.md updated for 1.5.0.

## 1.5.0 (2026-12-15)

- New licence: free for personal use and education; commercial use needs a licence from Soulbridge Corp (see
  LICENSE). Versions up to 1.4.0 keep the MIT licence they shipped with.
- Line charts show each line's value where you point: a guide at the nearest point and a box with the values there.
  The forecast chart names the period ("Period 26: Forecast 196.4, Low 190.7, High 202.2"); the cumulative views
  give the value and its percentage.
- Histogram bars name their share of trials on hover as well as the count ("23 trials (2.3%)").
- Explore data: with up to four numeric columns, the summary table puts one data column per table column and the
  nine figures down the side, so it fits the pane instead of scrolling 170 pixels sideways.
- Simulate: a fitted curve on the histogram gets a key naming it ("Fitted curve: Normal"). Compare forecasts labels
  its height as the share of trials (0% to 10%) from zero, where its axis used to run from −0.5 to 1.5, says what
  the height means, and suggests Standardize when one forecast spans only a sliver of the axis. Percentage axes keep
  a decimal where needed (2.5%, not "3%").
- Simulate: the assumption editor reads its curve in numbers as you type ("Middle 8,255.2 · 8 in 10 between 7,448.9
  and 9,335.6"), so you can check the range you meant without running anything.
- Optimize: when a decision's value in the sheet lies outside its allowed range, the range bar shows an arrow at that
  end instead of a ring that looked like a value inside it.
- Simulate results: the histogram fills its frame and labels four or five round values along the bottom instead of
  two. The 90% range reads "−6,338 to −756.3" rather than "−6,338 – −756.3", which looked like a double minus.
  The cumulative charts label their axis 0% to 100% rather than 0 to 1, and "What drives it" has a key for its two
  colours ("Raises Profit", "Lowers Profit").
- Charts: long names no longer run off the edge. Tornado and sensitivity rows, and the labels under bar, box,
  Pareto and 3D charts, are shortened to fit by the width of their letters; the full name is in the tooltip.
- Charts: every value axis uses round steps (0, 2M, 4M rather than 670, 1,913.4, 3,156.6) and short labels (40k,
  1.25M). This covers bar, box, control, Pareto, Q-Q, area, point, fan, 3D and dendrogram charts, which used four
  evenly spaced raw values, and the histogram's axis. Histogram markers show their value ("mean 454,670").
- Charts: a 95% range is shaded between its two edges (time-series forecasts, ARIMA, trend lines, simulated paths,
  survival curves). The observed history is drawn on top, so the fitted line no longer hides it.
- Fit from expert estimates reads each expert's minimum, most likely value, maximum and weight by column. A blank or
  text cell used to shift the later numbers into its place, so the pool could use the wrong figures without a word; it
  now names the expert and the cell ("Ben: the minimum is blank").
- Mood's median test, Bartlett's test, the coefficient-of-variation test and Bonferroni comparisons say when they skip
  a blank or text cell in a group, like the other tools, instead of leaving it out silently.
- Two-way ANOVA with replication and three-way ANOVA add, when the design comes out unbalanced, how many rows were
  left out for a blank or text value. Grid ANOVAs given only a column of labels say the range holds no numbers.
- Cox regression that cannot be fitted on a small sample says how many events there are per column and suggests about
  10 per column; custom regression with too few rows after lags says how many are usable and how many it needs.
- When a picked range is too short, the message says how many values or rows it has, not only how many are needed
  ("The data needs at least 8 values (it has 5)."). This comes from the shared length checks, so it covers the
  statistics, time-series, econometrics and machine-learning tools alike.
- Trend lines (linear, polynomial, exponential, logarithmic, power) show a 95% range around the forecast: the
  regression prediction interval, as R's predict(lm, interval = "prediction") gives it, built on the log scale for
  exponential and power curves. Nonlinear extrapolation (auto) still gives no range: there is no standard one for it.
- ARIMA and seasonal ARIMA draw their 95% range on the chart and put it in the forecast table and the sheet export,
  like the time-series forecast, instead of a second table below the coefficients.
- Time-series "Auto: best fit" ranks the methods by how far each missed the last few periods when they were held back
  (tuned on the history before them, then asked to forecast them), not by how closely it follows the history it was
  tuned to, which favoured the methods that bend most to the data. The ranking table shows both errors. A history too
  short to hold back two periods keeps the old ranking, and says so.
- The time-series forecast shows a 95% range around each forecast: dotted lines on the chart, Low and High columns in
  the table and in "Write to a new sheet", and a note on how the range was worked out. Single and double exponential
  smoothing, seasonal additive and Holt–Winters additive use R's predict.HoltWinters (checked against R in 28 cases).
  Moving averages and the multiplicative methods, where R's formula does not hold, use how far the method's own
  forecasts missed when rerun from earlier points of the history.
- Run buttons in Analyze and Forecast use what is selected in the sheet when one required cell or range was left
  "nothing picked", instead of asking you to go back and press "Use selection". A result cell must be a formula, an
  input a typed-in number, and a data range more than one cell, or nothing is filled.
- After "Create example" in Simulate or Optimize, the pane scrolls to the Run button, which the message tells you to
  press and which was below the example's long list of inputs.
- A picked cell with no label shows its address once ("Sheet1!U4"), not twice.
- Analyze's tornado and scenario tools say what the result cell has to be (a formula) when none is picked.
- Simulate's Run card shows only Trials; sampling, seed, early stopping and the batch and engine switches are under
  "More run options", which opens by itself when any of them is not its default.
- A quieter pane: neutral grey surfaces instead of tinted indigo and lavender, smaller corners, cards with a
  hairline edge, the system font everywhere but the wordmark, one segmented style for the module and view tabs, and
  a normal-height run button. Coral is still the only accent.
- The fast engine now runs models whose fixed cells (cells no assumption reaches) use functions it does not support,
  such as EOMONTH or SWITCH: those cells keep the value Excel shows for the whole run. Fixed cells using RAND,
  RANDBETWEEN, RANDARRAY, NOW, INDIRECT, CELL or INFO still send the run to Excel. Of the 25 benchmark models,
  12 now run on the fast engine, up from 8.
- The fast engine reads defined names that stand for a cell or a block of cells (`=Price*Units`, `=SUM(Costs)`),
  including a sheet's own names. Names for constants, formulas or whole columns still send the run to Excel. Of the
  25 benchmark models, 13 now run on the fast engine.
- The fast engine works out IRR, the way Excel documents it (Newton's method from the guess, at most 20 steps, to
  0.00001 percent), and IPMT and PPMT (the interest and principal parts of a payment). Of the 25 benchmark models, 16
  now run on the fast engine.
- The fast engine works out LARGE and SMALL (a k that is not a whole number is left to Excel), SLN, and STDEV.S,
  STDEV.P, STDEV, VAR.S, VAR.P and VAR. Of the 25 benchmark models, 19 now run on the fast engine.
- The fast engine reads an OFFSET whose position and size no assumption changes (a rolling window, `=SUM(OFFSET(B9,
  1-D1,0,D1,1))`) as the cells it points at. An OFFSET an assumption moves still sends the run to Excel. Of the 25
  benchmark models, 20 now run on the fast engine.
- Messages saying why a run went through Excel keep a function name's capitals ("because RAND gives…", not "rAND").
- The fast engine reads table references to a column or a table's data (`Sales[Revenue]`, `Sales[[#Data],[Revenue]]`,
  `Sales[]`) as those cells. References to this row, headers, totals or several columns still send the run to Excel.
  Of the 25 benchmark models, 21 now run on the fast engine. (The benchmark's rental property model had cash flows that
  were all negative, so its IRR had no answer; its rent is now high enough to have one.)
- The fast engine reads whole columns (`=SUMIF(A:A,"sale",B:B)`, `$B:$D`, `Sheet2!C:C`, and names that stand for
  one) in SUM, SUMIF(S), COUNTIF(S), AVERAGE, AVERAGEIF(S), MIN, MAX, MEDIAN, COUNT, LARGE, SMALL, STDEV, VAR,
  SUMPRODUCT, AND, OR, INDEX, MATCH and VLOOKUP, down to the workbook's last used row. The empty cells below still count
  where Excel counts them (`COUNTIF(A:A,"<>x")`, INDEX past the last row). Whole columns anywhere else, and whole rows,
  still send the run to Excel. Of the 25 benchmark models, 22 now run on the fast engine.
- The fast engine works out XLOOKUP for one result: exact match (the default), exact or next smaller or larger
  (numbers), wildcards, searching first to last or last to first, and the value to show when nothing is found. Its
  regular-expression match, binary searches, a return range that would spill, and next smaller or larger over text or
  blanks still send the run to Excel. Of the 25 benchmark models, 23 now run on the fast engine.
- Fixes from grading round 08:
  - The fast engine gives Excel's answers for `INDEX` with row 0 on a single row, for wildcards (`*`, `?`, `~`) in
    exact-match `MATCH` and `VLOOKUP`, and for numbers from 1E+15 up turned into text (`1E+20`, not 21 digits).
    Numbers below 0.0001 turned into text are left to Excel.
  - Regression diagnostics say what the squared-term (curvature) check found, and name predictors it could not test.
  - The spider chart says when it shows fewer inputs than the tornado.
  - Tables with five or more columns use a smaller size so they fit the pane.
  - The server removes the old Stochast log file; the uninstaller removes each user's log file.
  - INSTALL.md, the download page, COMPARISON.md and the privacy page are brought up to date: what has been tested
    (Apple silicon only, Excel 16.115), the "Error installing functions" message, and the 1.4.0 name and date.
- Fixes from grading round 09:
  - The installer's registration step refuses to follow symbolic links in a user's Excel folder and no longer writes
    a temporary file there.
  - Numbers in the pane use a true minus sign; t statistics keep four significant digits; the tornado table's numbers
    share decimals; line and scatter charts use round axis values.
  - The regression curvature check sits in the Diagnostics list; Holt–Winters, Box–Cox and Ljung–Box use en dashes.
  - Correlation names and the sampling method show in full at the pane's narrowest width.
  - README lists the fast engine's size and depth limits; INSTALL.md says which versions remove old log files.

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
