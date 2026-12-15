# Ensemble Amylofit

A browser tool for global fitting of amyloid aggregation kinetics in which every replicate curve keeps its own primary nucleation rate (a replica, or mixed-effects, fit). A standard global fit is always run alongside for comparison. Everything runs locally in your browser: no data leave your computer.

**Open online:** https://jiapengwei697.github.io/replica-kinetics-fitter/

Offline: download `index.html` from this repository and open it in a browser. Chrome or Edge is recommended (needed for the workspace folder).

---

## Quick start

1. Open the link above.
2. **1 Data** → *Upload file(s)…* and pick your `.txt` or `.xlsx` file. To try the tool first, click *Load example*.
3. **2 Settings** → choose units, normalisation and the model (for example *Secondary nucleation*).
4. **3 Fit** → click **Fit**.
5. Read the results on the right. Add the fit to the figure, then *Save as PDF…* or *Download figure (.svg)*.

---

## Step by step

### 0. Workspace folder (optional, recommended)

The bar at the top of the page manages where your work is saved.

- **Choose workspace folder…** lets you pick a folder on your computer. The tool then auto-saves your work there: data, settings, fits and figure rows. Close the tab and come back, and everything is restored. The folder stays linked after updates to the online page.
- **Project ▾** groups related work (for example one protein). **Session ▾** is one analysis within a project. Each has *New / Rename / Delete*.
- The status next to them shows whether the latest changes are saved.
- After a browser restart the browser may ask for permission again. Click **Reconnect**.
- **More** lets you change the folder, or *Save session file* / *Open session file…*. Use these to move a session between computers, or in browsers without folder access (Firefox, Safari).

Without a workspace folder the tool still works, but your work is lost when you close the tab unless you download the results.

### 1. Data

- **Upload file(s)…**: `.txt`/`.csv` or `.xlsx`. You can also use *Load example* or paste data.
- **Layout** (same as AmyloFit):
  - one column per curve;
  - the first row holds the monomer concentration of each curve;
  - the first column holds time.
  - Columns with the same concentration are replicates.
- **Several datasets:** an Excel file with one dataset per sheet, or several files chosen together, appears in the **Datasets** list. Click a dataset, or use *◀ Previous / Next ▶*, to show it on the right. ✕ removes a dataset (click twice to confirm).
- **Curves:** curves are grouped by concentration. Untick a concentration, or open it and untick single replicates, to leave them out of the fit.

### 2. Settings

*Same settings for all datasets*: when on, changes apply to every dataset. When off, changes apply only to the dataset shown.

**Data format**

- Concentration unit (µM, nM, mM, M) and time unit (h, min, s).
- **Normalisation:**
  - *Each curve, baseline → plateau* scales each curve from 0 to 1, using the average of the first and last *Avg. pts* points.
  - Use *Already normalised* if your data are already scaled 0–1.

**Model**

- Mechanism:
  - *Nucleation–elongation*
  - *Secondary nucleation*
  - *Saturating secondary nucleation*
  - *Fragmentation*
- Reaction orders n_c (primary) and n₂ (secondary) are fixed by default. Tick *fit* to fit them.
- Starting values can be set in the parameter table on the right. If left empty, the tool chooses them automatically.

**Replica fit mode**

| Mode | What it does | Figure |
|---|---|---|
| **replica** (default) | Each replicate has its own primary nucleation rate (random effect uᵢ). All replicates share the mechanism and rate constants. The spread τ is estimated. | five columns |
| **zero-sum** | As replica, but the replicate effects at each concentration must add up to zero. A check, not the default. | five columns |
| **compare** | Runs both replica fits (about twice as long). The page shows the replica fit; the figure shows standard · replica · zero-sum side by side. | three columns |

*Advanced → Correlated-residual weighting* is on by default (used in the paper). It accounts for the fact that neighbouring residuals of a slightly wrong curve shape are correlated, so the data carry fewer independent points than they contain. Leave it on unless you have a reason not to.

### 3. Fit

- Click **Fit**.
- With several datasets:
  - **Fit all N datasets** fits them in list order, and **Stop** interrupts the run.
  - *Skip datasets already fitted with these settings* avoids refitting.
  - *Add to the figure when fitted* puts each dataset in its own figure row (A, B, C …).

---

## AmyloFit models: seeds and inhibitors

The **Mechanism** list also contains the analytic models of AmyloFit (Meisl et al., *Nat. Protoc.* 2016; inhibitor protocol and its SI), for seeded data and inhibitors:

