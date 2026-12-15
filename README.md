# YouTube Comments on AI Risk

Shifan Feng · SURVMETH 727 Final Project

This project compares topics and sentiment in top-level YouTube comments on two Geoffrey Hinton interviews during the first six months after each upload. The 2023 [60 Minutes interview](https://www.youtube.com/watch?v=qrvK_KuIeJk) and the 2025 [Diary of a CEO interview](https://www.youtube.com/watch?v=giT0ytynSqg) have 1,417 comments each in the balanced sample. Jobs and money account for 13% and 20% of modeled comments, respectively. About 31% of comments in each sample are negative. The comparison describes the two videos and their comment sections.

## Report

- [Final report PDF](final_report.pdf) and [R Markdown source](final_report.Rmd)

## Reproduce the analysis

Install R, Pandoc (bundled with RStudio), a LaTeX distribution such as TinyTeX, and the R packages below. From the repository root, run:

```r
install.packages(c("tidyverse", "lubridate", "httr2", "quanteda", "seededlda",
                   "sentimentr", "cld2", "tidytext", "patchwork", "knitr", "rmarkdown"))
rmarkdown::render("final_report.Rmd", output_format = "pdf_document")
rmarkdown::render("final_presentation.Rmd")
```

Use `output_format = "word_document"` when rendering the report for Word. The presentation uses Beamer's Metropolis theme and XeLaTeX. The report generates `output/results.RData`, which the presentation reads.

Verified with R 4.4.1, rmarkdown 2.28, knitr 1.48, dplyr 1.1.4, quanteda 4.3.1, seededlda 1.4.3, sentimentr 2.9.0, and cld2 1.2.6.

## Data

- `data/comments_raw.csv` contains the top-level comments returned by the API as of November 4, 2026. The fields are comment ID, video ID, video label, comment text, posting timestamp, likes, and reply count.
- `data/video_metadata.csv` contains publication timestamps, channel, snapshot date, and platform totals. The platform comment counts include replies.

Rendering uses the saved CSV snapshots without credentials. To collect a fresh snapshot in a separate working copy, copy `.Renviron.example` to `.Renviron`, enter your own YouTube Data API key, start a new R session from the project root, and move the existing `data/comments_raw.csv` aside before rendering. A new snapshot may produce different results.
