_The following is based on an ecerpt of materials provided by the US COVID-19 Forecast Hub under the MIT license (https://github.com/reichlab/covid19-forecast-hub/blob/master/data-processed/README.md)_

We currently focus on national-level COVID-19 death forecasts (i.e. for the whole of Germany). We intend to add other targets, including targets stratified by Bundesland, in the near future. The following describes how the targets for incident and cumulative deaths are defined.

Note that we also encourage teams to provide the last two observed values for each forecast target with `type = "observed"` and `target = "-1 <wk or day> ahead <target>"` or `"0 <wk or day> ahead <target>"`.

There is also [a csv file](https://github.com/KITmetricslab/covid19-forecast-hub-de/blob/master/template/covid19-death-forecast-dates.csv) describing forecast collection dates and dates to which the different week-ahead forecasts refer.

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


#### N day ahead inc hosp

This target is the incident (daily) number of deaths predicted by the model
on day N after `forecast_date`.

As an example, for day-ahead forecasts with a `forecast_date` of a Monday, a 1 day ahead inc hosp forecast corresponds to the number of incident hospitalizations on Tuesday, 2 day ahead to Wednesday, etc.