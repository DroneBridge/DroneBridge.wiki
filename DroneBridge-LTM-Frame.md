# DroneBridge LTM-Frame

This LTM frame is inserted by the DroneBridge telemetry module after every LTM status frame. It is 20 bytes long and has the following structure:

| LTM identifier| mode | CPU usage drone| RSSI drone    | RSSI groundstation | damaged blocks (wbc)| lost packets (wbc) | kbitrate (wbc) | crc8 |
| ------------- |:----:| :---------:|:--------:|:----------:|:---------:| :----------:|:-----:|:------:|
| $TY           | UTF-8   | signed  | signed | signed | unsigned little endian | unsigned little endian | unsigned little endian | -
| 3 bytes       | 1 byte |        1byte |   1 byte      |      1 byte        |     4 bytes         |   4 bytes | 4 bytes | 1 byte