An Interactive GEDCOM Shiny Application

Author:
Alyson Barsalou


Project Overview
----------------
This project was developed as the final presentation for using Quarto and Shiny in R.

The purpose of this project is to demonstrate how structured genealogical data (GEDCOM files) can be parsed, interpreted, and visualized using bioinformatics tools. The application transforms raw text data into interactive visual representations, making genealogical information easier to understand.


What is GEDCOM?
---------------
GEDCOM (Genealogical Data Communication) is a standardized text-based file format used to store genealogical and family tree data.

GEDCOM files include:
- Individual IDs (example: @I1@)
- Family IDs (example: @F1@)
- Parent-child relationships
- Spousal relationships
- Birth and death records

Although structured, GEDCOM files are not easily interpretted. This project addresses that gap.


Shiny Application Description
-----------------------------
The GEDCOM Explorer + Relationship Tools application allows users to:

- Upload a GEDCOM file
- Search for individuals by name on the file
- View structured data tables
- Generate family tree visualizations
- Explore relational outputs

The application demonstrates:
- File upload
- File filtering
- Structured text parsing
- Graph rendering with DiagrammeR
- Reproducible reporting principles


Technology
-----------
- R
- Shiny
- tidyverse
- DiagrammeR
- bslib
- Quarto (revealjs slides)


Presentation Slides
-------------------
The presentation slides were created using Quarto with the revealjs format.

To render the slides:

1. Open report.qmd
2. Click "Render" in RStudio

The output will generate an HTML slide deck.


Project Purpose
---------------
This project demonstrates how bioinformatics principles can be applied to genealogical data structures. It highlights the transformation of raw text into interpretable visual outputs and interactive tools.
