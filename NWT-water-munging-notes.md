# Some notes on Green Lakes Valley dataset merging and cleaning

## Water chemistry
* Nel and Diane's water chemsitry datasets overlap in lake surface and outlet at GL4. How similar are those values?

Some feedback from CR (3/15) on combining datasets:

- Your description, "The outlet samples were collected by both groups in the summer months (Jun - Oct). The Caine lake samples are ones collected from just below the ice in winter months (Nov - May), whereas the McKnight lake samples were only collected in summer and at various depths (see above)" suggests that the lake samples should not be combined, while the outlet samples sound potentially compatible; what's strange is that both the lake and the outlet samples show that the McKnight data are less variable and have lower absolute values for all quantiles, suggesting differences in callibration and stability of measurements; using both datasets to inform an analysis will require some modeling, as your graphics clearly show 

## Water quality
* What is sampling frequency of data at different depths?

* How best to merge both water chemistry and water quality datasets? (for which sites, which dates, which depths, which metrics?) 

* Why are there secchi measurements at inlet, outlet and depths != c(Surface, 0, 0.05)?
Answer: Because they were copied down (repeated values), but secchi depth is constant throughout water column for each day/site

## Limno notes from KL on the standardized "core" dataset:
We have tried to start standardizing in 2014 (Inlet, outlet, 0m, 3, 9m, for GL4). 

As a reminder here's a list of the samples we collect for water chem: 
* GL4 (inlet, outlet, surface, 3m and 9m) for phytoplankton, DOC, nutrients and Chlorophyll-a; 6 consecutive visits after ice-off
* GL1 (surface, 3m, 6m) for phytoplankton, DOC, nutrients and Chlorophyll-a;  every other Thursday for  4 visits after ice-off
* Albion (inlet, surface, 3m, 12m) for phytoplankton, DOC, nutrients and Chlorophyll-a;  every other Thursday for  4 visits after ice-of.

We also take "water quality measurements" with a YSI for temp, DO, pH, conductivity, specific conductance and measure PAR using a Li-Cor Quantum sensor (LI-192)

