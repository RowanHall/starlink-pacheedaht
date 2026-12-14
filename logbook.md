# Logbook

[Home](README.md) · **Logbook** · [Website](https://rowanhall.github.io/starlink-pacheedaht/) · [Q1–Q3 notebook](q123.ipynb) · [Q4–Q5 notebook](q45.ipynb)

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

**Week of Nov 23, 2026**
- Ran LEOViz satellite identification on a first set of trips; early numbers: a satellite switch about every 14 s and almost every outage happening during a switch
- Answered Jinwei's questions on beam switching, outage durations and possible adaptations in the Teams thread (Nov 28)

**Week of Nov 30, 2026**
- Moved the analysis into one notebook (`explore.ipynb`), loading data from the bucket with rclone
- Mapped the Nov 23 morning trip: dish obstructed only 0.6% of the time but 5.1% of pings dropped, so obstruction alone does not explain loss
- Loaded all 144 sessions from Sep 9 to Nov 27 (~1.5 M readings); kept the 88 trips longer than 60 min
- Built ~100 m grid maps of average drop rate and latency across all full trips: 7.6% average drop rate, 11.0% west of 124.0°W vs. 3.1% east
- Checked that the high loss near Port Renfrew is not a dish warm-up effect (excluding the first 5 min did not change the map)
- Latency: ~21 ms median, 30.7 ms mean; per-square average 19.1–66.8 ms (5th–95th pct), worst near Port Renfrew and around 124.2°W
- Answered Question 1 (route hotspots)
- Rewrote the website and README to match the current project and added this logbook (Dec 2)
- Switched to the supervisor's five research questions
- Question 2: split-half check over 1,283 squares; drop rate r = 0.92, median latency r = 0.79, mean latency r = 0.41
- Question 3: AM (eastbound) 6.9% vs. PM (westbound) 8.3% loss (p = 1.3e-6), 20.4 vs. 21.4 ms median latency; no weekday effect; loss fell from 8.3% (Sep) to 6.9% (Nov), mostly on morning trips
- Split the notebooks: `q123.ipynb` (Q1–Q3) and `q45.ipynb` (Q4–Q5)
- Questions 4–5, preliminary on 54 trips: loss about doubles in the first 0.5 s after each 15 s reallocation; location explains most of the explainable variation
- Submitted Project Update 3 (Dec 4)
- Recorded and submitted the final presentation video, about 20 min, pptx and mp4 (Dec 4)

**Week of Dec 7, 2026**
- Finished satellite identification for all 88 full trips (90% of seconds identified) and finalized Q4–Q5:
  - satellite changes at 67% of 15 s boundaries (about 2.7 per minute)
  - loss 14.0% in the first 0.5 s after a reallocation vs. 6.4% for the rest of the slot, on all 88 trips
  - the spike appears when a new track starts (new satellite or same satellite re-acquired), not when the previous track continues
  - location explains about 36–38% of per-trip, per-square loss; all factors together about 40%
- Replied to peer feedback on the presentation in Teams (Dec 7, 9 and 11)
- Updated the README and website with the final Q1–Q5 results (Dec 9)
- Submitted Project Update 4, with final Q4–Q5 numbers and responses to peer feedback (Dec 13)

**Next**
- Final report (Dec 14)
- If time allows: AM vs. PM on open stretches only; change over the term in the west vs. east; Q5 with larger squares
- Finalize the website (Dec 21)
