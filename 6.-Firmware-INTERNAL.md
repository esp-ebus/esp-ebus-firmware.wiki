### Introduction

Firmware labeled as `INTERNAL` enables the device to operate independently as an eBUS device, eliminating the need for external control software like ebusd. To assess both passively received and actively sent commands, these must be installed in the internal command store. The outcomes of evaluated messages can be saved in this store, actively sent via MQTT, or accessed through HTTP.

**Key Features:**

- **Port Access:** Read and write operations are facilitated through ports 3333, 3334, and 3335 (supporting the ebusd enhanced protocol).
- **Status Queries:** Status checks can be conducted through port 5555.
- **Internal Command Store:** Supports both active and passive commands.
- **Command Installation:** Commands can be installed via MQTT or HTTP uploads.
- **Persistent Storage:** Installed commands are saved in NVS memory and automatically loaded upon device restart.
- **Message Evaluation:** Received or sent messages are processed, with results published to MQTT.
- **Non-Installed Command Support:** Non-installed commands can be sent via MQTT.
- **eBUS Device Scanning:** The system supports scanning for eBUS devices.
- **Startup Scanning:** Automatic detection of eBUS devices occurs during startup.
- **Message Forwarding:** Messages recognized through patterns can be forwarded via MQTT.
- **Value Reading/Writing:** The system allows reading values from stored commands via MQTT and writing values using these commands.
- **Home Assistant Auto Discovery:** Available for certain types of devices.

