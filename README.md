# Zone 14 & Half-Space Pass Analysis — Switzerland vs Spain

The most dangerous real estate in football is Zone 14 — the central area just outside the box — and the half-spaces beside it. This project maps how two national teams use those zones: every successful pass starting inside Zone 14 or a half-space, drawn as arrows on a vertical pitch, with zone-entry counts per team.

The notebook renders two side-by-side pitch maps (passes into, and passes from, the danger zones) — see the executed outputs in `Zone14_HalfSpace_Analysis.ipynb`.

## Match & data

- **Match:** Switzerland 1–4 Spain, UEFA Nations League A 2024/25
- **Data:** WhoScored match-centre event data, parsed from the match page HTML into `EventData.csv` / `PlayerData.csv` (the notebook's first section contains the extraction function)
- **Tools:** Python, pandas, mplsoccer, matplotlib

## Method

1. Parse the WhoScored match-centre JSON from the page HTML into event and player tables
2. Filter successful passes per team (corners excluded)
3. Classify pass origins by zone on UEFA pitch coordinates:
   - **Zone 14:** y 70–88.54, x 22.66–45.32
   - **Half-spaces:** y ≥ 70, x 11.33–22.66 (left) and x 45.32–56.95 (right)
4. Draw both teams side by side — passes *into* the danger zones and passes *from* them — with per-zone counts

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Zone14_HalfSpace_Analysis.ipynb
```

Place `EventData.csv` and `PlayerData.csv` next to the notebook (produced by the extraction section from the WhoScored match page).

## Why it matters

Zone 14 occupation is a standard scouting and opposition-analysis lens: teams that repeatedly receive and play from Zone 14 create higher-quality chances, and teams that cannot defend it concede them. Comparing both sides of the same match shows the tactical gap in one picture.
