# Changes

## 2026-12-15 — v1.2.5

The fitting engine is still unchanged (byte-for-byte identical to v1.2.1). This version corrects the downloaded
table only; no fitted number, figure or printed table changes.

Table CSV
- A quantity that the mechanism of a row does not define is now left empty instead of being written out. The
  engine leaves the growth rate undefined for nucleation-elongation and the half-saturation concentration
  undefined for every mechanism but saturating secondary nucleation, and those undefined values were written
  into the file as the text `NaN`. The reaction order of secondary nucleation enters only secondary and
  saturating secondary nucleation, but the parameter vector carries an unused value of 2 for the other
  mechanisms, and that 2 was written out as if it were a fitted or fixed order, together with an `n_2_fitted`
  flag of 0. A fragmentation row therefore disagreed with the table of the accompanying manuscript, where both
  the order and the half-saturation concentration are given as absent.
- The columns affected are `kappa_std_*`, `kappa_rep_*`, `kappa_zs_*`, `KMhalf_std_uM`, `KMhalf_rep_uM`,
  `KMhalf_zs_uM`, `n_2_std`, `n_2_rep` and `n_2_fitted`. Rows fitted with saturating secondary nucleation, which
  defines all of these, are unchanged. The printed table was never affected: it has always shown an en dash.

## 2026-12-15 — v1.2.4

The fitting engine is still unchanged (byte-for-byte identical to v1.2.1). This version clears the remaining
items that the review of the manuscript listed, all in the figure builder, the downloaded table and the
documentation.

Figure builder
- The axis labels of a figure row (time, registered time, half-time, mean and SD of the lag time) are written in
  the time unit selected for that data set. They were always written in hours, so a data set entered in minutes
  or seconds was labelled wrongly; rows entered in hours are unchanged.

Table CSV
- The rate columns are named after the time unit of the data (`lambda_std_per_min` and so on), instead of always
  `per_h`. If the rows of one figure use different units the columns are named `per_time_unit`, and a `time_unit`
  column is written for every row.
- New column `kappa_symbol`: the growth-rate columns hold κ_eff for saturating secondary nucleation, κ for simple
  secondary nucleation and κ_f for fragmentation. They were named `kappa_eff` for every mechanism.
- New columns `mechanism`, `n_c_std`, `n_c_rep`, `n_2_std`, `n_2_rep`, `n_c_fitted`, `n_2_fitted`, so that a
  downloaded table carries the mechanism and the reaction orders of each row and can be matched to the table of a
  manuscript on its own.
- The growth-rate columns are now called `kappa_std_per_<unit>` and `kappa_rep_per_<unit>` (before
  `kappa_eff_std_per_h`), with `kappa_symbol` saying which rate they hold.

Documentation
- The README described the between-concentration check as if it decided whether the mechanism fits. It now says
  what the check is: exploratory, with an uncalibrated reference distribution, a reason to look rather than a
  verdict, and it states that the ΔAIC of a shape-misfit fit should not be counted as evidence.

## 2026-12-15 — v1.2.3

No change to the page: this version only corrects the Zenodo address that the archive carries inside it.

- `CITATION.cff` and the README cited `10.5281/zenodo.24632637`. That address is the concept DOI of the
  versions deposited by hand (up to v1.2.1). When automatic archiving from GitHub was switched on for v1.2.2 it
  opened a series of its own, whose concept DOI is `10.5281/zenodo.25234984`, so following the address inside
  the v1.2.2 archive led to v1.2.1 instead of the version being read. Both files now carry the new address,
  which resolves to the most recent version, and the README names the older series as well.

## 2026-12-15 — v1.2.2

The fitting engine is unchanged in this version (the `<script id="engine">` block is byte-for-byte identical to
v1.2.1), so every fit made with v1.2.1 is reproduced exactly. The changes are in the workspace, the registered
display and the figure table.

Workspace (connected folder)
- **Rename project no longer deletes files.** The old folder was removed after only its session `.json` files had
  been copied, so any other file or subfolder kept in a project folder (spreadsheets, figures, notes) was lost.
  Every file is now copied, each copy is checked against the original, and the old folder is removed only if all
  of them arrived; otherwise the project is left untouched and the partial copy stays under the new name.
- **Rename session no longer deletes the old file after a failed save.** Saving reports a failure in the status
  bar instead of raising an error, so the old file was removed even when the renamed session had not been
  written. The new file is now checked first, and the old name is kept if it is missing or empty.
- **Open session file no longer overwrites the open session.** With a folder connected, an imported file was
  applied to the page and autosaved into the current session. It now becomes a new session of the current
  project, named after the file.

