# Measuring Artist Attention: Baseline Demand vs. Viral Volatility

## Business Question
In music streaming and entertainment marketing, raw popularity metrics hide how audiences actually engage with artists. Do top pop artists rely on steady evergreen demand, frequent mid-sized catalysts, or massive viral spikes—and how fast does that attention decay?

Using live daily human pageview data from the **Wikimedia Pageviews REST API** (filtering out bot traffic) as an open proxy for organic consumer attention, this analysis compares five major pop artists over a 12-month window.

---

## Key Findings

### 1. Three Distinct Attention Archetypes
Normalizing each artist's daily traffic against their own median baseline (`1.0x` = normal day) separates raw scale from volatility:

| Artist | Median Daily Views | Max Spike Multiple | Spike Days (≥2x Median) | Volatility (CV) | Archetype |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Taylor Swift** | 13,131 | **30.58x** | 36 | **1.39** | Mega-Event Supernova |
| **Miley Cyrus** | 7,510 | **22.72x** | 43 | **1.25** | High-Volatility Event Driver |
| **Ariana Grande** | 11,963 | 11.40x | **45** | 0.75 | High-Frequency Catalyst |
| **Sabrina Carpenter** | 8,872 | 10.24x | 36 | 0.74 | High-Frequency Catalyst |
| **Selena Gomez** | 6,601 | 3.20x | 3 | **0.26** | Steady Evergreen Baseline |

* **Mega-Event Volatility (Taylor Swift, Miley Cyrus):** Both exhibit high coefficients of variation (`1.25–1.39`) and extreme peak multiples (`22x–30x` normal volume), driven by concentrated cultural moments.
* **Frequent Mid-Tier Catalysts (Ariana Grande, Sabrina Carpenter):** Ariana Grande recorded the **highest number of 2x+ spike days (45)** despite a much smaller peak multiple (`11.4x`) than Taylor Swift or Miley Cyrus—pointing to recurring, sustained momentum rather than single-event spikes.
* **Evergreen Stability (Selena Gomez):** Maintained a steady baseline (`6.6k` median views/day) with minimal volatility (`CV = 0.26`) and only 3 days above `2x` baseline all year.

### 2. Relative Attention Trends
![Relative Artist Attention Over Time](fig1_indexed_attention.png)

### 3. Post-Peak Attention Decay (14-Day Window)
![14-Day Post-Peak Attention Decay](fig2_spike_decay.png)

---

## Product & Marketing Implications
* **Campaign & Discovery Optimization:** One-size-fits-all promotional windows waste spend. High-volatility artists require agile, short-window event-capture campaigns tuned to rapid decay curves, while steady-baseline artists (`CV < 0.30`) are better suited for evergreen algorithmic discovery.
* **Anomaly Detection:** Measuring demand in **median multiples** rather than raw view counts makes it easy to flag breakout events across artists of completely different catalog sizes.

---

## Methodology & Stack
* **Data Source:** Wikimedia Pageviews REST API (`en.wikipedia`, `all-access`, `user` agent to exclude bots)
* **Stack:** Python, `requests`, `pandas`, `numpy`, `matplotlib`, `seaborn`
* **Metrics:** Median-indexed demand (`views / artist_median`), 7-day rolling averages, Coefficient of Variation (`std / mean`), and 14-day post-peak decay curves.
