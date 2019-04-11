## Manual Installation
All of the files in the `circadian_lighting` folder must be placed under `config/custom_components/circadian_lighting/`. If copying and pasting, make sure to use the **Raw** button or the links below:

* [config/custom_components/circadian_lighting/\_\_init__.py](https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_components/circadian_lighting/__init__.py)
* [config/custom_components/circadian_lighting/sensor.py](https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_components/circadian_lighting/sensor.py)
* [config/custom_components/circadian_lighting/switch.py](https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_components/circadian_lighting/switch.py)

## Updating
You can manually replace updated files when a new version is released, or [Custom Updater](https://github.com/custom-components/custom_updater) can be used. Custom Updater _should_ automatically recognize that Circadian Lighting is installed and add it to your `sensor.custom_component_tracker`, but if it doesn't, add `https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_updater.json` to the `component_urls` section of the `custom_updater` configuration.