# DroneBridge raw protocol

This protocol is used for long range communication in monitor mode. Please note that it differs from the protocol used in wifibroadcast. However the basic idea behind it is the same.
DroneBridge uses 802.11 data frames with Ralink cards and beacon frames with Atheros cards to communicate.
The protocol allows simple plug & fly as no configuration is needed. Changing the `comm id` is required if multiple pilots want to use the same frequency.

## Protocol structure

Radiotapheader | custom IEEE 802.11 header | payload
--- | --- | ---

### Radiotapheader

Use any that works. You can set the transmission bit rate here (works with Ralink cards only). Higher bit rate means less latency and more data but also less range. You can use the ones of wifibroadcast e.g.

### Custom IEEE 802.11 header

This is whats different.

FCF | odd | direction | comm id | src. mac | version | port | direction | payload length | crc | Seq. num
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
4 bytes | 1 byte | 1 byte | 4 bytes | 6 bytes | 1 byte | 1 byte | 1 byte | 2 bytes | 1 byte | 2 bytes

Field | description
:---: | :---:
**FCF** | <ul><li>data frame: `0x08 0x00 0x00 0x00`</li><li>beacon frame: `0x80 0x00 0x00 0x00`</li></ul>
**odd** | First byte has to be `0x01`
**direction** | see further down. For compatibility reasons with libpcap (this is part of dest mac address)
**comm id** | Has to be the same on drone and groundstation. To determine for whom the packet is
**src. mac** | use the mac of sending interface. Nowhere used yet
**version** | `0x01`
**port** | <ul><li>DB-control: `0x01`</li><li>DB-telemetry: `0x02`</li><li>DB-video: `0x03` </li><li>DB-communication: `0x04`</li><li>DB-status: `0x05`</li><li>DB-proxy: `0x06`</li></ul>   
**direction** | `0x01` if packet is for drone `0x02` if packet is for groundstation
**payload length** | little endian 
**crc** | crc8 of `[version][port][direction][payload-length]` NOT USED YET
**sequ. num** | is overwritten anyway

### Payload

Can be anything. Just make sure the transmission bit rate is set appropriate.
In the case of DroneBridge the payload can be on of the following things:
* DroneBridge communication protocol (change settings etc.)
* MSP (Multiwii Serial Protocol)
* H264 in MPEG-TS container in case of GoPro video transmission using DroneBridge video module
* LTM (Light Telemetry Protocol)