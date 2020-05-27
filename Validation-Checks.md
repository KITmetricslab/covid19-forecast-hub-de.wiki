# Current Validation checks
Validation of data in the data-processed directory is performed by the function test-formatting.py. That function does these checks:

* validates metadata (In progress)
  * proper yaml format
  * includes: team_name,team_abbr, model_name, model_abbr, methods
  * methods is under 200 characters
  * forecast_startdate is date
  * this_model_is_an_ensemble and this_model_is_unconditional are boolean
  * model_name needs to be distinct from any already existing model_name
  * model_abbr needs to be distinct from any already existing model_abbr

* validates header
  * checks for required columns: location, target, type, quantile, value (required for zoltpy) plus these covid19 ones: forecast_date, target_end_date

* validates csv rows at the row level:
  * checks each row has same # columns as header
  * requires location be in locations.csv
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
  * validates date alignment as documented in the issue add additional validations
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