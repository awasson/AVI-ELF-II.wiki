## Assembly Manual
<img src="https://github.com/awasson/AVI-ELF-II/blob/main/notes/TIL311-6DIGIT-DISPLAY/AVI%20ELF%20II%20TIL311%206-Digit%20Display%20Card.jpeg" alt="AVI ELF II TIL311 6-Digit Display Card" width="50%" />

**This page documents the detailed assembly notes for building the AVI ELF II TIL311 6-Digit Display Card daughter board**. 

## Notes

The AVI ELF II TIL311 6-Digit Display Card incorporates TIL311 dot matrix LED displays to add a 4 digit 16-bit address display to your AVI ELF II, in addition to 2 TIL311 data displays. The board uses 6 TIL311 LED dot matrix displays, 2 74HC244 non-inverting buffer/drivers, 1 74HC04 Hex Inverter and an LED for the Q-bit. If you choose to only populate the two data TIL311’s, only one 74HC244 (and no 74HC04) is required. This board is a slight departure from the period look of the AVI ELF II but it makes for a great companion board for the STG ELF2K for ELF II board. 

**A Note of Caution:** The 6 TIL311 displays on this card draw a lot of current. If you choose to add this card to your AVI ELF II, we highly recommend using the V7805-2000R, miniature DC-to-DC converter on your AVI ELF II main board instead of an LM7805 voltage regulator. The V7805-2000R has the capacity to produce 5 volts at 2 Amp and produces next to no heat; even when powering this 6 digit display board and expansion boards. If you choose to use a LM7805 on your ELF II main board with this card, do use an adequate heat sink and do not leave your ELF II running for long periods of time or unattended.

### Gerber files
Download the [zipped archive of Gerber Files](https://github.com/awasson/AVI-ELF-II/blob/main/gerbers/TIL311-6DIGIT-DISPLAY/gerbers.zip) to produce your AVI ELF II TIL311 6-Digit Display Card. You can send this zipped archive to most PC Board Fabricators to have a set of boards created at a reasonable cost.

### Bill of Materials (BOM)
In progress…

### Socket Your IC's
We suggest that all integrated circuits for your AVI ELF II TIL311 6-Digit Display Card are installed with high quality sockets. We have found that "cheap" turned pin machine sockets have failed us on more than one occasion. If you can't find affordable high quality machine sockets, then we suggest you rely on dual leaf sockets which are rarely known to fail.

## Board Assembly
### Start Small
The easiest way to build the AVI ELF II TIL311 6-Digit Display Card is to start small and move up. Begin your build with the smallest components and then start moving up to larger components. The entries below detail the order of component installation we have chosen for ease of construction. 

### 1 - Resistors
Our build methodology begins with installing the current limiting resistor for the Q-LED. Bend the leads on the resistor with with small needle nose pliers, then insert the resistor and tape it in place on the top of the board with masking tape to hold it in place while soldering and then remove the tape after the resistor is soldered in place. Solder as quickly as possible to avoid overheating and damaging the resistor.  

### 2 - Capacitors
The next smallest components to the resistors are the 3 0.1uf capacitors. Insert the capacitors into the board and in a similar fashion to the resistors, use masking tape to temporarily position the capacitors for soldering. Solder the capacitors as quickly as possible so as to avoid heat damage the the components. 

### 3 - IC Sockets
If you choose to socket the IC's, now is the time to install the IC sockets. Please take care to install your IC sockets and IC's according to the silkscreen markings on the PC board. 

### 4 - Q-LED
The next component is the Q-LED. Insert the Q-LED for installation taking care to make sure that it is oriented correctly. Typically, the negative lead of the LED is dignified by the flat side of the otherwise rounded lens and the negative lead is generally slightly shorter than the positive lead. Use tape to hold the LED in place and solder the pins as quickly as possible. LED’s are highly susceptible to heat and overheating an LED can shorten its lifespan or damage it. 

### 5 - Mounting Headers
The final pieces to install on this board are the four 16-pin headers that connect the AVI ELF II TIL311 6-Digit Display Card to the main board. In order to ensure proper alignment of the pins, we pushed the pin headers for the display board into the sockets on the main board and then placed the display board on the exposed pins and soldered them in place. 

### 6 - Testing and Checkout
<img src="https://github.com/awasson/AVI-ELF-II/blob/main/notes/TIL311-6DIGIT-DISPLAY/AVI%20ELF%20II%20TIL311%206-Digit%20Display%20Card.jpeg" alt="AVI ELF II TIL311 6-Digit Display Card" width="50%" />

After you have finished assembling the AVI ELF II TIL311 6-Digit Display Card, check your connections under a magnifying lens for cold solder joints and bridges. Once you are satisfied that the board has no flaws, insert the IC’s and insert the board on your AVI ELF II using the four 16-pin headers and sockets. This card draws a great deal of current. We recommend removing the existing LED data displays from the main board when using this display. 