This firmware is powered by the ebus library, which can be found at [C++ library for eBUS communication](https://github.com/yuhu-/ebus). 

## Structure of the internal command store
For an example of how to install a command via MQTT, see `Inserting (Installing) of new commands`.

```
struct Command {
  // Command Fields
  std::string key = "";                             // unique key of command
  std::string name = "";                            // name of the command used as mqtt topic below "values/"
  std::vector<uint8_t> read_cmd = {};               // read command as vector of "ZZPBSBNNDBx"
  std::vector<uint8_t> write_cmd = {};              // write command as vector of "ZZPBSBNNDBx" (OPTIONAL)
  bool active = false;                              // active sending of command
  uint32_t interval = 60;                           // minimum interval between two commands in seconds (OPTIONAL)
  uint32_t last = 0;                                // last time of the successful command (INTERNAL)
  std::vector<uint8_t> data = {};                   // received raw data (INTERNAL)
  
  // Data Fields
  bool master = false;                              // value of interest is in master or slave part
  size_t position = 1;                              // starting position
  ebus::DataType datatype = ebus::DataType::HEX1;   // ebus data type
  size_t length = 1;                                // length (INTERNAL)
  bool numeric = false;                             // indicate numeric types (INTERNAL)
  float divider = 1;                                // divider for value conversion (OPTIONAL)
  float min = 1;                                    // minimum value (OPTIONAL)
  float max = 100;                                  // maximum value (OPTIONAL)
  uint8_t digits = 2;                               // decimal digits of value (OPTIONAL)
  std::string unit = "";                            // unit (OPTIONAL)
          
  // Home Assistant (OPTIONAL)          
  bool ha = false;                                  // home assistant support for auto discovery
  std::string ha_component = "";                    // home assistant component type
  std::string ha_device_class = "";                 // home assistant device class
  std::string ha_entity_category = "";              // home assistant entity category
  std::string ha_mode = "auto";                     // home assistant mode
  std::map<int, std::string> ha_key_value_map = {}; // home assistant options as pairs of "key":"value"
  int ha_default_key = 0;                           // home assistant options default key
  uint8_t ha_payload_on = 1;                        // home assistant payload for ON state
  uint8_t ha_payload_off = 0;                       // home assistant payload for OFF state
  std::string ha_state_class = "";                  // home assistant state class
  float ha_step = 1;                                // home assistant step value
};
```

Available ebus data types: 
- numeric: BCD, UINT8, INT8, DATA1B, DATA1C, UINT16, INT16, DATA2B, DATA2C, UINT32, INT32, FLOAT (IEEE 754)
- character: CHAR1 - CHAR8, HEX1 - HEX8

## MQTT support
MQTT support can be enabled globally on the configuration webpage. For a minimal configuration, at least the IP address or hostname of the MQTT server must be specified.
At the configuration web page you can set
- server IP address or hostname
- user name
- password

**Warning: The current implementation does not support TLS encryption. The MQTT server should therefore be run in a secure environment!**

### MQTT interface
- The device's MQTT **root topic** begins with ebus/,
- followed by the last 6 characters of its MAC address as a unique device ID
- and a trailing slash.
- Example root topic: **`ebus/8406ac/`**.

The following sub topics are available on any device and are published regularly.
|***topic***                    |***description***
|:-                             |:-
|state/available                |indicates status for Home Assistant
|state/uptime                   |uptime since last reboot in milliseconds 
|state/free_heap                |free heap of the device in bytes
|state/loop_duration            |duration of main loop in milliseconds
|***counters***                 |
|state/addresses                |collected ebus addresses
|state/errors                   |errors of finite state machine  
|state/messages                 |processed messages
|state/requests                 |bus requests (arbitration)
|state/resets                   |resets of finite state machine (passive, reactive, active)
|***timings***                  |
|state/timings                  |time required by internal routines / states
|***values***                   |
|values/...                     |received values of installed commands

### Details of MQTT commands
The MQTT command interface is divided into two topics for bidirectional communication.
- Commands can be sent to the **request** topic.
- After processing, a response is sent to the **response** topic.
- Only **JSON-encoded** messages are processed.
- To distinguish between commands, each message contains a **unique ID**.

|***communication***            |***description***
|:-                             |:-   
|request                        |JSON encoded request 
|response                       |JSON encoded response / error message

Available MQTT commands.
|***command***                  |***description***                                              
|:-                             |:-                                                            
|restart                        |Restarting of the device
|insert                         |Inserting (Installing) of new commands                        
|remove                         |Removing installed commands                                   
|publish                        |Publishing installed commands                                 
|load                           |Loading (Installing) saved commands                           
|save                           |Saving the currently installed commands                       
|wipe                           |Wiping of the saved commands                                  
|scan                           |Scanning of ebus participants                                 
|participants                   |Publishing scanned ebus participants                          
|send                           |Sending ebus commands once                                    
|forward                        |Activate/deactivate data forwarding (including filtering)     
|reset                          |Resetting counter and timing values
|read                           |Reading the value of a stored command
|write                          |Writing a value using a stored command     


## HTTP endpoints
Most of the listed MQTT commands are also available via the web interface http://esp-ebus.local.

|***endpoint***                            |***description***                                              
|:-                                        |:-         
|http://esp-ebus.local/status              |Displays the current status
|http://esp-ebus.local/commands/list       |List of installed commands
|http://esp-ebus.local/commands/upload     |Uploading of new commands
|http://esp-ebus.local/commands/download   |Downloading of installed commands
|http://esp-ebus.local/commands/load       |Loading (Installing) saved commands
|http://esp-ebus.local/commands/save       |Saving the currently installed commands
|http://esp-ebus.local/commands/wipe       |Wiping of the saved commands
|http://esp-ebus.local/values              |List all commands with current values         
|http://esp-ebus.local/scan                |Start scanning of seen ebus participants 
|http://esp-ebus.local/scanfull            |Start a full scan 
|http://esp-ebus.local/scanvendor          |Start vendor spedific scan
|http://esp-ebus.local/participants        |List of scanned ebus participants
|http://esp-ebus.local/reset               |Resetting counter and timing values
|http://esp-ebus.local/log                 |Online logging of internal messages
|http://esp-ebus.local/restart             |Restarting of the device
|http://esp-ebus.local/config              |Configuration webpage
|http://esp-ebus.local/firmware            |Uploading new firmware

The following endpoints are not listed on the main page:
|***endpoint***                            |***description***                                              
|:-                                        |:-
|http://esp-ebus.local/logdata             |Raw value of logging data     
|http://esp-ebus.local/api/v1/GetStatus    |Displays the current status (JSON)
|http://esp-ebus.local/api/v1/GetCounter   |Displays internal counters (JSON)
|http://esp-ebus.local/api/v1/GetTiming    |Displays internal timings (JSON)


## Home Assistant Support
Home Assistant support can be globally activated on the configuration web page.
- Once Home Assistant support is activated there will be the followed MQTT topics created under **homeassistant**.
- A running Home Assistant instance should create new entities in Home Assistant if MQTT autodiscovery is enabled.


**Table of used fields / components**

- X...Used
- O...Optional
- R...Required
- N...Documented, but not used

| Used | Field                       | Type           | Default | Sensor | Binary Sensor | Switch | Number | Select |
| ---- | --------------------------- | -------------- | ------- | ------ | ------------- | ------ | ------ | ------ |
|      | availability                | list           |         | O      | O             | O      | O      | O      |
|      | \- payload_available        | string         | online  | O      | O             | O      | O      | O      |
|      | \- payload_not_available    | string         | offline | O      | O             | O      | O      | O      |
|      | \- topic                    | string         |         | O      | O             | O      | O      | O      |
|      | \- value_template           | template       |         | O      | O             | O      |        | O      |
|      | availability_mode           | string         | latest  | O      | O             | O      | O      | O      |
|      | availability_template       | template       |         | O      | O             | O      |        | O      |
| X    | availability_topic          | string         |         | O      | O             | O      | O      | O      |
| X    | command_template            | template       |         |        |               | O      | O      | O      |
| X    | command_topic               | string         |         |        |               | O      | O      | O      |
|      | default_entity_id           | string         |         | O      | O             | O      | O      | O      |
| X    | device                      | map            |         | O      | O             | O      | O      | O      |
| X    | \- configuration_url        | string         |         | O      | O             | O      | O      | O      |
|      | \- connections              | list           |         | O      | O             | O      | O      | O      |
| X    | \- hw_version               | string         |         | O      | O             | O      | O      | O      |
| X    | \- identifiers              | list \| string |         | O      | O             | O      | O      | O      |
| X    | \- manufacturer             | string         |         | O      | O             | O      | O      | O      |
| X    | \- model                    | string         |         | O      | O             | O      | O      | O      |
| X    | \- model_id                 | string         |         | O      | O             | O      | O      | O      |
| X    | \- name                     | string         |         | O      | O             | O      | O      | O      |
| X    | \- serial_number            | string         |         | O      | O             | O      | O      | O      |
|      | \- suggested_area           | string         |         | O      | O             | O      | O      | O      |
| X    | \- sw_version               | string         |         | O      | O             | O      | O      | O      |
|      | \- via_device               | string         |         | O      | O             | O      | O      | O      |
| X    | device_class                | string         |         | O      | O             | O      | O      |        |
|      | enabled_by_default          | boolean        | true    | O      | O             | O      | O      | O      |
|      | encoding                    | string         | Utf-8   | O      | O             | O      | O      | O      |
| X    | entity_category             | string         |         | O      | O             | O      | O      | O      |
|      | entity_picture              | string         |         | O      | O             | O      | O      | O      |
|      | expire_after                | integer        | 0       | O      | O             |        |        |        |
|      | force_update                | boolean        | false   | O      | O             |        |        |        |
|      | icon                        | icon           |         | O      | O             | O      | O      | O      |
|      | json_attributes_template    | template       |         | O      | O             | O      | O      | O      |
|      | json_attributes_topic       | string         |         | O      | O             | O      | O      | O      |
|      | last_reset_value_template   | template       |         | O      |               |        |        |        |
| X    | min                         | float          | 1       |        |               |        | O      |        |
| X    | max                         | float          | 100     |        |               |        | O      |        |
| X    | mode                        | string         | auto    |        |               |        | O      |        |
| X    | name                        | string         |         | O      | O             | O      | O      | O      |
|      | off_delay                   | integer        |         |        | O             |        |        |        |
|      | optimistic                  | boolean        | true    |        |               | O      | O      | O      |
| X    | options                     | list           |         | N      |               |        |        | R      |
|      | payload_available           | string         | online  | O      | O             | O      |        |        |
|      | payload_not_available       | string         | offline | O      | O             | O      |        |        |
| X    | payload_off                 | string         | OFF     |        | O             | O      |        |        |
| X    | payload_on                  | string         | ON      |        | O             | O      |        |        |
|      | payload_reset               | string         | None    |        |               |        | O      |        |
|      | platform                    | string         |         | R      | R             | R      | R      | R      |
|      | retain                      | boolean        | false   |        |               | O      | O      | O      |
|      | suggested_display_precision | integer        |         | O      |               |        |        |        |
|      | qos                         | integer        | 0       | O      | O             | O      | O      | O      |
| X    | state_class                 | string         |         | O      |               |        |        |        |
| X    | step                        | float          | 1       |        |               |        | O      |        |
|      | state_off                   | string         |         |        |               | O      |        |        |
|      | state_on                    | string         |         |        |               | O      |        |        |
| X    | state_topic                 | string         |         | R      | R             | O      | O      | O      |
| X    | unique_id                   | string         |         | O      | O             | O      | O      | O      |
| X    | unit_of_measurement         | string         |         | O      |               |        | O      |        |
| X    | value_template              | template       |         | O      | O             | O      | O      | O      |


**The following entries should be displayed below MQTT Device**
- Diagnostic - Uptime of device (DD HH:MM:SS)
- Diagnostic - Free Heap
- Diagnostic - Loop Duration
- Configuration - Restart button


**MQTT Device - Sensors**
- When a command is loaded with **ha** (true), an MQTT topic is automatically created under **homeassistant**. 
- A running Home Assistant instance should create a new entity in Home Assistant if MQTT autodiscovery is enabled. 
- According to the above data it should look like the following example.
```
topic: homeassistant/sensor/ebus8406ac/outdoor_temperature/config
payload:
{
  "unique_id": "ebus8406ac_01",
  "name": "outdoor temperature",
  "availability_topic": "ebus/8406ac/state/available",
  "device_class": "temperature",
  "state_topic": "ebus/8406ac/values/outdoor_temperature",
  "unit_of_measurement": "°C",
  "value_template": "{{value_json.value}}",
  "device": {
    "identifiers": "ebus8406ac"
  }
}
```


### Examples of MQTT commands
The provided examples were created using `Mosquitto` in a `Linux shell`. The `server IP address or hostname` and `unique device ID` must be adjusted to your environment.
- server IP address or hostname = `server`
- unique device ID = `8406ac`
- request topic = `ebus/8406ac/request`
- response topic = `ebus/8406ac/response`

**Restarting of the device**
```
payload:
{
  "id": "restart"
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"restart"}' 
```

**Inserting (Installing) of new commands**
```
payload:
{
  "id": "insert",
  "commands": [
    {
      ...
    },
    {
      ...
    }
   ]
} 
```

**Specific examples:**
```
payload: - sensor
{
  "id": "insert",
  "commands": [
    {
      "key": "01",                       // unique key of command
      "name": "outdoor/temperature",     // mqtt topic below "values/"
      "read_cmd": "fe070009",            // read command as vector of "ZZPBSBNNDBx"
      "active": false,                   // active sending of command
      "interval": 0,                     // minimum interval between two commands in seconds
      "master": true,                    // value of interest is in master or slave part
      "position": 1,                     // starting position in the interested part
      "datatype": "DATA2B",              // ebus datatype
      "divider": 1,                      // divider for value conversion
      "digits": 2,                       // deciaml digits of value
      "unit": "°C",                      // unit of the interested part
      "ha": true,                        // home assistant support for auto discovery
      "ha_component": "sensor",          // home assistant component type
      "ha_device_class": "temperature"   // home assistant device class
    }
  ]
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"insert","commands":[{"key":"01","read_cmd":"fe070009","active":false,"interval":0,"master":true,"position":1,"datatype":"DATA2B","divider":1,"digits":2,"topic":"outdoor/temperature","unit":"°C","ha":true,"ha_component":"sensor","ha_device_class":"temperature"}]}'
```

```
payload: - number
{
  "id": "insert",
  "commands": [
    {
      "key": "55",                       // unique key of command
      "name": "desired_temp_low",        // mqtt topic below "values/"
      "read_cmd": "50b509030d3300",      // read command as vector of "ZZPBSBNNDBx"
      "write_cmd": "50b509040e3300",     // write command as vector of "ZZPBSBNNDBx"
      "active": true,                    // active sending of command
      "interval": 60,                    // minimum interval between two commands in seconds
      "master": false,                   // value of interest is in master or slave part
      "position": 1,                     // starting position in the interested part
      "datatype": "DATA1C",              // ebus datatype
      "divider": 1,                      // divider for value conversion
      "min": 15,                         // minimum value
      "max": 20,                         // maximum value
      "digits": 2,                       // deciaml digits of value
      "unit": "°C",                      // unit of the interested part
      "ha": true,                        // home assistant support for auto discovery
      "ha_component": "number",          // home assistant component type
      "ha_device_class": "temperature",  // home assistant device class
      "ha_step": 1,                      // home assistant step value
      "ha_mode": "box"                   // home assistant mode
    }
  ]
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"insert","commands":[{"key":"55","name":"desired_temp_low","read_cmd":"50b509030d3300","write_cmd":"50b509040e3300","active":true,"interval":60,"master":false,"position":1,"datatype":"DATA1C","divider":1,"min":15,"max":20,"digits":2,"unit":"°C","ha":true,"ha_component":"number","ha_device_class":"temperature","ha_step":1,"ha_mode":"box"}]}'
```

```
payload: - select
{
  "id": "insert",
  "commands": [
    {
      "key": "66",                       // unique key of command
      "name": "operating_mode",          // mqtt topic below "values/"
      "read_cmd": "50b509030d2b00",      // read command as vector of "ZZPBSBNNDBx"
      "write_cmd": "50b509040e2b00",     // write command as vector of "ZZPBSBNNDBx"
      "active": true,                    // active sending of command
      "interval": 60,                    // minimum interval between two commands in seconds
      "master": false,                   // value of interest is in master or slave part
      "position": 1,                     // starting position in the interested part
      "datatype": "UINT8",               // ebus datatype
      "ha": true,                        // home assistant support for auto discovery
      "ha_component": "select",          // home assistant component type
      "ha_device_class": "enum",         // home assistant device class
      "ha_entity_category": "config",    // home assistant entity category
      "ha_options_list":{"1":"On","2":"Off","3":"Auto","4":"Eco","5":"Night"}, // home assistant possible options
      "ha_options_default": 3            // home assistant default option
    }
  ]
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"insert","commands":[{"key":"66","name":"operating_mode","read_cmd":"50b509030d2b00","write_cmd":"50b509040e2b00","active":true,"interval":60,"master":false,"position":1,"datatype":"UINT8","ha":true,"ha_component":"select","ha_device_class":"enum","ha_entity_category":"config","ha_options_list":{"1":"On","2":"Off","3":"Auto","4":"Eco","5":"Night"},"ha_options_default":3}]}'
```

```
payload: - binary_sensor
{
  "id": "insert",
  "commands": [
    {
      "key": "88",                       // unique key of command
      "name": "compressor",              // mqtt topic below "values/"
      "read_cmd": "08b509030d1d00",      // read command as vector of "ZZPBSBNNDBx"
      "active": true,                    // active sending of command
      "interval": 60,                    // minimum interval between two commands in seconds
      "master": false,                   // value of interest is in master or slave part
      "position": 1,                     // starting position in the interested part
      "datatype": "UINT8",               // ebus datatype
      "ha": true,                        // home assistant support for auto discovery
      "ha_component": "binary_sensor",   // home assistant component type
      "ha_device_class": "running",      // home assistant device class
      "ha_payload_on": 1,                // home assistant payload for ON state               
      "ha_payload_off": 0                // home assistant payload for OFF state 
    }
  ]
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"insert","commands":[{"key":"77","name":"compressor","read_cmd":"08b509030d1d00","active":true,"interval":60,"master":false,"position":1,"datatype":"UINT8","ha":true,"ha_component":"binary_sensor","ha_device_class":"running","ha_payload_on":1,"ha_payload_off":0}]}'

```

```
payload: - switch
{
  "id": "insert",
  "commands": [
    {
      "key": "88",                       // unique key of command
      "name": "cooling_supported",       // mqtt topic below "values/"
      "read_cmd": "50b509030d8601",      // read command as vector of "ZZPBSBNNDBx"
      "write_cmd": "50b509040e8601",     // write command as vector of "ZZPBSBNNDBx"      
      "active": true,                    // active sending of command
      "interval": 60,                    // minimum interval between two commands in seconds
      "master": false,                   // value of interest is in master or slave part
      "position": 1,                     // starting position in the interested part
      "datatype": "UINT8",               // ebus datatype
      "ha": true,                        // home assistant support for auto discovery
      "ha_component": "switch",          // home assistant component type
      "ha_payload_on": 1,                // home assistant payload for ON state               
      "ha_payload_off": 0                // home assistant payload for OFF state 
    }
  ]
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"insert","commands":[{"key":"88","name":"cooling_supported","read_cmd":"50b509030d8601","write_cmd":"50b509040e8601","active":true,"interval":60,"master":false,"position":1,"datatype":"UINT8","ha":true,"ha_component":"switch","ha_payload_on":1,"ha_payload_off":0}]}'

```

**Removing installed commands**
```
payload:
{
  "id": "remove",
  "keys": [                              // optional
    "UNIQUE_KEY",
    ...
  ]
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"remove","keys":["01","02"]}'
```

**Publishing installed commands**
```
payload:
{
  "id": "publish"
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"publish"}'
```

**Loading (Installing) saved commands**
```
payload:
{
  "id": "load"
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"load"}'
```

**Saving the currently installed commands**
```
payload:
{
  "id": "save"
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"save"}'
```

**Wiping of the saved commands**
```
payload:
{
  "id": "wipe"
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"wipe"}'
```

**Scanning of ebus participants**
```
payload:
{
  "id": "scan",
  "full": false,                         // optional
  "vendor": false,                       // optional
  "addresses": [                         // optional
    "ZZ",
    ...
  ]
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"scan","full":false,"vendor":false,"addresses":["05","15"]}'
```

**Publishing scanned ebus participants**
```
payload:
{
  "id": "participants"
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"participants"}'
```

**Sending ebus commands once**
```
payload:
{
  "id": "send",
  "commands": [
    "ZZPBSBNNDBx",
    ...
  ]
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"send","commands":["05070400","15070400"]}'
```

**Activate/deactivate data forwarding (including filtering)**
```
payload:
{
  "id": "forward",
  "enable": true,
  "filters": [                           // optional
    "DB(x)",
    ...
  ]
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"forward","enable":true,"filters":["0700","fe"]}'
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"forward","enable":false}'
```

**Resetting counter and timing values**
```
payload:
{
  "id": "reset"
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"reset"}' 
```

**Reading the value of a stored command**
```
payload:
{
  "id": "read",
  "key": "01"
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"read","key":"01"}' 
```

**Writing a value using a stored command**
```
payload:
{
  "id": "write",
  "key": "01",
  "value": 1.25                          // character types within quotation marks 
}
```
```
mosquitto_pub -h server -t 'ebus/8406ac/request' -m '{"id":"write","key":"01","value":1.25}' 
```
