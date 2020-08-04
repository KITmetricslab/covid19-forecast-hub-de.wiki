_The following is based on an excerpt of materials provided by the US COVID-19 Forecast Hub under the MIT license (https://github.com/reichlab/covid19-forecast-hub/blob/master/data-processed/README.md)_

We currently focus on **COVID-19 death forecasts** (national level and per Bundesland, by reporting date of death), **both incident and cumulative**. Moreover, we have recently introduced **targets for ICU use and cases**. The following describes how the existing targets are defined.

Note that for deaths we treat the data provided by [RKI](https://www.arcgis.com/home/item.html?id=f10774f1c63e40168479a1feb6c7ca74) (national level and Bundesländer) and [ECDC](https://www.ecdc.europa.eu/en/publications-data/download-todays-data-geographic-distribution-covid-19-cases-worldwide) (national level) as our **ground truth**. We provide these in a time series format [here](https://github.com/KITmetricslab/covid19-forecast-hub-de/tree/master/data-truth/RKI). For the RKI data this involves some processing as the original data are reported by notification of the case rather than death. Forecasts for ICU use refer to the [DIVI](https://www.divi.de/register/tagesreport) data which we provide in a time series format [here](https://github.com/KITmetricslab/covid19-forecast-hub-de/tree/master/data-truth/divi).

**Forecasts should be updated in a weekly rhythm, with new forecasts added on Mondays (before 11.59 pm).** We also accept forecasts uploaded on other days of the week (not more than one per day), but these will not be included in visualizations or ensemble forecasts (submissions made on Friday through Sunday are used if no forecast was made available on Monday).

We accept forecasts at a weekly and daily resolution, **with a focus on one through four week ahead forecasts.** On a technical level we accept forecasts for 1 through 20 weeks and 1 through 130 days ahead. **Note that there is no obligation to submit forecasts for all suggested horizons and it is up to you to decide which targets you are comfortable forecasting with your model.** For week-ahead forecasts, we will use the specification of epidemiological weeks (EWs) [defined by the US CDC](https://wwwn.cdc.gov/nndss/document/MMWR_Week_overview.pdf). 
There are standard software packages to convert from dates to epidemic weeks and vice versa. E.g. [MMWRweek](https://cran.r-project.org/web/packages/MMWRweek/) for R and [pymmwr](https://pypi.org/project/pymmwr/) and [epiweeks](https://pypi.org/project/epiweeks/) for Python.

There is also [a csv file](https://github.com/KITmetricslab/covid19-forecast-hub-de/blob/master/template/covid19-death-forecast-dates.csv) providing the start and end dates for one-week-ahead forecasts at the respective forecast dates (which we assume to be Mondays, in line with the weekly submission deadlines).

Note that we also encourage teams to provide the last two observed values for each forecast target with `type = "observed"` and `target = "-1 <wk or day> ahead <target>"` or `"0 <wk or day> ahead <target>"`. This is helpful to determine quickly which ground truth a model is using.

In the following we briefly describe the targets currently included.

## Death forecasts

The following targets need to be included in files dedicated to death forecasts. These should be named following the convention `YYYY-MM-DD-Germany-team-model.csv`.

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

#### `"N wk ahead cum death`"

This target is the cumulative number of deaths predicted by the model up to 
and including N weeks after `forecast_date`.


## Case forecasts

The following targets need to be included in files dedicated to case forecasts. These should be named following the convention `YYYY-MM-DD-Germany-team-model-case.csv`.

#### `"N day ahead cum case"`

This target is the cumulative number of cases predicted by the model for 
N days after `forecast_date`. 

As an example, for day-ahead forecasts with a `forecast_date` of a Monday, a 1 day ahead cum case forecast corresponds to cumulative cases by the end of Tuesday, 2 day ahead to Wednesday, etc.... 

#### `"N day ahead inc case"`

This target is the incident (daily) number of cases predicted by the model
on day N after `forecast_date`. 

As an example, for day-ahead forecasts with a `forecast_date` of a Monday, a 1 day ahead cum case forecast corresponds to incident cases on Tuesday, 2 day ahead to Wednesday, etc.... 


#### `"N wk ahead cum case`"

This target is the cumulative number of cases predicted by the model up to 
and including N weeks after `forecast_date`. 

For week-ahead forecasts with `forecast_date` of Sunday or Monday of EW12, a 1 week ahead forecast corresponds to EW12 and should have `target_end_date` of the Saturday of EW12. For week-ahead forecasts with `forecast_date` of Tuesday through Saturday of EW12, a 1 week ahead forecast corresponds to EW13 and should have `target_end_date` of the Saturday of EW13. 

A week-ahead forecast should represent the cumulative number of cases reported on the Saturday of a given epiweek.


#### `"N wk ahead inc case`"

This target is the incident (weekly) number of cases predicted by the model 
during the week that is N weeks after `forecast_date`. 

For week-ahead forecasts with `forecast_date` of Sunday or Monday of EW12, a 1 week ahead forecast corresponds to EW12 and should have `target_end_date` of the Saturday of EW12. For week-ahead forecasts with `forecast_date` of Tuesday through Saturday of EW12, a 1 week ahead forecast corresponds to EW13 and should have `target_end_date` of the Saturday of EW13. 

A week-ahead forecast should represent the total number of incident cases within a given epiweek (from Sunday through Saturday, inclusive).

#### `"N wk ahead cum case`"

This target is the cumulative number of cases predicted by the model up to 
and including N weeks after `forecast_date`.



## ICU forecasts

The following targets need to be included in files dedicated to death forecasts. These should be named following the convention `YYYY-MM-DD-Germany-team-model-ICU.csv`.

#### `"N day ahead curr ICU`"

This target is the current number of COVID-19 patients in intensive care N days ahead (variable `faelle_covid_aktuell` from the original DIVI data).

#### `"N wk ahead curr ICU`"

This target is the current number of COVID-19 patients in intensive care at the end (i.e. Saturday) of the Nth week ahead (variable `faelle_covid_aktuell` from the original DIVI data).

#### `"N day ahead curr ventilated`"

This target is the current number of COVID-19 patients under ventilation N days ahead (variable `faelle_covid_aktuell_beatmet` from the original DIVI data).

#### `"N wk ahead curr ventilated`"

This target is the current number of COVID-19 patients under ventilation at the end (i.e. Saturday) of the Nth week ahead (variable `faelle_covid_aktuell_beatmet` from the original DIVI data).