In this guide we will see how to make klipper on original board (ET4000). 

What will you need: 
1. Easythreed printer with ET4000 board (X1, X2, X3, X4, K7 ...) 
2. Raspberry Pi 
3. Micro SD card (8GB+)
4. USB A --> USB B cable 
5. Micro USB to USB A reduction 
6. 5V power supply for Raspberry Pi (micro USB connector) 

Installation: 
1. Insert micro SD card to computer, download Raspberry Pi Imager and select Raspberry Pi OS Lite 32 bit (or 64 bit if you have Pi 3/4)

2. In _Advanced options_ you must set hostname (to connect from computer), enable SSH (and choose password autgentication), set username and password (which one you like) and configure wifi (wifi name, password and below country of your origin, mine is CZ as Czechia) 

3. Click Save and then Write, wait the software to write image on SD card 

4. Insert sd card to Raspberry Pi and wait it to boot (few minutes) 

5. Open some SSH software (PuTTy etc.) and type here your hostname (raspberrypi.local originally), then you must type username and password (password is typing ,,invisible" so don't panic) 

6. Update system: sudo apt-get update and then sudo apt-get upgrade

7. Install git: sudo apt-get install git -y 

8. Install kiauh: git clone https://github.com/th33xitus/kiauh.git

9. Run kiauh: ./kiauh/kiauh.sh 

