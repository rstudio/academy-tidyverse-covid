# Welcome

This repository contains everything you need for your Posit Academy course (COVID-19 Tracking Project): your **project milestones** (in `milestones/`) and the **starter files for the IDE tutorials** (in `tutorials/`). You will work in Positron or RStudio using a dedicated instance of Posit Workbench (instructions for accessing Posit Workbench will be shared at the beginning of your course). You clone this repository **once**; the **Set Up Posit Workbench** tutorial on your course site walks you through it.

**By accessing these Posit Academy course materials, you agree to Posit's [End User License Agreement](https://posit.co/about/eula/) and [Learning Services Agreement](https://posit.co/learning-services-agreement/).**

## What is in this repository

- **`milestones/`**: the weekly project milestone files (`.qmd`), with the `data/`, `assets/` and `images/` they use

- **`tutorials/`**: one folder per IDE tutorial, each with its starter `.qmd` file and any data or images it needs

## Getting started

**Positron:** if a **Restricted Mode** banner shows, click **Trust this folder** in the Console, then **Trust**. Then click **Start Session** (top right) > the highest **R** version; do this again whenever the Console says no session is running (for example after **Open Folder...**).

**Step 1: Install R packages** (one command covers the milestones and the tutorials)

1. Open your Console tab at the bottom of the IDE.

2. Run the following in your Console:

```r
install.packages(c("broom", "gt", "knitr", "palmerpenguins", "quarto", "rmarkdown", "tidyverse", "waldo"))
```

Note: This may take several minutes to complete.

**Step 2: Open the folder you work in.**

- **Positron**: click **Open** (top left) > **Open Folder...**, click this repository's folder, then `milestones`, then **OK** (**OK** again if the list only changes). The window reloads and closes your open files; then **Start Session** > **R** again. (Positron runs code from the folder you open, and the milestones read their data as `data/...`.)

- **RStudio**: keep the project open at the top level of this repository. (RStudio runs a milestone's chunks in the milestone's own folder.)

**Step 3: Open your first milestone.**

1. Open the file `milestones/covid_01_visualize.qmd` (in Positron, where `milestones/` is the open folder, the Explorer lists it as `covid_01_visualize.qmd`)

2. Follow the instructions in this file to complete the exercises

## Working directory: where to run code from

The milestone files read their data as `data/<file>.csv` and the tutorial files read theirs the same way, each relative to **its own folder**. Rendering a document always works, from any folder, because Quarto runs it inside the document's own folder: click **Preview** in Positron or **Render** in RStudio. Running code *interactively* depends on the IDE:

- **Positron** runs Console code from the folder you opened. Open **`milestones/`** (**Open > Open Folder...**, Step 2) before running milestone chunks interactively; if you open the top level of this repository instead, `read_csv("data/...")` cannot find the file.

- **Tutorials in Positron**: when a tutorial asks you to open its starter file, open that tutorial's folder (**Open > Open Folder...** > `tutorials/<folder>`) and start R; the Explorer shows one folder at a time. To go back to your milestone, open `milestones/` again: the **Open** menu lists your recent folders.

- **RStudio** evaluates a chunk in the document's folder, so milestone and tutorial chunks work while the project stays open at the top level. Code typed straight into the Console runs in the project folder (the top level): prefix the path with the folder, for example `read_csv("milestones/data/...")`, or run `setwd("milestones")` first.

## Milestones (`milestones/`)

| Week | File | Title |
|---|---|---|
| Week 1 | `milestones/covid_01_visualize.qmd` | Import and visualize |
| Week 2 | `milestones/covid_02_summarize.qmd` | Summarize data |
| Week 3 | `milestones/covid_03_wrangle.qmd` | Wrangle rows and columns |
| Week 4 | `milestones/covid_04_tidy.qmd` | Tidy and join tables |
| Week 5 | `milestones/covid_05_types.qmd` | Work with data types |
| Week 6, Track 1 | `milestones/covid_06_track_01_report.qmd` | Track I: Report and publish |
| Week 6, Track 2 | `milestones/covid_06_track_02_visualize.qmd` | Track II: Data visualization |
| Week 6, Track 3 | `milestones/covid_06_track_03_model.qmd` | Track III: Transform and model |

### One milestone at a time

You have access to all of the milestone files for your project, but we encourage you to **only focus on the milestone corresponding to the current week of your Academy course**. Milestone files are numbered sequentially according to the week of the course.

## IDE tutorials (`tutorials/`)

These tutorials run in your browser but ask you to work with files in your IDE alongside the tutorial. When a tutorial asks you to open a starter file, open the corresponding folder inside `tutorials/`:

| Folder | Starter File | Tutorial |
|--------|-------------|----------|
| `tutorials/01-quarto-survey/` | `penguins.qmd` | Quarto basics: rendering, markdown, chunk options |
| `tutorials/02-quarto-layouts/` | `sleep.qmd` | Quarto document layouts: columns, tabsets, callouts, margins |
| `tutorials/03-quarto-parameterize/` | `tx-housing.qmd` | Parameterized Quarto reports |
| `tutorials/04-quarto-slideshow/` | `storms.qmd` | Reveal.js slide presentations in Quarto |

