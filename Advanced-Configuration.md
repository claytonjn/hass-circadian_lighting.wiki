### Component configuration variables
_Note: all variables listed below are optional_

|Variable|Description|Type|Default|
|--------|-----------|----|-------|
|**min_colortemp**|Minimum color temperature to set.|Integer (1000-10000)|2500|
|**max_colortemp**|Maximum color temperature to set.|Integer (1000-10000)|5500|
|**sunrise_offset**|Positive/negative offset for sunrise.|Sting ((-)HH:MM:SS)|None|
|**sunset_offset**|Positive/negative offset for sunset.|Sting ((-)HH:MM:SS)|None|
|**sunrise_time**|Time for sunrise.|Time (HH:MM:SS)|None (use actual sunrise at location)|
|**sunset_time**|Time for sunset.|Time (HH:MM:SS)|None (use actual sunset at location)|
|**latitude**|Latitude used to determine sunrise/sunset.|Float (-90-90)|None (use homeassistant value)|
|**longitude**|Longitude used to determine sunrise/sunset.|Float (-90-90)|None (use homeassistant value)|
|**interval**|Frequency at which the lights should be updated (in seconds).|Positive integer|900 (seconds - 15 minutes)|
|**transition**|Transition time for the light changes (high values may not be supported by all light models).|Float (0-6553)|900 (seconds - 15 minutes)|