# Changes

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
