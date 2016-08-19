# Intro

Thanks for reading this.

This wiki page will describe most of the steps taken for reverse engineering the infrared codes of my DeLonghi PAC N81 airconditioning unit.

While the unit was easily controllable via infrared, it lacked the option to turn it on from the internet.

# Basic Observations about the IR Protocol

![Remote](http://www.klimaanlagetest.com/wp-content/uploads/2014/03/DeLonghi-PAC-N-81-Mobiles-Klimageraet-mit-Fernbedienung-209x300.jpg)

First it is noticeable that the remote has its own display - this means that either the unit sends back its settings once changed or that the remote has its own settings.

Changing the values on the remote and on the unit revealed that all settings entered on the remote get sent to the unit but not the other way. So even if you cover the transmitter for one button press, the change will be sent in the next packet too. E.g. you set the temperature to 24°C, cover the sensor, set to 23°, uncover it and set to 22°C - after that, the unit will be set to 22°C.

**Observation / Assumption:** Each IR-Packet sends the whole configuration

