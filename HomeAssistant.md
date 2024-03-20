HCPY acts as an MQTT bridge between HomeConnect devices. HomeAssistant can integrate this by creating entities using the `mqtt` yaml configuration. This can be loaded by the main HA `configuration.yaml` with the following entry:

```yaml
mqtt: !include mqtt.yaml
```

# Example Entities

The following examples could be used as a basis for the entities in HomeAssistant. Further template sensors may need to be created to retrieve `state_attr` attributes. 

## Extractor Fan

```yaml
fan:
  - name: "Hood"
    state_topic: "homeconnect/hood/state"
    state_value_template: "{{ value_json.PowerState }}"
    command_topic: "homeconnect/hood/set"
    command_template: "{{ iif(value == 'On', '{\"uid\":539,\"value\":2}', '{\"uid\":539,\"value\":1}') }}"
    payload_on: "On"
    payload_off: "Off"
light:
  - name: "Hood Work Light" # We can only turn the light on, but not off as no command_template
    state_topic: "homeconnect/hood/state"
    state_value_template: "{{ value_json.Lighting }}"
    brightness_state_topic: "homeconnect/hood/state"
    brightness_value_template: "{{ value_json.LightingBrightness }}"
    brightness_command_topic: "homeconnect/hood/set"
    brightness_command_template: "{{ '{\"uid\":53254,\"value\":' + value|string + '}'  }}"
    brightness_scale: 100
    command_topic: "homeconnect/hood/set"
    on_command_type: brightness
    #command_template: "{{ iif(value == 'on', '{\"uid\":53253,\"value\":true}', '{\"uid\":53253,\"value\":false}') }}" WIP - HA MQTT settings doesn't allow this to be configured
    payload_on: true
    payload_off: false
```

## Refrigerator/Freezers

```yaml
binary_sensor:
  - name: "Freezer Door"
    state_topic: "homeconnect/freezer/state"
    value_template: "{{ value_json.Freezer }}"
    payload_on: "Open"
    payload_off: "Closed"
    device_class: door
    json_attributes_topic: "homeconnect/freezer/state"
  - name: "Fridge Door"
    state_topic: "homeconnect/refrigerator/state"
    value_template: "{{ value_json.DoorState }}" # Also Refrigerator
    payload_on: "Open"
    payload_off: "Closed"
    device_class: door
    json_attributes_topic: "homeconnect/refrigerator/state"
```

## Dishwasher

```yaml
sensor:
  - name: "Dishwasher"
    state_topic: "homeconnect/dishwasher/state"
    value_template: "{{ value_json.PowerState }}"
    payload_on: "On"
    payload_off: "Off"
    json_attributes_topic: "homeconnect/dishwasher/state"
  - name: "Dishwasher Door"
    state_topic: "homeconnect/dishwasher/state"
    value_template: "{{ value_json.DoorState }}"
    payload_on: "Open"
    payload_off: "Closed"
    device_class: door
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
  payload: "{\"uid\":539,\"value\":2}"
```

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
      payload: "{\"program\":8196,\"options\":[{\"uid\":558,\"value\":600}]}"
mode: single
icon: mdi:dishwasher
```