- *Elongation + Primary Nuc only*, *Elongation + Primary + Secondary Nuc*, *Elongation + Primary + Multi-step Secondary Nuc*, *Elongation + Primary + Fragmentation*, *Elongation + Primary + Fragmentation + Secondary Nuc*.
- Switches as in AmyloFit: **Only unseeded data** (k₊ combined with kₙ, k₂, k₋), **Inhibition model** (monomer only; elongation; secondary nucleation; primary nucleation; and their combinations) and **monomer inhibition**.
- Parameter types as in AmyloFit: **Global fit**, **Global const**, **Const** (one value per entry, from the conditions table), **Fit** (fitted per entry) and **Group fit** (fitted per group; group numbers in the conditions table). With an inhibition model the constants of the aggregation model become global constants, as in AmyloFit: fit the data without inhibitor first, press *Use results as start*, then fit the inhibitor constants.

**Data.** Curves with the same column name are replicates of one entry. The conditions of each entry (m₀, M(0), c_d, …) are read from the name in AmyloFit's form `name_m0:3e-6_M0:1e-6_cd:5e-7` (molar). Other codes, such as `hs-i1-m1`, are translated with **Name codes** (one per line, e.g. `hs = M0 1`, value in the page units); all values can be edited in the table. Files saved with AmyloFit's *Download data* (X/Y column pairs) are read directly. With *Each curve, baseline → plateau*, a seeded curve is scaled to start at M(0)/(M(0) + m₀).

**Fits.** The standard fit is AmyloFit's least-squares fit (sum of squared residuals of all points; Nelder–Mead from the start values, a random scan around them and *basin hops* restarts). The replica fit gives each replicate its own primary nucleation constant (kₙ·e^u, or k₊kₙ·e^u unseeded). *Download fits* saves the parameters and the fitted curves; *Download data* saves the normalised curves with their conditions in the column names, ready to load again.

### Inhibitor workflow (protocol Fig. 10)

In the AmyloFit mode the top of the right side is the **Inhibitor workflow**: the analysis of the inhibitor protocol (Part 5, Fig. 10, Table 2, Steps 23–33) as a guided sequence. Press **Run to next decision**; the page runs the fits in order and stops whenever a fit has to be judged.

1. **Data**: curves per seed level (none: M(0) = 0; of two seed concentrations the lower is low, the higher high; or labels hs / Ls in the names; Seed column in the conditions) and with / without inhibitor.
2. **Step 23**: global fit of all curves without inhibitor (k₊, kₙ, k₂; orders as set). You judge the fit.
3. **Qualitative step**: inhibition at high, low and no seed and "inhibitor ≪ monomer", from the half-times at the highest inhibitor concentration against the replicate scatter (any answer can be changed); the page asks whether the inhibitor binds monomer when the flowchart needs it. Warnings for plateaus, inhibitor loss, seeds and depletion (Steps 13, 14, 21).
4. **Models 1 → 2 → 3** of the branch, aggregation constants fixed, K_I fitted, all data together. Each fit shows three pieces of evidence: overall error and error of each seed level relative to the Step-23 fit, and ΔAIC against the simpler model (effective number of points from the residual correlation length), with a suggestion; **you decide** (Good fit / Not good).
5. **Step 33**: a K_I above the highest inhibitor concentration → the model without that process is fitted and both are shown; you choose.
6. **Conclusion** (mechanism, K_I, upper bounds, path), *Show in the manual fitting*, *Replica fit of this model*, *Download report*.

The flowchart above the cards shows the path taken. The manual fitting (conditions, curves, parameters) is folded below the workflow.

**Differences from AmyloFit**

- Same formula (`all_inhib_all_sat_base_function`), evaluated without the round-off in exp(κt) + exp(−κt) − 2. AmyloFit's version loses all digits when κt is very small but the curve is not (for example with strong secondary-nucleation inhibition) and can then return 0 instead of the correct value.
- Models without any secondary process (*Elongation + Primary Nuc only*): AmyloFit's general formula divides 0 by 0 there and returns NaN; the exact nucleation–elongation solution (AmyloFit's legacy model) is used, with the same inhibition terms.
- *Multi-step secondary nucleation* is offered without inhibition only: AmyloFit's inhibition variants of this model set K_S = 10³⁰ and are therefore identical to *Elongation + Primary + Secondary Nuc*. Its constant is shown as K_S, a concentration; AmyloFit labels it KM (units conc^n₂) but passes the value unchanged as K_S, so the numbers agree.
- Not included: AmyloFit's legacy and saturating-elongation models, the stochastic model and custom equations; koff (unused in AmyloFit's analytic functions) is not shown.

