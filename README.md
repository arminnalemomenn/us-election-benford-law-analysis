# us-election-benford-law-analysis
US 2020 Election Data Integrity Analysis using Benford's Law
**Project by:** Armin Alemomen 
This project evaluates the statistical distribution of the first digits of the 2020 US Presidential Election votes for Joe Biden and Donald Trump at the county level to check for conformity with **Benford's Law**.

---

## 🎯 Project Objective
Benford's Law states that in naturally occurring datasets, the number $1$ appears as the leading digit about $30\%$ of the time, while $9$ appears with the lowest probability (around $4.6\%$). This project investigates whether the counted votes follow this natural logarithmic pattern or show significant anomalies.

---

## 📊 Data & Preprocessing
* **Dataset:** County-level vote counts for each major candidate in the 2020 election.
* **Key Columns:** Candidate Name, State, and Total Votes.
* **Preprocessing:** Counties with zero or negative votes were filtered out to ensure valid first-digit extraction. Votes were converted to strings to isolate the leftmost digit as a new numerical variable.

---

## 📐 Mathematical Framework & Chi-Square Test

The theoretical probability of a leading digit $d$ is derived as:

$$P(d) = \log_{10}\left(1 + \frac{1}{d}\right) \quad \text{for } d \in \{1, 2, \dots, 9\}$$

To go beyond visual analysis, a non-parametric **Chi-Square ($\chi^2$) Goodness-of-Fit test** was implemented:
* **$H_0$:** The election data follows Benford's distribution.
* **$H_1$:** The election data does not follow Benford's distribution.

$$\chi^2 = \sum_{i=1}^{k} \frac{(O_i - E_i)^2}{E_i}$$

---

## 📈 Statistical Results

| Metric | Total Votes | Joe Biden (DEM) | Donald Trump (REP) |
| :--- | :---: | :---: | :---: |
| **Sample Size ($N$)** | 27,279 | 4,630 | 4,629 |
| **Chi-Square ($\chi^2$)** | 65.124 | 19.830 | 12.743 |
| **Critical Value** | 15.507 | 15.507 | 15.507 |
| **$P\text{-value}$** | $4.56 \times 10^{-11}$ | 0.011 | 0.121 |
| **$H_0$ Status** | ❌ Rejected | ❌ Rejected | ✔️ Not Rejected |

### Key Findings:
* **Donald Trump:** The distribution closely follows Benford's curve. The test statistic ($12.743$) is below the critical value ($15.507$) with a $P\text{-value} > 0.05$, meaning his votes show an acceptable statistical fit.
* **Joe Biden & Total Votes:** In both cases, the test statistic exceeds the critical value, rejecting the null hypothesis ($H_0$) and indicating a statistically significant deviation.

---

## 💡 Analytical Insight & Conclusion

While rejecting $H_0$ for Joe Biden and Total Votes might look suspicious at first glance, from a statistical standpoint, **this deviation is completely natural, predictable, and does not indicate fraud**:

1. **Sample Size Effect:** The Chi-Square test is highly sensitive to large sample sizes ($N > 27,000$ for total votes). With such massive data, the test gains extreme power, rejecting $H_0$ even over minor, practically irrelevant mathematical deviations.
2. **Demographics:** Deviations in Biden's votes are driven by large, highly populated counties where vote distributions naturally tilt toward specific digit ranges, clashing with Benford's baseline.

**Final Verdict:** Academic research confirms that Benford's Law alone is not a definitive tool for proving or disproving election integrity. The deviations observed here are well-known statistical behaviors related to sample size and demographics, not evidence of data manipulation.

---
🛠️ *Implemented in Python — computationally rigorous, cleaned, and fully verified.*
