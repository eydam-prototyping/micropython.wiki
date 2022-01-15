# Methods for RTU- and TCP Slave

## Register Area
Prepare Registers. At first, slave has to be initialized.

```python
ra = modbus.Register_Area(    # allocate memory for register area
    modbus.HOLDING,           # type of area (HOLDING, INPUT, COIL, DISCRETE)
    1,                        # start offset
    100)                      # size in registers

ra.read(                      # read raw bytes, returns bytearray
    0,                        # start register
    2)                        # number of registers to read

ra.write(                     # write raw bytes
    0,                        # start register
    1,                        # number of registers to write
    bytearray([0xaa, 0xbb]))  # bytes

ra.get_registers(             # read register, returns list of integer
  1,                          # start register
  2)                          # number of registers

ra.set_registers(             # write register
  1,                          # start register
  [2])                        # list of integers that will be written to registers

ra.get_bits(                  # read bits, returns list of boolean
  1,                          # start bit
  2)                          # number of bits

ra.set_bits(                  # write bits
  1,                          # start register
  [True, False])              # list of booleans that will be written to registers

ra.read_num(                  # read a register (or more) and interpret it as the given type
  1,                          # start register
  modbus.TYPE_FLOAT)          # Type

ra.write_num(                 # write a register (or more) as the given type
  1,                          # start register
  modbus.TYPE_FLOAT,          # Type
  1.5)                        # Value, must fit to the given type

ra.read_txt(                  # read a register (or more) and interpret it as text
  1,                          # start register
  10)                         # length in registers (=0.5*length in bytes)

ra.write_txt(                 # write a register (or more) as text
  1,                          # start register
  "test")                     # value
```

## RTU Slave

```python
s = modbus.Serial_Slave(            # Create a Serial Slave
    slave_address,                  # int
    uart_port,                      # int
    baudrate=9600,                  # int
    parity=PARITY_NONE,             # PARITY_EVEN, PARITY_ODD
    tx=12,                          # int, tx pin
    rx=13,                          # int, rx pin
    rts=32,                         # int, rts pin
    serial_mode=SERIAL_MODE_RTU)    # SERIAL_MODE_ASCII

# define Register Areas

s.run()                             # start slave
```

## Example RTU Slave

```python
>>> import modbus
>>> import ubinascii
>>> s = modbus.Serial_Slave(1,2,9600)                                # Slave, addr=1, uart_port=2, baudrate=9600
>>> a_holding_1 = modbus.Register_Area(modbus.HOLDING,1,100)         # Holding Area, start at register address 1, 100 bytes length (=50 registers)
>>> a_holding_2 = modbus.Register_Area(modbus.HOLDING,200,100)       # 2. Holding area is allowed
>>> a_input_1 = modbus.Register_Area(modbus.INPUT,1,100)             # Input Area
>>> a_coil_1 = modbus.Register_Area(modbus.COIL,1,100)               # Coil Area
>>> a_discrete_1 = modbus.Register_Area(modbus.DISCRETE,1,100)       # Discrete Area
>>> s.run()

# Master:   read holding registers, start=1, number=3            (01 03 00 01 00 03 54 0B)
# Slave:    response                                             (01 03 06 00 00 00 00 00 00 21 75)

# Master:   write multiple registers, start=1, number=3          (01 10 00 01 00 03 06 12 34 56 78 AB CD 2A C7)
# Slave:    acknowledge                                          (01 10 00 01 00 03 D1 C8)

>>> ubinascii.hexlify(a_holding_1.read(1,3)).decode("utf-8")
'34127856cdab'    # notice the byte order

>>> a_holding_1.get_registers(1,3)
[4660, 22136, 43981]  # = [0x1234, 0x5678, 0xABCD]

>>> a_holding_1.set_registers(2,[0])

# Master:   read holding registers, start=1, number=3            (01 03 00 01 00 03 54 0B)
# Slave:    response                                             (01 03 06 12 34 00 00 AB CD 2D 66)
```

## TCP Slave

The `network2` module is required for this to work.

```python
s = modbus.TCP_Slave(               # Create a TCP Slave
    port,                           # int
    network_interface)              # see example

# define Register Areas

s.run()                             # start slave
```

## Example TCP Slave

