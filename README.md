# Mobile Starlink Performance over a Recurring Route

A CSC 466 research project measuring how a Starlink dish on a school bus performs as it drives the same route along Highway 14 (Port Renfrew to Sooke, BC) twice every school day.

**Live site:** https://rowanhall.github.io/starlink-pacheedaht/

**Team:** Jasper McLennan, Rowan Hall
**Course:** CSC 466, University of Victoria, Fall 2026
**Prof. / Supervisor:** Dr. Pan / Jinwei Zhao

## Status (December 14, 2026)

All five research questions are answered on the full dataset (88 trips). The presentation was submitted December 4 and the final report on December 14. Still to come: finishing the website (Dec 21).

**Final report:** [`deliverables/final_report/CSC466_Final_Report_Jasper_Rowan.pdf`](deliverables/final_report/CSC466_Final_Report_Jasper_Rowan.pdf)

## The Problem

Starlink performance changes once the terminal is moving: latency spikes, packet loss and short dropouts. Most mobile Starlink studies look at one drive, or a few drives over different roads. That makes it hard to tell whether a bad connection comes from a fixed spot on the road (trees, hills), from satellite handovers, or from conditions that change day to day.

## Our Approach

The bus drives the same route over a hundred times across different days, weather and loads, so it acts as a natural controlled experiment. Data was collected from September 9 to November 27, 2026. It includes:
- dish status and GPS, about twice a second
- outage logs
- 10 ms pings to the Starlink gateway

The data is saved in 30-minute chunks, one session per trip. We kept the 88 full trips (longer than 60 minutes).

## Research Questions

1. How does latency vary along the route, and are there locations with consistently degraded performance?
2. Are these patterns repeatable across days when the bus passes the same locations?
3. How does performance differ between outbound and return trips, time of day, day of the week and season?
4. How often does the terminal switch satellites, and how do handovers relate to latency spikes or dropouts?
5. How much of the variation is explained by location, obstruction and satellite, and what else contributes?

## Results

**Q1: Route hotspots**
- Ping loss averages 7.6%: 11.0% on the forested western half (west of 124.0°W, about Jordan River) and 3.1% on the eastern half.
- Median latency is 20.8 ms. The mean is 30.7 ms because of spikes.
- Average latency per ~100 m square ranges from 19.1 to 66.8 ms (5th–95th percentile). The worst stretch is around Port Renfrew.
- Obstruction alone does not explain the loss. On the Nov 23 trip, the dish reported obstruction 0.6% of the time but dropped 5.1% of pings.

**Q2: Repeatability**
- We split the trips into two halves and compared the per-square values. Loss is highly repeatable (r = 0.92 across 1,283 squares).
- Median latency is fairly repeatable (r = 0.79). Mean latency is not (r = 0.41), because spikes are random.

**Q3: Direction, time of day, weekday, season**
- Morning trips lose 6.9% of pings and afternoon trips 8.3%. Median latency is 20.4 vs 21.4 ms. Both differences are significant, but small.
- Weekdays look much the same: 7.1–7.9% loss.
- Loss went down from September to November (8.3%, 7.7%, 6.9%), mostly on the morning trips.

**Q4: Satellite switching**
- The dish is reassigned a satellite every 15 s. It changes satellite at 67% of these boundaries, about 2.7 times per minute, and a trip uses a median of 296 satellites.
- Loss in the first 0.5 s after a boundary is 14.0%, compared with 6.4% for the rest of the slot. This held on all 88 trips (Wilcoxon p = 3.7×10⁻¹⁶).
- The spike appears whenever a new connection is set up (a new satellite, or the same satellite re-acquired), and not when the previous track simply continues. Part of this difference may be because LEOViz can only follow an unbroken track when the connection is clean.
- 12% of outages start in the first 0.5 s of a slot, against 3% expected by chance.
- Loss falls as the serving satellite gets higher in the sky: 9.6% below 40°, 4.1% above 80°.

**Q5: What explains the variation**
- We predicted loss per trip in each ~100 m square, tested on held-out trips.
- Location alone explains about 36–38% of the variation (R²). Adding obstruction, satellite and other factors brings this to about 40%.
- Almost none of the remaining ~59% is a constant day-to-day shift. It is likely mostly noise from short bursts of loss falling in small squares, plus factors we can't measure.

## This Repository

| File | What it is |
|------|------------|
| `q123.ipynb` | Questions 1–3: loading, GPS merge, route maps, repeatability, time comparisons (Jasper) |
| `q45.ipynb` | Questions 4–5: satellite identification, handover analysis, variance model (Rowan) |
| `rowan.ipynb` | Rowan's earlier exploratory notebook |
| `index.html` | Project website, hosted on GitHub Pages |
| `images/` | Figures exported from the notebooks |
| `deliverables/` | Biweekly updates (Update 1, midterm, Update 3, Update 4) and the final report (`final_report/`: PDF, LaTeX source and figures) |
| `research_questions.md` | The research questions from our supervisor |
| `logbook.md` | Project logbook |

## Running the Notebooks

The raw data is not committed. It comes from the project bucket (pulled with rclone) and goes in `pacheedaht_data/session-*/`.

`q123.ipynb` reads only the `grpc/GRPC_*.csv` files and needs pandas, matplotlib and scipy.

`q45.ipynb` also needs the satellite estimates from LEOViz (`clarkzjw/leoviz`, `process identify`), the latency ping files, and scikit-learn. The first cells show the paths it expects.
