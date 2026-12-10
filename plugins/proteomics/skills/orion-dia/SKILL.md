---
name: orion-dia
description: "Help with Orion, the DIA proteomics search engine and result browser for Windows (Thermo Orbitrap/Astral RAW, Bruker timsTOF diaPASEF .d, centroided DIA mzML). Use when the user asks how to install, run or read results from Orion, about Parallax cross-run matching, Orion's FDR, calibration or system requirements, or which DIA files Orion accepts."
---

# Orion DIA

Orion is a DIA (data-independent acquisition) proteomics search engine with a desktop program and a result browser. It is currently an alpha release, distributed as a Windows x64 installer. Its source code is not public, so answer from the public information below and the program's own help, and never guess at internals.

- Download page: https://pcarvalho75.github.io/OrionDIA-releases/
- Releases and release notes: https://github.com/pcarvalho75/OrionDIA-releases/releases

## Inputs

- Thermo Orbitrap and Astral `.raw` files
- Bruker timsTOF diaPASEF `.d` acquisitions
- Centroided DIA `.mzML` (for example from Waters Xevo MRT; any vendor can export mzML)
- A spectral library, either supplied or predicted from a FASTA

## How a search runs

1. Read each acquisition once into a fast spectrum cache.
2. Calibrate mass and retention time per run (plus ion mobility on timsTOF).
3. Score each candidate precursor in its isolation windows.
4. Decide: learned scores and decoys control the false discovery rate (FDR).
5. Measure peptide quantities and infer protein groups.
6. Optional **Parallax** cross-run pass: builds a library from first-pass observations and searches each run again. It keeps each run's first-pass identifications and adds a cross-run match only when the receiving run has qualifying evidence, at the same requested FDR. Parallax protein groups get their own error estimate.
7. Everything ends in one result file, opened in the result browser.

## Reading results

In the result browser, open any precursor to see why it was accepted: q-value, PEP, the score families that contributed and how closely the trained networks agreed. The identification viewer shows the b and y ions on the sequence and each ion's trace over retention time and m/z in 3D. Opening a protein shows its peptide coverage on a matched AlphaFold or PDB structure. For Parallax results, the browser shows which pass identified a peptide and which pass supplied its abundance.

## System requirements

- 64-bit Windows 10 or 11, a processor with AVX2 (Intel or AMD, about 2013 or newer)
- 32 GB memory required, 64 GB recommended
- Optional NVIDIA GPU (CUDA 12.x and cuDNN 9 runtimes, installed separately) speeds up library prediction; prediction also runs on the CPU
- DirectX 11 for the 3D identification viewer
- Command-line builds for Linux and macOS (mzML only) are announced but not yet released

## Practical tips

- Orion updates itself: it checks for new releases in the background and offers **Install on restart** or **Later**. Updates wait for active searches to finish.
- The work folder for a new search defaults to the user's own folder, and Orion warns when that drive is short of space. Choose another folder in step 3 (Search settings), under *More settings*. Point it at a fast SSD with plenty of free space.
- When a user reports a problem, ask for the Orion version (shown on the download page and in the program) and compare it with the latest release notes before troubleshooting.
