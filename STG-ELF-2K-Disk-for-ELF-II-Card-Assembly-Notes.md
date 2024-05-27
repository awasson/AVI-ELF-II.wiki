## Assembly Manual

![ELF 2K Disk for ELF II Card Image](https://github.com/awasson/AVI-ELF-II/blob/8928c67fba4fe1b0681573f0c9db759c360ad798/photos/IMG_0655.jpeg)

**This page documents the detailed assembly notes for building the ELF 2K Disk for ELF II Expansion Card**. 

## Notes
The board is feature complete and ready to go. The docs and Bill of Materials are in progress and will be done soon. 
### Gerber files
Download the [zipped archive of Gerber Files](https://github.com/awasson/AVI-ELF-II/blob/main/gerbers/AVIELFSTGDISK0/AVIELFSTGDISK0-Gerbers.zip) to produce your ELF 2K Disk for ELF II Expansion Card. You can send this zipped archive to most PC Board Fabricators to have a set of boards created at a reasonable cost.

### Bill of Materials (BOM)
Download the [preliminary Bill of Materials Excel file](https://github.com/awasson/AVI-ELF-II/blob/main/notes/AVIELFSTGDISK0/AVIELFSTGDISK0-BOM.xlsx). The preliminary BOM details all of the parts required and will be updated shortly with links to DigiKey and Mouser.

In progress...

### Socket Your IC's
We suggest that all integrated circuits for your AVI ELF II expansion cards are installed with high quality sockets. We have found that "cheap" turned pin machine sockets have failed us on more than one occasion. If you can't find affordable high quality machine sockets, then we suggest you rely on dual leaf sockets which are rarely known to fail.

## Board Assembly
### Start Small
The easiest way to build the ELF 2K Disk for ELF II Expansion Card is to start small and move up. Begin your build with the smallest components and then start moving up to larger components. The entries below detail the order of component installation we have chosen for ease of construction. 

### CF Card Socket
Typically we start with the smallest components first however, several parts are surface mount components and it is generally easier to install surface mount components on a bare board than when other components have populated the board. With this in mind, we will install the CF Card Socket first. The BOM recommends using a 3M N7E50-M516RB-40 50 Position Card Connector CompactFlash® - Type I, II Surface Mount, Right Angle socket which can be found at Digikey and Mouser. 

**Note:** If you are planning to use a IDE to CF Card adapter then you don't need to install the CF Card Socket.

![IMG_0941](https://github.com/awasson/AVI-ELF-II/assets/2935397/b7bb4bb5-7c18-4839-b742-d7a7ea1588f1)

### FT232RL USB 2.0 UART Interface 
The next surface mount component is a 28 pin SSOP FT232RL USB 2.0 UART Interface. If you are planning to use the mini USB connection for you terminal connection, this is a required component. If you choose to use the COM1 header or COM2 header for your terminal connection or the DB9 serial connector, this part is not required. 

![IMG_0942](https://github.com/awasson/AVI-ELF-II/assets/2935397/fed3f158-50f1-4b5e-9291-52adf82cab35)

### USB - mini B USB 2.0 Receptacle
The final surface mount device is the USB - mini B USB 2.0 Receptacle. The BOM recommends using a EDAC Inc. part #690-005-299-043 which can be found at DigiKey and Mouser. As noted above, if you choose to use the COM1 header or COM2 header for your terminal connection or the DB9 serial connector, this part is not required. 



More to come soon...

## Testing and Usage
### Jumper Settings ELF II Main Board
In order to run Robert Armstrongs's STG ELF 2K Firmware, you will need to set jumpers on the AVI ELF II main board as follows:

* **Jumper J3** to "I61" by placing a jumper shorting connector on the left and middle pins of J3.
* **Jumper J9** to "DISP ST" by placing a jumper shorting connector on the top and middle pins of J9.
* **Jumper J11** to "I69" by placing a jumper shorting connector on the top and middle pins of J11. 

### Jumper Settings STG ELF 2K Disk for ELF II Card (General Settings)
The STG ELF 2K Disk for ELF II Card has several jumper settings that should be set as follows:
* **Jumper JP6:** Set auto boot On or Off to boot the STG ELF 2K Firmware when the ELF II RUN switch is toggled on.
* **Jumper JP7:** Set according to the type of EPROM/EEPROM device you are using. See the silkscreen legend above the jumper block.
* **Jumper JP8:** Set to power Pin 20 of the IDE connector to provide +5 volts to an IDE to CF Drive adapter. You will use this if you choose not to install the surface mount CF Socket.

### Jumper Settings STG ELF 2K Disk for ELF II Card (J3 for Serial Connection)

The jumper block for J3 provides options for connecting your ELF II to a remote computer terminal. There are options to use the DB9 type serial connector on the STG ELF 2K Disk for ELF II Card as well as the mini-USB connection via the surface mount FT232 chip as well as through a TTL/Serial USB adapter cable using the COM1/COM2 headers at J8 and J7.   

More to come soon...