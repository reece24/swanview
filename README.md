# SwanView

A free, browser-based teaching simulator for the pulmonary artery (Swan-Ganz) catheter.

- **Floating the catheter:** what the RA, RV, PA and wedge waveforms look like and how to tell them apart. The balloon inflates by itself while floating; press Wedge to read the PCWP.
- **Normal values:** pressures, what each number means, and shock profiles.
- **Cases:** shock states, post-MI complications, pericardial and valve disease, rhythm, and measurement or catheter problems, with optional patient settings and a quiz mode.

A second page, `iabp/`, covers the intra-aortic balloon pump: mechanism, the 1:2 tracing, timing errors, position on the film, weaning and troubleshooting.

Educational use only. Not for clinical decisions.

## Running it

Everything is in `index.html`. Open it in a browser, or serve the folder with any static host.

## Attribution

Heart, aorta and branches, great vessels, vena cava, brachiocephalic, iliac and lung anatomy come from the Human Reference Atlas
3D Reference Object Library (Visible Human Male), HuBMAP, licensed CC BY 4.0
(https://creativecommons.org/licenses/by/4.0/). The models were decimated and re-centered for the web.
Jugular and subclavian veins, ribs and spine are schematic.

Teaching sources include LITFL, EMCrit IBCC, Deranged Physiology, and the case reports cited in each page.

3D rendering uses three.js (MIT license), loaded from cdnjs.
