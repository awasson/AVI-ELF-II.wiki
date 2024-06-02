## Assembly Manual

![ELF 2K Disk for ELF II Card Image](https://github.com/awasson/AVI-ELF-II/blob/main/photos/IMG_0655.jpeg)

**This page documents the detailed assembly notes for building the ELF 2K Disk for ELF II Expansion Card**. 

## Notes
Works with an original Netronics ELF II or the AVI ELF II Rev D Variant described in these documents. 

The ELF 2K Disk for ELF II expansion board provides four serial connection ports with two options for high speed UART serial connections and two options for low speed bit-bang serial connections to a remote terminal, a real time clock chip with non-volatile RAM (for settings) and a Compact Flash hard drive to be used with Mike Riley’s ELF/OS; the current version of ELF/OS is version 5.x. 

In order to provide the features described, the board relies on Robert Armstrong’s STG ELF2K firmware; the current STG ELF2K firmware is version 120 and this board should work with any of the earlier version. Robert Armstrong’s STG ELF2K firmware Can be found in the COSMAC ELF Group files area (requires a membership at the COSMAC ELF Group): 
* The firmware this card supports is the STG ELF2K firmware which is version 120 at the time of this writing. [STG ELF2K Files Directory at the COSMAC ELF Group site](https://groups.io/g/cosmacelf/files/STG%20Elf2K). 

Mike Riley’s ELF/OS can be found on: 
* [his GitHub repo](https://github.com/rileym65/ElfosV5)
* Prebuilt ELF/OS 5.1.0 images can be found at [ELF/OS Prebuilt Image Downloads](https://files.misty.com/elf/elfos/).

The board is feature complete, tested and ready to go. The docs and Bill of Materials are in progress and will be finalized soon. 
### Gerber files
Download the [zipped archive of Gerber Files](https://github.com/awasson/AVI-ELF-II/blob/main/gerbers/AVIELFSTGDISK0/AVIELFSTGDISK0-Gerbers.zip) to produce your ELF 2K Disk for ELF II Expansion Card. You can send this zipped archive to most PC Board Fabricators to have a set of boards created at a reasonable cost.

### Bill of Materials (BOM)
Download the [preliminary Bill of Materials Excel file](https://github.com/awasson/AVI-ELF-II/blob/main/notes/AVIELFSTGDISK0/AVIELFSTGDISK0-BOM.xlsx). The preliminary BOM details all of the parts required and will be updated shortly with links to DigiKey and Mouser.

### Schematic Diagram
[View the schematic diagram here](https://github.com/awasson/AVI-ELF-II/blob/main/notes/AVIELFSTGDISK0/AVIELFSTGDISK0-SCH.pdf)

### Socket Your IC's
We suggest that all integrated circuits for your AVI ELF II expansion cards are installed with high quality sockets. We have found that "cheap" turned pin machine sockets have failed us on more than one occasion. If you can't find affordable high quality machine sockets, then we suggest you rely on dual leaf sockets which are rarely known to fail.

## Board Assembly
### Start Small
The easiest way to build the ELF 2K Disk for ELF II Expansion Card is to start small and move up. Begin your build with the smallest components and then start moving up to larger components. The entries below detail the order of component installation we have chosen for ease of construction. 

### 1 - CF Card Socket
Typically we start with the smallest components first however, several parts are surface mount components and it is generally easier to install surface mount components on a bare board than when other components have populated the board. With this in mind, we will install the CF Card Socket first. The BOM recommends using a 3M N7E50-M516RB-40 50 Position Card Connector CompactFlash® - Type I, II Surface Mount, Right Angle socket which can be found at Digikey and Mouser. 

**Note:** If you are planning to use a IDE to CF Card adapter then you don't need to install the CF Card Socket.

![IMG_0941](https://github.com/awasson/AVI-ELF-II/assets/2935397/b7bb4bb5-7c18-4839-b742-d7a7ea1588f1)

### 2 - FT232RL USB 2.0 UART Interface 
The next surface mount component is a 28 pin SSOP FT232RL USB 2.0 UART Interface. If you are planning to use the mini USB connection for you terminal connection, this is a required component. If you choose to use the COM1 header or COM2 header for your terminal connection or the DB9 serial connector, this part is not required. 

![IMG_0942](https://github.com/awasson/AVI-ELF-II/assets/2935397/fed3f158-50f1-4b5e-9291-52adf82cab35)

### 3 - USB - mini B USB 2.0 Receptacle
The final surface mount device is the USB - mini B USB 2.0 Receptacle. The BOM recommends using a EDAC Inc. part #690-005-299-043 which can be found at DigiKey and Mouser. As noted above, if you choose to use the COM1 header or COM2 header for your terminal connection or the DB9 serial connector, this part is not required. 

![IMG_0946](https://github.com/awasson/AVI-ELF-II/assets/2935397/fce0f6eb-2d9d-4a92-9e2f-3cf28942412b)

### 4 - Diodes
After the surface mount components have been attended to, our build methodology continues with installing the 4-1N914 diodes. Gather the parts and bend the leads with with small needle nose pliers, then insert the diodes and tape them in place on the top of the board with masking tape to hold them in place while soldering and then remove the tape after the diodes are soldered in place. Solder the diodes as quickly as possible to avoid overheating and damaging them.  

**Note:** If 1N914 diodes are unavailable, for our purposes 1N4148 diodes are a suitable substitute.

![IMG_0949](https://github.com/awasson/AVI-ELF-II/assets/2935397/63e2e6c2-f332-4a7e-8bdc-bfc16b50ef87)

### 5 - Resistors
After the diodes, resistors are the next smallest components so they are next to be installed. Use the same method you used to install the diodes as you use with the 7 resistors on the board. 

**Note:** There is 1 resistor networks to install on the board but we tend to install resistor networks later during the build after all of the lower profile components have been installed.  

![IMG_0950](https://github.com/awasson/AVI-ELF-II/assets/2935397/8d41eaa4-1937-49d1-98bf-aa6ba94c54b5)

### 6 - Ceramic Capacitors
The 15 ceramic capacitors that populate the board are the next smallest components after the resistors so they are the next components to install. The shape of the capacitors make them a little tricky to solder in vertically but with some care and attention they should be reasonably simple to install. Take care not to overheat the capacitors when you install them. It should only take a fraction of a second to solder each end with a good soldering iron and good quality solder.

**Note:** In this example build, I have used 3 0.1 uf disk ceramic capacitors and the remaining 0.1 uf capacitors are general purpose modern capacitors. This was a decision based on the capacitors I had on hand and have no effect on the performance of the board. 

![IMG_0952](https://github.com/awasson/AVI-ELF-II/assets/2935397/e0d46a83-fe78-43d4-b263-9e4076bedc76)

### 7 - Crystal
The next lowest profile item to install is the 2.4576Mhz crystal. 

![IMG_0953](https://github.com/awasson/AVI-ELF-II/assets/2935397/558d491d-2463-4e99-9090-7735942d8eb0)

### 8 - IC Sockets
We have taken care with the STG ELF 2K Disk for ELF II board to orient all IC's consistently. All vertical IC's are oriented with the notch locating pin 1 up and all horizontally mounted IC's are oriented with the notch locating pin 1 on the right side. Please take care to install your IC sockets and IC's accordingly. 

![IMG_0954](https://github.com/awasson/AVI-ELF-II/assets/2935397/13223201-e62c-432e-8f5b-b25f3cf45182)

### 9 - Resistor Network
Install the resistor network next. Resistor networks have a common pin which is often marked on the resistor network with a circle or solid dot. If in doubt, use an ohm meter to assess which pin is the common pin and take care when placing it to make sure that you have it oriented in the correct direction. RN1 has the common pin in the leftmost location.

![IMG_0966](https://github.com/awasson/AVI-ELF-II/assets/2935397/8ae7b60d-01ca-4866-8c02-b718f0ebb66b)

### 10 - 2N3906 Transistor
The next component to install is the PNP 2N3906 transistor. The spacing between the pads on the PC board is tight so a narrow tipped soldering iron will be necessary when soldering the transistor leads to the board. As with the LED and diode, make your connections quickly so as to avoid overheating the transistor. Download the pinout of the 2N3906 to ensure that you orient the base, emitter and collector leads properly.

![IMG_0968](https://github.com/awasson/AVI-ELF-II/assets/2935397/a38e8534-e2e5-4cae-8e09-9141ff43403d)

### 11 - Status LED's
Install the 8 LED's for Boot ROM, Status and Communications, taking care to make sure that they are oriented correctly. Typically, the negative lead of the LED is dignified by the flat side of the otherwise rounded lens and the negative lead is generally slightly shorter than the positive lead.

![IMG_0969](https://github.com/awasson/AVI-ELF-II/assets/2935397/f110251a-480e-4a27-9ec1-eed601a111f7)

### 12 - Jumper Pin Headers
The jumper pins are made up from Breakaway Male Pins Headers that come in rows of 40 conductors that are easily snapped into headers of however many conductors you need. In this case we are using some that were purchased from Digikey but they are commonly available from most electronic supply houses. 

**Note:** For JP6 (Boot ROM Enabled/Disabled), we are using a micro sized SPDT switch. This allows us to switch between the run switch automatically booting the ROM or not. We purchased these switches from Amazon. They were describes as: "_uxcell uxcell55 Pcs 3 Terminals PCB Mount 2 Position SPDT Mini Slide Switch_"

![IMG_0971](https://github.com/awasson/AVI-ELF-II/assets/2935397/5537d1a4-5579-4ad7-9ff8-3179ef315be1)

### 13 - Dual Row Pin Headers
The dual row pin headers are made up from Breakaway Male Dual Pin Headers that come in dual rows of 40 conductors on each side that are easily snapped into headers of however many conductors you need. In this case we are using some that were purchased from Digikey but they are commonly available from most electronic supply houses. 

![IMG_0972](https://github.com/awasson/AVI-ELF-II/assets/2935397/5ab768bb-de17-417f-aee3-d07b6aa316f5)

### 14 - 40-Pin IDE Socket 
If you are planning to use an IDE to CF Card adapter, you will need to install the 40-Pin IDE socket. On our example build, we are using a male IDE socket but in some use cases a female socket may be preferable; the decision is up to you and your needs. Install the IDE socket with the locating key-way facing inward (to the left side of the board. 

![IMG_0978](https://github.com/awasson/AVI-ELF-II/assets/2935397/d33469a9-76a6-4bcc-a12d-c08d1e8076bf)

### 15 - Electrolytic Capacitors 
The next components to install are the 7 electrolytic capacitors. Be careful to ensure that you’re installing them according to their correct polarity. 

![IMG_0974](https://github.com/awasson/AVI-ELF-II/assets/2935397/6751156e-8459-4b04-bccc-75e7bdb16802)

### 16 - 9 Position D-Sub Receptacle
If you plan on using a traditional 9-pin serial connector then install the 9 Position D-Sub Receptacle, Female Sockets Connector next.

![IMG_0976](https://github.com/awasson/AVI-ELF-II/assets/2935397/f6acfad6-9499-48c2-9847-2b46fbbad41c)

## Testing and Usage
![ELF 2K Disk for ELF II Card Image](https://github.com/awasson/AVI-ELF-II/blob/main/photos/IMG_0655.jpeg)
The STG ELF 2K Disk for ELF II Card in the above photo is configured to boot into the STG ELF2K firmware when the ELF II is toggled from RESET to RUN. The jumpers on the J3 jumper block are set to be connected to a serial terminal via the DB9 serial connector or the mini-USB plug. The JP7 jumper block configures the card for a 28C256 EEPROM. JP4 (CSEL) configures the board to put the CF Card socket at Disk 0. 
### Jumper Settings ELF II Main Board
In order to run Robert Armstrongs's STG ELF 2K Firmware, you will need to set jumpers on the AVI ELF II main board as follows:

* **Jumper J3** to "I61" by placing a jumper shorting connector on the left and middle pins of J3.
* **Jumper J9** to "EF1" by placing a jumper shorting connector on the bottom and middle pins of J9.
* **Jumper J11** to "I69" by placing a jumper shorting connector on the top and middle pins of J11. 

### Jumper Settings STG ELF 2K Disk for ELF II Card (General Settings)
The STG ELF 2K Disk for ELF II Card has several jumper settings that should be set as follows:
* **Jumper JP6:** Set auto boot On or Off to boot the STG ELF 2K Firmware when the ELF II RUN switch is toggled on.
* **Jumper JP7:** Set according to the type of EPROM/EEPROM device you are using. See the silkscreen legend above the jumper block.

### Jumper Settings STG ELF 2K Disk for ELF II Card (CF Disk Settings)
* **Jumper JP8:** If you are using a 40-pin IDE to Compact Flash Disk adapter for your ELF/OS hard drive, place a jumper here in order to power Pin 20 of the IDE connector with +5 volts for the IDE to CF Drive adapter.\
\
**Note:** If you are using the the surface mount CF Socket, you can ignore this jumper.

* **Jumper JP4 (CSEL):** If you are using the surface mount Compact Flash Disk socket, set this jumper to make the CF Socket, Disk 0.\
\
**Note:** If you are using an IDE to CF Drive adapter for your Disk, you can ignore this jumper.

### Jumper Settings STG ELF 2K Disk for ELF II Card (RTC CLEAR)
JP5 is the RTC CLEAR jumper. It must be left open when power is applied to the system. This jumper will clear the board settings in the non-volatile RAM in the real time clock device. If you change the serial connection or serial connection baud rate, you will need to power the system off, jumper the JP5 RTC CLEAR jumper for a second to clear the settings and then leave it open before you power up the system again. This jumper is a helpful tool when troubleshooting any issues that may arise when you first put this board into service. 

## Serial Connection Settings
The STG ELF 2K Disk for ELF II card provides options for connecting your ELF II to a remote computer terminal through the mini-USB, DB9 Connector or through the TTL Serial Connection headers J8 (COM1) and J7 (COM2). 

### J8 (COM1)
J8, COM1 provides a header for connecting an TTL/USB Serial adapter for bit-bang serial using the inverted Q output and inverted EF3. It is limited to 2400 BAUD at the standard ELF II clock speed. In order to use J8 for your connection, you must not have any jumpers set on the J3 jumper block.

### J6 (DB9 Serial Connection) 
The DB9 Serial Connection uses the MAX232 to relay the bit-bang serial using the inverted Q output and inverted EF3. In order to use the DB9 connection on the STG ELF 2K Disk for ELF II Card, you will need to jumper TX1 -> 232 and RX1 -> 232 on the J3 jumper block.

### J7 (COM2)
J7, COM2 provides a header for connecting an TTL/USB Serial adapter to the 16C450 UART chip which provides a higher speed serial connection of up to 19200 BAUD at the standard ELF II clock speed. In order to use J7 for your connection, you must not have any jumpers set on the J3 jumper block.

### J5 (Mini-USB Serial Connection)
J5, the mini-USB connection provides a serial connection through the 16C450 UART chip providing a serial connection of up to 19200 BAUD at the standard ELF II clock speed. In order to use the mini-USB serial connection on the STG ELF 2K Disk for ELF II Card, you will need to jumper USB -> TX2 and USB -> RX2 on the J3 jumper block.

More to come soon...