Registered display and exported registration
- The level that is mapped onto the population curve, t' = P⁻¹(R_i(t)), is now the fitted replicate curve at the
  measurement times, as in the fit itself and in the figure builder. The results panel read it from a curve
  computed on a grid that extends to four times the data range; because the integration step is bounded by the
  end of the requested range, that curve differs from the one at the measurement times — for the longest curves
  of a dense data set by up to 0.1 in normalised signal, which made the registered residuals and the copied
  registered data wrong.
- The population curve used for the inverse map is computed on the same grid as the figure builder (one range for
  the whole data set, 16001 nodes, extended until the curve is complete). The panel and the figure builder now
  give the same registered times; they differed by up to about 0.6 h for the longest curves tested.
- Fits, parameters, ΔAIC, the saved figure and the published results are not affected: the figure builder, which
  draws the figure of the manuscript, already used the measurement times and its own grid.

Figure table
- The shape-misfit flag (†) is now shown in the ordinary parameter table as well, with its footnote in the
  caption. It appeared only in the three-column comparison table, so a ΔAIC obtained at full data weight could
  be read as ordinary evidence.
- With the correlated-residual weighting switched off in *Advanced*, the fit carries no data weight and no
  misfit flag; the table and the preview caption raised a TypeError. They now fall back to w = 1 and no flag.

Known issues (to be addressed in a later version)
- The figure builder writes the axis labels and the table CSV headers in hours, whatever time unit is selected
  for the data; the CSV names the growth rate `kappa_eff` also for fragmentation, where the page writes κ_f, and
  does not record every mechanism and fitted order, so SI Table S3 of the manuscript cannot be rebuilt from the
  downloaded table alone.
- The residual diagnostics described in the README are exploratory and not calibrated model tests.

## 2026-12-14 — v1.2.1

Fitting engine
- The numerical bound on the replicate effects (the deviation u of the logarithm of a rate constant for each curve) is widened from |u| ≤ 12 to |u| ≤ 40. With a large replicate spread (τ about 3) a single late curve could reach 12. The bound then held back the population value of k₊kₙ and changed the fitted reaction order: for the β₂-microglobulin data of the accompanying manuscript the fitted n_c was 4.32 with the old bound and is 3.74 without the bound being reached. Fits in which no effect reached 12 are unchanged (checked for the Aβ42 and insulin data of the manuscript).
- A replica fit now records how many effects reach the bound, and the page shows a warning ("Effect at bound") when any does.

Results table and export
- Parameter table: when a reaction order is fitted, the units of k₊kₙ, k₊k₂ and K_M are given for the standard and for the replica value separately (before, both columns carried the units of the standard fit).
- Table CSV of the figure builder: new column `shape_misfit_flag` (1 = the fit is flagged for shape misfit, so its ΔAIC is computed at full data weight and should not be counted); `shape_misfit_flag_zs` in the three-column comparison.

## 2026-12-10 — v1.2.0

Name
- The tool is now called Ensemble Amylofit, as in the paper (released earlier as Replica Amylofit); the repository address is unchanged. The figure builder's column-6 axis now reads "Ensemble / standard".

Licence
- From this version on, the code and documentation are licensed under CC BY-NC-SA 4.0 (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International). Versions up to and including v1.1.0 were released under the MIT License. The page shows the licence at the bottom and in its header comment.

Figure builder
- Point sizes: "Points on curves" and "Points, columns 4–5" (diameters in pt) next to the text sizes; the defaults give the same figure as before.
- Point spacing per figure row: on dense curves a point is drawn only if it is at least this far (pt) from the last one drawn; empty = automatic (1.5 pt for rows with more than 20,000 points), 0 = every point.
- Column 5: published points (mean, SD and their standard errors, from a CSV) can replace a row's own points; they are drawn and coloured like the row's points. The prediction line is unchanged.
- Smaller SVG and PDF files (a five-row figure: 9.7 MB → 0.5 MB): model lines and bands are simplified within 0.03 pt, and curve points are written as round dots that look the same as before.


- The tool is renamed Replica Amylofit (formerly Replicate Kinetics Fitter); the repository address is unchanged.

Results table and export
- The saturation column now gives the half-saturation concentration K_M^(1/n₂) for any n₂. Before, it showed √K_M, which equals K_M^(1/n₂) only for n₂ = 2 (for example, insulin with n₂ ≈ 6 showed about 6 × 10⁻⁶ µM instead of about 170 µM). Column headings and CSV names changed accordingly (`KMhalf_*_uM`). Fits are unchanged.

## 2026-12-01 — paper figure