---

## What the right side shows

**Top: curves**

- **Raw data** (left): the normalised curves with the fitted replicate curves. Optional overlays:
  - population curve (u = 0);
  - 90% predictive band;
  - mean of replicates;
  - standard global fit.
- **Registered** (right): each replicate is shifted in time onto the population curve of its concentration, so you can see how well one mechanism describes all curves once the replicate-to-replicate lag differences are removed. This is a display only. *Exact warp* is the default; *t½ shift* is the simple alternative.

**Middle: fitted parameters**

- **Verdict:** whether the replica fit beats the standard fit, based on ΔAIC.
- **Consistency check (χ² between concentrations):** an exploratory diagnostic, not a calibrated test. It compares the mean replicate effect of each concentration with the fitted spread; the effects are shrunk and estimated from the same data, so its reference distribution does not hold exactly and no p value from it should be reported as evidence.
  - *Consistent* means the check found nothing to flag. It does not establish that the mechanism describes all concentrations, and in particular does not rule out offsets shared by the replicates of one concentration.
  - *Misfit* (p < 0.01) points at concentrations whose replicates sit away from the common trend. The cause may be the mechanism, the normalisation, or a difference between experimental series; it is a reason to look, not a verdict on the model.
  - A shape-misfit warning appears if neighbouring residuals are almost fully correlated (ρ₁ > 0.95). The weighting is then not applied, and the ΔAIC of such a fit is computed at full data weight and should not be counted as evidence.
- **Parameter table:** standard vs replica fit, with AIC/BIC.
  - Shown: rate constants (e.g. k₊k_n, k₊k₂), λ, κ_eff, the replicate spread τ, and reaction orders.
  - The *Start* row sets starting values. *Use results as start* and *Copy table* are next to the title.

**Bottom: diagnostics and history**

- **Half-time scaling:** log t½ vs log m₀ with the fitted lines. The slope is the scaling exponent.
- **Replicate effects:** the fitted uᵢ for each replicate. *Copy* and *Copy registered data* export them.
- **Fit history:** earlier fits on this page. Any of them can be added to the figure.

---

## Making a figure

The **Figure** card at the bottom builds the paper-style figure. Each row is one dataset, with these columns:

- standard fit;
- replica fit (thick line u = 0, shading 90% of replicates);
- registered time;
- half-time vs concentration;
- replica / standard ratios for λ, κ_eff, the half-saturation concentration K_M^(1/n₂) and the replicate spread.

1. **Current fit**: type a *Name in the figure* and click **Add to figure**. Repeat for each dataset, or use auto-add when fitting all datasets.
2. **Figure rows**: rename a row by typing, use ↑ ↓ to reorder, ✕ to remove. *Load results files…* re-adds rows from `.json` files saved earlier.
3. **Text size (pt)**: point sizes as printed at 16.2 cm width. Click *Update figure* to apply, or *Defaults* to reset.
4. **Aspect ratio**: *Auto* (paper layout), 16:9, 3:2, 4:3, 1:1, or your own width : height.
5. **Export**:
   - *Save as PDF…* or *Download figure (.svg)* for the figure;
   - *Download results (.json)* or *Download all results (.json)* to keep the fits and reload them later;
   - **Table**: one line per figure row, as *Save table as PDF…* or *Download table (.csv)*.

---

## Output files

- **Figure:** PDF / SVG.
- **Results:** `.json` per dataset or for all datasets. Reload with *Load results files…*.
- **Parameter table:** PDF / CSV; or copy to the clipboard.
- **Registered data and replicate effects:** copied to the clipboard as tab-separated text.

## Citation

If you use this tool, please cite the archive on Zenodo: https://doi.org/10.5281/zenodo.25234984. This address always resolves to the most recent version and lists every version; `CITATION.cff` carries the same address. Versions up to and including v1.2.1 were deposited by hand and form a separate series (https://doi.org/10.5281/zenodo.24632637); automatic archiving from GitHub starts at v1.2.2. The fits of the accompanying manuscript were made with v1.2.1; the fitting engine has not changed since, so they are reproduced exactly (see [CHANGES.md](CHANGES.md)).

## Changes

See [CHANGES.md](CHANGES.md).

## License

This work is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/); see [LICENSE](LICENSE). For commercial use, please contact the authors. Versions up to and including v1.1.0 were released under the MIT License.
