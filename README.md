# Ad Traffic Fraud Detection: A Case Study in Pattern Analysis

## 1. The Business Problem

As a data analyst, I was investigating a critical business problem: a suspected increase in invalid traffic (IVT) from an ad network. This fraudulent traffic was costing the company money and skewing performance metrics. My objective was to find a reliable "fingerprint" for this fraud to build a new detection rule.

## 2. Tools Used

* **MS Excel:** Initial data consolidation and cleaning of raw log files.
* **Power BI:** Data modeling, visualization, and final analysis.

## 3. Key Metrics Defined

To understand the analysis, these are the three key metrics that were central to the investigation:

* **`total_requests`**: The total number of ad requests received during the given time period. [cite_start]It shows the overall volume of ad traffic from all devices. [cite: 5]
* **`idfa_ua_ratio`**: Calculated as `unique_idfas / unique_uas`. This shows how many devices share the same User-Agent. [cite_start]A very high ratio indicates possible device spoofing, where many fake devices pretend to have the same setup. [cite: 10]
* **`IVT`**: Stands for Invalid Traffic — a metric estimating the level of suspicious or non-human traffic. [cite_start]High values indicate likely bot or spoofed traffic. [cite: 11]

## 4. My Analytical Process

My initial analysis checked for simple, common fraud indicators, but the data was contradictory. I had to disprove several theories before I found the real pattern.

* **Failed Hypothesis #1: High Request Volume = Fraud**
    * **Finding:** This was **false**. The `total_requests` chart showed that *both* valid and invalid apps had massive volume spikes. This is normal, not an indicator.

* **Failed Hypothesis #2: High User-Agent (UA) Diversity = Fraud**
    * **Finding:** This was also **false**. The `idfa_ua_ratio` chart showed that the valid, clean apps *also* had extremely high and spiky UA diversity. This was also normal.

## 5. The Core Finding (The "Fraud Fingerprint")

The true fraud "fingerprint" was not a single metric, but a **multi-variate pattern**. By comparing the charts, the real story became clear:

* **✅ Valid Traffic:** `High total_requests` + a **HIGH `idfa_ua_ratio`**.
    *(This is a real, viral event: many real users on many different devices).*

* **❌ Fraudulent Traffic:** `High total_requests` + an abnormally **LOW `idfa_ua_ratio`**.
    *(This is the smoking gun: a "Low-Diversity Flood Attack." It's a bot attack sending a flood of requests while faking a very low number of device types).*

## 6. The Final Dashboard

The final dashboard tells this story. The top chart shows that high volume is normal, while the bottom chart proves the *real* indicator is the low User-Agent (UA) diversity in the fraudulent apps.



## 7. Business Recommendation

Based on this finding, I recommended that our engineering team stop flagging traffic based on simple request volume. The correct, actionable solution is to implement a new detection rule that flags any app showing the **"High Request Volume + Low UA Diversity"** pattern. This will save the company money by not paying for this fraudulent traffic.
