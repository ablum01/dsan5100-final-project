# Natural Gas Prices and Retail Electricity Costs

DSAN 5100 final project. We study how natural gas price spikes affect retail electricity prices, how the effect varies by state and customer sector, and what households can expect to pay over the next year. The written report is `paper/paper.pdf`, and this repository holds the full analysis behind it.

Team: Anand Blum, Petra Chuenarrom, Marco Da Santos Manziano, Michael Taglia

## Run it

1. Install R and [Quarto](https://quarto.org/docs/get-started/).
2. Install the R packages listed in `requirements.txt`. Run this in R from the project folder:
   ```r
   pkgs <- readLines("requirements.txt")
   install.packages(pkgs[!grepl("^#|^$", pkgs)])
   ```
   `FSA` runs Dunn's test, `tseries` runs the ADF and KPSS tests, `seasonal` runs the X-11 decomposition (it installs the X-13 program it needs), `forecast` fits the ARIMA models and forecasts, and `astsa` runs the `sarima()` diagnostics.
3. Render the full analysis from the project folder: `quarto render gas_electricity_project.qmd`
4. Render the paper: `quarto render paper/paper.qmd --to pdf`. The paper runs the section files, so every number in it comes from the analysis. It needs LaTeX, which Quarto can install with `quarto install tinytex`.

If rendering fails with a "file not found" error, check that the terminal is in the project folder, since data paths like `data/raw/` are relative.

The data is cached in `data/raw/`, so no API key is needed to render.

To refresh the data, delete everything in `data/raw/` and render again. Retail prices and generation come from the EIA API and need a free key (https://www.eia.gov/opendata/register.php). Copy `.Renviron.example` to `.Renviron` and add your key. Henry Hub and the CPI are downloaded without a key.

## Layout

- `paper/paper.qmd`: the final report, rendered to `paper/paper.pdf`, with its references in `paper/references.bib`
- `gas_electricity_project.qmd`: the full analysis with all code and output, pulls in the section files
- `sections/01_data.qmd`: data pull, cleaning, inflation adjustment, join
- `sections/02_eda.qmd`: general exploratory analysis and findings
- `sections/03_hypothesis.qmd`: spike definition, state responses, H1, H2 with state maps, and H3
- `sections/04_timeseries.qmd`: time series EDA, regression on Henry Hub with SARIMA errors, benchmark comparison and a 24 month forecast
- `sections/06_bootstrap.qmd`: bootstrap comparing high and low natural gas share states, and a summary table of all hypothesis tests
- `sections/05_appendix.qmd`: H1 on the national monthly data, kept as a check
- `slides/slide_figures.qmd`: every chart in the presentation deck, built from the report code. Render with `quarto render slides/slide_figures.qmd`, and the PNGs go to `slides/figures/`
- `requirements.txt`: R packages to install before rendering
- `data/`: cached raw pulls and the joined monthly dataset
- `proposal/`: the submitted proposal
