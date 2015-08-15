When attaching the ChipWhisperer or ChipWhisperer-Lite to a board, we need to get nice clean signals to the ADC. The best way to do this is to use the provided coaxial cable terminated by SMA connectors to get as close to the target as possible. However, these don't attach to a breadboard. Well, just like with the [20 pin connector](veroboard-20-pin-connector) we're going to use phenolic veroboard to make things easier.

![First attempt components](images/veroboard-sma-connector-components.png)

To keep the SMA connector firmly supported, you'll need a 4-strip piece of veroboard, with strips at least 3 holes long. Note that the SMA connector is 4 strips wide, but you can align it so that one strip is empty while the others are connected: ground, center, disconnected, ground. My first attempt at an adapter contained a 100Ω resistor between the center pin of the SMA connector and the 3V3 pin exiting the adapter. I then put a 1x4 right-angle header pin strip, and cut off every other pin. It looked like this:
![First attempt](images/veroboard-sma-connector-first-attempt.png)

However, the measurements I got back from this were a little noisy, so I went back to the drawing board (specifically, my multimeter) to discover that the measurement should be directly between VCC and ground of the chip being measured, and any resistors should be placed between that chip and other components. This made the second version much simpler.

![Second attempt](images/veroboard-sma-connector-second-attempt.png)
