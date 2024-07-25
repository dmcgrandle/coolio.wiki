Harry is a Raspberry Pi 4B+ running the 64bit lite version of Raspbian OS (without a desktop).

Here is Harry (on the left) connected to the protoboard which connects fans and temperature sensors:

![Harry with connections](https://github.com/user-attachments/assets/6bbacf22-d30f-4427-8aea-eb6ddaa945a6)

Here is the protoboard in detail:

![ProtoBoard v0 2](https://github.com/user-attachments/assets/546dfcd8-b792-4677-bb66-9811a41663bb)

Under the protoboard are all the wires connecting, as well as resistors, diodes, etc.  Here is the circuit diagram I came up with for the PWM fan switches for example, showing how I turn the fans on and off with a switch.  I did this since fans can't typically be turned all the way off with PWM alone, they just go down to about a 20% duty cycle or so.

![Fan circuit diagram](https://github.com/user-attachments/assets/09eec016-20df-46a4-9048-5ea322f5a844)

I used the IRLZ34NPBF logic level MOSFETs as fan switches since they work very nicely with the 3.3v logic levels of the Pi output pins.  Eventually I may want to opt for using a Pi breakout board with a flat cable from the Pi pins to my protoboard to be cleaner, but this is a first go at it.

