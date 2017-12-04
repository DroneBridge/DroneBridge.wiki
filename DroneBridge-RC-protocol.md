## Introduction

With DroneBridge Beta v3 and higher you can decide whether you want to control your UAV by generating MSP/MAVLink messages on the groundstation or use the DroneBridge RC protocol.
If you choose to generate the final MSP/MAVLink-set-RC messages on the ground you can have up to 16 channels with MSP and 8 channels with MAVLink. Just send the message with the DroneBridge raw protocol to DB_PORT_CONTROL and the control module on the UAV will pass the message on the to flight controller.

Using the DroneBridge RC protocol has the advantage of being lighter and thus causing less lost packets on your data down-link from the drone. This is a natural issue when you have a bi directional link on just one frequency. In case you do not want to have a second adapter operating on a different frequency on the drone and groundstation and still want to have good video performance it is recommended you control your drone with the DroneBridge control module (groundstation). It uses the DroneBridge RC protocol and allows for 12 channels with 1024 steps of resolution. Note that with using a MAVLink based flight controller the maximum number of usable channels is 8.

**DroneBridge RC messages are 52% shorter compared to MSPv2 messages with a equal number of channels while security and latency remain the same!**

## The protocol
### Specification
12 channels | crc
:---:|:---:
10bit/channel (values from 0-1000)| CRC8-DVB-S2 of all channel data
15 bytes Little-Endian | 1 byte

### Example
A valid RC message could look like this with desired channel values of 1500. Note that we are sending a value of 500 with the RC protocol. The control module adds 1000 to every DB-RC value before creating the MSP/MAVLink message.

`TODO: add example here!`

## Integration

The messages can be sent using the DroneBridge common-lib and the raw protocol. They are received on the drone by the control module on port 0x07. The control module builds valid MSP/MAVLink messages from the information and sends those to the flight controller.
The control module adds 1000 to every value from the DB-RC message. That way valid MSP/MAVLink RC messages are created.