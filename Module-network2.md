Module network2
================

This module is based on the original network module of micropython, but provides more functionality, such as WPS, monitoring and some requirements for modbus. 

Expamles
---------

WPS
____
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

Monitoring
__________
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
    write_to_file(4, 2)                             # mainor version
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
# is nessesary!


time.sleep(5)
w.stop_sniffer()
for x in l:
    write_pcap_packet(x)
f.close()

print(os.listdir())
```




