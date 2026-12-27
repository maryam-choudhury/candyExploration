# Data Has Never Tasted So Sweet: A Data-Driven Candy Value Assessment

**Exploratory data analysis and statistical visualization in R | STAT 228 | March 2025**

An exploratory analysis of FiveThirtyEight's candy preference data to investigate how sugar content, chocolate and other ingredients, and relative price relate to popularity in head-to-head matchups. The project combines data transformation, correlation analysis, linear trend visualization, and budget-tier comparisons to explore a consumer-oriented question: **what can candy preferences and relative prices tell us about potential value when buying candy for a crowd?**

[Read the original PDF report](reports/miniProject1_new.pdf) · [Download the R Markdown notebook](reports/miniProject1_new.nb.html) · [View the analysis source](miniProject1_new.Rmd)

## Table of Contents

- [Project Context](#project-context)
- [Technical Skills Demonstrated](#technical-skills-demonstrated)
- [Data](#data)
- [Analysis and Findings](#analysis-and-findings)
- [Repository Structure](#repository-structure)
- [How to Reproduce the Analysis](#how-to-reproduce-the-analysis)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Data Attribution](#data-attribution)

## Project Context

I originally developed this mini-project for my STAT 228 course in March 2025. I am publishing it retrospectively as part of my GitHub portfolio to document my experience applying R, statistical reasoning, and data visualization to a real-world dataset.

The repository preserves my original coursework, including the rendered reports and exploratory plotting decisions. The README and repository organization were added retrospectively. The only change to the analysis source was wrapping the data viewer call in `if (interactive())` so it does not attempt to open a viewer during non-interactive rendering. This is not a newly conducted study or a production recommendation system.

## Technical Skills Demonstrated

| Skill | Application in this project |
| --- | --- |
| **R programming & data ingestion** | Imported CSV data with `read.csv()`, inspected data, and organized the analysis in an RStudio project. |
| **Data manipulation (dplyr)** | Used `mutate()`, `filter()`, `select()`, `summarize()`, and `pull()` with R's native pipe to derive variables and compute group-level summaries. |
| **Data reshaping (tidyr)** | Used `pivot_longer()` to turn ingredient indicators into a long-format dataset and reshape multiple quantitative variables for faceted plots. |
| **Feature engineering & categorical data** | Preserved chocolate status during reshaping, constructed relative-price budget tiers with `case_when()`, created an exploratory value proxy, rescaled percentiles, and ordered factor levels. |
| **Statistical analysis** | Calculated Pearson correlation coefficients for chocolate and non-chocolate groups and overlaid separate ordinary least-squares trend lines to examine associations. |
| **Data visualization (ggplot2)** | Developed scatterplots with trend lines, faceted ingredient comparisons, price-ordered bar charts, and violin plots to compare distributions across budget tiers. |
| **Visual communication & iteration** | Applied color encodings, transparency, labeling, custom themes, factor ordering, and horizontal chart layouts; experimented with alternatives to address overlapping labels. |
| **Literate programming & reporting** | Integrated narrative, R code, and visual outputs in R Markdown using knitr/R Markdown, with HTML notebook and PDF deliverables. |

**Tools:** R, RStudio, tidyverse (dplyr, tidyr, ggplot2, stringr), knitr, R Markdown, Pandoc, LaTeX. The original source also imports ggthemes.

## Data

The bundled [candy-power-ranking dataset](data/candy-data.csv) comes from FiveThirtyEight's head-to-head candy preference poll. It contains **85 observations and 13 variables**. Each observation represents a poll competitor (including a small number of non-candy comparisons).

| Variable(s) | Meaning |
| --- | --- |
| `competitorname` | Name of the poll competitor |
| `chocolate`, `fruity`, `caramel`, `peanutyalmondy`, `nougat`, `crispedricewafer` | Binary ingredient or characteristic indicators |
| `hard`, `bar`, `pluribus` | Binary indicators for hard candy, candy bar, or multiple pieces in one package |
| `sugarpercent` | Relative sugar-content percentile, represented on a 0–1 scale |
| `pricepercent` | Relative price percentile, represented on a 0–1 scale |
| `winpercent` | Percentage of head-to-head matchups won, used as a measure of poll popularity |

Price and sugar percentiles are relative rankings, not dollar amounts or the percentage of a product's weight made up of sugar.

## Analysis and Findings

### 1. Sugar and popularity by chocolate status

![Original scatterplot of sugar percentile versus win percentage, colored by chocolate status with separate fitted linear trend lines](figures/sugar-popularity.png)

*Original visualization extracted from the archived HTML notebook.*

The analysis calculated Pearson correlations between sugar percentile and win percentage separately for the two chocolate-status groups:

| Group | Observations | Pearson correlation (r) |
| --- | ---: | ---: |
| Contains chocolate | 37 | 0.298 |
| Does not contain chocolate | 48 | 0.159 |

Both associations were weakly positive, with a stronger observed correlation among chocolate-containing competitors. This is a descriptive finding, not evidence that increasing sugar causes higher popularity or that the difference in correlations is statistically significant.

### 2. Ingredient-level comparison

The ingredient indicators were reshaped from wide to long format. Faceted scatterplots compared sugar percentile and win percentage across six ingredient categories, while preserving chocolate status as a color encoding. A competitor could appear in multiple facets because ingredients are not mutually exclusive.

### 3. Relative price and popularity

Bar charts ordered competitors by price percentile and displayed their observed win percentages, with chocolate status encoded by fill color. A horizontal alternative explored ways to improve readability when displaying all 85 competitors.

### 4. Budget-tier assessment

Price percentiles were rescaled to 0–100 and grouped into low (below 33), mid (33 to below 66), and high (66 and above) relative-price tiers. Faceted violin plots compared the distributions of popularity, price, sugar, and an exploratory value proxy within these tiers.

This last stage demonstrates how feature engineering and distribution visualization can support a budget-oriented exploratory question; it does not establish which candy offers the highest monetary value.

## Repository Structure

```text
candy-value-analysis/
├── README.md
├── .gitignore
├── miniProject1_new.Rmd         # R Markdown analysis source
├── miniProject1_new.Rproj       # RStudio project configuration
├── data/
│   └── candy-data.csv          # Original input dataset
├── figures/
│   └── sugar-popularity.png    # Visualization from original notebook
└── reports/
    ├── miniProject1_new.nb.html # Archived HTML notebook (March 15, 2025)
    └── miniProject1_new.pdf     # Archived PDF report (March 14, 2025)
```

The original reports are snapshots from successive versions of the coursework; some plotting choices differ between them. On GitHub, open the PDF for a quick review of the original results. Download the self-contained HTML notebook and open it in a browser to see the notebook with its visualizations.

## How to Reproduce the Analysis

### Requirements

- R 4.1 or newer (the analysis uses the native `|>` pipe).
- RStudio is recommended but not required.
- Pandoc for rendering R Markdown (typically bundled with RStudio).
- A LaTeX distribution with the `fvextra` package if generating PDF output.

### 1. Obtain the repository

Use GitHub's **Code → Download ZIP** option or clone the repository using its Git URL. Extract it if downloaded as a ZIP, and open the project folder. Keep the dataset at `data/candy-data.csv` because the source uses this relative path.

### 2. Install dependencies

Run the following once in an R console:

```r
install.packages(c("tidyverse", "ggthemes", "knitr", "rmarkdown"))
```

### 3. Run the analysis in RStudio

1. Open `miniProject1_new.Rproj` in RStudio.
2. Open `miniProject1_new.Rmd`.
3. Run the code chunks from top to bottom to inspect the analysis and plots.

Alternatively, from an R console with the repository root as the working directory, generate a new standalone HTML report:

```r
dir.create("reproduced", showWarnings = FALSE)

rmarkdown::render(
  "miniProject1_new.Rmd",
  output_format = "html_document",
  output_file = "candy-analysis.html",
  output_dir = "reproduced"
)
```

Open `reproduced/candy-analysis.html` in a browser.

### 4. Optional: regenerate a PDF

With a working LaTeX installation, render:

```r
dir.create("reproduced", showWarnings = FALSE)

rmarkdown::render(
  "miniProject1_new.Rmd",
  output_format = "pdf_document",
  output_file = "candy-analysis.pdf",
  output_dir = "reproduced"
)
```

If LaTeX is not installed, one option is TinyTeX (`install.packages("tinytex")` followed by `tinytex::install_tinytex()`). Install `fvextra` if your LaTeX distribution does not already include it.

New renders are kept in the local, Git-ignored `reproduced/` directory so the archived reports remain unchanged. The source generates the date at render time, and package versions were not locked for the original coursework, so regenerated output may differ in date and appearance from the snapshots.

## Limitations and Future Improvements

- The data comes from a voluntary preference poll, not a controlled experiment. Its results may not represent every consumer, and associations should not be interpreted causally.
- Price and sugar are comparative percentiles; actual prices, serving sizes, and quantity per package are not available.
- The original `bang_for_your_buck` feature is a preliminary proxy that assigns the price percentile to multi-piece products and zero to other products. It is not an actual value-for-money measure, nor is a higher score necessarily better value.
- The original source includes exploratory comments and some unfinished explanatory prompts. Potential next steps include improving dense chart labels, evaluating relationships with multivariable models, defining a defensible value metric, and pinning package versions for reproducible rendering.

## Data Attribution

**Project author:** Maryam Choudhury

**Dataset:** FiveThirtyEight, *Candy Power Ranking*. [Original dataset and documentation](https://github.com/fivethirtyeight/data/tree/master/candy-power-ranking).
