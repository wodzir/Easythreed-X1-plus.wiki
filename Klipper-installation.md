In this guide we will see how to make klipper on original board (ET4000). 

***

What will you need: 
1. Easythreed printer with ET4000 board (X1, X2, X3, X4, K7 ...) 
2. Raspberry Pi 
3. Micro SD card (8GB+)
4. USB A --> USB B cable 
5. Micro USB to USB A reduction 
6. 5V power supply for Raspberry Pi (micro USB connector) 

***

Installation: 
1. Raspberry Pi OS configuration 
> 1. Insert micro SD card to computer, download Raspberry Pi Imager and select Raspberry Pi OS Lite 32 bit (or 64 bit if you have Pi 3/4)

![](https://github.com/wodzir/Easythreed-X1-plus/blob/main/Images/Klipper%20installation/Rpi%20imager.PNG)
> 2. In _Advanced options_ you must set hostname (to connect from computer), enable SSH (and choose password autgentication), set username and password (which one you like) and configure wifi (wifi name, password and below country of your origin, mine is CZ as Czechia) 

![](https://github.com/wodzir/Easythreed-X1-plus/blob/main/Images/Klipper%20installation/Rpi%20imager%20setup.PNG)
> 3. Click Save and then Write, wait the software to write image on SD card 
> 4. Insert sd card to Raspberry Pi and wait it to boot (few minutes) 
> 5. Open some SSH software (PuTTy etc.) and type here your hostname (raspberrypi.local originally), then you must type username and password (password is typing ,,invisible" so don't panic) 
> 6. Update system: `sudo apt-get update` and then `sudo apt-get upgrade`

2. Kiauh configuration (Klipper, Fluidd ...)

> 1. Install git: `sudo apt-get install git -y` 
> 2. Install kiauh: `git clone https://github.com/th33xitus/kiauh.git`
> 3. Run kiauh: `./kiauh/kiauh.sh` 
> 4. Open installation folder (type 1 and Enter), and install **Klipper, Moonraker and Fluidd** (again, typing correct numbers, 1 instance only) 
> 5. Close kiauh (type B and then Q to close it back to terminal) 

3. Firmware configuration and flash

> 1. Type `cd ./klipper` 

![](https://github.com/wodzir/Easythreed-X1-plus/blob/main/Images/Klipper%20installation/klipper%20making%20menuconfig.PNG)
> 2. Type `make menuconfig` there you must choose correct MCU type (AVR boards, Atmega 1284p) 

![](https://github.com/wodzir/Easythreed-X1-plus/blob/main/Images/Klipper%20installation/klipper%20make%20menuconfig.PNG)
> 3. Press Q and then Y to save config
> 4. Type: `make`
> 5. Type: `avrdude -p atmega1284p -c arduino -b 57600 -P /dev/ttyUSB0 -U out/klipper.elf.hex`

![](https://github.com/wodzir/Easythreed-X1-plus/blob/main/Images/Klipper%20installation/klipper%20flash%20firmware.PNG)
> 6. You should see flashed firmware like me

4. Klipper configurations 

> 1. Open browser and type your Pi's hostname (raspberrypi.local if you didn't change it) 
> 2. On left side find _Configuration_ folder, click on `printer.cfg` 
> 3. Copy everything from my [printer.cfg](https://github.com/wodzir/Easythreed-X1-plus/blob/main/Firmware/printer.cfg) to this file
> 4. In PuTTy type: `ls /dev/serial/by-id/*`
> 5. Copy the whole line in `printer.cfg` after MCU (to correct connection with board, only mark it in putty and ctrl+v in browser) 
> 6. Click _Save&Restart_, choose Home folder and wait ... it should now start working (you can see temp) 

5. Motor direction configuration 

> 1. Plug printer into socket
> 2. Try to home X axis then Y axis and on the end all axis ... check if motors are spinning in right direction
>> * if not
>>> * Click correct endstop by hand (2 times) 
>>> * Go to configuration and `printer.cfg` and find correct axis `stepper_x/y/z` and delete _!_ in `dir_pin`
>>> * Try it again 

6. Extruder direction configuration 
> 1. Heat hotend to 200°C 
> 2. Try extrude 10mm of filament with 2mm/s speed ... if it's spinning in opposite direction, use same method as X,Y,Z motor
> 3. Cool down hotend by typing 0°C 

7. You have klipped your printer
