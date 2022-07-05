# braindump workflow for precipitation QA and infill

aims: similar to temp data, read in raw-ish annual ppt (probably in jan of the following year?.. may be problematic if adding by water year).. scan for problems (summary report), flag and NA (there aren't too many potential issues that can be flagged since ppt is so variable), backfill any qdays > 1, infill the rest, reality check, write out.

> saddle will be tricky with overcatch, but metadata search shows not too much to be done. it is near impossible to say what could have happened on any given day in the winter up there. just have good documentation of everything we know.
> note possible undercatch at d1 too

### 0. prep data
- get in format to run functions

### 1. scan ahead: summarize possible issues
- missing days (with available backfill vs. no data)
- high precip days (esp. when other stations have no snow)

### 2. backfill qdays > 1
- when 0 it's easy, otherwise regressions

### 3. infill all else (data truly missing)

### 4. reality check
- do infill values look realistic? 

### 5. final report and dat out
- summarize trends (try to match what ML used to make, e.g. # ppt days, monthlies and annual trends)
- final data to publish on EDI


#### options
- 'snotelr' is an R package to dynamically read in snotel data.. however, it does not download data with flagging. it does download data with site info, which is nice.
- 'amerifluxr' similarly dynamically reads ameriflux data.. but process seems not too much better than requesting static files if only infilling once per year (multi-step code process to get from downloaded zip to actual data frame in environment via amerifluxr.. similarly flagging may not be there).