# Background

For PC-Arduino communications, a basic serial protocol was established for fast and efficient communication of data. Any changes here must be made in both the Arduino side software and PC side software. For octave scripts, the common, tested serial functions are in \RoboSim\Octave\SerialUtils

# Arduino Serial Configuration

For proper behavior, the Arduino requires the serial port be set to 115200 baud, 8 data bits, 1 stop bit, and no parity. Having a timeout is also a good idea (length is application-specific)

# Packet Definition
## Arduino->Plant Packet Definition:
| byte | Description | Units | Conversion |
| - | ---------------------- | --- | ------------ |
| 0 | start of packet marker | N/A |  always '~' |
| 1 | bit-packed digital inputs | N/A | N/A |
| 2 | motor 1 voltage | signed int8 | 0.09375 V/bit (-12 to 12 V range) |
| 3 | motor 2 voltage | signed int8 | 0.09375 V/bit |
| 4 | motor 3 voltage | signed int8 | 0.09375 V/bit |
| 5 | motor 4 voltage | signed int8 | 0.09375 V/bit |
| 6 | motor 5 voltage | signed int8 | 0.09375 V/bit |
| 7 | motor 6 voltage | signed int8 | 0.09375 V/bit |

0'th byte is rxed first, nth byte is rxed last.

# Timing Considerations 