Figure builder
- New column: standard deviation against mean of the lag time per concentration, with the prediction of the replica fit (mean and SD of the lag time over the fitted replicate distribution, 16 concentrations over the measured range).
- Lag time: the slope at the half-time uses the points with 0.3 ≤ y ≤ 0.7; with fewer than three, those with 0.1 ≤ y ≤ 0.9, else the two points either side of y = 0.5 (same rule as the lag-time panel of the page).
- Concentration legend to the right of column 3; tick labels thinned where they would overlap; finer ticks for narrow ranges; column descriptions updated (replica / standard).

## 2026-11-30 — seeds, normalisation and figure

- Seeded curves: a seed mass M(0) per curve (from names or an optional seed row), with one more constant k₊/L₀; unseeded fits unchanged.
- Automatic normalisation per curve (baseline from the lag phase, plateau where the slope stays below 10 % of its maximum, points after the plateau not fitted); time windows per concentration or replicate.
- Fragmentation: κ in the table and figure now uses k₊k₋ (it used the secondary-nucleation constant before). Rates are compared at 3 µM, or at the middle measured concentration for data sets that do not include 3 µM.
- Figure kept across page reloads; axis limits no longer stretched by a few noisy points.

## 2026-11-29 — inhibitor workflow

- AmyloFit mode: guided inhibitor analysis following the protocol flowchart (Fig. 10, Table 2, Steps 23–33): Step 23 fit of all no-inhibitor data, qualitative answers from the curves (editable), Models 1–3 of the branch, Step 33 check, conclusion and report. The user judges every fit; evidence and suggestion are shown (error vs Step 23 fit overall and per seed level, ΔAIC with effective N).
- Interactive flowchart with the path taken; manual fitting folded below.
- Seed level per entry (auto from M(0) or hs / Ls labels, editable in the conditions table).
- Data (i): rules for seeds and inhibitors, template with seeds and inhibitors (.csv), AI instructions updated.

## 2026-11-29 — AmyloFit models: seeds and inhibitors

- Mechanism list: AmyloFit's analytic models (elongation, primary, secondary, multi-step secondary nucleation, fragmentation) with *Only unseeded data*, *Inhibition model* and *monomer inhibition*.
- Parameter types Global fit, Global const, Const, Fit and Group fit; conditions table per entry (curves with the same name); name codes and AmyloFit key:value names; AmyloFit *Download data* files read directly.
- Standard fit = AmyloFit least squares; replica fit with a primary nucleation effect per replicate. Download fits and normalised data.
- Checked against AmyloFit's Python code: identical model values (to 2×10⁻¹⁵ against 50-digit arithmetic) and identical fitted constants on the inhibitor test data (e.g. K_I,E = 6.76 µM, K_I,S = 0.048 µM, SSE 64.091).
- Paper models unchanged (identical fits); headers without a concentration no longer stop loading.
- Curve list (left): within each m₀, curves are listed by condition (column name) with seeds and inhibitor read from the name, replicates inside; m₀ is taken from AmyloFit names (m0:3e-6).
- Read check moved behind the (i) of the curve list, with a short status next to it; seeded curves (start M(0)/(M(0) + m₀)) and AmyloFit names are no longer flagged.

## 2026-11-28 — data import help

- Data (i): short layout rules, CSV and Excel templates, and a button that copies instructions for an AI assistant to convert other layouts.
- Read check under the data summary: curves left out (fewer than 5 points), rows without a numeric time, headers with more than one number, unit mentioned in the headers vs the unit setting, curves that do not look normalised, concentrations without replicates.
- Header parsing takes the first proper number in each cell (e.g. "Sample 5 uM" is read as 5).
- Axis ticks: zero no longer shows as a tiny floating-point number (e.g. 1.4e-17) in the replicate-effects plot.

## 2026-11-28 — first version on GitHub

Fitting
- Replica fit with correlated-residual weighting (on by default); correlation length from Geyer's initial-positive-sequence rule (pairs ρ₂ₘ + ρ₂ₘ₊₁).
- Standard-fit start uses λ = √2 κ e^(−κt½/2).
- Methods: replica fit, replica fit with zero-sum constraint, or both compared (three-column figure, half-time difference).

Data
- Several datasets at once (one per file or Excel sheet); fit all or one; per-dataset or shared settings; remove datasets.
- Curve list: tick concentrations or single replicates to include in the fit.

Parameters
- Parameter table with type and start/value: m₀ constant from the column headers; rate constants global fit; reaction orders n_c, n₂ global fit or global constant.

Workspace
- Local account, projects and sessions stored as JSON in a chosen folder (Chrome/Edge); automatic saving; session files for other browsers.

Figure
- Raw and registered curves side by side; adjustable text sizes and aspect ratio; figure and table export.
