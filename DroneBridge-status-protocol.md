# DroneBridge Status-Frame

This frame is generated and sent by the status module as a UDP packet to port 1608. It is 20 bytes long and has the following structure:

| identifier| message id | mode | packetloss_rc | RSSI drone    | RSSI groundstation | damaged blocks (wbc)| lost packets (wbc) | kbitrate (wbc) | crc8 |
| :-------------: |:----: |:----:| :---------:|:--------:|:----------:|:---------:| :----------:|:-----:|:------:|
| $D    |   1   | UTF-8   | signed  | signed | signed | unsigned little endian | unsigned little endian | unsigned little endian | -
| 2 bytes    | 1 byte   | 1 byte |        1byte |   1 byte      |      1 byte        |     4 bytes         |   4 bytes | 4 bytes | 1 byte