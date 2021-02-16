**This overview is preliminary as certain aspects are yet to be decided for the European Forecast Hub. We will add more details and references to updated documentation soon.**

We here compile an overview of things to keep in mind when transitioning from the German and Polish to the European COVID-19 Forecast Hub.

What stays the same:
* The basic file format with point forecasts and 23 forecast quantiles.
* The definition of targets one through four weeks ahead with weeks running from Sunday to Saturday.
* The submission via GitHub pull requests, you just need to fork a new repository.
* All evaluation criteria which will be applied to your forecasts (weighted interval score, absolute error, interval coverage rates).

What changes:
* The authoritative **truth data source is JHU**.
* Forecasts need to be submitted in a **single file per submission date** (pooling over countries and targets), the naming convention being `YYYY-mm-dd-team_name-model_name.csv`.
* Use of rows with `type = "observed"` has been deprecated as there is only one truth data source. Including them will cause validation checks to fail.
* An **additional column called** `scenario_id` needs to be included. For short-term forecasts it needs to be set to `"forecast"` in all rows. Other scenarios (e.g., on vaccination strategies) may be added in the future.
* **Only incidence targets on a weekly scale** are addressed (`"k wk ahead inc death"` and `"k wk ahead inc case"`).
* At least in the beginning **only national level forecasts** are accepted (i.e. no Bundesländer and voivodeships).
* **Location codes** have been changed to [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). This means you need to use `"DE"` for Germany and `"PL"` for Poland.
* The **submission deadline** may be moved forward.
* The **metadata format** will be updated and checked more strictly.