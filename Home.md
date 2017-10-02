# Welcome to the Sonoff-Touch-TeHu wiki!

Firmware to use a Sonoff TH10/16 device as a remote relay and temp/humidity sensor with MQTT and WiFi capabilities.

!!! WORK IN PROGRESS !!!

## General

Features:
* Supports OTA update (from Arduino IDE)
* Includes WiFiManager for easy configuration and WiFi configuration.
* Communicates via MQTT.
* Reads temperatur and humidity from an attached sensor.
* Remote maneuvering of relay.
* Simple regulator controlling the relay from temp/humidity.

Runs on this harware:
http://sonoff.itead.cc/en/products/residential/sonoff-th10



## Flashing

Flashed in Arduino IDE with these parameters:
* Board:       Generic ESP8285 Module
* Flash size:  4M (1M SPIFFS)

If flashing OTA, select the port corresponding to the device you want to flash. When uploading enter the password "UPDATE_PW" when requested to.  
If there are errors during the upload, try to enter a wrong password, then the correct one.

## Configuration
Configuration of the firmware is done by a WiFiManager. The device acts as an accesspoint named "Sonoff-Touch-WallSw". Connect to it with a smartphone using password "wificonfig" will start a captive web portal where the configuration can be set.

There are two ways to set the device in configuration mode:
* When the device is initially flashed
* ...

These are the parameters that can be configured:

* SSID - the SSID to connect to
* Password - Password to use for connection
* MQTT server URL
* MQTT server port
* MQTT server user
* MQTT server password
* Unit Id - Unique identifier of the device
* Group Id - An optional group id to combine devices with the same group id

## Operation

tbd

## MQTT
The firmware handles three "objects" in the sonoff device; relay, temp sensor and humidity sensor.  
The relay is obviously the internal relay turning on lights or whatever.
The sensors report values on demand or at a specified cycle, vam also be used to maneuver the relay.

### Subscribed topics

#### action/{unitid}/relay
Enables MQTT messages to turn on, turn off, toggle or query status of the relay.
Acceptable payloads are: 0, off, 1, on, X, toggle, S, and status.

#### action/{groupid}/relay
Enables MQTT messages to turn on, turn off, toggle or query status of all relays with the same groupid.
Acceptable payloads are: 0, off, 1, on, X, toggle, S, and status.


### Published topics

#### event/{unitid}/temp
tbd

#### event/{unitid}/humid
tbd

#### status/{unitid}/relay
A message that is sent whenever the relay changes state.
0 when the relay turns off.
1 when the relay turns on.

#### status/{unitid}/temp
tbd

#### status/{unitid}/humid
tbd