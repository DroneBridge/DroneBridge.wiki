# Using DroneBridge C lib
The lib is very simple and provides some convenience functions to help you get started. 
They set up a socket with a BPF filter according to the DroneBridge raw protocol and give you easy to use functions to send data.

It is optimized to cause minimum lag and cpu load.

## Example: Send & receive data
A simple program that can send packets and receive other DroneBridge packets on (DroneBridge raw) ports 8 & 9

```C
#include "../common/db_raw_receive.h"
#include "../common/db_raw_send_receive.h"
#include <stdint.h>
...

uint8_t comm_id = DEFAULT_V2_COMMID; // define communication ID - same on sender and receiver
uint8_t bitrate_op = 3; // define transmission bitrate for raw message (3=6Mbit) - only works with ralink cards
char wifi_interface[IFNAMSIZ] = ""; // Name of the wireless adapter that you want to use

// Open a raw socket that can send data to any port to/in direction of the UAV & receive data on port 8
// Only open one of these sockets! - More are not necessary as they can send to any port
int lr_socket = open_socket_send_receive(wifi_interface, comm_id, 'm', bitrate_op, DB_DIREC_DRONE, 0x08);

// A receive only socket - multiple instances possible
// Receives raw messages that are sent to the ground station (DB_DIREC_GROUND) and port 9
int lr_socket_recv_only = open_receive_socket(wifi_interface, 'm', comm_id, DB_DIREC_GROUND, 0x09);

...

// Receive messages the standard way -----
uint8_t lr_buffer[DATA_UNI_LENGTH];
uint8_t my_payload[DATA_UNI_LENGTH-DB_RAW_V2_HEADER_LENGTH];

ssize_t l = recv(lr_socket, lr_buffer, DATA_UNI_LENGTH, 0);
ssize_t l = recv(lr_socket_recv_only, lr_buffer, DATA_UNI_LENGTH, 0);
if (l > 0){
    int radiotap_length = lr_buffer[2] | (lr_buffer[3] << 8);
    size_t message_length = lr_buffer[radiotap_length+7] | (lr_buffer[radiotap_length+8] << 8); // DB_v2
    // get the payload
    memcpy(my_payload, lr_buffer+(radiotap_length + DB_RAW_V2_HEADER_LENGTH), message_length);
}

...

// Sending messages (direct write to send buffer - good for big payloads - uses lr_socket) -----
uint8_t seq_number = 0;
// Init transmission buffer
struct data_uni *data_uni_to_drone = (struct data_uni *)
            (monitor_framebuffer + RADIOTAP_LENGTH + DB_RAW_V2_HEADER_LENGTH);
memcpy(data_uni_to_drone->bytes, my_payload, l);
// Send the data to port 6 using the high performance function (no additional memcpy)
send_packet_hp(0x06, (u_int16_t) l, update_seq_num(&seq_number));

// Sending messages (straight forward - uses lr_socket) -----
send_packet(my_payload, 0x06, (u_int16_t) message_length, update_seq_num(&seq_number));

...

close(lr_socket);
close(lr_socket_recv_only);
``` 

## Example: Read/Write info from/to other modules
A lot of the DroneBridge modules create shared memory segments where they place data that might be usefull to other applications.

The control module e.g. writes the RC values to the shared memory from where other modules can access that information. The OSD also reads a lot of information from the shared memory. The C lib gives you some simple functions to access the memory.

```C
#include "../common/shared_memory.h"

// open wbc rc shared memory to push rc rssi etc. to wbc OSD
wifibroadcast_rx_status_t_rc *wbc_rc_status = wbc_rc_status_memory_open();
// open db rc shared memory
db_rc_values *rc_values = db_rc_values_memory_open();
// open db rc overwrite shared memory
db_rc_overwrite_values *rc_overwrite_values = db_rc_overwrite_values_memory_open();
// open wbc rx status shared memory
wifibroadcast_rx_status_t *wbc_rx_status = wbc_status_memory_open();
// open wbc air sys status shared memory - gets read by OSD
wifibroadcast_rx_status_t_sysair *wbc_sys_air_status = wbc_sysair_status_memory_open();
```

## Example: Get smartphone IP
The IP Checker modules write the IP of the desired destination device to a shared memory segemnt. That way unidirectional UDP streams can be addressed correctly.

```C
#include "../common/db_get_ip.h"

shID = init_shared_memory_ip();
struct sockaddr_in remoteServAddr;
remoteServAddr.sin_family = AF_INET;
remoteServAddr.sin_port = htons(app_port_status);
remoteServAddr.sin_addr.s_addr = inet_addr(get_ip_from_ipchecker(shID));
```

**The common lib also includes the latest MAVLink v2 libs.**

**For more examples take a look at the code for the `control`, `status`, `proxy` or `telemetry` module. They should be very easy to understand.**