# ShopFloor Tolerance

An offline-ready, single-file web application for **1D tolerance stack-up analysis**, **ISO 2768-1** general tolerance lookups, **Design for Manufacturing (DFM)** checks, and **Pareto sensitivity analysis**.

**[Live Demo](https://<NomadTash>.github.io/shopfloor-tolerance/)**

## Key Features
* **1D Stack-Up Analysis:** Calculates Nominal Gap, Mean Shift (for asymmetric `+/−` tolerances), **Worst-Case (WC)**, and **RSS Statistical** limits with a live SVG clearance/interference envelope chart.
* **ISO 2768-1 Lookup:** Built-in linear tolerance table (0.5–4000 mm) for classes `f` (fine), `m` (medium), `c` (coarse), and `v` (very coarse), with a global preset and reference table.
* **Process-Aware DFM Checks:** Evaluates custom and ISO tolerances against 18+ built-in manufacturing processes (machining, cutting, sheet metal, additive, and forming/welding) and lets you save custom shop machines in `localStorage`.
* **Pareto Sensitivity Analysis:** Ranks components by `WC %` and `RSS %` variance contribution to highlight the top tolerance driver.
* **Spreadsheet Workflow:** Copy/paste TSV/CSV directly from Excel or Google Sheets and export full stack-up reports to CSV.

## Engineering Formulas
For each component with nominal $n_i$, direction $d_i \in \{+1, -1\}$, upper allowance $u_i$, and lower allowance $l_i$:
* **Mean Shift:** $\bar{x} = \sum d_i \left(n_i + \frac{u_i - l_i}{2}\right)$
* **Half-Band Tolerance:** $t_i = \frac{u_i + l_i}{2}$
* **Worst-Case (WC):** $T_{WC} = \sum t_i$
* **RSS Statistical:** $T_{RSS} = \sqrt{\sum t_i^2}$
* **Variance Contribution:** $\text{WC \%} = \frac{t_i}{T_{WC}} \times 100$ · $\text{RSS \%} = \frac{t_i^2}{T_{RSS}^2} \times 100$

## Usage
Open the [Live Demo](https://<NomadTash>.github.io/shopfloor-tolerance/) in any browser, or download `index.html` and open it locally—no installation or internet connection required.
