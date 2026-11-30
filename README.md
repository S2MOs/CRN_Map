# Mapping Chemical Reaction Networks with Propagating Concentration Perturbations

Much like ripples propagating through water, concentration perturbations travel through chemical reactions. As they propagate through successive reaction steps, these perturbations become progressively delayed and attenuated, thereby embedding information about reaction connectivity and rates. Here, we harness electrospray ionization-mass spectrometry to analyse the propagation of periodic concentration perturbations to a prebiotic reaction network that generates key intermediates of the Krebs cycle.

This repository contains datasets and Jupyter notebooks accompanying the publication **Mapping Chemical Reaction Networks with Propagating Concentration Perturbations**, Q.Duez, P. Gerbaux, *Submitted*.

## Before you start
### Create a Conda environment

The environment, containing necessary Python packages can be installed by running:

`conda env create -f environment.yml`

after which the environment can be activated by running:

`conda activate perturbation-crn`

Additional packages are required, and can be found at the following locations:
- NorthNet (https://github.com/Will-Robin/NorthNet)
- Graphviz (https://graphviz.org/download/)
- CFM-ID 4.0 (https://hub.docker.com/r/wishartlab/cfmid)
- FIORA (https://github.com/BAMeScience/fiora)
- 3DMolMS (https://github.com/JosieHong/3DMolMS)

## Repository structure

Jupyter notebooks can be run in the order suggested by the numbering.

- `1_NetworkGeneration` generates the *in silico* reaction network: all reactions allowed by reaction rules, within the limits on molecule size and number of iterations.
- `2_ExperimentalData` contains the ESI-MS 'perturbation-response' data and the notebooks that fit them to determine the phase shift and relative amplitude of each ion, relative to a reference ion.
- `3_MSMSPrediction` contains experimental MS/MS spectra and the spectra predicted with CFM-ID and FIORA, which are compared and scored.
- `4_NetworkRefinement` refines the *in silico* network. A reaction is kept if:
  - all its reactants and products were observed experimentally (structures not supported by MS/MS are excluded),
  - the phase shift of its product is not smaller than that of its reactant, within the experimental uncertainty, and
  - it can be reached from the starting compounds (pyruvate and glyoxylate).
