# DroneBridge raw protocol

This protocol is used for long range communication in monitor mode. Please note that it differs from the protocol used in wifibroadcast. However the basic idea behind it is the same.
The protocol allows simple plug & fly as no configuration is needed. Changing the `comm id` is required if multiple pilots want to use the same frequency.

<h2>Protocol structure (v1 and v2)</h2>

Radiotapheader | custom header | payload
--- | --- | ---

### Radiotapheader

Use any that works. You can set the transmission bit rate here (works with Ralink cards only). Higher bit rate means less latency and more data but also less range. You can use the ones of wifibroadcast e.g.

<h3>DroneBridge raw protocol v2 custom header</h3>
10 bytes in length compared to 24 bytes of v1. That means v2 header is 58% smaller than v1 causing less collisions and faster transfers without sacrificing features. Note that direction bytes and endianness have changed compared to v1!

FCF | direction | comm id | port | payload length | seq. number
:---: | :---: | :---: | :---: | :---: | :---:
4 bytes | 1 byte | 1 byte | 1 byte | 2 bytes | 1 byte

Everything is unsigned and little endian. 1 byte = 8 bit.

field | description
:---: | :---:
**FCF+Duration** | <ul><li>**RTS frame: `0xb4 0x00 0x00 0x00` (default)**</li><li>data frame: `0x08 0x00 0x00 0x00` (for CTS protection)</li></ul>
**direction** | <ul><li>`0x01` if packet is for drone</li><li>`0x03` if packet is for groundstation</li></ul>
**comm id** | Has to be the same on drone and groundstation. Associates drone with groundstation
**port** | <ul><li>DB-control: `0x01`</li><li>DB-telemetry: `0x02`</li><li>DB-video: `0x03` </li><li>DB-communication: `0x04`</li><li>DB-status: `0x05`</li><li>DB-proxy: `0x06`</li><li>DB-RC: `0x07`</li></ul>
**payload length** | little endian
**sequence number** | increases with every frame sent to same port. Used to make software diversity possible. Range: 0-255


<h3>DroneBridge raw protocol v1 custom header (deprecated - use v2!)</h3>

It is a IEEE 802.11 data/beacon frame format with different meaning of the bytes. DroneBridge raw v1 uses 802.11 data frames with Ralink cards and beacon frames with Atheros cards to communicate.

FCF | odd | direction | comm id | src. mac | version | port | direction | payload length | crc | Seq. num
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
4 bytes | 1 byte | 1 byte | 4 bytes | 6 bytes | 1 byte | 1 byte | 1 byte | 2 bytes | 1 byte | 2 bytes

field | description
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

<h3>Payload</h3>

Can be anything. Just make sure the transmission bit rate is set appropriate.
In the case of DroneBridge the payload can be on of the following things:
* DroneBridge communication protocol (change settings etc.)
* MSP (Multiwii Serial Protocol)
* H264 in MPEG-TS container in case of GoPro video transmission using DroneBridge video module
* LTM (Light Telemetry Protocol)