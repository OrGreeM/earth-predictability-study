# Is the Earth Predictable? A Statistical Study of Global Earthquakes and Tsunami Risk
**Intermediate report - Probability and Statistics**

**Research team**
- Vitalii Voloskyi
- Oleksandr Markhevka
- Andrii Dviborodchyn

## Topic
We study earthquakes around the world from 2000 to 2023 and the tsunamis they cause.

## Goal
We cannot predict when a single earthquake will happen. Instead, we want to find out two things:
1. Do earthquakes as a whole follow a stable statistical pattern?
2. Can we use the strength and depth of an earthquake to predict whether it will cause a tsunami?

## Data
1. **USGS Earthquake Catalog:** 166,243 earthquakes of magnitude 4.5 and above, 2000-2023.
   - Original source: https://earthquake.usgs.gov/earthquakes/search/
   - Downloaded from: https://github.com/nadeeshafdo/SeismicDataWorldwide (file query_M4.5+_2000-2024.csv)
   - Variables: magnitude, depth, date, location.

2. **NOAA Significant Earthquake Database:** 3,370 strong earthquakes, with a mark of whether each one caused a tsunami.
   - Original source: https://www.ngdc.noaa.gov/hazard/earthquake.shtml
   - Downloaded from: https://github.com/cran/DATAstudio (R package DATAstudio, dataset earthquake_tsunami)
   - Variables: tsunami (yes/no), magnitude, depth, location.

## Hypotheses
1. **Earthquake magnitudes follow an exponential distribution: each one-point increase in magnitude makes earthquakes about 10 times rarer.**
   - *Why it is reasonable:* seismologists have observed this pattern (the Gutenberg-Richter law) in many regions, so we expect our global data to follow it too.
   - *How we will test it:* compare the distribution of magnitudes with an exponential distribution and check for a linear relationship between magnitude and the logarithm of the number of earthquakes (linear regression).

2. **Earthquakes that cause a tsunami are stronger and shallower than those that do not.**
   - *Why it is reasonable:* a tsunami starts when the sea floor moves suddenly, and this movement is larger when an earthquake is strong and happens close to the surface.
   - *How we will test it:* compare the average magnitude and depth of the two groups (two-sample t-test), then build a logit model that predicts a tsunami from magnitude and depth, trained on 70% of the data and tested on the other 30%.
