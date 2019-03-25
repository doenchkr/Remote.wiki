In doing research into the various IR transmission protocols, the most common ones I came across were Sony, Matsushita, NEC, and RC5. The most frequently used for Arduino programming is NEC. Unlike most protocols, NEC decodes the binary data into a modulated signal, as opposed to HIGH and LOW pulses.

When any button is pressed on the remote control, the [code](https://github.com/doenchkr/Remote/blob/master/Initial%20Code) will output a HEX code onto the serial monitor. This code utilizes the IRremote library, which can be found online. From these outputs, we can code the receiver to take these values and obtain an action done by the arduino. 

<img src="http://www.circuitbasics.com/wp-content/uploads/2017/05/Arduino-IR-Remote-Receiver-Finding-Remote-HEX-Codes.png" width="300" height="350" />

[This site](http://www.circuitbasics.com/arduino-ir-remote-receiver-tutorial/) gives a few examples based off of the HX1838 IR receiver and remote set, allows you to [turn on an LED](https://github.com/doenchkr/Remote/blob/master/LED%20on)

<img src="http://www.circuitbasics.com/wp-content/uploads/2017/05/Arduino-IR-Remote-Receiver-Controlling-LEDs-with-the-IR-Remote.png" width="200" height="100" />