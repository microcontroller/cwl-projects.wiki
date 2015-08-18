The goal of this project is to replicate the CWL Notduino target on a breadboard. I originally thought that I'd be able to take an off-the-shelf Arduino and hook it up to the CWL to run some attacks. Not so. The CWL really likes to provide its own clock signal, and if it can't provide the clock then it at least wants a copy of the clock. This allows it to sync measurements to clock pulses, and so dramatically reduce noise in measurements, as well as reducing the speed of the sampling clock required to recover a good signal. Unfortunately, the Arduinos and clones that I've seen make it very difficult to either provide clock as an external signal or export clock off the board.

Fortunately, an Arduino is simply an ATMega chip with a little circuitry around it. We can therefore achieve the same effect on a breadboard with not too much effort. From there, it's only a small step to building custom target breadboards for other chips.

To route various signals onto the breadboard, I constructed a [veroboard 20 pin connector](veroboard-20-pin-connector). To pull measurements off the breadboard, I constructed a [veroboard SMA connector](veroboard-SMA-connector). In each case, I could just as easily have used simple M-F jumper cables, but it's much more convenient to have a custom connector.

With those in hand, and the [pinout](http://jobs.arduinoexperts.com/wp-content/uploads/2013/03/atmega328w.png) from the ATMega328P, and the pinout for the ChipWhisperer's [20 pin IO connector](http://www.newae.com/sidechannel/cwdocs/hwcapturerev2.html#i-o-connections).

That was all very well, and gave me programming access for the chip, and serial communications to/from the chip. But measurements were very noisy, even with the first attempt at a veroboard SMA connector. So I took a multimeter to the notduino and discovered that not all 3V3 pins on the notduino are the same. There are two 51 ohm resistors isolating the measured pin from other 3V3 levels. My first attempt at the SMA connector combined these into a single 100Ω resistor, and while the attack did complete, I had to use a much larger number of traces than with the original notduino target. I had already run out of 51Ω resistors so instead I used 47Ω resistors. With those in place, and a simpler SMA breadboard adapter, I can do the basic AES attack on this board in exactly the same way as on the notduino target.

Breadboard circuit diagram:
![Breadboard circuit diagram](images/breadboard-notduino-diagram.png)
The assembled breadboard:
![The assembled breadboard](images/breadboard-notduino-assembled.png)

