# ECO346 Assignment 2 (Fall 2026), Section B
**Registration number:** FA24-BED-094 <br>
**Name:** Salman Ali <br>
**Focus country:** El Salvador (SLV)
**Group:** El Salvador, West Bank and Gaza, Spain, Singapore, Iceland + Pakistan (benchmark)
**Language:** Python. Code is in `code/`, figures (SVG) are in `figures/`.

---

## Question 1: Ranking the world three ways

![Figure 1](figures/fig1_slopegraph.svg)

**World ranks of El Salvador (out of 137):** I1 = 97, I2 = 96, I3 = 97

Changing the indicators moved ranks much more than changing the formula. For my six countries the average rank change from I1 to I2 is only 1.00, but from I1 to I3 it is 6.83. The five indicators in I1 and I2 are strongly correlated, so a country scores similarly on all of them and the arithmetic and geometric means order countries almost the same way. Women's labour force participation is almost uncorrelated with them, so adding it brings new information. West Bank and Gaza falls from 98 to 110 because its participation score is only 0.19, while Iceland rises from 17 to 7. Caveat: a league table shows order, not distance. El Salvador (97) and West Bank and Gaza (98) may be very close, and ranks depend on the chosen goalposts

---

## Question 2: How the indicators move together

![Figure 2a](figures/fig2a_heatmap.svg)
![Figure 2b](figures/fig2b_profiles.svg)

**Least correlated indicator:** lfp_female (women's labour force participation)

(i) Women's labour force participation is the least correlated indicator (mean |ρ| about 0.04 with the others). An index that includes it measures something different from development, so it can reorder countries and does not simply add one more sign of the same thing. (ii) West Bank and Gaza departs from the pattern. Its internet score is high (0.87) and its tertiary score is decent (0.45), yet its women's participation score is very low (0.19). (iii) I chose small multiples. They make each country's overall shape easy to read and compare, with no tangle of crossing lines. They make it harder to compare one indicator across countries, because the bars sit in different panels.

---

## Question 3: One country, four views

![Figure 3](figures/fig3_four_views.svg)

**Base year:** 1950
**Average annual growth of GDP per capita, 1950-2022:** 1.88%

(i) The log axis (panel b) gives the truer picture. On a log axis a constant growth rate is a straight line, so equal slopes mean equal percentage growth. The linear axis makes later years look more dramatic only because the same percentage growth adds more dollars when income is higher. (ii) I chose 1950 as the base year because it is the start of the sample, so every value reads as a percentage of the starting level. A later base year would make earlier years fall below 100 and change the impression of how much growth has happened, though not the growth rates. (iii) The centred moving average needs two years on each side, so it has no values for 2021 and 2022. The HP trend uses every year, but at the end of the sample it has no future data. It is pulled by the 2020 dip and the recovery, and it smooths the dip heavily (trend 9.08 against actual 9.00 in 2020). Average annual growth was 1.88%.

---

## Question 4: Your countries among the world's trajectories

![Figure 4a](figures/fig4a_spaghetti.svg)
![Figure 4b](figures/fig4b_event_time.svg)
![Figure 4c](figures/fig4c_sigma.svg)

**Doubling year (El Salvador):** 1997
**Std. dev. of log GDP per capita across the six countries:** 0.74 in 1950, 1.18 in 2022 (sample standard deviation, n-1)

(i) My six countries diverged. The standard deviation of log GDP per capita rose from 0.74 in 1950 to 1.18 in 2022. The world also diverged, from 0.94 to 1.27, but my group diverged by more (+0.44 against +0.33). (ii) Figure 4b lines countries up at their own doubling year, so it shows how fast each one grew, not when. Spain doubled in 1964, 14 years after 1950, while Singapore and West Bank and Gaza took 21 years (1971), Iceland 22 (1972), Pakistan 33 (1983) and El Salvador 47 (1997). In Figure 4a these timing differences are hidden by the levels. (iii) Six countries is a very small, non-random group, with rich and poor countries chosen by the course. One country such as Singapore can drive the result, so this says little about convergence in general.
