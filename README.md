# Replicate Kinetics Fitter

A single-file web page for fitting protein aggregation kinetics (normalised ThT-type curves) with integrated rate laws, as in AmyloFit, plus a **replica fit**: a mixed-effects model in which each replicate has its own shift in the primary nucleation rate (stochastic primary nucleation). A standard global fit is always run for comparison.

**Open online:** https://jiapengwei697.github.io/replica-kinetics-fitter/

## Use

1. Open the link above, or download `index.html` and open it in Chrome or Edge. No installation and no server.
2. Load data (file, Excel sheet per dataset, or paste), choose the model, press **Fit**.
3. Optional: **Choose workspace folder…** (top bar) keeps projects and sessions (data, settings, fits, figure) in a folder of your choice and saves every change automatically.

Other browsers work too, but without folder storage; use *More → Save / Open session file* instead.

## Data format

One column per curve. First row: monomer concentration of each curve (columns with the same concentration are replicates). First column: time. Tab, comma or semicolon separated; `.xlsx` needs an internet connection (the Excel reader is loaded from cdnjs).

## Models

Nucleation–elongation, secondary nucleation, saturating secondary nucleation, fragmentation (unseeded). Replica fit: independent replicate effects (default), zero-sum constraint, or both compared.

## Output

Parameter table (standard and replica fit, ΔAIC), curve and half-time plots, five-column figure (SVG / PDF), parameter table (PDF / CSV), results file (JSON).

## Changes

See [CHANGES.md](CHANGES.md).

## License

MIT, see [LICENSE](LICENSE).
