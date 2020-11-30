
## Hardware
Please find the datasheet of the TLE5012B [here](https://www.infineon.com/dgdl/Infineon-TLE5012B_Exxxx-DS-v02_01-EN.pdf?fileId=db3a304334fac4c601350f31c43c433f). It depends on the evaluation board which you are using or the respective configuration of the sensor on your PCB which communication protocol as well as addresses you need to use for communicating with the sensor. This library only works with the SPI compatible Synchronous Serial Communication (SSC) interface of the TLE5012B.

### Sens2Go
The Infineon TLE5012B Sens2Go evaluation kit use 3-wire SPI on board, so MISO/MOSI pin 0 and 1 are short. Here the Sensor PCB is
breakable from the XMC2Go part. If you do so, than you can attache the Sensor PCB to any SPI interface but still only as a 3-wire SPI.
The left over XMC2Go can also used for any other project but also has only a 3-wire SPI on board, otherwise it is identical to the XMC2Go.

### XMC1100 Boot Kit
Use the 5V instead of the 3.3V connector for proper SPI connection due to the attached LED to the SCK pin.

### XMC4700 Relax Kit
The Infineon XMC4700 Relax Kit has up to five different SPI channels, whereas the default SPI is in the arduino header at its
default position, SPI3 and SPI4 are already in use, so that at the end three SPIs can be used. On the XMC4700 Relax Kit the sensor
can run with 3.3V or 5V (depending on the board version)

### Arduino/Genuino UNO
Due to very limited memory this both microcontroller can not run all examples. In that case an error message appears.

### Bulk Sensor
To connect the 3-wire SSC interface to an Arduino with a 4-wire SPI interface you will need a resistor with a value between 3.3k Ohm and 10k Ohm.
Connect the resistor between DATA and MOSI (pin 11 on an UNO). If you are connecting multiple sensors they can all share one DATA line and one resistor.
The Sensor2Go evaluation board uses 3-wire SSC, so no resistor is needed between MISO and MOSI.

| TLE5012B Pin | Sensor2Go Pin | Pin Function | Arduino Pin | Function | 
|:------------:|---------------|--------------|:-----------:|----------|
|       2      | 3 / P0.8      | SCK          |      13     | SCK      |
|       3      | 4 / P0.9      | CSQ          |      10     | SS       |
|       4      | 2 / P0.7      | DATA         |      12     | MISO     | 
|              | no resistor   | resistor     |      11     | MOSI     |
|       6      | 14 /3.3V      | Vdd          |  3.3V or 5V | Power    |
|       7      | 15            | GND          |     GND     | Ground   |

### Variants
The TLE5012 sensor comes in various Interface variants but the SSC interface is always possible.
See the documentation which options and settings are available for each interface and for the
Sensor2Go kit see the checkmark at the back of the package. If you don't know which sensor setup
you have use the examples/Read_Sensor_Type/Read_Sensor_Type.ino or the  examples/Read_Sensor_Registers/Read_Sensor_Registers.ino
scetch to check.
* TLE5012B E1000 automotive predefined variant with SSC & IIF communication protocols
* TLE5012B E5000 automotive predefined variant with SSC & PWM communication protocols
* TLE5012B E9000 automotive predefined variant with SSC & SPC communication protocols
* TLI5012B E1000 industrial predefined variant with SSC & IIF communication protocols

