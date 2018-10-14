# What can it do?
* **Request settings** and configuration of drone, ground station and camera including DroneBridge-, GoPro-, WifiBroadcast-Settings
* **Change settings** of DroneBridge, WifiBroadcast and GoPro
* **Request & send firmware/hardware version**
* Easily to be extended to send any command to ground station or drone. Like shell commands

This protocol is based on JSON which can be transported using the DroneBridge Raw protocol (Groundstation <--> Drone), DroneBridge USB protocol (App <--> Groundstation) or standard network protocols like UDP (wifi mode or USB tethering)

# Structure

JSON | CRC32
--- | ---
UTF-8 | 4 bytes

# CRC32

CRC32 of the entire JSON

# JSON Format Examples
## General settings request (deprecated - use specific settings request)
Return a standard set of settings
```javascript
{ "destination": 1, 
  "type": "settingsrequest",
  "request": "wbc",
  "id": 1234
}
```

## Specific settings request
**Deprecated**
```javascript
{ "destination": 1, 
  "type": "settingsrequest",
  "request": "wbc",
  "id": 1234,
  "settings": {
    "wbc": ["communication_id", "en_control"]
  }
}
```

Request of specific sections and keys of the config file. Destination can be 1, 2, 5
```javascript
{ "destination": 1, 
  "type": "settingsrequest",
  "request": "db",
  "id": 1234,
  "settings": {
    "COMMON": ["communication_id", "rc_proto"],
    "GROUND": ["datarate", "en_control", "wifi_ap_if"],
    "AIR": ["datarate", "keyframerate"]
  }
}
```

## Settings response
**Deprecated**
```javascript
{ "destination": 4, 
  "type": "settingsresponse",
  "response": "wbc",
  "origin": "groundstation",
  "id": 1234,
  "settings":
     {
       "name1": "value1",
       "name2": "value2"
     }
}
```

Response of specific sections and keys of the config file. Multiple responses possible if requested from UAV and ground station.
```javascript
{
  "destination": 4,
  "type": "settingsresponse",
  "response": "db",
  "origin": "drone",
  "id": 1234,
  "settings": {
    "COMMON": {
      "name1": "value1",
      "name2": "value2"
    },
    "GROUND": {
      "name3": "value3",
      "name4": "value4"
    },
    "AIR": {
      "name5": "value5",
      "name6": "value6"
    }
  }
}
```

## MSP Message (deprecated - use port 1607 for raw Mavlink/MSP in future)
MSP commands get sent directly by the communication module. They get addressed directly to the Air control module
```javascript
{ "destination": 1, 
  "type": "mspcommand",
  "MSP": "<a BASE64 encoded MSP command>",
  "id": 1234
}
```

## Settings change: WifiBroadcast
**deprecated**
```javascript
{ "destination": 2, 
  "type": "settingschange",
  "change": "wbc",
  "id": 4321,
  "settings":
     {
       "name1": "value4",
       "name2": "value2"
     }
}
```

## Settings change: DroneBridge
Change specific settings of the specified sections. Destination can be 1, 2 or 5
```javascript
{
  "destination": 2,
  "type": "settingschange",
  "change": "db",
  "id": 4321,
  "settings": {
    "COMMON": {
      "freq": "2472",
      "communication_id": "202"
    },
    "GROUND": {
      "joy_interface": "0",
      "wifi_ap_if": "internal"
    },
    "AIR": {
      "en_plugin": "Y",
      "video_bitrate": "auto"
    }
  }
}
```
Followed by a settings change success message

## Settings change: GoPro
```javascript
{ "destination": 3, 
  "type": "settingschange",
  "change": "gopro",
  "id": 4321,
  "command": "http://10.5.5.9/gp/gpControl/setting/62/2500000"
}
```

## Settings change success message
```javascript
{ "destination": 4, 
  "type": "settingssuccess",
  "origin": "drone",
  "id": 4321
}
```

## System identification request
```javascript
{ "destination": 1, 
  "type": "system_ident_req",
  "id": 4321
}
```

## System identification response
```javascript
{ "destination": 4,
  "type": "system_ident_rsp",
  "origin": "groundstation",
  "HID": 0,
  "FID": 101,
  "id": 4321
}
```

## Camera select 
http://www.arducam.com/multi-camera-adapter-module-raspberry-pi/ is required!

"cam" is the index and can be 0 or 1
```javascript
{ "destination": 5,
  "type": "camselect",
  "cam": 0,
  "id": 4321
}
```

## "Calibrate" RC/Joystick
This is no real calibration. "jscal" is told to use the full range for each axis provided by the HID (eg -127 to 127). By default the system may only use values from -125 to 125 and adds a dead zone. As the user needs to calibrate his RC locally it is not necessary to do it all over again on the ground station. We just make sure the fully range is used. 

```javascript
{ "destination": 1,
  "type": "adjustrc",
  "device": "/dev/input/js0",
  "id": 4321
}
```

## Ping request
```javascript
{ "destination": 2, 
  "type": "pingrequest",
  "id": 4321
}
```

## Ping response
```javascript
{ "destination": 4, 
  "type": "pingresponse",
  "origin": "drone",
  "id": 4321
}
```

## Error response
```javascript
{ "destination": 4, 
  "type": "error",
  "origin": "groundstation",
  "message": "Some kind of error message",
  "id": 4321
}
```

## ACK response
```javascript
{ "destination": 4, 
  "type": "ack",
  "id": 4321
}
```

## Fields
* **destination**: 1 for groundstation only; 2 for groundstation and drone; 3 for GoPro, 4 for app, 5 for UAV only
* **request**: What settings are requested? Choose: db, wbc, gp
* **response**: What settings are included? Choose: db, wbc, gp
* **id**: random 4 digit ID to identify request and response
* **origin**: "drone" | "groundstation" | "gopro"
* **change**: "db" | "wbc" | "gopro"
* **settings**: Object with all settings inside. "name1" etc. are the names from the original settings file
* **HID**: Hardware ID: 0 = DroneBridge for RPi, 1 = DroneBridge for ESP32 (wifi mode)
* **FID**: Firmware version: devide by 100 to get exact formatting (101 = firmware version v1.10)

# Sequence Diagramms
![Settings Request Sequence Diagramm](https://raw.githubusercontent.com/seeul8er/DroneBridge/master/wiki/Comm_Sequence_SettingsRequest.jpg)