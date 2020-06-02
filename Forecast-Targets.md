_The following is based on an ecerpt of materials provided by the US COVID-19 Forecast Hub under the MIT license (https://github.com/reichlab/covid19-forecast-hub/blob/master/data-processed/README.md)_

We currently focus on **national-level COVID-19 death forecasts** (i.e. for the whole of Germany), **both incident and cumulative**. We intend to add other targets, including targets stratified by Bundesland, in the near future. The following describes how the targets for incident and cumulative deaths are defined. Note that we currently treat the **ECDC data** available [here](https://www.ecdc.europa.eu/en/publications-data/download-todays-data-geographic-distribution-covid-19-cases-worldwide) as our ground truth for which forecasts should be made. Our R script to compute cumulative deaths can be found [here](https://github.com/KITmetricslab/covid19-forecast-hub-de/blob/master/data-truth/ECDC/ECDC.R). 

**Forecasts should be updated in a weekly rhythm, with new forecasts added on Mondays (before 11.59 pm).** We also accept forecasts uploaded on other days of the week (not more than one per day), but these will not be included in visualizations or ensemble forecasts (submissions made on Friday through Sunday are used if no forecast was made available on Monday).

We accept forecasts at a weekly and daily resolution, **with a focus on one through four week ahead forecasts.** On a technical level we accept forecasts for 1 through 20 weeks and 1 through 130 days ahead. **Note that there is no obligation to submit forecasts for all suggested horizons and it is up to you to decide which targets you are comfortable forecasting with your model.** For week-ahead forecasts, we will use the specification of epidemiological weeks (EWs) [defined by the US CDC](https://wwwn.cdc.gov/nndss/document/MMWR_Week_overview.pdf). 
There are standard software packages to convert from dates to epidemic weeks and vice versa. E.g. [MMWRweek](https://cran.r-project.org/web/packages/MMWRweek/) for R and [pymmwr](https://pypi.org/project/pymmwr/) and [epiweeks](https://pypi.org/project/epiweeks/) for Python.

There is also [a csv file](https://github.com/KITmetricslab/covid19-forecast-hub-de/blob/master/template/covid19-death-forecast-dates.csv) providing the start and end dates for one-week-ahead forecasts at the respective forecast dates (which we assume to be Mondays, in line with the weekly submission deadlines).

Note that we also encourage teams to provide the last two observed values for each forecast target with `type = "observed"` and `target = "-1 <wk or day> ahead <target>"` or `"0 <wk or day> ahead <target>"`. This is helpful to determine quickly which ground truth a model is using.

In the following we briefly describe the four targets currently included.

#### `"N day ahead cum death"`

This target is the cumulative number of deaths predicted by the model for 
N days after `forecast_date`. 

As an example, for day-ahead forecasts with a `forecast_date` of a Monday, a 1 day ahead cum death forecast corresponds to cumulative deaths by the end of Tuesday, 2 day ahead to Wednesday, etc.... 

#### `"N day ahead inc death"`

This target is the incident (daily) number of deaths predicted by the model
on day N after `forecast_date`. 

As an example, for day-ahead forecasts with a `forecast_date` of a Monday, a 1 day ahead cum death forecast corresponds to incident deaths on Tuesday, 2 day ahead to Wednesday, etc.... 


#### `"N wk ahead cum death`"

This target is the cumulative number of deaths predicted by the model up to 
and including N weeks after `forecast_date`. 

For week-ahead forecasts with `forecast_date` of Sunday or Monday of EW12, a 1 week ahead forecast corresponds to EW12 and should have `target_end_date` of the Saturday of EW12. For week-ahead forecasts with `forecast_date` of Tuesday through Saturday of EW12, a 1 week ahead forecast corresponds to EW13 and should have `target_end_date` of the Saturday of EW13. 

A week-ahead forecast should represent the cumulative number of deaths reported on the Saturday of a given epiweek.


#### `"N wk ahead inc death`"

This target is the incident (weekly) number of deaths predicted by the model 
during the week that is N weeks after `forecast_date`. 

For week-ahead forecasts with `forecast_date` of Sunday or Monday of EW12, a 1 week ahead forecast corresponds to EW12 and should have `target_end_date` of the Saturday of EW12. For week-ahead forecasts with `forecast_date` of Tuesday through Saturday of EW12, a 1 week ahead forecast corresponds to EW13 and should have `target_end_date` of the Saturday of EW13. 

A week-ahead forecast should represent the total number of incident deaths within a given epiweek (from Sunday through Saturday, inclusive).