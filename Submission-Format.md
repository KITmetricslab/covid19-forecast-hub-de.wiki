_This is an adapted version of [materials](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-processed/README.md) provided by the US COVID-19 Forecast Hub under the MIT license._

This page is intended to provide teams with all the information they need to
submit forecasts.
All forecasts should be submitted directly to the [data-processed/](./) folder.
Data in this directory should be added to the repository through a pull request
so that automatic data validation checks are run.

These instructions provide detail about the 
[data format](#Data-formatting) as well as the
[meta-data](#Metadata) that each model should provide.

For a detailed step by step guide on how to perform the pull request, please refer to the section [Upload Submission](https://github.com/KITmetricslab/covid19-forecast-hub-de/wiki/Upload-Submission).


## Data formatting

The automatic check validates both the filename and file contents to ensure the 
file can be used in the visualization and ensemble forecasting.

_You can find an example forecast in this [folder](https://github.com/KITmetricslab/covid19-forecast-hub-de/tree/master/data-processed/ABC-exampleModel1)._

### Subdirectory

Each subdirectory within the [data-processed/](data-processed/) directory has 
the format

    team-model
    
where 

- `team` is the teamname and 
- `model` is the name of your model. 

Both team and model should be less than 15 characters and not include hyphens.

Within each subdirectory, there should be a metadata file, a license file
(optional), and a set of forecasts. 


### Metadata 

Participating teams must provide a metadata file (see [example](https://github.com/KITmetricslab/covid19-forecast-hub-de/blob/master/data-processed/ABC-exampleModel1/metadata-ABC-exampleModel1.txt)), 
including methodological detail about their approach.

The metadata file should have the following format

    metadata-team-model.txt
    
### License (optional)

If you would like to include a license file, 
please use the following format

    LICENSE-team.txt




### Forecasts

Each forecast file within the subdirectory should have the following format

    YYYY-MM-DD-Germany-team-model.csv
    
where

- `YYYY` is the 4 digit year, 
- `MM` is the 2 digit month,
- `DD` is the 2 digit day,
- `team` is the teamname, and
- `model` is the name of your model. 

The date YYYY-MM-DD is the date the forecasts were made from your model, 
i.e. the most recent data is YYYY-MM-DD.

The `team` and `model` in this file must match the `team` and `model` in the
directory this file is in. Both `team` and `model` should be less than 20 characters, alpha-numeric and underscores only, with no spaces or hyphens.


## Forecast file format

The file must be a comma-separated value (csv) file with the following 
columns (in any order):

- `forecast_date`
- `target`
- `target_end_date`
- `location`
- `type`
- `quantile`
- `value`

Additional columns are allowed, but ignored. 

Each row in the file is either a point or quantile forecast for a location on a 
particular date for a particular target. 


### `forecast_date`

Values in the `forecast_date` column must be a date in the format

    YYYY-MM-DD
    
This is the date on which the submitted forecast data was made available in `YYYY-MM-DD` format. In general, this will typically be the date on which the model finishes running and produces the standard formatted file. `forecast_date` should correspond and be redundant with the date in the filename, but is included here by request from some analysts. We will enforce that the forecast_date for a file must be either the date on which the file was submitted to the repository or the previous day. Exceptions will be made for legitimate extenuating circumstances.


### `target`

Values in the `target` column must be a character (string) and be one of the 
following specific targets:

- "N day ahead cum death" where N is a number between -1 and 130
- "N day ahead inc death" where N is a number between -1 and 130
- "N wk ahead cum death"  where N is a number between -1 and  30
- "N wk ahead inc death"  where N is a number between -1 and  30

For week-ahead forecasts, we will use the specification of epidemiological weeks (EWs) [defined by the US CDC](https://wwwn.cdc.gov/nndss/document/MMWR_Week_overview.pdf). 
There are standard software packages to convert from dates to epidemic weeks and vice versa. E.g. [MMWRweek](https://cran.r-project.org/web/packages/MMWRweek/) for R and [pymmwr](https://pypi.org/project/pymmwr/) and [epiweeks](https://pypi.org/project/epiweeks/) for python.

#### N day ahead cum death

This target is the cumulative number of deaths predicted by the model for 
N days after `forecast_date`. 

As an example, for day-ahead forecasts with a `forecast_date` of a Monday, a 1 day ahead cum death forecast corresponds to cumulative deaths by the end of Tuesday, 2 day ahead to Wednesday, etc.... 

#### N day ahead inc death

This target is the incident (daily) number of deaths predicted by the model
on day N after `forecast_date`. 

As an example, for day-ahead forecasts with a `forecast_date` of a Monday, a 1 day ahead cum death forecast corresponds to incident deaths on Tuesday, 2 day ahead to Wednesday, etc.... 


#### N wk ahead cum death

This target is the cumulative number of deaths predicted by the model up to 
and including N weeks after `forecast_date`. 

For week-ahead forecasts with `forecast_date` of Sunday or Monday of EW12, a 1 week ahead forecast corresponds to EW12 and should have `target_end_date` of the Saturday of EW12. For week-ahead forecasts with `forecast_date` of Tuesday through Saturday of EW12, a 1 week ahead forecast corresponds to EW13 and should have `target_end_date` of the Saturday of EW13. 

A week-ahead forecast should represent the cumulative number of deaths reported on the Saturday of a given epiweek.


#### N wk ahead inc death

This target is the incident (weekly) number of deaths predicted by the model 
during the week that is N weeks after `forecast_date`. 

For week-ahead forecasts with `forecast_date` of Sunday or Monday of EW12, a 1 week ahead forecast corresponds to EW12 and should have `target_end_date` of the Saturday of EW12. For week-ahead forecasts with `forecast_date` of Tuesday through Saturday of EW12, a 1 week ahead forecast corresponds to EW13 and should have `target_end_date` of the Saturday of EW13. 

A week-ahead forecast should represent the total number of incident deaths within a given epiweek (from Sunday through Saturday, inclusive).



#### -1/0 day or wk ahead <target>
Unlike the US hub we also allow for -1 wk ahead <target>, 0 wk ahead <target>, -1 day ahead <target> and 0 day ahead <target> which, if they have already been observed (this may or may not be the case for 0 wk ahead) are assigned `type = "observed"`. We decided to include this as there is more heterogeneity concerning the ground truths used by different teams. By also storing the last observed values as provided by teams it becomes easier to spot such differences.


### `target_end_date`

Values in the `target_end_date` column must be a date in the format

    YYYY-MM-DD
    
This is the date for the forecast `target`. 
For "# day" targets, `target_end_date` will be # days after `forecast_date`.
For "# wk" targets, `target_end_date` will be the Saturday at the end of the 
week time period.


### `location`

Values in the `location` column must be

- "GM" or
- a [FIPS code](https://en.wikipedia.org/wiki/List_of_FIPS_region_codes_(G%E2%80%93I)#GM:_Germany) representing the state (Bundesland)

A file with FIPS codes for states in Germany is available [here](https://github.com/KITmetricslab/covid19-forecast-hub-de/blob/master/template/state_codes_germany.csv). 

This location identifies the geographical location for the forecast.


### `type`

Values in the `type` column are either

- "point" or
- "quantile". 

This value indicates whether that row corresponds to a point forecast or a 
quantile forecast. 
Point forecasts are used in visualization while quantile forecasts are used in
visualization and in ensemble construction.

**Forecasts must include exactly 1 "point" forecast for every location-target
pair.**

### `quantile`

Values in the `quantile` column are either "NA" (if `type` is "point") or 
a quantile in the format

    0.###
    
For quantile forecasts, this value indicates the quantile for the `value`
in this row. 

Teams should provide the following 23 quantiles:


```r
c(0.01, 0.025, seq(0.05, 0.95, by = 0.05), 0.975, 0.99)
```

```
##  [1] 0.010 0.025 0.050 0.100 0.150 0.200 0.250 0.300 0.350 0.400 0.450
## [12] 0.500 0.550 0.600 0.650 0.700 0.750 0.800 0.850 0.900 0.950 0.975
## [23] 0.990
```


### `value`

Values in the `value` column are numeric indicating the "point" or "quantile"
prediction for this row. 
For a "point" prediction, `value` is simply the value of that point prediction
for the `target` and `location` associated with that row. 
For a "quantile" prediction, `value` is the inverse of the cumulative 
distribution function (CDF)
for the `target`, `location`, and `quantile` associated with that row.

An example inverse CDF is below.

![plot of chunk example_inverse_cdf](https://github.com/reichlab/covid19-forecast-hub/blob/master/data-processed/example_inverse_cdf-1.png)



## Forecast validation

To ensure proper data formatting, 
pull requests for new data in data-processed/ will be automatically run.



### Pull request forecast validation

When a pull request is submitted, 
the data are validated through [Travis CI](https://travis-ci.org/) which runs
the tests in [test-formatting.py](https://github.com/KITmetricslab/covid19-forecast-hub-de/blob/master/code/validation/test-formatting.py).
The intent for these tests are to validate the requirements above and 
specifically enumerated [on the wiki](https://github.com/KITmetricslab/covid19-forecast-hub-de/wiki/Validation-Checks).
Please [let us know](https://github.com/KITmetricslab/covid19-forecast-hub-de/issues) 
if the wiki is inaccurate.

If the pull request fails, please 
[follow these instructions](https://github.com/KITmetricslab/covid19-forecast-hub-de/wiki/Troubleshooting-Pull-Requests)
for details on how to troubleshoot.