# Changes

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
