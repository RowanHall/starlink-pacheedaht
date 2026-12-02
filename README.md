# Mobile Starlink Performance over a Recurring Route

A CSC 466 research project measuring how a Starlink dish on a school bus performs as it drives
the same route along Highway 14 (Port Renfrew to Sooke, BC) twice every school day.

**Live site:** https://rowanhall.github.io/starlink-pacheedaht/

**Team:** Jasper McLennan, Rowan Hall
**Course:** CSC 466, University of Victoria, Fall 2026

## The Problem

Starlink performance changes once the terminal is moving: latency spikes, packet loss and short
dropouts. Most mobile Starlink studies look at a single drive or a few drives over different roads,
so it is hard to tell whether a bad connection comes from a fixed spot on the road (trees, hills),
from satellite handovers, or from conditions that change day to day.

## Our Approach

The bus drives the same route over a hundred times across different days, weather and loads, so
it acts as a natural controlled experiment. Data has been collected since September 9, 2026:
dish status and GPS (about twice a second), outage logs, and 10 ms pings, saved in 30-minute
chunks with one session per trip.

Research questions:

1. **Route hotspots:** how does latency vary along the route, and are there locations with
   consistently degraded performance?
2. **Repeatability:** are those patterns the same from day to day (morning vs. afternoon, dry vs. rainy)?
3. **Satellite handovers:** how often do handovers line up with latency spikes or dropouts?

## Results So Far (Question 1)

From 88 full trips (> 60 min) between Sept 9 and Nov 27, 2026:

- Average ping drop rate is **7.6%**: **11.0%** on the forested western half (west of 124.0°W,
  about Jordan River) vs. **3.1%** on the eastern half.
- Median latency to the Starlink PoP is about **21 ms**; the mean is **30.7 ms** because of spikes.
- The worst stretch is around Port Renfrew. Dropping the first 5 minutes after power-on does not
  change this, so it is not a warm-up effect.
- On a single trip (Nov 23 AM) the dish reported an obstruction only 0.6% of the time but dropped
  5.1% of pings, so obstruction alone does not explain the loss.

## This Repository

| File | What it is |
|------|------------|
| `explore.ipynb` | Main analysis notebook (loading, GPS merge, route maps, aggregate results) |
| `index.html` | Project website, hosted on GitHub Pages |
| `images/` | Figures exported from the notebook for the website |
| `logbook.md` | Weekly project logbook |
| `CSC_466_Project_Update_*.pdf` | Project Update 1 and Midterm Update |

## Running the Notebook

The notebook expects the raw data in `pacheedaht_data/session-*/` (pulled from the project bucket
with `rclone`; not committed). It needs `pandas` and `matplotlib`.
