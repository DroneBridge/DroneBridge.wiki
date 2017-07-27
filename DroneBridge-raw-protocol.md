# DroneBridge raw protocol

This protocol is used for long range communication in monitor mode. Please note that it differs from the protocol used in wifibroadcast. However the basic idea behind it is the same.
DroneBridge uses 802.11 data frames for communication. This might change in the future as wifibroadcast already uses many other types of frames which might be better suited.

## Protocol structure

Radiotapheader | custom IEEE 802.11 header | payload
--- | --- | ---

### Radiotapheader

Use any that works. You can set the transmission bit rate here. Higher bit rate means less latency and more data but also less range. You can use the on of wifibroadcast e.g.

### custom IEEE 802.11 header

This is whats different.

FCF | dest. mac | src. mac | version | port | direction | payload length | crc | undefined
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
4 bytes | 6 bytes | 6 bytes | 1 byte | 1 byte | 1 byte | 2 bytes | 1 byte | 2 bytes

Field | description
:---: | :---:
**FCF** | data frame: `0x08 0x00 0x00 0x00`
**dest. mac** | use the mac of receiving interface. First byte has to be 0x01! Overwrite it.
**src. mac** | use the mac of sending interface. Nowhere used yet
**version** | `0x01`
**port** | <ul><li>DB-control: `0x01`</li><li>DB-LTM: `0x02`</li><li>DB-video: `0x03` </li><li>DB-comm: `0x04`</li></ul>   
**direction** | `0x01` if packet is for drone `0x02` if packet is for groundstation
**payload length** | Should be clear
**crc** | crc8 of `[version][port][direction][payload-length]` NOT USED YET
**undefined** | set it to `0x10 0x86` and everything will be fine

### payload

Can be anything. Just make sure the transmission bit rate is set appropriate.
In the case of DroneBridge the payload can be on of the following things:
* DroneBridge communication protocol (change settings etc.)
* MSP (Multiwii Serial Protocol)
* H264 in MPEP-TS container in case of GoPro video transmission using DroneBridge video module
* LTM (Light telemetry protocol)