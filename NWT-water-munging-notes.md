# Some notes on Green Lakes Valley dataset merging and cleaning

## Water chemistry
* Nel and Diane's water chemistry datasets overlap in lake surface and outlet at GL4. How similar are those values?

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

## Round 2 To Do (feedback from KS 3/19/18):

**Needed generally**:
1. QA Procedure for "Level 1" data (raw data)
* Algorithms or automated checks for screening outliers (consult outside sources for best practices)
* Data viz for QA (consult outside sources for best practices, e.g. EDI)

2. Secondary data generation (from QA'd "Level 2" data)
* Automate any calculations made off of primary data (e.g. is pH calculated from H+ concentrations?)
* Vizualize data summaries

**Considerations in all the above**:
* Need a "master" dataset: contains things measured over the long-term, (fairly) consistently (e.g. pair down to 10 covariates). ID which measurements, at which sites, and at which depths. Moving forward, these records would have precedence in being pushed through data QA, metadata creation, and uploading to NWT website and EDI.
    * What's not measured consistently through time should be stored in a dataset separate from the "core" data (e.g. keep in a supplemental or experimental dataset)
* Need to detach PI names from datasets. What's measured will stay consistent, but who measures it may change so better to have NWT core (signature) datasets unassociated with specific people
* Can show Coefficient of Variation with data summaries to show variability in sampling frequency
* Our "core" datasets run through this process should align with table in data supplement of NWT renewal

**Next steps**:
- [ ] April 2 NWT All Staff meeting: show workflow of taking data from L1 to L2, in procedures and in data viz
- [ ] April 6 Data Team meeting: Present data availability viz and data summary figs to data team to decide collectively on how team wants to show NWT datasets. Formalize process, so CTW can move on to other NWT signature datasets.
- [ ] Once workflow and desired data visuals formalized, CTW will tackle a new signature dataset every two weeks 
 
