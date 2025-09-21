This repository contains a single Python script and helper modules to produce publication-quality visualisations that compare Scott McTominay’s spell at Manchester United with his season at Napoli. The scripts generate: pitch positioning maps, shot and goal maps, a dribbling map that visualises carry quality, and a progressive passes & runs map to illustrate his forward influence. Designed for reproducible, data-driven reporting — outputs are ready to drop into tactical articles or presentations.

Key features

Side-by-side comparison of United & Napoli data.

Positioning heatmaps and average touch maps.

Shot and goal maps with shot density and expected-goals (xG) overlays.

Dribbling/carry maps showing direction, frequency and end locations.

Progressive passes & runs map to highlight lines that advance play.

Export to PNG/SVG at publication resolution.

Suggested file(s)

scott_mctominay_maps.py — main script (CLI).

utils/plotting.py — plotting helpers (pitch, legends, annotations).

data/sample_united.csv, data/sample_napoli.csv — sample CSV format.

README.md — usage and examples.

Minimal requirements (for README)

Python 3.9+

pandas

numpy

matplotlib

mplsoccer

scipy (optional, for kernel density)

seaborn (optional, for quick palettes)
(Install with pip install -r requirements.txt)
