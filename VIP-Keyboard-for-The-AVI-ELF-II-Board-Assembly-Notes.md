## Assembly Manual

<img src="https://github.com/awasson/AVI-ELF-II/blob/8b53b2ec36446c2e50bac4996d5d2eec87617d4d/photos/IMG_0656.jpeg" width="50%" />

**This page documents the detailed assembly notes for building the VIP Keyboard for The AVI ELF II Card**. 

## Notes
The VIP Keyboard for The AVI ELF II is an add-on card that works in tandem with the ELF II SD Card board to provide VIP compatibility to your AVI ELF II computer. The resulting system can be used to load VIP programs in binary or hex format from the SD Card and run them using the Chip8 interpreter. An add-on cassette tape interface board allows for loading and saving form a cassette tape recorder. 

### Gerber files
Download the [zipped archive of Gerber Files](https://github.com/awasson/AVI-ELF-II/blob/main/gerbers/AVIELF2-VIP/AVIELF2-VIP-Gerbers.zip) to produce your VIP Keyboard for The AVI ELF II Card. You can send this zipped archive to most PC Board Fabricators to have a set of boards created at a reasonable cost.

### Bill of Materials (BOM)
Please download the [VIP Keyboard for The AVI ELF II Card Bill of Materials Excel spreadsheet](https://github.com/awasson/AVI-ELF-II/blob/main/notes/AVIELF2-VIP/AVIELF2-VIP-BOM.xlsx) to help you to acquire all of the components for the board. We have included links to all of the components that we were able to source from known electronics parts houses and have included notes for the components that may be difficult to find. 

**Note:** This board contains two 45xx series devices that are no longer in production. We have been able to source them for our prototype boards Digikey and Jameco as noted in the BOM file. It may be necessary to resort to Ebay to find these devices if they aren't stocked at the vendors noted in the BOM.

### Socket Your IC's
We suggest that the integrated circuits for your VIP Keyboard for The AVI ELF II card are installed with high quality sockets. We have found that "cheap" turned pin machine sockets have failed us on more than one occasion. If you can't find affordable high quality machine sockets, then we suggest you rely on dual leaf sockets which are rarely known to fail.

## Board Assembly
### Start Small
The easiest way to build the VIP Keyboard for The AVI ELF II card is to start small and move up. Begin your build with the smallest components and then start moving up to larger components. The entries below detail the order of component installation we have chosen for ease of construction.  

### 1 - Install the Microspeaker 
**For this build, I decided to install the microspeaker first.** 

The Microspeaker was designed to be mounted with the spring-loaded conductors on the backside of the microspeaker mated to pads on a PC board, however, we are mounting ours in the opposite direction with the face of the speaker mated to the PC board where a grill has been routed. This being the case, the wax paper on the front of the speaker can be removed, revealing double sided adhesive to connect the speaker to the PC board grill. For my build I chose to use 4 standard header pins, soldered at the PC board eyelets at each corner of the microspeaker, which I trimmed and soldered to the conductors on the microspeaker. The two pins that line up with the spring-loaded conductors needed to be arced slightly to follow the radius of the spring-loaded conductors.   

**NOTE:** The speaker is located directly above the resistor networks on the main board so if you find that they are preventing the VIP Keypad from seating properly, you can always mount the speaker on the top side of the PC board. 

![IMG_0588](https://github.com/awasson/AVI-ELF-II/assets/2935397/0bcbb57b-9d84-4b71-9b3b-1099818e4295)

![IMG_0587](https://github.com/awasson/AVI-ELF-II/assets/2935397/d59e0346-2001-4497-b1b1-26f140ed7590)

![IMG_0589](https://github.com/awasson/AVI-ELF-II/assets/2935397/b4b2ae54-52d1-4ef1-b85c-3478a7dcbf62)

### 2 - Diode
Starting with the smallest component first, I installed the 1-1N914 diode. Bend the leads with with small needle nose pliers, then insert the diode and tape it in place on the top of the board with masking tape to hold it in place while soldering and then remove the tape after the diode is soldered in place. Solder the diode as quickly as possible to avoid overheating and damaging it.

Note: If a 1N914 diodes is unavailable, for our purposes 1N4148 diodes are a suitable substitute.

![IMG_0590](https://github.com/awasson/AVI-ELF-II/assets/2935397/e4159366-15b1-4b7f-b8a5-d5435e99a170)

### 3 - Resistors

After the diode, resistors are the next smallest components so they are next to be installed. Use the same method you used to install the diode as you use with the 7 resistors on the board.

![IMG_0595](https://github.com/awasson/AVI-ELF-II/assets/2935397/00080b54-ddba-4000-906e-9525b73c8fd1)

### 4 - Ceramic Capacitors

The 4 ceramic capacitors that populate the board are the next smallest components after the resistors so they are the next components to install. The shape of the capacitors make them a little tricky to solder in vertically but with some care and attention they should be reasonably simple to install. Take care not to overheat the capacitors when you install them. It should only take a fraction of a second to solder each end with a good soldering iron and good quality solder.

![IMG_0597](https://github.com/awasson/AVI-ELF-II/assets/2935397/41a317bd-3901-4c16-926c-e1014e00b7cf)

### 5 - Q-LED

I chose to install the Q-LED next, taking care to make sure that they it was oriented correctly. Typically, the negative lead of the LED is dignified by the flat side of the otherwise rounded lens and the negative lead is generally slightly shorter than the positive lead.

![IMG_0599](https://github.com/awasson/AVI-ELF-II/assets/2935397/c139c41f-0e9b-41e3-bfcf-05e2f8d5b7c7)

### 6 - IC Sockets

We have taken care with the VIP Keyboard to orient all IC's consistently. The IC's are oriented with the notch locating pin 1 up. Please take care to install your IC sockets and IC's accordingly.

![IMG_0604](https://github.com/awasson/AVI-ELF-II/assets/2935397/3599d116-c2a3-4562-877f-95d8297cbc02)

### 7 - Jumper Headers

The jumper pins are made up from Breakaway Male Pins Headers that come in rows of 40 conductors that are easily snapped into headers of however many conductors you need. In this case we are using some that were purchased from Digikey but they are commonly available from most electronic supply houses.

![IMG_0606](https://github.com/awasson/AVI-ELF-II/assets/2935397/87770da7-5c80-418d-8398-d6696950b60b)

### 8 - 2N3906 Transistor
The next component to install is the PNP 2N3906 transistor. The spacing between the pads on the PC board is tight so a narrow tipped soldering iron will be necessary when soldering the transistor leads to the board. As with the LED and diode, make your connections quickly so as to avoid overheating the transistor. Download the pinout of the 2N3906 to ensure that you orient the base, emitter and collector leads properly. 

**Note:** Often times it can be helpful to use spring-loaded or locking tweezers as a heat sink to protect the transistor from overheating while soldering. 

![IMG_0608](https://github.com/awasson/AVI-ELF-II/assets/2935397/4cc6aea3-d063-4507-a206-da2518899212)

### 9 - Electrolytic Capacitors
The next components to install are the four (4) electrolytic capacitors. Be careful to ensure that you’re installing them according to their correct polarity.

![IMG_0609](https://github.com/awasson/AVI-ELF-II/assets/2935397/97962b3e-66f4-4abc-8327-2f68bd0b7f0f)

### 10 - Key Switches 

Next up for installation are the 16 keys for 0-to-9 and A-to-F

![IMG_0627](https://github.com/awasson/AVI-ELF-II/assets/2935397/931e3739-3693-43fc-8c49-6ff1ced0e505)

In Progress...

### 11 - Mezzanine Headers 

In order to use the VIP Keyboard card with your AVI ELF II, you will need to install the 8 connectors that connect the card to the main board. We have named those "mezzanine" connectors M1 - M4 and DM1 - DM4. For this build, I have installed the female mezzanine connectors to the main board and the male pins to the VIP Keyboard card. The image below shows the female connectors, highlighted on the main board.

![IMG_0610](https://github.com/awasson/AVI-ELF-II/assets/2935397/8e8a04ce-ee2f-43fc-94d4-49767970687f)

The most effective method I have found for installing the 8 connectors to the VIP Keyboard card is to slide the mail header pins into the connectors on the main board and then lining up the exposed pin ends with the VIP Keyboard card and carefully lowering it until the pins slide through the solder pad eyelets and the solder side of the board meets with the pin insulators. At this point the ends of the pins are just exposed on the component side of the board and they are ready to be soldered in place. The images below illustrate the steps involved in inserting and soldering the pins to the VIP Keyboard card.

**Note:** As with all component soldering, you will want to solder your connections quickly so as not to overhead the pins and sockets.    

![IMG_0611](https://github.com/awasson/AVI-ELF-II/assets/2935397/7a234ccc-9728-446a-aa91-c5662361c818)

![IMG_0613](https://github.com/awasson/AVI-ELF-II/assets/2935397/6b12c38b-d560-4fce-be87-b2f7fc6aac06)

![IMG_0614](https://github.com/awasson/AVI-ELF-II/assets/2935397/fc76e27e-549a-4be1-a819-86a56e452701)

## Checkout and Testing

![IMG_0629](https://github.com/awasson/AVI-ELF-II/assets/2935397/748161d1-6b9c-426e-92c7-53e4064a7038)

Before installing the VIP Keyboard for the AVI ELF II on your computer, double check all of your connections for shorts and bridges.  

### Jumper Settings

There are two jumper settings for your VIP Keyboard for AVI ELF II. The single jumper point just to the right of the 2N3906 transistor mutes the speaker so that you can use the system without the speaker making beeping sounds. The three position, dual row jumper header on the right side of the board sets the EF line for the keypad. For our purposes, we will set it for EF3 as shown in the photo. 

## Using the VIP Keyboard for the AVI ELF II

As noted above, the VIP Keyboard for AVI ELF II was designed to complement the ELF II SD Card expansion board and requires the SD Board firmware to function. Please visit the documentation for the ELF II SD Card expansion board for details of how to complete and run your VIP’d ELF II system. 