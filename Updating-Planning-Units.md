# Updating MarinePlanner with new planning units
**Note:** Below there are several references to either a **MARCO process** or an **OFR process**. These notes have been derived from notes for using the OFR process, but the code between the code bases are very different.
See the OFR code in it's final state inside of the EFH project [here](https://github.com/Ecotrust/PEW-EFH), or jump straight to the scenario code [here](https://github.com/Ecotrust/PEW-EFH/tree/master/mp/scenarios). View the original 'Updating the Planning Units' document for the OFR/EFH codebase [here](https://github.com/Ecotrust/PEW-EFH/wiki/Updating-The-Grid).
In the meantime, we hope to instead use this modularized, though sadly more primitive version of the madrona scenarios module in future projects. As this code is cleaned up we will remove the references to OFR, but for now, this will be referred to at the 'MARCO process'.

## Inspect shapefile
Check out the delivered shapefile with `ogrinfo` and/or `qgis` to make sure everything is in web mercator and generally checks out.

## Field and Attribute Definitions
* Create a new model in your custom application the inherits from the PlanningUnit model
* Each attribute in the shapefile to be imported needs a field created in your new custom PlanningUnit model
* Create a file in your custom app's scripts directory called field_map.json and map the attributes to the fields:
```
{
  "shapefile_attr": "model_field",
  "min_meter": "min_meter",
  "mean_meter": "mean_meter",
  "max_meter": "max_meter",
  ...
  "pug_id": "unique_id"
}
```

## Filter Fields
If scenarios are to be defined by a collection of planning units the meet a user's given constraints, then fields to represent these constraints (or 'filters') need to be created on a model that inherits from scenarios.models.Scenario
* `customApp/`
   * `models.py`
      * `class CustomAppScenario(scenarios.models.Scenario):`
         * You also need to override serialize_attributes to report on the filters being applied:
            * `def serialize_attributes(self):`
         * If following the **MARCO** process rather than OFR, override the `run` method as well:
            * `run_filters(self, result):`
   * `forms.py`
      * `class CustomAppScenarioForm(scenarios.forms.ScenarioForm):`
         * Define your fields and widgets (borrowing from analysistools.widgets)
         * Consider modelling after **OFR** approach with `get_step_#_fields` and `get_steps`
   * `views.py` (if following **OFR** process)
      * `def run_filter_query`
   * **Marco Process**
      * `static/`
         * `scenarios_form.js`
            * `function validate(step) {`
            * **NOTE**: there are a lot of knockout ties to mp-visualize/visualize/static/js/scenarios.js. This needs to be isolated and brought into madrona-scenarios.
      * `templates/scenarios/form.html`
      * `templates/scenarios/show.html`
      * **NOTE:** These can be replaces by changing the 'form_template' and 'show_template' fields under 'Options' in your custom Scenarios model.
   * **OFR Process**
      * `media/js/scenarios.js`
         * `function scenarioFormModel`
            * Create observables for all filter fields 
         * `function ScenarioModel`
            * `self.editScenario`
               * Add each field id to the array of parameters (under `success`)

## On-Click Reporting (UTF, OFR)
* `media/js/clickAttributes.js`
* This appears to be dependent on setting up a UTF grid server and using a UTF grid layer to support click events. Notes on setting this up are [here](https://github.com/Ecotrust/PEW-EFH/wiki/Serving-UTF-Grid-Tiles), but now that we're moving from OpenLayers2 to OpenLayers4, it is hoped that we can use vector tiles, or query in a way that doesn't rely on UTF grid tiles.

## Drawing Summary Reports (UTF, OFR)
This too seems dependent on OFR's approach of serving UTF grids, and is also dependent on OFR's drawing module's `reports.py` file. The mp-drawing module has no reports.py file, nor does it have a `get_summary_reports` function.
* Update `drawing/reports.py`
   * `get_summary_reports(...`
