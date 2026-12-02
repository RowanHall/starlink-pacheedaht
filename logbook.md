# Logbook

[Home](README.md) · **Logbook** · [Website](https://rowanhall.github.io/starlink-pacheedaht/) · [Project Update 1](CSC_466_Project_Update__1__Jasper___Rowan_.pdf) · [Midterm Update](CSC_466_Project_Update__Midterm__Jasper___Rowan_.pdf) · [Notebook](explore.ipynb)

---

**Week of Oct 5, 2026**
- Started with a maritime Starlink idea (traffic prioritization / AQM for fishing vessels); created the GitHub repository (Oct 8)
- Switched to studying mobile Starlink performance using the school bus dataset (same Highway 14 route, Port Renfrew to Sooke, twice per school day)
- Wrote and submitted the project proposal (Oct 9): problem, prior work (Laniewski et al., Zhao et al.), approach, deliverables, biweekly schedule

**Week of Oct 26, 2026**
- Downloaded and processed 84 trips from Sep 9 to Oct 22 (~9 GB)
- Wrote three Python scripts: merge (dish status + GPS + outages, matched within 2 s), grid (~100 m squares), and map (interactive route map)

**Week of Nov 2, 2026**
- Submitted Project Update 1 (Nov 2)

**Week of Nov 16, 2026**
- Processed the Oct 20 morning trip end-to-end (~2 h 15 min, 84 km) with two scripts: build dataset (one row per second, including 10 ms pings) and analyze (common "km along the route" axis)
- Found that outage logs repeat across 30-minute chunks and must be de-duplicated, and that the dish's outage log misses most longer dropouts, so we measure loss from the 10 ms pings instead
- Early results: 5.8% ping loss, 21 ms median latency; western half (km 0–42) lost 11.1% vs. 3.4% on the eastern half
- Loss roughly doubles (11.0% vs. 5.6%) in the half-second after Starlink's 15 s scheduled reconfiguration, matching Zhao et al.
- Submitted the Midterm Update (Nov 18)

**Week of Nov 30, 2026**
- Moved the analysis into one notebook (`explore.ipynb`), loading data from the bucket with rclone
- Mapped the Nov 23 morning trip: dish obstructed only 0.6% of the time but 5.1% of pings dropped, so obstruction alone does not explain loss
- Loaded all 144 sessions from Sep 9 to Nov 27 (~1.5 M readings); kept the 88 trips longer than 60 min
- Built ~100 m grid maps of average drop rate and latency across all full trips: 7.6% average drop rate, 11.0% west of 124.0°W vs. 3.1% east
- Checked that the high loss near Port Renfrew is not a dish warm-up effect (excluding the first 5 min did not change the map)
- Latency: ~21 ms median, 30.7 ms mean; per-square average 19.1–66.8 ms (5th–95th pct), worst near Port Renfrew and around 124.2°W
- Answered Question 1 (route hotspots); started Question 2 (repeatability across days)
- Rewrote the website and README to match the current project and added this logbook (Dec 2)

**Next**
- Question 2: check whether bad squares repeat trip to trip; compare AM vs. PM runs and dry vs. rainy days
- Question 3: identify satellite handovers and measure loss/latency around them
- Final presentation video (Dec 4), report (Dec 14), website final (Dec 21)
