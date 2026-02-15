# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the 2025 EBS (Eastern Bering Sea) walleye pollock stock assessment report, part of the `wp_sporc` wrapper project. It generates SAFE (Stock Assessment and Fishery Evaluation) reports using Quarto, with SPoRC as the underlying statistical modeling engine.

## Repository Structure

```
wp_sporc/                           # Parent wrapper project
├── config/                         # YAML configurations
│   ├── base.yml                    # Base model parameters
│   └── scenarios.yml               # Selectivity random effects scenarios
├── R/                              # Core functions
│   ├── config.R                    # YAML config loading
│   └── build_inputs.R              # SPoRC input construction
├── analysis/
│   └── run_scenarios.R             # Fits all model scenarios
├── data-raw/
│   └── build_ebs_pollock_data.R    # ADMB data parser
├── data/                           # RDS data files
└── reporting/ebs_pollock_2025/     # This report (current directory)
    ├── ebswp_2025.qmd              # Main report document
    ├── sections/                   # Chapter files (00-13)
    └── _quarto.yml                 # Quarto configuration
```

## Common Commands

**Render the report:**
```bash
quarto render ebswp_2025.qmd
```

**Run model fitting (from wp_sporc root):**
```r
source("analysis/run_scenarios.R")
```

**Build data from ADMB files (from wp_sporc root):**
```r
source("data-raw/build_ebs_pollock_data.R")
```

**Install SPoRC dependency:**
```r
source("scripts/install_sporc.R")
```

## Architecture

### Config-Driven Model Fitting
- `config/base.yml` defines model dimensions, biology, recruitment, fishery/survey specifications
- `config/scenarios.yml` overlays selectivity random effects (6 scenarios: constant, iid_p, rw_p, 2dar1_sp, 3dgmrf_sp, iid_sp)
- `R/config.R` merges base + scenario configs
- `R/build_inputs.R` converts config + data into SPoRC input lists

### Report Generation
- Main doc `ebswp_2025.qmd` includes 13 section files
- Report parameters: `data_path`, `results_dir`, `scenario`, `assessment_year`
- Requires `EBS_POLLOCK_SAFE` env var or sibling `ebs_pollock_safe` directory for legacy data/figures
- Depends on `ebswp` R package for legacy helper functions

### Legacy Integration
The report pulls from the `ebs_pollock_safe` legacy project:
- Figure/table captions from `doc/data/*.csv`
- Pre-generated figures from `doc/figs/`
- Previous year model results from `{year}/runs/`

**Required symlinks for rendering:**
```bash
# From reporting/ebs_pollock_2025 directory:
ln -sf /path/to/ebs_pollock_safe/doc doc

# From wp_sporc directory:
ln -sf /path/to/ebs_pollock_safe/doc doc
```

**Known issues:**
- Only models with valid `proj/spm_detail.csv` files can be loaded (currently lastyr and m23)
- The `ebswp` package uses `here::here()` which expects files relative to project root
- PDF rendering requires the `cleveref` LaTeX package for `\cref` commands
- The `params.qmd` section is temporarily disabled due to path issues with `R/pm24.R`

## Key Dependencies

- **SPoRC**: Statistical modeling engine (pinned via `config/base.yml` sporc.ref)
- **ebswp**: Legacy R package with helper functions
- **Quarto**: Report rendering
- **R packages**: yaml, dplyr, tidyr, readr, ggplot2, gt, xtable, RTMB

## NOAA Styling

The report uses NOAA branding defined in `ebswp_2025.qmd`:
- `noaa_colors`: navy (#003087), blue (#0072CE), teal (#008EAA), orange (#F2A900)
- `noaa_theme()`: Custom ggplot2 theme
- `noaa_gt_theme()` / `gt_noaa()`: Custom gt table styling
