### Turn on lights to correct color temperature / brightness

Circadian Lighting "listens" for when any configured lights turn on and immediately adjusts them to the calculated circadian values, however a number of factors can cause this adjustment to be delayed enough that the initial adjustment is noticeable. This can easily be eliminated by sending the correct color temperature and/or brightness in the turn_on service call.

Circadian Lighting exposes the calculated color temperature as an attribute of the `sensor.circadian_values` entity, and exposes brightness as an attribute of the `switch.circadian_lighting_[...]` entity(s). The following are a couple examples of how these values can easily be extracted:

#### Automation:
```yaml
action:
  service: light.turn_on
  data_template:
    entity_id: light.entity
    kelvin: "{{ state_attr('sensor.circadian_values', 'colortemp') | int }}"
    brightness_pct: "{{ state_attr('switch.circadian_lighting_[...]', 'brightness') | int }}"
```

#### Python Script:
```python
hass.services.call('light', 'turn_on', { "entity_id" : "light.entity" , "kelvin" : int(float(hass.states.get('sensor.circadian_values').attributes['colortemp'])) , "brightness_pct" : int(float(hass.states.get('switch.circadian_lighting_[...]').attributes['brightness'])) })
```

### Update Hue scenes to Circadian Lighting values

_COMING SOON!_