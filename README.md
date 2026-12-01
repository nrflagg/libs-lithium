# LIBS Lithium Comparison

**Open the tool: https://nrflagg.github.io/libs-lithium/**

A single-page tool for LIBS `.tdms` spectra. Open `index.html` in a browser (or the GitHub Pages address for this repository) and drop files onto it. Everything runs in the browser; no data is uploaded.

Choose what you're running at the top of the page; each choice has its own link:

- Comparing samples: https://nrflagg.github.io/libs-lithium/#compare
- An experiment (conditions such as time, pH, salinity): https://nrflagg.github.io/libs-lithium/#experiment
- A sediment core (depth, plotted as a downhole profile): https://nrflagg.github.io/libs-lithium/#core
- Mapping a rock (microscope images, micro-XRF maps): https://nrflagg.github.io/libs-lithium/#map

What it does:

- Converts each `.tdms` file to CSV (one column per channel, the same layout as `nptdms` `as_dataframe().to_csv()`).
- Measures Li I 670.78 nm in each sample and ranks samples against one another, with the spread across grid locations.
- Plots relative lithium for every sample as a scatter, with each grid location shown and the mean ± one standard deviation.
- When you import files, asks for each sample's conditions (experiment) or depth (core), typed in or loaded from a CSV.
- Lets you give each sample values for experimental variables (time, pH, salinity, depth, or any other), typed in or loaded from a CSV, and plot lithium against any of them.
- Checks the 610.3 nm feature for calcium (Ca I 610.27 overlaps Li I 610.36) using Ca I 612.22.
- Flags peaks near the detector ceiling and flat-topped peaks.
- Maps the LIBS spots in stage coordinates over microscope images and micro-XRF maps. Images are registered either by pixel size and corner position or by clicking points of known stage position; spot positions come from the file when it records them, or from a grid you describe (columns, spacing, row-by-row or back-and-forth). Spots are coloured by lithium, a companion element, or a ratio, and can be compared with the micro-XRF value under each spot.
- Micro-XRF maps: a CSV/TXT table of numbers (one map row per line) or a greyscale PNG/JPEG.
- Experiment view: plot any two of lithium and the conditions against each other, colour by a third, join runs that share conditions, and tick which values to include.
- Kinetics: fits each joined series as no change, a constant rate, or a first-order approach to a plateau, weighted by each point's uncertainty, and reports the rate constant with a 95% interval only when the data pin it down.
- Tracks companion elements chosen from a periodic table, and plots lithium against any of them.

How lines are measured:

- Baseline: a straight line through the flank pixels 0.35 to 1.2 nm either side of each line, using only pixels that sit on the baseline in the sample's mean spectrum.
- Default measure: peak area over ±0.25 nm (height is available). Area is less sensitive than height to where a two-pixel-wide line falls on the detector.
- Sample value ± 95% confidence interval of the mean over grid locations; heterogeneity is reported separately as the median and the middle half of locations.
- Wavelength correction is local: each line uses reference lines (Ca, Na, K, Mg, Ar) within 60 nm.
- The 610.3 nm feature is compared with Ca I 612.22 by area. When the calcium triplet shows self-absorption, or the remainder exceeds what Li I 670.78 allows, the remainder is reported as an upper limit on lithium only.
- Normalisation: none, or Ar I 811.53 as a plasma-brightness proxy. No line is a true internal standard.
- Li I 460.29 is not used (iron and strontium interference). Li I 812.64 sits on the wing of Ar I 811.53 under an argon purge and is a high-lithium check only.

Notes:

- Sample-value CSV: first column is the sample (file) name, then one column per value, e.g. `sample,time (days),pH,salinity (g/L)` or `sample,depth (cm)`. Drop it on the page with the `.tdms` files. Depths in mm, cm or m are converted to the page's depth unit.
- Results are relative intensities for comparing similar samples. They are not concentrations until calibration standards are added.
- The detector ceiling defaults to 65,535 counts; change it under Analysis settings if your spectrometer differs.
- Line wavelengths are air wavelengths in nm and are listed in the `LINES` table near the top of the script in `index.html`.

## License

MIT. See `LICENSE`.
