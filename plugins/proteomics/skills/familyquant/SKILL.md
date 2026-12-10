---
name: familyquant
description: "Help with FamilyQuant 2, the Windows program that measures protein-family composition from database identifications (PatternLab .sepr2) and de novo peptide evidence (PEAKS, DeepNovo), with curated family panels and Word, Excel and HTML reports. Use when the user asks how to build or curate families, import a family list, run Quantify, read FamilyQuant results or troubleshoot it, for example in venom or other protein-family studies."
---

# FamilyQuant 2

FamilyQuant is a Windows desktop application for exploring protein-family composition from database identifications and de novo peptide evidence. Users curate families with their own panel and quantify each family's contribution across runs.

- Download (latest release): https://github.com/pcarvalho75/FamilyQuant2-releases/releases/latest
- Full guide and release notes: https://github.com/pcarvalho75/FamilyQuant2-releases
- In the program: **Help > What do I do first?** and **Help > How to read these numbers**

## Files

- Project: `.fqproj`. Curated families on their own: Family Cluster File `.fcf` (**File > Save families as**).
- Inputs to Quantify: a folder of Thermo `.raw` acquisitions, the PatternLab identifications package `.sepr2` from the same runs, optionally a de novo folder (PEAKS `*.denovoOnly.csv` / `*.denovo.csv`, DeepNovo `*.deepnovo.csv`) and optionally a search `.params` file.

## Workflow (Home shows these steps in order)

1. **Build families**: from a FASTA or target-decoy `.T-R` database, set the identity and build an `.fcf`; or **File > Open** an existing project.
2. **Import family list** (optional): **File > Import family list** with an Excel workbook (Pfam codes, UniProt family column, subclasses). **Use template** writes an empty sheet. The import is one undoable step.
3. **Curate families**: in the Grouping panel, follow the numbered order: **Fetch evidence** (UniProt, needs internet), **Group by evidence** (review scope and Panel links, then **Apply grouping**), optionally **Fetch UniProt families**, then **Quantify**. **Group by words** (keywords or description words) merges families; **Undo** reverses it.
4. **Quantify**: set the RAW folder, the `.sepr2` file and optional inputs; **PatternLab wins conflicting precursors** is on by default. Save the project after computing.
5. **De novo review** (optional).
6. **Results**, then **File > Report details** and **File > Export > Report**. This writes `report.docx`, `report_supplement.xlsx` and an offline interactive `report.html` with the same base name; keep them together.

## Reading the numbers

- A family with **no peptide observed** is not proof the family is absent from the sample.
- Unavailable values are shown as unavailable, not zero.
- Families made only of contaminants (every target member has the `contaminant_` prefix) are pooled into one "contaminants" row beside "shared" and "unattributed".
- The Results screen follows the signal from TIC to measured isotope envelopes, PSM and de novo signal, and the signal credited to families.

## Troubleshooting

- **Export unavailable / Results missing**: open a computed project and wait for attribution to finish; if there are no stored Results, run Quantify and save.
- **Input not found**: check that the RAW folder holds the acquisitions and that the `.sepr2` matches those runs.
- **AI draft asks for a key**: the optional **File > Draft interpretation with AI** uses the user's own Anthropic API key (**Help > AI assistant key**). Everything else works without a key.
