## Assembly Manual
![AVI ASCII Keyboard Rev D](https://github.com/awasson/AVI-ELF-II/blob/main/notes/ASCII-KEYBOARD/IMG_3334.jpeg)

**This page documents the detailed assembly notes for building the AVI ASCII Keyboard Rev D board**. 

## Notes

The AVI ASCII keyboard is an updated reproduction of the Netronics ASCII Keyboard II that faithfully reproduces the features of the original ASCII Keyboard II with modern key switches and PCB layout. The board uses the original KR2376 keyboard encoder chip with standard through hole parts and cherry style keyswitches. The board can be built with the power supply circuit that derives +5 volts, Ground and -12 volts from an 8 volt AC supply (for example a doorbell power transformer). Alternatively, power for the keyboard can be provided from the ELF II computer it is connected to and the power supply components can be left unpopulated.   

### Schematic Diagram
Download the [schematic diagram here](https://github.com/awasson/AVI-ELF-II/blob/main/notes/ASCII-KEYBOARD/Netronics%20ASCII%20Keyboard.pdf).

### Gerber files
Download the [zipped archive of Gerber Files](https://github.com/awasson/AVI-ELF-II/blob/main/gerbers/ASCII-KEYBOARD/Gerbers.zip) to produce your AVI ASCII Keyboard Rev D board. You can send this zipped archive to most PC Board Fabricators to have a set of boards created at a reasonable cost.

### Bill of Materials (BOM)
Download the [Bill of materials here](https://github.com/awasson/AVI-ELF-II/blob/main/notes/ASCII-KEYBOARD/Netronics-ASCII-Keyboard-BOM.xlsx).

### Socket Your IC's
We suggest that the keyboard encoder integrated circuit and the shift lock relay for your AVI ASCII Keyboard Rev D board are installed with high quality sockets. We have found that "cheap" turned pin machine sockets have failed us on more than one occasion. If you can't find affordable high quality machine sockets, then we suggest you rely on dual leaf sockets which are rarely known to fail.

## Board Assembly
### Start Small
The easiest way to build the AVI ASCII Keyboard Rev D board is to start small and move up. Begin your build with the smallest components and then start moving up to larger components. The entries below detail the order of component installation we have chosen for ease of construction. 

### 1 - Diodes
Our build methodology begins with installing the 3-1N4001 diodes. Gather the parts and bend the leads with with small needle nose pliers, then insert the diodes and tape them in place on the top of the board with masking tape to hold them in place while soldering and then remove the tape after the diodes are soldered in place. Solder the diodes as quickly as possible to avoid overheating and damaging them.

### 2 - Resistors
After the diodes, resistors are the next smallest components so they are next to be installed. Use the same method you used to install the diodes as you use with the 12 resistors on the board.

### 3 - Capacitors
The next smallest components to the resistors are the 8 capacitors. Insert the capacitors into the board and in a similar fashion to the resistors, use masking tape to temporarily position the capacitors for soldering. Solder the capacitors as quickly as possible so as to avoid heat damage the components. 

### 4 - Voltage Regulators 
If you intend to build the regulated power supply on the board, you will next want to install the voltage regulators for +5 volts (LM7805) and -12 volts (LM7912). Using pliers, bend the leads at 90 degrees and insert in the board so that the hole in the tab on the voltage regulator lines up with the hole on the circuit board, tape in place and solder the 3 connections on each regulator. Solder the connections as quickly as possible so as to avoid heat damage the components. 

### 5 - IC Sockets
If you choose to socket the keyboard encoder chip and the shift lock relay, now is the time to install the IC sockets. The output port for the keyboard is a 14 position connector which consists of a 14 pin socket. We suggest that you use a high quality machine pin socket for the output port. Please take care to install your IC sockets and IC's according to the silkscreen markings on the PC board. 

### 6 - Shift Lock LED
The next component is the Shift lock LED. Insert the LED for installation taking care to make sure that it is oriented correctly. Typically, the negative lead of the LED is dignified by the flat side of the otherwise rounded lens and the negative lead is generally slightly shorter than the positive lead. Use tape to hold the LED in place and solder the pins as quickly as possible. LED’s are highly susceptible to heat and overheating an LED can shorten its lifespan or damage it. 

### 7 - Transistors

### 8 - Mounting Headers
The next pieces to install on this board are the jumper headers. There are three 2-pin headers beside the output pot that are used to connected power, ground and -12 volts from the host ELF II computer via output port. There are also 3, 3-pin headers for Logic +/-, Text (upper/lower case) and Parity. We used micro-sized slide switches for Logic and Text; the ELF II doesn’t use parity so we left it empty. 

### 9 - Key Switches 

### 10 - Testing and Checkout
![AVI ASCII Keyboard Rev D](https://github.com/awasson/AVI-ELF-II/blob/main/notes/ASCII-KEYBOARD/IMG_3334.jpeg)

After you have finished assembling the AVI ASCII Keyboard Rev D, check your connections under a magnifying lens for cold solder joints and bridges. Once you are satisfied that the board has no flaws, insert the IC’s. 

In progress…

## Using with Netronics Tiny BASIC (Pixie display)
The ASCII Keyboard can be used with the AVI or Netronics ELF II to run a copy of Netronics Tiny BASIC (found in the files area of the Cosmac ELF Group website). This requires a parallel connection between the Keyboard and the ELF II computer using a Netronics Giant Board or AVI Hyperboard and Tiny BASIC will need to be loaded into the ELF II and ready to run via tape or some other method. These directions are for using an ELF II with at least 4KB of RAM and a Hyperboard.

In progress…  

## Using with Netronics BASIC III (ASCII Keyboard with Terminal connection)

In progress…
