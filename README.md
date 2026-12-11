# Cryo-ET-study1: the missing wedge, simulated and measured in real CZII data

A cryo-electron microscope can tilt the sample only part of the way, so some viewing angles are never recorded. This gap, the **missing wedge**, stretches every 3D tomogram along z. This notebook simulates that stretch for six proteins, then measures it in a real, open tomogram.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/Cryo-ET-study1/blob/main/cryoet_end_to_end_CZII.ipynb)

## What the notebook does

| Part | Data | Output |
| --- | --- | --- |
| A. Simulation | Six CZII particle types at their real sizes, with a missing wedge and noise | z-stretch of each particle across tilt ranges from ±40° to ±90°, against point-object theory [3] |
| B. Real data | One tomogram plus expert particle centres from the [CryoET Data Portal, dataset 10440](https://cryoetdataportal.czscience.com/datasets/10440) [2] | Particle map, tilt range estimated from the power spectrum, class averages, contrast-to-noise ratio |
| C. Comparison | Both | Simulated vs real z-stretch for each particle type |


## References
``` bash

1. M.-Y. Ho and A. Bartesaghi, "At FullTilt: Real-time open-set 3D macromolecule detection directly from tilted 2D projections," arXiv:2604.10766, 2026.
2. A. Peck et al., "Lessons learned from a Kaggle challenge for particle picking in cryo-electron tomography," bioRxiv, 2025, doi:10.1101/2025.11.03.686153.
3. M. Radermacher, "Three-dimensional reconstruction of single particles from random and nonrandom tilt series," J. Electron Microsc. Tech., vol. 9, pp. 359–394, 1988.
```
