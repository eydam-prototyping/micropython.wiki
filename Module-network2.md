
This module is based on the original network module of micropython, but provides more functionality, such as WPS, monitoring and some requirements for modbus. 

# Expamles

## WPS

Currently, only the push button method (PBC) works and you have to start WPS at first at your router and then start it on the ESP32 (at least with my FritzBox). 

```python
import network2
import time

w = network2.Wifi(network2.WIFI_MODE_STA)
w.active(True)

print("start WPS on router")
for i in range(11):
    print(10-i)
    time.sleep(1)
    
print("starting WPS")
w.start_wps()

while w.wps_probing:
    time.sleep(1)
    print(".")

print("WPS finished")

# after we received SSID and password we have to connect to ap
time.sleep(10)

if w.connected:
    print("WPS succsessful")
else:
    print("WPS failed")

print(w.ssid)
print(w.password)
```

## Monitoring

This feature is based on [this example from ESP-IDF](https://github.com/espressif/esp-idf/tree/v4.3/examples/wifi/simple_sniffer).

You can create pcap-files that can be read with Wireshark.

```python
import network2
import time
import os

w = network2.Wifi(network2.WIFI_MODE_NULL)
w.active(True)
l = []

f = open("test.pcap", "wb")

def write_pcap_header():
    f.write(bytearray([0xD4, 0xC3, 0xB2, 0xA1]))    # pcap magic number
    write_to_file(2, 2)                             # major version
    write_to_file(4, 2)                             # minor version
    write_to_file(0, 4)                             # reserved
    write_to_file(0, 4)                             # reserved
    write_to_file(1024, 4)                          # snap len
    write_to_file(105, 4)                           # link type 

def write_to_file(num, length):
    b = bytearray([0]*length)
    i = 0
    while i < length:
        b[i] = (num>>(i*8))&0xFF
        i += 1
    f.write(b)

def write_pcap_packet(packet):
    seconds = packet[0]//1000000
    microseconds = packet[0]%1000000
    data = packet[1]
    length = len(data)
    write_to_file(seconds, 4)
    write_to_file(microseconds, 4)
    write_to_file(length, 4)
    write_to_file(length, 4)
    f.write(data)

write_pcap_header()


w.start_sniffer(
    filter=network2.PROMIS_FILTER_MASK_MGMT, 
    channel=1, 
    handler=lambda x: l.append((x[0], bytearray(x[1])))     
    )                                                        
# you have to store the packets into a list, because writing to 
# file directly would be to slow and the bytes from the first packet 
# would be mixed with the second packet. Also copying the bytearray 
# is necessary!

# record 5s, then stop recording
time.sleep(5)
w.stop_sniffer()

# write recorded list to file
for x in l:
    write_pcap_packet(x)
f.close()

print(os.listdir())
```
### start_sniffer

Arguments:
  - filter, could be:
    - PROMIS_FILTER_MASK_ALL              (filter all packets)
    - PROMIS_FILTER_MASK_MGMT             (filter the packets with type of WIFI_PKT_MGMT)
    - PROMIS_FILTER_MASK_CTRL             (filter the packets with type of WIFI_PKT_CTRL)
    - PROMIS_FILTER_MASK_DATA             (filter the packets with type of WIFI_PKT_DATA)
    - PROMIS_FILTER_MASK_MISC             (filter the packets with type of WIFI_PKT_MISC)
    - PROMIS_FILTER_MASK_DATA_MPDU        (filter the MPDU which is a kind of WIFI_PKT_DATA)
    - PROMIS_FILTER_MASK_DATA_AMPDU       (filter the AMPDU which is a kind of WIFI_PKT_DATA)
    - PROMIS_FILTER_MASK_FCSFAIL          (filter the FCS failed packets, do not open it in general)
  
    - PROMIS_CTRL_FILTER_MASK_ALL         (filter all control packets)
    - PROMIS_CTRL_FILTER_MASK_WRAPPER     (filter the control packets with subtype of Control Wrapper)
    - PROMIS_CTRL_FILTER_MASK_BAR         (filter the control packets with subtype of Block Ack Request)
    - PROMIS_CTRL_FILTER_MASK_BA          (filter the control packets with subtype of Block Ack)
    - PROMIS_CTRL_FILTER_MASK_PSPOLL      (filter the control packets with subtype of PS-Poll)
    - PROMIS_CTRL_FILTER_MASK_RTS         (filter the control packets with subtype of RTS)
    - PROMIS_CTRL_FILTER_MASK_CTS         (filter the control packets with subtype of CTS)
    - PROMIS_CTRL_FILTER_MASK_ACK         (filter the control packets with subtype of ACK)
    - PROMIS_CTRL_FILTER_MASK_CFEND       (filter the control packets with subtype of CF-END)
    - PROMIS_CTRL_FILTER_MASK_CFENDACK    (filter the control packets with subtype of CF-END+CF-ACK)
  - channel: the Wifi-Channel (1-11)
  - handler: callback, whenever a packet is received. 
    - Argument: 2-Tuple, (int [time], bytearray [raw data])
    - bytearray is by reference. To store it permanently, you have to make a copy like in the example above.

