## Assembly Manual
![IMG_2642](https://github.com/user-attachments/assets/83270f09-ead6-46a8-b6eb-a47d250a57e4)

**This page documents the detailed assembly notes for building the AVI ASCII Keyboard II Rev D board**. 

## Notes

The AVI ASCII keyboard II is an updated reproduction of the Netronics ASCII Keyboard II that faithfully reproduces the features of the original ASCII Keyboard II with modern key switches and PCB layout. The board uses the original KR2376 keyboard encoder chip with standard through hole parts and cherry style keyswitches. The board can be built with the power supply circuit that derives +5 volts, Ground and -12 volts from an 8 volt AC supply (for example a doorbell power transformer). Alternatively, power for the keyboard can be provided from the ELF II computer it is connected to and the power supply components can be left unpopulated.   

### Gerber files
Download the [zipped archive of Gerber Files](https://github.com/awasson/AVI-ELF-II/blob/main/gerbers/ASCII-KEYBOARD/Gerbers.zip) to produce your AVI ASCII Keyboard II Rev D board. You can send this zipped archive to most PC Board Fabricators to have a set of boards created at a reasonable cost.

### Bill of Materials (BOM)
Download the [Bill of materials here](https://github.com/awasson/AVI-ELF-II/blob/main/notes/ASCII-KEYBOARD/Netronics-ASCII-Keyboard-BOM.xlsx).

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
