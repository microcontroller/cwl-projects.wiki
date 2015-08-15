Taking the ChipWhisperer's 2x10 connector and attaching it to a breadboard is not a trivial task. However, once we  make a breadboard adapter, it's a breeze, and it allows us to make sure that we don't accidentally plug the cable in the wrong way around.

Phenolic veroboard (aka stripboard) is still around, and it's pretty easy to cut and shape. There are plenty of guides online showing how to use it to make breadboard adapters of various kinds. And places like amazon and ebay sell relatively big boards, along with header pins and shrouded headers, all for very cheap. We only need a 12x6 hole piece to make a breadboard adapter like this:
![Breadboard adapter in breadboard](images/veroboard-20-pin-on-board.png)

Take a larger board and with a knife score the top and bottom until you have a nice groove on each side. Then place over the edge of a hard surface and crack the board. Now you can use wire snips or a similar cutting tool to trim it down to 12x6. Finally, score a line in the middle to cut the traces so you have two sets of 12 traces, each 3 holes long.

Note that you can make it 10x6 if you want - the extras at each end are for structural support rather than electrical connection, but 10x4 or 12x4 will be too small to house the shrouded header.

![Trimmed piece of veroboard](images/veroboard-trimmed-split.png)

Now that you have the veroboard, assemble the rest of the components:
![Breadboard adapter components](images/veroboard-20-pin-components.png)

In the male header pin strips, the pins stick out at the top of the plastic, and this part usually goes through and gets soldered. Here, you'll want to place the strips so that the plastic is on top of the non-metal side of the veroboard, so the extra sticking out is unnecessary. So put the pins in, flip it over and press down, and the pins should suddenly be a couple of mm longer.

With the board upside down, solder the 4 corner pins. Now that they're in place, you can add the shrouded header to the underside of the board, and solder all the rest of the pins. The result should look something like this:
![Soldered breadboard adapter](images/veroboard-20-pin-under.png)