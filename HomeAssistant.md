HCPY acts as an MQTT bridge between HomeConnect devices. HomeAssistant can integrate this by creating entities using the `mqtt` yaml configuration. This can be loaded by the main HA `configuration.yaml` with the following entry:

```yaml
mqtt: !include mqtt.yaml
```

# Example Entities

The following examples could be used as a basis for the entities in HomeAssistant. Further template sensors may need to be created to retrieve `state_attr` attributes. 

## Extractor Fan

Neff N90 D96IKW1SOB/04
```yaml
fan:
  - name: "Hood"
    unique_id: "hood_fan_SERIAL"
    state_topic: "homeconnect/hood/state"
    state_value_template: "{{ value_json.PowerState }}"
    command_topic: "homeconnect/hood/set"
    command_template: "{{ iif(value == 'On', '{\"uid\":539,\"value\":2}', '{\"uid\":539,\"value\":1}') }}"
    payload_on: "On"
    payload_off: "Off"
    device:
      identifiers: "extractor_fan_hood_SERIAL"
      name: "Hood"
      manufacturer: "Neff"
      model: "N90"
      serial_number: "SERIAL"
light:
  - name: "Hood Work Light"
    schema: template
    state_topic: "homeconnect/hood/state"
    state_template: "{{ iif(value_json.Lighting, 'on', 'off') }}"
    availability:
      - topic:  "homeconnect/LWT"
    brightness_template: "{{ value_json.LightingBrightness | float(0) | multiply(2.55) | round(0) }}"
    command_topic: "homeconnect/hood/set"
    command_on_template: >
        {%- if brightness is defined -%}
          {"uid":53254,"value":{{ [10,brightness | float | multiply(0.39215686) | round(0)]|max }} }
        {%- else -%}
          {"uid":53253,"value":true}
        {%- endif -%}
    command_off_template: '{"uid":53253,"value":false}'
    device:
      identifiers: "extractor_fan_hood_SERIAL"
  - name: "Hood Ambient Light"
    schema: template
    state_topic: "homeconnect/hood/state"
    state_template: "{{ iif(value_json.AmbientLightEnabled, 'on', 'off') }}"
    availability:
      - topic:  "homeconnect/LWT"
    brightness_template: "{{ value_json.AmbientLightBrightness | float(0) | multiply(2.55) | round(0) }}"
    command_topic: "homeconnect/hood/set"
    command_on_template: >
        {%- if brightness is defined -%}
          [{"uid":588,"value":{{ [10,brightness | float | multiply(0.39215686) | round(0)]|max }} }]
        {%- elif red is defined -%}
         [{"uid":589,"value":1},{"uid":590,"value":"{{ '#%02x%02x%02x' % (red,green,blue) }}"}]
        {%- else -%}
          [{"uid":587,"value":true}]
        {%- endif -%}
    command_off_template: '{"uid":587,"value":false}'
    # There are multiple preset colours indicated by Color2
    red_template: >
      {%- if value_json.AmbientLightColor == "CustomColor" -%}
        {{ value_json.AmbientLightCustomColor.strip('#')[:2] | int(base=16) }}
      {%- else -%}
        0
      {%- endif -%}
    green_template: >
      {%- if value_json.AmbientLightColor == "CustomColor" -%}
        {{ value_json.AmbientLightCustomColor.strip('#')[2:4] | int(base=16) }}
      {%- else -%}
        0
      {%- endif -%}
    blue_template: >
      {%- if value_json.AmbientLightColor == "CustomColor" -%}
        {{ value_json.AmbientLightCustomColor.strip('#')[4:6] | int(base=16) }}
      {%- else -%}
        0
      {%- endif -%}
    device:
      identifiers: "extractor_fan_hood_SERIAL"
```

## Freezer

Neff N50 GU7212FE0G/01

```yaml
binary_sensor:
  - name: "Freezer Door"
    state_topic: "homeconnect/freezer/state"
    value_template: "{{ value_json.Freezer }}"
    payload_on: "Open"
    payload_off: "Closed"
    device_class: door
    json_attributes_topic: "homeconnect/freezer/state"
```
## Refrigerator

Neff N90 KI8815OD0/01
```yaml
binary_sensor:
  - name: "Fridge Door"
    state_topic: "homeconnect/refrigerator/state"
    value_template: "{{ value_json.DoorState }}" # Also Refrigerator
    payload_on: "Open"
    payload_off: "Closed"
    device_class: door
    json_attributes_topic: "homeconnect/refrigerator/state"
```

## Dishwasher

Neff N90 S189YCX02E/38

```yaml
sensor:
  - name: "Dishwasher"
    unique_id: "dishwasher_SERIAL"
    state_topic: "homeconnect/dishwasher/state"
    value_template: "{{ value_json.PowerState }}"
    payload_on: "On"
    payload_off: "Off"
    json_attributes_topic: "homeconnect/dishwasher/state"
    device:
      identifiers: "dishwasher_SERIAL"
      name: "Dishwasher"
      manufacturer: "Neff"
      model: "N90"
      serial_number: "SERIAL"
  - name: "Dishwasher Door"
    unique_id: "dishwasher_door_SERIAL"
    state_topic: "homeconnect/dishwasher/state"
    value_template: "{{ value_json.DoorState }}"
    payload_on: "Open"
    payload_off: "Closed"
    device_class: door
    device:
      identifiers: "dishwasher_SERIAL"
```

## Coffee Machine

```yaml
sensor:
- unique_id: "coffee_machine"
  name: "Coffee Machine"
  state_topic: "homeconnect/coffeemaker/state"
  value_template: "{{ value_json.PowerState }}"
  json_attributes_topic: "homeconnect/coffeemaker/state"
  json_attributes_template: "{{ value_json | tojson }}"
```

# Performing Actions

## Set
HCPY listens on the `prefix/device_name/set` topic e.g. `homeconnect/coffeemaker/set` to apply state changes. 

In the devices.json file you can find items that contain `readWrite` or `writeOnly`, some of them contain values so you know what to provide:

```json
"539": {
	"name": "BSH.Common.Setting.PowerState",
	"access": "readWrite",
	"available": "true",
	"refCID": "03",
	"refDID": "80",
	"values": {
		"2": "On",
		"3": "Standby"
	}
},
```

To change the `PowerState` we need to send a `UID` of `539` with a `value` of `2` to turn on the device:
 
```json
{"uid":539,"value":2}
```

Within HomeAssistant this can be performed with the following Action in a script or automation:

```yaml
service: mqtt.publish
metadata: {}
data:
  topic: homeconnect/coffeemaker/set
  payload: '[{"uid":539,"value":2}]'
```

Multiple values can be set in the array to configure multiple items at the same time.

## Active Program

Devices that run programs will listen on `prefix/device_name/activeProgram`. 

The `Eco` program on a Dishwasher is id `8196`, and the `StartInRelative` option is `558` - this allows us to create a delayed start in 600 seconds in the following example script:

```yaml
alias: Start Dishwasher Eco Program
sequence:
  - service: mqtt.publish
    metadata: {}
    data:
      topic: homeconnect/dishwasher/activeProgram
      payload: '[{"program":8196,"options":[{"uid":558,"value":600}]}]'
mode: single
icon: mdi:dishwasher
```

The `options` array is optional, programs can be triggered with no additional options without it.
