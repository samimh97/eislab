# EIS Lab

Equivalent-circuit fitting of impedance spectra and Mott–Schottky analysis in the browser. You can plot several samples together and export journal-style figures.

The whole app is one file, `index.html`. Download it and open it in a browser. Nothing is installed and your data stay on your computer. The plotting library (Plotly) loads from the internet, so you need a connection when you open the page.

## Impedance fitting

### Data
- **File types:** `.txt`, `.csv`, `.dat`, `.z` and `.dta` files. You can drop several at once, or paste columns.
- **Columns:** frequency with Z′ and Z″, or frequency with |Z| and phase. If the file stores −Z″ or −phase, tick the sign flip.
- **Sample names:** rename any sample (✎ or double-click). The name is used in the legend.
- **Electrode area:** set an area per sample and plot and fit area-normalised impedance (Ω·cm²).
- **Fit range:** limit the fit to a frequency range, or click points on the Nyquist plot to exclude them.

### Circuits
- **Writing a circuit:** join elements in series with `-` and in parallel with `p( , )`, for example `R0-p(R1,CPE1)-p(R2-Wo1,CPE2)`.
- **Elements:** R, C, L, CPE (or Q), W (semi-infinite Warburg), Ws (finite short Warburg), Wo (finite open Warburg) and G (Gerischer).
- **Circuit library:** 29 ready-made circuits in eight groups: basic, diffusion, batteries, solid electrolytes, corrosion and coatings, supercapacitors and porous electrodes, fuel cells and SOFC, and electrocatalysis and photoelectrodes. Load one, edit it, and save your own under *My circuits*.

### Parameters
- **Modes:** each parameter can be free, fixed at a value, or linked to another parameter (for example two CPE exponents shared).
- **Limits:** set lower and upper limits for the fit.
- **Slider:** click a parameter name to adjust it with a slider while the model curve follows.
- **Starting values:** *Estimate starting values* guesses them from the data.

### Fitting
- **Method:** complex nonlinear least squares (Levenberg–Marquardt) with random restarts.
- **Weighting:** calc-modulus, data-modulus, calc-proportional, data-proportional or unit.
- **Data fitted:** Z′ and Z″ together, or Z′ or Z″ alone.
- **Errors:** each parameter is reported with its error (%).
- **Progress:** the fit shows its progress as it runs.
- **Pressing Fit again:** searches from new starting points over a wider range. If two different parameter sets fit equally well, the app warns you.
- **Fit all datasets:** each fit can start from the previous result, which suits series of measurements.

### Kramers–Kronig check
The Lin-KK test (Schönleber et al., 2014) checks that the data are linear, causal and stable before you trust a circuit fit. Residuals under about 1% are a good sign.

### Plots
- **Nyquist:** equal scales on both axes, starting from zero. Frequency labels can mark each decade or every 5th or 10th point.
- **Bode:** |Z| and phase, |Z| only, phase only, or |Z| stacked over phase.
- **Z′ and −Z″ against frequency.**
- **Fit residuals** and **Lin-KK residuals**.
- **Results across datasets:** the fitted values of all datasets together.

## Mott–Schottky

### Data
- **File types:** potential with Z′ and Z″ (at one or several frequencies), with capacitance, or with C⁻².
- **Columns:** you choose the potential, frequency, Z′, Z″ and current columns, and their units.

### Capacitance
- **Series RC:** C = −1/(ωZ″).
- **Parallel RC:** C = −Z″/(ω|Z|²).
- **Area:** capacitance is divided by the electrode area, unless the file is already per cm².

### Material
- **Permittivity:** relative permittivity ε, with common values for Si, GaAs, CdS, ZnO, BiVO₄ and α-Fe₂O₃. Values differ across the literature, so enter the one you cite.
- **Temperature.**
- **Semiconductor type:** n or p, or taken from the sign of the slope.

### iR drop correction
- **Formula:** E = E_applied − I·R_u.
- **Where R_u comes from:**
  - a value you enter
  - Z′ of each point
  - the series resistance fitted in the impedance tab
- **Potentiostat compensation:** enter the percentage the potentiostat already compensated, and only the remaining part is corrected.

### Potential scale
- **References:** Ag/AgCl (saturated or 3 M KCl), SCE, Hg/HgO, SHE/NHE or your own reference. Type your own reference potential if your electrode differs from the usual value.
- **Plot against:** the reference used, SHE or RHE.
- **RHE conversion:** from the reference potential and pH, or from an offset you calibrated yourself.

### Fit
- **Linear fit:** gives the flat-band potential E_fb, the doping density N and R².
- **Fit range:** choose it yourself, or let the app find the best straight section of each curve and watch the search as it runs.
- **Depletion width:** W at the potentials you choose, from the fitted E_fb and N. The data export also lists W = εε₀/C at every measured point.

## Figures and export

- **Journal styles:** figure widths and font sizes for ACS, Elsevier, RSC and Nature (single and double column), plus a slide style and an on-screen style. Check your journal's current author guidelines before you submit.
- **Colours and markers:** classic, colour-blind safe (Okabe–Ito), viridis for series, or greyscale palettes; filled or open markers; and a colour picker for each sample.
- **Text and lines:** font, font size, and separate sizes for the axis titles, tick labels, legend and annotations (frequency labels and fit results). Also marker size, line width, and the fit line's colour and style.
- **Text and axis colours:** separate colours for all text, axis titles, tick labels, legend, annotations, and axis lines and ticks. Each one can be left on *auto*, which follows the text colour.
- **Axes:** labels and ranges for every figure. Labels accept `<sub>`, `<sup>` and `<i>`.
- **Images:** PNG at 300, 600 or 1200 dpi, with the resolution stored in the file so Word places it at the right size. SVG with a journal style is sized in mm, so it opens at the column width in Inkscape and Illustrator.
- **Copy:** fitted parameters, fit data or Mott–Schottky results, for pasting into a spreadsheet.
- **CSV files:** fit data and Mott–Schottky data with fit lines, ready to plot in Origin or Excel.
- **Sessions:** save a session (`.json`) and open it again later by dropping it onto the page.
