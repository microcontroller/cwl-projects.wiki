The goal of this project is to replicate the CWL Notduino target on a breadboard. I originally thought that I'd be able to take an off-the-shelf Arduino and hook it up to the CWL to run some attacks. Not so. The CWL really likes to provide its own clock signal, and if it can't provide the clock then it at least wants a copy of the clock. This allows it to sync measurements to clock pulses, and so dramatically reduce noise in measurements, as well as reducing the speed of the sampling clock required to recover a good signal. Unfortunately, the Arduinos and clones that I've seen make it very difficult to either provide clock as an external signal or export clock off the board.

Fortunately, an Arduino is simply an ATMega chip with a little circuitry around it. We can therefore achieve the same effect on a breadboard with not too much effort.

To route various signals onto the breadboard, I constructed a [veroboard 20 pin connector](veroboard-20-pin-connector). To pull measurements off the breadboard, I constructed a [veroboard SMA connector](veroboard-SMA-connector).

The assembled breadboard:
![The assembled breadboard](images/breadboard-notduino-assembled.png)
[...](images/breadboard-notduino-assembled.png)
[....](https://raw.githubusercontent.com/wiki/microcontroller/cwl-projects/images/breadboard-notduino-assembled.png)
