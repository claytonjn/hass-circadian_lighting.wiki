## Installation
### Automatic Installation
#### HACS
The easiest way to install Circadian Lighting is by using [HACS](https://custom-components.github.io/hacs/). Once you have HACS setup you can simply search for and install Circadian Lighting under STORE.

_**NOTE: HACS will install the files, but you still need to enable Circadian Lighting in your configuration by following the instructions [here](https://github.com/claytonjn/hass-circadian_lighting#basic-installationconfiguration-instructions).**_

#### Custom Updater
Another option for automatic installation is [Custom Updater](https://github.com/custom-components/custom_updater). Once you have Custom Updater setup, simply go to the `dev-service` page (<img alt="dev-services" src="https://www.home-assistant.io/images/screenshots/developer-tool-services-icon.png" height="40" width="40">) and call the `custom_updater.install` service with this service data:
```json
{
  "element":"circadian_lighting"
}
```
_**NOTE: Custom Updater will install the files, but you still need to enable Circadian Lighting in your configuration by following the instructions [here](https://github.com/claytonjn/hass-circadian_lighting#basic-installationconfiguration-instructions).**_

### Manual Installation
All of the files in the `circadian_lighting` folder must be placed under `config/custom_components/circadian_lighting/`. If copying and pasting, make sure to use the **Raw** button or the links below:

* [config/custom_components/circadian_lighting/\_\_init__.py](https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_components/circadian_lighting/__init__.py)
* [config/custom_components/circadian_lighting/sensor.py](https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_components/circadian_lighting/sensor.py)
* [config/custom_components/circadian_lighting/switch.py](https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_components/circadian_lighting/switch.py)
* [config/custom_components/circadian_lighting/manifest.json](https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_components/circadian_lighting/manifest.json)
* [config/custom_components/circadian_lighting/services.yaml](https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_components/circadian_lighting/services.yaml)

_**NOTE: After installing the files, you still need to enable Circadian Lighting in your configuration by following the instructions [here](https://github.com/claytonjn/hass-circadian_lighting#basic-installationconfiguration-instructions).**_

## Updating
You can manually replace updated files when a new version is released, or [Custom Updater](https://github.com/custom-components/custom_updater) can be used. Custom Updater _should_ automatically recognize that Circadian Lighting is installed and add it to your `sensor.custom_component_tracker`, but if it doesn't, add `https://raw.githubusercontent.com/claytonjn/hass-circadian_lighting/master/custom_updater.json` to the `component_urls` section of the `custom_updater` configuration.