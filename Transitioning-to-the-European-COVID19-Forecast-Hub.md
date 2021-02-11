We here compile an overview of things to keep in mind when transitioning from the German and Polish to the European COVID-19 Forecast Hub.

What stays the same:
* The basic file format with point forecasts and 23 forecast quantiles.
* The definition of targets one through four weeks ahead with weeks running from Sunday to Saturday.
* The submission via GitHub pull requests, you just need to fork a new repository.
* All evaluation criteria which will be applied to your forecasts (weighted interval score, absolute error, interval coverage rates).

What changes:
* The authoritative truth data source is JHU.
* All forecasts from a given date have to be put into a single file (pooling over countries and targets), the naming convention being `YYYY-mm-dd-team_name-model_name.csv`.
* Only incidence targets are addressed (`"k wk ahead inc death"` and `"k wk ahead inc case"`).
* At least in the beginning only forecasts at the national level are accepted (i.e. no Bundesländer and voivodeships).
* Location codes have been changed to [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). This means you need to use `"DE"` for Germany and `"PL"` for Poland.
* *Submission deadline* may be moved forward.