```python
>>> import network2
>>> import modbus
>>> import ubinascii
>>> 
>>> w = network2.Wifi()
>>> w.active(True)
>>> w.connect("SSID", "Password")
>>> print(w.connected)
True
>>> print(w.ip_addr)
192.168.178.76
>>> 
>>> s = modbus.TCP_Slave(502, w)
>>> a_holding_1 = modbus.Register_Area(modbus.HOLDING,1,100)
>>> a_holding_2 = modbus.Register_Area(modbus.HOLDING,200,100)
>>> a_input_1 = modbus.Register_Area(modbus.INPUT,1,100)
>>> a_coil_1 = modbus.Register_Area(modbus.COIL,1,100)
>>> a_discrete_1 = modbus.Register_Area(modbus.DISCRETE,1,100)
>>> s.run()

# Master:   read holding registers, start=1, number=3            (00 01 00 00 00 06 01 03 00 01 00 03)
# Slave:    response                                             (00 01 00 00 00 09 01 03 06 00 00 00 00 00 00)

# Master:   write multiple registers, start=1, number=3          (00 02 00 00 00 0D 01 10 00 01 00 03 12 34 56 78 AB CD)
# Slave:    acknowledge                                          (00 02 00 00 00 06 01 10 00 01 00 03)

>>> ubinascii.hexlify(a_holding_1.read(0,6)).decode("utf-8")
'34127856cdab'    # notice the byte order

>>> a_holding_1.get_registers(1,3)
[4660, 22136, 43981]  # = [0x1234, 0x5678, 0xABCD]

>>> a_holding_1.set_registers(2,[0])

# Master:   read holding registers, start=1, number=3            (00 03 00 00 00 06 01 03 00 01 00 03)
# Slave:    response                                             (00 03 00 00 00 09 01 03 06 12 34 00 00 AB CD)
```

# Methods for RTU- and TCP Master

## Parameter Descriptor
This is from the freemodbus-lib, so I am not completely sure, what every parameter does. They are just passed to freemodbus.
Only reading is currently supported.

```python
pd = modbus.Parameter_Descriptor(          # Create Parameter Descriptor
    "U",                                   # str, key, must be unique
    "V",                                   # str, unit
    1,                                     # int, slave address
    modbus.HOLDING,                        # int, type
    305,                                   # int, start address
    1,                                     # number of registers
    modbus.TYPE_U8)                        # int, data type (not sure... in the example below the real data type is U16, but you have to use U8...)

pd.read()                                  # read the register

pd.write(123)                              # write the register, value can be a number or text
```

## Modbus RTU-Master

```python
m = modbus.Serial_Master(
    uart_port,                      # int
    baudrate=9600,                  # int
    parity=PARITY_NONE,             # PARITY_EVEN, PARITY_ODD
    tx=12,                          # int, tx pin
    rx=13,                          # int, rx pin
    rts=32,                         # int, rts pin
    serial_mode=SERIAL_MODE_RTU)    # SERIAL_MODE_ASCII

m.run()                             # start
```

## Example RTU Master

I tested this with an ORNO WE-514 power meter:

```python
>>> import modbus
>>> m = modbus.Serial_Master(2, 9600, modbus.PARITY_EVEN)
>>> u = modbus.Parameter_Descriptor("U", "V", 1, modbus.HOLDING, 305, 1, modbus.TYPE_U8)
>>> m.run()
>>> u.read()
>>> 23378
>>> voltage = u.read()/100
```

## TCP Master

The `network2` module is required for this to work.

```python
s = modbus.TCP_Master(              # Create a TCP Slave
    ip,                             # str
    port,                           # int
    network_interface)              # see example

# define Register Areas

s.run()                             # start slave
```

## Example TCP Master

```python
>>> import network2
>>> import modbus
>>> import ubinascii
>>> 
>>> w = network2.Wifi()
>>> w.active(True)
>>> w.connect("SSID", "Password")
>>> print(w.connected)
True
>>> print(w.ip_addr)
192.168.178.75
>>> 
>>> s = modbus.TCP_Master("192.168.178.76", 502, w)
>>> params = [
>>>     modbus.Parameter_Descriptor("P1", "", 1, modbus.HOLDING, 1, 1, modbus.TYPE_U8),
>>>     modbus.Parameter_Descriptor("P2", "", 1, modbus.HOLDING, 2, 1, modbus.TYPE_U16),
>>>     modbus.Parameter_Descriptor("P3", "", 1, modbus.HOLDING, 3, 2, modbus.TYPE_U32),
>>>     modbus.Parameter_Descriptor("P4", "", 1, modbus.HOLDING, 5, 2, modbus.TYPE_FLOAT),
>>>     modbus.Parameter_Descriptor("P5", "", 1, modbus.HOLDING, 7, 10, modbus.TYPE_ASCII),
>>> ]
>>> m.run()
>>> 
>>> params[0].read()
>>> 13
>>> params[0].write(15)
>>> params[0].read()
>>> 15
```

