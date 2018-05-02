# TODO

### Data:
* Find out about full availability of krill data (missing for some periods) - emailed Ron about contacting Aker
* Check to make sure that all trawls are consistent lengths of time (1 hour or 2 hours or whatever it is) - this is an assumption that is made in `1-process-data.R`
* Get full penguin watch dataset (classifications in progress)
* Check with Fiona about nest observations with more than 2 chicks
```
# 1% of nest observations have more than 2 chicks in them
which(DATA$y > 2, arr.ind = TRUE)
num_o2 <- length(DATA$y[which(DATA$y > 2, arr.ind = TRUE)])
total <- length(DATA$y[which(!is.na(DATA$y), arr.ind = TRUE)])
num_o2/total
```

### Model:
* Center time covariate?
* Exponentiate parameters in logit space and interpret as log-odds (probably only exponentiate as a derived qty within the model on final[ish] run; could always exponentiate after model run is finished)
* Fit model with covariates (center or standardize covariates)
  * Create SIC matrix for each site/year (define time period)
  * Create KRILL matrix for each site/year (define time period)
  * Think about including krill covariate at the site level (average yearly krill caught at each site) as site/year might miss some krill fishing if a narrow time window is specified
  * Create time series of krill fishing using AP shp file