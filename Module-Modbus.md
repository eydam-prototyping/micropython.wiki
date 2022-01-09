# Methods for RTU- or TCP Slave

## Register Area
Prepare Registers. At first, slave has to be initialized.

```python
ra = modbus.Register_Area(    # allocate memory for register area
    modbus.AREA_HOLDING,      # type of area (AREA_HOLDING, AREA_INPUT, AREA_COIL, AREA_DISCRETE)
    1,                        # start offset
    100)                      # size in bytes

ra.read(                      # read raw bytes, returns bytearray
    0,                        # start offset inside of area
    2)                        # number of bytes to read

ra.write(                     # write raw bytes
    0,                        # start offset inside of area
    2,                        # number of bytes to write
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
```

## RTU Slave

```python
s = modbus.Serial_Slave(      # Create a Serial Slave
    slave_address,            # int
    uart_port,                # int
    baudrate=9600,            # int
    parity=PARITY_NONE,       # PARITY_EVEN, PARITY_ODD
    tx=12,                    # int, tx pin
    rx=13,                    # int, rx pin
    rts=32,                   # int, rts pin
    serial_mode=SERIAL_MODE_RTU # SERIAL_MODE_ASCII

# define Register Areas

s.run()                       # start slave
```

## Example

```python
>>> import modbus
>>> import ubinascii
>>> s = modbus.Serial_Slave(1,2,9600)                                # Slave, addr=1, uart_port=2, baudrate=9600
>>> a_holding_1 = modbus.Register_Area(modbus.AREA_HOLDING,1,100)    # Holding Area, start at register address 1, 100 bytes length (=50 registers)
>>> a_holding_2 = modbus.Register_Area(modbus.AREA_HOLDING,200,100)  # 2. Holding area is allowed
>>> a_input_1 = modbus.Register_Area(modbus.AREA_INPUT,1,100)        # Input Area
>>> a_coil_1 = modbus.Register_Area(modbus.AREA_COIL,1,100)          # Coil Area
>>> a_discrete_1 = modbus.Register_Area(modbus.AREA_DISCRETE,1,100)  # Discrete Area
>>> s.run()

# Master:   read holding registers, start=1, number=3            (01 03 00 01 00 03 54 0B)
# Slave:    response                                             (01 03 06 00 00 00 00 00 00 21 75)

# Master:   write multiple registers, start=1, number=3          (01 10 00 01 00 03 06 12 34 56 78 AB CD 2A C7)
# Slave:    acknowledge                                          (01 10 00 01 00 03 D1 C8)

>>> ubinascii.hexlify(a_holding_1.read(0,6)).decode("utf-8")
'34127856cdab'    # notice the byte order

>>> a_holding_1.get_registers(1,3)
[4660, 22136, 43981]  # = [0x1234, 0x5678, 0xABCD]

>>> a_holding_1.set_registers(2,[0])

# Master:   read holding registers, start=1, number=3            (01 03 00 01 00 03 54 0B)
# Slave:    response                                             (01 03 06 12 34 00 00 AB CD 2D 66)
```