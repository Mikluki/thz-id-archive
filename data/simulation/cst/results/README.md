# Dataset README

This dir contains optimization results from the convergence analysis.  
Files follow the naming convention:

    designN-efX-eaY-T.txt

where:
- `designN`   : dataset version
- `efX`   : minimum edge length in the feed region mesh, in µm  
- `eaY`   : maximum edge length in the antenna region mesh, in µm  
- `T`     : data type flag
   - `g` → reflection coefficient Γ (gamma)
   - `z` → complex impedance Z

Example:
    design1563-ef0.1-ea13.9-g.txt  
    → feed mesh edge length = 0.1 µm, antenna mesh edge length = 13.9 µm, data = reflection coefficient Γ.

All dimensions are given in micrometers (µm).
