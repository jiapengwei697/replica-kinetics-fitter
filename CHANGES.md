# Changes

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
