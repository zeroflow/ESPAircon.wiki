# Intro

Thanks for reading this.

This wiki page will describe most of the steps taken for reverse engineering the infrared codes of my DeLonghi PAC N81 airconditioning unit.

While the unit was easily controllable via infrared, it lacked the option to turn it on from the internet.

# Basic Observations about the IR Protocol

![Remote](http://www.klimaanlagetest.com/wp-content/uploads/2014/03/DeLonghi-PAC-N-81-Mobiles-Klimageraet-mit-Fernbedienung-209x300.jpg)

First it is noticeable that the remote has its own display - this means that either the unit sends back its settings once changed or that the remote has its own settings.

Changing the values on the remote and on the unit revealed that all settings entered on the remote get sent to the unit but not the other way. So even if you cover the transmitter for one button press, the change will be sent in the next packet too. E.g. you set the temperature to 24°C, cover the sensor, set to 23°, uncover it and set to 22°C - after that, the unit will be set to 22°C.

**Observation / Assumption:** Each IR-Packet sends the whole configuration

# Decoding the IR Packet

## Hardware

First we need to check if the remote speaks a known IR protocol (Sony, Panasonic, ...)

To do this, we whip out an Arduino, connect a IR receiver and load the IRRecvDump from https://github.com/z3t0/Arduino-IRremote

When pointing the remote to the sensor and pressing any button, we get the following infomation from the serial terminal.

    Decoded NEC:
    12181140 (32 bits)

**Observation:** The remote sends in NEC format, 32 bits of data

This is great news since the NEC protocol is widely supported and we only have to find out the structure of the 32bit value instead of also analyzing the protocol used.

## Getting the first bits: On/Off

This step will be the easiest part. Simply pointing the remote to the arduino and switching on/off multiple times, the packets yield the following data.

    12181140
    12181040
    12181140
    12181040

Comparing the 2 codes, it becomes obvious that on/off toggles one bit.

I use the notation as in RFCs where bits in network protocols are shown to give a picture of the currently known fields.

    +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
    |                                               |
    +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
    |                    |ON|                       |
    +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+

