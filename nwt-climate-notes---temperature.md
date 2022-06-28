# space for organizing temperature treatment workflow

Aiming for: workflow that reads in raw-ish (QA'd thru GCW Toolbox) annual data, processes [scans, flags, NAs, and infills], compares processed data to record to make sure treatment is realistic/assess how affects long term trends. Once all is good, append to long term dataset.
Intermediate outputs should be: scan-ahead summary report, flagged data (flagged and actually NAd after review) dataset -- just those records
Final outputs: ready-to-publish dataset(s), summary trends report
Superstar output: R package with ample doc for NWT IM.. but figure out workflow first.. build like a package, then make it one if want

## sections:
### 0. prep: read in and standardize data to run with functions
- prep script is to organize data structure and rename cols
- output: prepped data (but then it's saving data files on hard drive.. may be undesirable.. could write to temp folder then delete when done with process?)

### 1. explore: what is the status of data to be treated?
- how many missing data points?
- how many questionable data points?
- missing or redundant date/times?
- possible signs of drift?
- possible outliers?
- possible step changes (mean or variability, including DTR)
- output: summary report

### 2. qa: id violations (diff automatic NA vs. needs review)

**2a. internal (same station) violations**
- absolute value outlier (automatic NA)
- max !> min (NR [don't know which one needs to be NAd, or both])
- flatlines (NR)
- spike change (NR)
- rel extreme value (NR)


**2b. comparative violations (with nearby stations)**
- target flatlines, others don't
- target spike change, others don't
- target rel extreme, others don't
- could use ref stations to inform internal max-min violation?
- outputs: 
> 1. dates/data with flags
> 2. summary report

3. visual review
- plot target against comparatives, confirm which dates should be NA'd
- maybe can keep running list of dates to ignore if those flags have already been reviewed in the past?

> * note: somewhere in 3 or 4, try to be consistent w keith's flagging

### 4. infill using TK's methods
- but also see KJ's ARIMA?

### 5. homogenize??
- after QA and infill, then check for step changes and adjust?
> CTW has always been unsure of whether step change adjustments should happen before or after infill.. but if infill by instrument, then homogeneity smoothing can happen after that

### 6. reality check
- does the QA'd and infilled data make sense with long term record, or is it better to keep raw values? (or try something else?)
- how does infilled data compare w another QA/infill package like climatol (note: climatol only really makes sense for monthly agg data at finest res -- too greedy in removing data otherwise on daily res)

### 7. final summary report
- all stations (C1, D1, SDL), trends in tmax, tmean, tmin and DTR, monthly trends, periodicity (spectral analysis)
- final dataset(s) (sce could help here maybe to prep it how she prefers for publishing on EDI)
