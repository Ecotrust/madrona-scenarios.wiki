# Installation
* clone this repo into your project
   * `git clone https://github.com/Ecotrust/madrona-scenarios.git`
* Activate your python virtualenvironment (if using one)
* `pip install -e /absolute/path/to/madrona-scenarios`
* Add `scenarios` to `INSTALLED_APPS` in your settings.py file.
* Be sure to also have [madrona-features](https://github.com/Ecotrust/madrona-features) and [madrona-analysistools](https://github.com/Ecotrust/madrona-analysistools) installed.

# Scenario Models
To include Madrona Scenario models in a custom MarinePlanner application, make the following additions to your models.py file:
```
from django.db import models
from features.registry import register
from scenarios.models import Scenario

@register
class CustomScenario(Scenario):   ### This class can have any name to fit your needs
    field = models....   ### add your fields that you would like to have for filtering or reporting
    ...
    class Options:
        verbose_name = 'Name of your Scenario Objects'
        icon_url = 'a/url/that/is/probably/good/for/something.png'
        form = 'customapp.forms.ScenarioForm'   ### The Django form to be used for creating/editing scenarios
        form_template = 'customapp/form.html'   ### A template for displaying your form in the browser
        show_template = 'customapp/show.html'   ### A template for viewing scenario details (default = 'scenarios/show.html')
```
You will need to create your custom icon image, form, and templates. Vanilla examples can be found in this project.

Be sure to make relevant edits to your custom app's urls.py file for each API endpoint you wish to hit:
```
url(r'get_scenarios$', get_scenarios),
```

# Filtering and Planning Units
If Planning Units are part of your Scenario-building workflow, you will need to expand on the generic PlanningUnit model in this app by once again modifying your models.py file:
```
from scenarios.models import PlanningUnit

class CustomPlanningUnit(PlanningUnit):
    # your_fields = ....
```

Add something similar to the following to your custom Scenarios model:
```
    def run_filters(self, query):
        # logic to filter your custom PlanningUnits by your scenario's values
        return query
    
    def run(self, result=None):
        result = {CUSTOM_PLANNING_UNIT_MODEL}.objects.all()
        return super(type(self), self).run(result)
```

Be sure to make relevant edits to your custom app's urls.py file for each API endpoint you wish to hit:
```
url(r'get_planningunits$', views.get_planningunits),
url(r'get_filter_count$', views.get_filter_count),
url(r'get_filter_results$', views.get_filter_results),
....
```

Be sure to check out [Updating Planning Units](Updating-Planning-Units) for more info on how to load these and integrate the models.

# Demo and Testing Filters
Scenarios has a built-in demo page, you can access it at /scenario/demo once you have scenarios installed.
Of course, being a demo, you'll need to add planning-unit records, and the only attribute worth filtering on to create scenarios is area.

As you create your custom planning units and scenarios, you will want to test these as well, and hijacking the demo page is the perfect place to test this out. There are two ways to do this:
## Use custom settings
Update your project's `settings.py` file to include:
* GET_SCENARIOS_URL = a custom view endpoint to request all custom scenarios objects
* SCENARIO_FORM_URL = a custom form for filtering your planning units into scenarios
   * generally this uses madrona-features' API and looks like `'/features/{custom_scenario_model}/form/'`
* SCENARIO_LINK_BASE = prefix for interacting with your scenario via the Madrona API:
   * generally something like `'/features/{custom_scenario_model}/{module_name}_{custom_scenario_model}'`

## Override the 'demo' view
* Update your project's `urls.py` file to catch '/scenario/demo/$' and pass it to a custom view
* copy/paste/edit the Scenario `demo` view as necessary into your custom module's `views.py` file.
