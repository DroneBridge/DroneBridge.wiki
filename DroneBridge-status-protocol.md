# DroneBridge system-status message

This frame is generated and sent by the status module as a UDP packet to port 1608. It is 20 bytes long and has the following structure:

| identifier| message id | mode | RC ~(lost_packets)/s | RSSI drone    | RSSI groundstation | damaged blocks (wbc)| lost packets (wbc) | kbitrate (wbc) | crc8 |
| :-------------: |:----: |:----:| :---------:|:--------:|:----------:|:---------:| :----------:|:-----:|:------:|
| $D    |   1   | UTF-8   | unsigned  | signed | signed | unsigned little endian | unsigned little endian | unsigned little endian | -
| 2 bytes    | 1 byte   | 1 byte |        1byte |   1 byte      |      1 byte        |     4 bytes         |   4 bytes | 4 bytes | 1 byte

# DroneBridge RC-status message

Gets the RC-Channel values from control module (groundstation). The values are in between 1000 and 2000. These are the values right before they get transformed to DroneBridge RC protocol so calibration issues can be detected!

Description     | Values                   | Details
:-------------: | :--------:               | :--------:
identifier      | $D                       | 2 bytes
message id      | 2                        | 1 byte
ch1             | unsigned little endian   | 2 bytes
ch2             | unsigned little endian   | 2 bytes
ch3             | unsigned little endian   | 2 bytes
ch4             | unsigned little endian   | 2 bytes
ch5             | unsigned little endian   | 2 bytes
ch6             | unsigned little endian   | 2 bytes
ch7             | unsigned little endian   | 2 bytes
ch8             | unsigned little endian   | 2 bytes
ch9             | unsigned little endian   | 2 bytes
ch10            | unsigned little endian   | 2 bytes
ch11            | unsigned little endian   | 2 bytes
ch12            | unsigned little endian   | 2 bytes
ch13            | unsigned little endian   | 2 bytes
ch14            | unsigned little endian   | 2 bytes