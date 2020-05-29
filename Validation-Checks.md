# Current Validation checks
Each pull request to our repository triggers an automated validation of the formatting requirements for forecast files in the [data-processed](https://github.com/KITmetricslab/covid19-forecast-hub-de/tree/master/data-processed). These are implemented in the script [test-formatting.py](https://github.com/KITmetricslab/covid19-forecast-hub-de/blob/master/code/validation/test-formatting.py). We are using a somewhat shortened form of the procedure implemented by the US Forecast Hub, see [here](https://github.com/reichlab/covid19-forecast-hub/wiki/Validation-Checks) for their documentation. You can also run these checks locally or apply a similar set of checks in R, see [here](https://github.com/KITmetricslab/covid19-forecast-hub-de/wiki/Checking-your-submission-using-Python-or-R). Specifically, the following checks are performed:

* validates header
  * checks for required columns: location, target, type, quantile, value, forecast_date, target_end_date

* validates csv rows at the row level:
  * checks each row has same # columns as header
  * requires location to be one of the following FIPS codes:
    ```r
    ["GM", "GM01", "GM02", "GM03", "GM04", "GM05", "GM06", "GM07", "GM08", "GM09", "GM10", "GM11", "GM12", "GM13", "GM14", 
    "GM15", "GM16"]
    ```
    The FIPS code - "Bundesland" mapping can be found [here].(https://en.wikipedia.org/wiki/List_of_FIPS_region_codes_(G%E2%80%93I)#GM:_Germany)
  * validates target name:
    ```r
    paste(-1:130, "day ahead inc death")
    paste(-1:130, "day ahead cum death")
    paste(-1:20,  "wk ahead inc death")
    paste(-1:20,  "wk ahead cum death")
    paste(-1:130, "day ahead inc hosp")
    ```
  * validates forecast_date and target_end_date format
  * validates "__ day ahead" or "__ week ahead" step ahead increments are integers
  * validates quantiles are in these 23 values:

    ```r
    c(0.01, 0.025, seq(0.05, 0.95, by = 0.05), 0.975, 0.99)
    ```

  * checks quantile must be an int or float in [0, 1]
  * checks value must be an int or float

* validates quantiles and values (i.e,. at the prediction level):
  * checks that entries in value must be non-decreasing as quantiles increase
  * checks that elements in the quantile are unique

* validates quantiles as a group:
  * there must be exactly one point prediction for each location/target pair

* validates metadata (In progress)
  * proper yaml format
  * includes: team_name,team_abbr, model_name, model_abbr, methods
  * methods is under 200 characters
  * forecast_startdate is date
  * this_model_is_an_ensemble and this_model_is_unconditional are boolean
  * model_name needs to be distinct from any already existing model_name
  * model_abbr needs to be distinct from any already existing model_abbr