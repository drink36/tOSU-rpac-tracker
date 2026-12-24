# RPAC Crowd Tracker

Wondering when the pool at Ohio State's **RPAC** (Recreation and Physical Activity Center) is least crowded? This project records the head counts that RecSports publishes for every area of the RPAC and the other rec centers, and turns them into typical crowds by day and hour.

**[📊 Open the site](https://drink36.github.io/tOSU-rpac-tracker/)**: the latest counts, the quietest hours for any day, and a weekly heatmap for every pool, gym and fitness floor at the RPAC, North Rec, Jesse Owens North and South, and the ARC.

## How it works

- A GitHub Action reads the counts from the RecSports website and appends them to one CSV per rec center (`rpac_stats.csv`, `nrc_stats.csv`, `jon_stats.csv`, `jos_stats.csv`, `arc_stats.csv`). It's scheduled every 15 minutes, but GitHub runs it a few times a day in practice.
- RecSports staff enter the counts, so a number can sit unchanged for hours. A reading only counts when its number was updated shortly before it was recorded. Closed hours and counts left over from the night before are skipped.
- Pool counts are updated every few minutes. Gym and fitness counts are entered by hand, often hours apart, so the site shows their latest count but no hourly pattern.
- The site and the tables below default to the current semester, because summer hours and crowds are different.
- If a fetch fails, the run fails, and GitHub emails the repo owner.

## Run it locally

```bash
pip install -r requirements.txt
```

```bash
python rpac.py
```

That records one reading for every rec center. To rebuild the site data (`docs/data.json`), the tables below and `rpac_grid.csv`:

```bash
python rpac.py --site --readme --grid
```

To preview the site, serve the `docs` folder and open http://localhost:8000:

```bash
python -m http.server 8000 --directory docs
```

`python rpac.py --stats` prints RPAC averages by month, and `python rpac.py --loop` polls every 5 minutes until you press Ctrl+C.

## Typical crowds at the RPAC pools

Everything between the markers below is rewritten on every run; the rest of this file is safe to edit.

<!-- tables:start -->
_Average % full by hour: All data, data through Dec 24, 2026, 10:02 AM ET. A blank cell has fewer than 5 readings. [See every area on the site](https://drink36.github.io/tOSU-rpac-tracker/)._

### Class Pool (capacity 32)

_Marked closed by RecSports at the last reading._

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|---|
| 6 AM | 16% | 9.7% | 15% | 11% | 15% |  |  |
| 7 AM | 2.5% | 13% | 10% | 7.5% | 7.2% |  |  |
| 8 AM | 5.0% | 6.9% | 6.9% | 9.7% | 8.8% | 6.6% |  |
| 9 AM | 6.9% | 8.4% | 8.1% | 6.2% | 9.7% | 7.8% |  |
| 10 AM | 12% | 5.6% | 9.7% | 5.9% | 6.2% | 11% |  |
| 11 AM | 11% | 5.3% | 5.6% | 5.9% | 7.5% | 15% |  |
| 12 PM | 6.6% | 6.9% | 8.4% | 6.9% | 7.5% | 12% | 8.8% |
| 1 PM | 8.1% | 7.8% | 8.1% | 11% | 10% | 13% | 14% |
| 2 PM | 5.3% | 7.5% | 6.9% | 6.6% | 7.8% | 13% | 7.2% |
| 3 PM | 6.2% | 6.6% | 11% | 9.7% | 8.1% | 20% | 14% |
| 4 PM | 16% | 15% | 15% | 11% | 17% | 19% | 18% |
| 5 PM | 23% | 23% | 20% | 20% | 25% | 29% | 19% |
| 6 PM | 28% | 28% | 28% | 26% | 26% | 25% | 18% |
| 7 PM | 30% | 15% | 22% | 14% | 22% | 19% | 8.4% |
| 8 PM | 18% | 19% |  |  |  |  |  |
| 9 PM | 6.2% | 8.8% |  | 9.1% |  |  | 6.9% |

### Comp Pool (capacity 25)

_Marked closed by RecSports at the last reading._

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|---|
| 7 AM |  |  |  | 0.0% |  |  |  |
| 11 AM |  |  |  | 0.0% |  |  |  |
| 12 PM |  |  | 1.6% |  |  |  |  |
| 3 PM |  |  | 0.0% |  |  |  |  |
| 4 PM |  | 0.0% |  |  |  |  |  |
| 5 PM |  |  |  | 0.0% |  |  |  |
| 6 PM |  | 8.8% | 12% |  |  |  |  |
| 7 PM | 14% |  |  | 0.0% |  |  |  |

### Hot Tub (capacity 15)

_Marked closed by RecSports at the last reading._

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|---|
| 6 AM | 0.0% | 1.3% | 1.3% | 2.0% | 5.3% |  |  |
| 7 AM | 1.3% | 3.3% | 5.3% | 2.0% | 1.3% |  |  |
| 8 AM | 2.7% | 4.7% | 2.0% | 3.3% | 8.7% | 0.0% |  |
| 9 AM | 5.3% | 2.7% | 6.0% | 4.0% | 4.0% | 4.7% |  |
| 10 AM | 4.0% | 3.3% | 5.3% | 1.3% | 3.3% | 5.3% |  |
| 11 AM | 4.7% | 5.3% | 8.0% | 4.7% | 4.7% | 9.3% |  |
| 12 PM | 4.0% | 6.0% | 8.7% | 7.3% | 7.3% | 8.7% | 6.0% |
| 1 PM | 9.3% | 6.7% | 6.7% | 8.0% | 10% | 8.7% | 13% |
| 2 PM | 9.3% | 5.3% | 8.0% | 13% | 11% | 11% | 15% |
| 3 PM | 8.0% | 6.0% | 7.3% | 10% | 11% | 15% | 12% |
| 4 PM | 15% | 11% | 13% | 12% | 14% | 22% | 17% |
| 5 PM | 13% | 21% | 18% | 13% | 20% | 22% | 23% |
| 6 PM | 22% | 25% | 23% | 23% | 28% | 31% | 25% |
| 7 PM | 23% | 21% | 23% | 27% | 6.7% | 28% | 21% |
| 8 PM | 32% | 23% |  |  |  |  |  |
| 9 PM | 27% | 25% |  | 40% |  |  | 28% |

### Lap Pool (capacity 24)

_Marked closed by RecSports at the last reading._

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|---|
| 6 AM | 18% | 13% | 13% | 12% | 14% |  |  |
| 7 AM | 11% | 15% | 15% | 11% | 14% |  |  |
| 8 AM | 14% | 15% | 18% | 15% | 15% | 7.9% |  |
| 9 AM | 14% | 15% | 16% | 12% | 14% | 14% |  |
| 10 AM | 16% | 12% | 17% | 12% | 12% | 13% |  |
| 11 AM | 14% | 14% | 15% | 15% | 14% | 9.6% |  |
| 12 PM | 15% | 11% | 16% | 13% | 15% | 9.6% | 11% |
| 1 PM | 16% | 13% | 15% | 12% | 16% | 8.8% | 19% |
| 2 PM | 12% | 14% | 15% | 13% | 19% | 12% | 13% |
| 3 PM | 15% | 15% | 15% | 14% | 20% | 9.6% | 17% |
| 4 PM | 25% | 16% | 21% | 19% | 20% | 9.6% | 15% |
| 5 PM | 29% | 25% | 25% | 22% | 19% | 7.9% | 18% |
| 6 PM | 33% | 19% | 27% | 21% | 24% | 11% | 18% |
| 7 PM | 24% | 15% | 28% | 18% | 22% | 13% | 13% |
| 8 PM | 32% | 22% |  |  |  |  |  |
| 9 PM | 24% | 15% |  | 20% |  |  | 9.2% |

### Leisure Pool (capacity 40)

_Marked closed by RecSports at the last reading._

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|---|
| 6 AM | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |  |  |
| 7 AM | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |  |  |
| 8 AM | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |  |
| 9 AM | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.8% |  |
| 10 AM | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 2.8% |  |
| 11 AM | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 6.5% |  |
| 12 PM | 0.0% | 0.2% | 0.0% | 0.0% | 0.0% | 5.8% | 4.0% |
| 1 PM | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 8.0% | 6.8% |
| 2 PM | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 7.5% | 7.0% |
| 3 PM | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 11% | 14% |
| 4 PM | 0.5% | 3.5% | 1.7% | 1.7% | 4.0% | 12% | 14% |
| 5 PM | 5.0% | 12% | 4.0% | 6.8% | 14% | 16% | 16% |
| 6 PM | 7.8% | 8.2% | 13% | 7.0% | 16% | 13% | 17% |
| 7 PM | 16% | 4.5% | 5.5% | 5.0% |  | 16% | 5.5% |
| 8 PM | 14% | 2.5% |  |  |  |  |  |
| 9 PM | 28% | 8.0% |  | 13% |  |  | 8.0% |
<!-- tables:end -->
