# Methods for RTU- or TCP Slave

## Register Area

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

