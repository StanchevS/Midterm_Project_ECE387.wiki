# **Arduino**
The platform on which this project is built is Arduino Uno R3. This board uses ATmega328 microcontroller. It has 14 digital input/output pins, 6 of which can be used for PWM. Also, according to its data sheet, it has 6 analog inputs and a 16 MHz ceramic resonator. It provides a USB to serial connection through which the board is more easily programmed and operated.
 
Useful data characteristics: 
* Operating Voltage - 5V;
* Input Voltage – 7-12V;
* DC Current per I/O Pin 40 mA; 
* DC Current for 3.3V Pin 50 mA;
* Flash Memory 32 KB (ATmega328) of which 0.5 KB used by bootloader;
* SRAM 2 KB (ATmega328);
* EEPROM 1 KB (ATmega328);
* Clock Speed 16 MHz;

The board offers basic capabilities that are perfect for beginners in electronic circuits hardware in terms of in/out interface. What makes the Arduino stand out from the other platforms is the built-in ability to program the pins for enhanced communication. For example, digital pins 0 and 1 can be used for serial communication between two Arduino boards. Also, pins 10 through 13 could be used for SPI communication using the built-in SPI library. The board also supports TWI (I2C) protocol communication through its analog pins 4 and 5, also using a built-in, Wire library. The functionality of the board comes from the extensive library support that makes the use of the board more efficient. The limited IO on the board force most users to plan accordingly their projects. In this project, the Arduino needs to be paired with a RF chip to acquire wireless capabilities. The chip that was chosen is nRF24LO1.

# **nRF24LO1**
The wireless transceiver modules provide long range up to 800 m, in open space, fast data rates between 250Kbps and 2 Mbps and operate at a low Voltage of 1.9-3.6V. While the radio operates at 3.3V, all the pins tolerate 5V, which makes it convenient to connect straight to the Arduino pins with no voltage regulator needed. These modules operate in the 2.4 GHz band like most WIFI routers for personal use. One of the advantages of these modules is that they can operate over 125 communication channels. This means that these modules can create 125 independent working modems and have up to six pipes or addresses per channel (up to six other devices to communicate simultaneously on each channel). The table below provides the nRF24LO1 pin configuration and its corresponding Arduino pin pairs:

     
 # nRF24LO1-to-Arduino Pin Layout
1. VCC	                        -3.3V
1. GND	                        -GND
1. CSN (Chip Select)	        -Pin 8
1. CE(Chip Enable)	        -Pin 7
1. CLK(Clock)	                -Pin 13
1. MOSI (“Master Out Slave In”)	-Pin 11
1. MISO (“Master In Slave Out”)	-Pin 12
1. IRQ (Interrupt Pin) Active low	   /

 

# Power
The power output of the RF module has direct impact on the communication range. There is power amplifier control table for reference. In TX mode there are four programmable steps.
 
The power of a signal is what plays a major role of how far a signal can reach before it dissipates. Typically, a signal is amplified before it is transmitted. The amplification means that the amplitude of the signal is increased. The increase of amplitude increases the power of the signal. Power for all practical purposes is measured in dBm (decibels as reference to 1mW). This is a good measurement for power because when dealing with high frequency signals the voltage and current become irrelevant as measurement. Power, at the same time, is more consistent and less prone to fast changes that voltage and current undergo. 
Transmit Bit Rate
According to the data sheet, the transfer bit rates at which the radio operates are 250Kbps, 1Mbps and 2Mbps. These numbers explain how fast the internal oscillator of the radio can encode the information stream. For example, if information is sent with 250Kbps rate, this means that the oscillator can switch between f_s+∆f  and f_s-∆f, where f_s-is some signal frequency around (2.4GHz); ∆f-is the frequency of the oscillator switching 250,000 times per second on and off. The bit rate is a measure of how much information can be encoded in the original signal to be transferred. Naturally the bit rate can not be larger than the frequency of the signal itself. The bit rate has no bearing on transmission distance.
LED X4
PB X4 (push buttons for switching)
10KΩ X4
330Ω X4
