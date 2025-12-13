Code description (for GMD code upload)

This repository provides the scripts and configuration files used to reproduce the WRF physics parameterization evaluation and scheme selection experiments reported in the accompanying manuscript. The code is organized by physics-scheme directories, each representing one candidate WRF physics configuration.

1. Repository structure and scheme directories

The repository contains directories named scheme1-1 through scheme39-1. Although the numbering spans 39, only 34 directories are present. This is because a subset of candidate physics combinations was removed during preparation of the public code release due to unsupported or incompatible configurations (e.g., combinations that cannot be compiled, fail at runtime, or cannot integrate stably).

Importantly, the 34 retained directories (ordered by their scheme index from small to large) correspond one-to-one with the 34 scheme groups in the manuscript, also ordered from small to large. Therefore, the directory index is consistent with the scheme numbering, evaluation, ranking, and conclusions reported in the paper.

2. Experiment design and simulation periods

To represent the seasonal climate characteristics of the study region, simulations were performed for seven representative years: 1960, 1970, 1980, 1990, 2000, 2010, and 2020. For each year, four typical months were selected: January, April, July, and October. Within each selected month, the simulation window covers days 2–27 (26 days).

In total, this design yields:

7 years × 4 months = 28 months of simulations,

which are evaluated against concurrent observations to quantify scheme performance and to identify the optimal physics combination.

3. Segmented-run strategy for numerical stability

To reduce numerical instability and error accumulation associated with long continuous integrations, the experiments adopt a segmented-run strategy:

each segment is 5 days long,

the first day of each segment is treated as spin-up,

and the model re-reads the initial conditions at the start of each segment.

This approach has been widely applied in long-term/long-sequence climate simulations to improve robustness and reduce the growth of integration errors.

4. Included example case (1960-01-01 to 1960-01-05)

Each schemeX-1 directory includes a minimal runnable example covering 1960-01-01 00:00 to 1960-01-05 00:00 (a single 5-day segment). This example is provided to illustrate the scheme-specific configuration and the run workflow.

5. Key files in each scheme directory

Each scheme directory contains the following key files:

namelist.wps
WPS preprocessing configuration (e.g., geogrid/metgrid settings, projection, time window, and related preprocessing options).

namelist.input
The main WRF runtime configuration. This file contains the core differences among physics schemes, including settings for microphysics, cumulus convection, PBL, surface layer, land-surface model, radiation, and related options.

scheme*.sh
Custom shell scripts used to drive WRF execution. These scripts implement the segmented-run workflow (e.g., segment timing, directory management, executable calls, and logging), consistent with the “5-day segments with first-day spin-up and re-initialization at each segment start” strategy.

6. Reproducibility and mapping to the manuscript

The 34 available schemeX-1 directories constitute the complete set of physics-scheme experiments analyzed in the manuscript. The mapping is direct: scheme indices (ascending order) in the repository match scheme indices (ascending order) in the manuscript. As a result, the configurations and the scheme performance assessment reported in the paper can be reproduced and traced using this repository.

Users may run the included 5-day example to validate their environment and workflow, and then extend the same segmented-run strategy to the full set of 28-month experiments described above, following the data sources and model setup documented in the manuscript.
