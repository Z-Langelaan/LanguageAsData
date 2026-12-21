# Language as Data – Mini-Corpus Annotation Project

This repository contains all materials for multiple stage annotation and analysis project on collaborative memory construction in dialogue, completed as part of the Language as Data course. The project consists of three main parts (A1, A2, and Squib), each building on the previous stage.

## Repository Structure

### Folder A1 – Corpus Preparation & Initial Analysis

This folder contains the materials for Assignment 1, focusing on corpus preparation and exploratory analysis.

**Contents:**
* **ELAN files**
  * Initial transcription and dialogue-act annotation of the 3-minute audio.
* **Assignment file**
  * LaD_A1.pdf contains the questions from assignment 1.
* **A1_notebook.ipynb**
  * Jupyter notebook containing the first exploratory analysis of the corpus (e.g., word counts, frequency analysis, speaker comparison).
* **Data/**
  * Full audio recording
  * 3-minute audio used for analysis
  * Transcription in 3 different exports (eaf, html, json and txt)

### Folder A2 – Inter-Annotator Agreement & LLM Annotation

This folder contains materials for Assignment 2, which extends the annotation work with inter-annotator agreement (IAA) analysis and LLM-based annotation.

**Contents:**
* **A2_part1.ipynb**
  * Notebook with annotator agreement calculations with the provided schema.
* **A2_part2_Labels.ipynb**
  * Quantitative analysis of human annotations, including Cohen's κ and Holle & Rein's modified κ.
* **A2_part3_LLM.ipynb**
  * Implementation of LLM-based dialogue act annotation and prompt engineering experiments.
* **Assignment file**
  * LaD_A2.pdf contains the questions from assignment 2.
* **data/**
  * RoosA2_Part1.txt file with utterances labelled using the provided schema.
  * RoosA2_Part2.txt file with utterances labelled using the newly implemented schema.
  * LangelaanA2_Part1.txt file with utterances labelled using the provided schema.
  * LangelaanA2_Part2.txt file with utterances labelled using the newly implemented schema.

### Squib (main page) – Final Analysis

This folder contains the final squib materials, focusing on a new annotation scheme and deeper analysis of collaborative elaboration.

**Contents:**
* **Squib_Part1.ipynb**
  * Final computational analysis, including agreement analysis, confusion matrices, per-label F1-scores, and speaker-based distributions.
* **metadata.md**
   * File with all the correct metadata of the project
* **Assignment file**
  * LaD_Final_Squib.pdf contains the final version.
* **Results**
  * gold_aligned.csv
  * confusion_matrix_humna.csv


All analyses are reproducible using the provided notebooks and data files.
