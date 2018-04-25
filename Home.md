# TODO

### Data:
* Find out about full availability of krill data (missing for some periods) - emailed Ron about contacting Aker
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
* Check convergence/PPO for initial run
* Fit model without eps_phi term
* Fit model with covariates
  * Create SIC matrix for each site/year (define time period)
  * Create KRILL matrix for each site/year (define time period)
  * Think about including krill covariate at the site level (average yearly krill caught at each site) as site/year might miss some krill fishing if a narrow time window is specified