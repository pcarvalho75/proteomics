---
name: scpbrowser
description: "Help with SCPBrowser, the Windows desktop environment for single-cell proteomics: plates and cellenONE isolation images, image-based doublet QC, DIA-NN parquet or gene-matrix import, blank (negative control) background removal, cell-type classification, PCA/UMAP, GO enrichment and export to PatternLab. Use when the user asks how to set up or analyze a single-cell proteomics project in SCPBrowser or interpret its QC."
---

# SCPBrowser

SCPBrowser keeps one single-cell proteomics experiment in one project, so every result traces back to the cell it came from: the isolation micrograph, isolation metadata, the MS run, QC decisions, cell-type assignment and figures stay linked. The in-program user guide (Help) is the reference; source: https://github.com/pcarvalho75/SCPBrowser

## Project

A project is one SQLite `.db` file plus an `imports/` folder holding copies of imported data. If files are missing at open, the window title shows **PARTIAL DATA**: restore the files and press **F5** (Reload). Do not re-import.

## Workflow (fixed order: each step uses the previous one)

1. **File > New Project**.
2. **Import > Import Plate Metadata**: register a plate first (MS data cannot be imported before a plate exists). Optionally attach a cellenONE isolation run (`.Run` folder with `*_isolated.xls`), or later via **Import cellenONE Run into Existing Plate**. This import cannot be undone, so check the target plate.
3. **Import MS data**: **Import > Parquet File** for DIA-NN reports (uses `Precursor.Quantity`, filtered at 1% FDR on `Q.Value` and `PG.Q.Value`), or **Import > Excel Gene Matrix**. A project holds one format or the other, never both. Assign each run a plate and condition.
4. **Utils > Reconcile Cells <-> Runs**: link each isolated well to its raw file. **Apply links** replaces that run's existing links.
5. **Quality control**: minimum/maximum protein groups on the Explorer tab; mark contaminants on the Protein Matrix tab (bundled cRAP subset or your own list) and press **Apply Contaminants**.
6. **Import > Omic Profile**: reference profile defining candidate cell types; then classify, colour by cell type, switch to PCA or UMAP, run GO enrichment.
7. **Export**: **Utils > Export to PatternLab (PLP)** and **Utils > Export Analysis Report**.

## Doublet QC from images

Proteomic metrics cannot catch doublets (two cells score *better*). **Utils > Cell Plate Viewer** re-segments isolation micrographs and flags wells with more than one cell; mark **Keep** or **Discard**, then **Apply discards > exclusions** (cells must be reconciled to runs first). Rationale: Loi et al., 2025 preprint (scpImaging).

## Blanks and background removal

Mark blank conditions as **Negative control (blanks)** in Project Browser > Conditions. Rules:
- **Frequency** (on by default): a protein in at least X% of selected blanks (default 50%; 75% is conservative) is removed as background.
- **Intensity** (off by default): a measurement below k times the protein's blank level (default k = 2) is removed. Choose k by sorting the Blank Proteins tab by Cell / blank: about 1 is background, 10 or more is cell signal.
- Blanks apply per plate by default and need at least 2 blanks per plate. Every change is previewed before **Apply**.

## Cautions

- **Clear Exclusions** restores every manually excluded run in the project and cannot be undone.
- Some cRAP entries (albumin, transferrin, immunoglobulins) are real human proteins; judge them for the experiment.
