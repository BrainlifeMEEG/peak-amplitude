<h1 align="center">Mean Amplitude of PSD Data</h1>

<p align="center">
  Computes, for each channel, the mean power spectral density within a frequency band from a PSD table and plots the distribution across channels.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.583"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.583-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Computes, for each channel, the mean power spectral density within a frequency band from a PSD table and plots the distribution across channels.**

Reads a per-channel PSD table (a `channels` column followed by one column per frequency, named by the frequency in Hz) and, for each channel, averages the PSD values at the frequencies strictly between `fmin` and `fmax` (both bounds excluded) with NumPy. It does not call MNE-Python itself. Saves a TSV with one value per channel (column `peak`) and a histogram, with a kernel density estimate, of those values across channels; `product.json` shows the histogram. Use it on the PSD table of an earlier step, for instance to get the alpha-band amplitude with `fmin` 8 and `fmax` 12. It needs a `neuro/meeg/psd` dataset and both band edges.

| | |
|---|---|
| **Inputs** | `neuro/meeg/psd` |
| **Outputs** | `neuro/meeg/psd` · `raw` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.583](https://doi.org/10.25663/brainlife.app.583) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `psd` | `neuro/meeg/psd` | yes | Per-channel power spectral density table (`psd.tsv`): one row per channel, a `channels` column, then one column per frequency. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/psd` (tag `peak_ampl`) | Table with the mean PSD amplitude of each channel in the band (`psd.tsv`, column `peak`). |
| `out_figs` | `raw` (tag `peak_ampl`) | Histogram of the per-channel amplitudes across channels (`hist_peak_amplitude.png`). |

<details>
<summary><b>Parameters</b> (2)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `fmin` | number | `required` | Lower edge of the frequency band (Hz); frequencies equal to `fmin` are excluded. |
| `fmax` | number | `required` | Upper edge of the frequency band (Hz); frequencies equal to `fmax` are excluded. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.583](https://doi.org/10.25663/brainlife.app.583).
2. Select the input `psd`: a `neuro/meeg/psd` dataset from your project.
3. Set the band edges `fmin` and `fmax` (in Hz).
4. Press **Execute**.
5. The table of mean amplitudes (`out_dir/psd.tsv`) and the histogram (`out_figs/hist_peak_amplitude.png`) are saved to your project.

### Locally

You need Singularity/Apptainer, which pulls the image `brainlifemeeg/mne:1.12.1` named in `main`.

1. Clone the App with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/peak-amplitude.git
   cd peak-amplitude
   ```

2. Create a `config.json` with the input path and the band edges:

   ```bash
   cat > config.json <<'EOF'
   {
       "psd": "/path/to/sub-01_task-example_psd.tsv",
       "fmin": 8,
       "fmax": 12
   }
   EOF
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The results are written to `out_dir/` and `out_figs/`, and `product.json` is written to the current directory.

## Configuration Parameters

The input path is the config key `psd` (the PSD table); the other keys are the band edges below. The App reads all three directly and stops with an error message in `product.json` if any of them is absent or blank (`load_config()` turns a blank value into `None`), so none has a default; the `config.json` shipped with the App holds example values (`in_dir/psd.tsv`, 8 and 12), not defaults.

| key | type | default | description |
|---|---|---|---|
| `fmin` | number | `required` | Lower edge of the frequency band (Hz); frequencies equal to `fmin` are excluded. |
| `fmax` | number | `required` | Upper edge of the frequency band (Hz); frequencies equal to `fmax` are excluded. |

## Technical Details

### Input table

`psd` is read as a tab-separated table with `pandas.read_csv`. The `channels` column gives the channel names and every other column header must be a number: the frequency in Hz of that column.

### Amplitude computation

For each channel, the values of all frequency columns with `fmin < f < fmax` are averaged (`numpy.mean`). The values are used as they are in the table, with no unit conversion or log transform. The band edges are not checked against each other or against the frequencies in the table.

### Outputs

`out_dir/psd.tsv` has one row per channel and the column `peak`. `out_figs/hist_peak_amplitude.png` is a seaborn histogram (bin width 0.25 in the units of the table) with a kernel density estimate, of the per-channel values. `main.py` also puts the mean across channels into `product.json` as an info message; `main` then rewrites `product.json` so that it holds only the histogram, named "Amplitude".

## Limitations

- If no column of the table falls strictly between `fmin` and `fmax`, every channel's value is NaN.
- The App does not produce an HTML report (`out_report`).

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Mean Amplitude of PSD Data. brainlife.io App. [doi:10.25663/brainlife.app.583](https://doi.org/10.25663/brainlife.app.583)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
