# Data Repository for:

Inverse Design of Broadband Antennas for Terahertz Devices Based on 2D Materials

This repository contains the data associated with the manuscript
_Inverse Design of Broadband Antennas for Terahertz Devices Based on 2D Materials_.  
It provides simulation results and optimization outputs supporting the figures and analysis in the paper.  
Source code is not included at this stage; only simulation data and optimization records are provided.

## Repository structure

```
└── data
    ├── optimization_data
    │   ├── design1563_evo1_04d-07h-29-20   # logs of optimization run 1 (design 1563)
    │   ├── design1563_evo2_05d-22h-04-32   # logs of optimization run 2 (design 1563)
    │   └── evolution.gif                   # visualization of the optimization process
    │
    ├── selected_frames
    │   ├── csv                             # exported frames in CSV format
    │   └── mat                             # exported frames in MATLAB .mat format
    │
    └── simulation_data
        ├── cst                             # CST Studio Suite simulation outputs
        ├── matlab                          # MATLAB Antenna Toolbox simulations
        └── xgeometry                       # geometry files used for simulation
```

## Optimization Process Demo

The animation below shows the antenna shape evolution during optimization:

![Antenna Evolution](https://github.com/Mikluki/thz-id-archive/blob/main/data/optimization/evolution.gif)

## Notes

- All data are provided in raw numerical or exported formats to ensure transparency of the results.
- Dimensions are reported in micrometers (µm) unless otherwise specified.
- No source code is included in this release; optimization algorithms will be made available in a future update.

## Citation

If you use this dataset, please cite the associated publication:  
_Inverse Design of Broadband Antennas for Terahertz Devices Based on 2D Materials_.
