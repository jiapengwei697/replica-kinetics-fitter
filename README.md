# Replica Kinetics Fitter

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
- **Consistency check (χ² between concentrations):**
  - *Consistent* means the mechanism describes all concentrations.
  - *Misfit* (p < 0.01) means the model shape does not fit some concentrations. Try another mechanism or check the data.
  - A shape-misfit warning appears if the residuals are almost fully correlated.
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
- replica / standard ratios for λ, κ_eff, √K_M and the replicate spread.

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

If you use this tool, please cite the archived version: https://doi.org/10.5281/zenodo.24632638 (see `CITATION.cff`).

## Changes

See [CHANGES.md](CHANGES.md).

## License

MIT, see [LICENSE](LICENSE).
