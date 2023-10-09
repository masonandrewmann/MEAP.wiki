Welcome to the M.E.A.P. wiki!

__________
**M**.ason's

**E**.SP32

**A**.udio

**P**.rototyping board

_______________________
## Resources

### [Learning to use M.E.A.P.](https://github.com/masonandrewmann/M.E.A.P./wiki/How-to)

### [Mozzi Library](https://sensorium.github.io/Mozzi/)
________________



**The M.E.A.P. board is**... a self-contained computer music prototyping device. It includes a microcontroller (a very basic computer) which can be programmed to generate audio in many ways. This class will focus on programming it in the Arduino environment using the Mozzi library, a collection of code which allows you to generate complex sounds on even the most basic microcontrollers (including the DAC-less Arduino UNO!). 

**The M.E.A.P. board is**... NOT an instrument but more of a platform for developing digital instruments and performance systems. It won't make any sounds until you program it and tell it what kind of sounds you want it to create.

**The M.E.A.P. board**... contains a basic interface for real-time interaction, including two knobs, 8 DIP switches and a breakout board with 8 capacitive touch pads. These controls can all be programmed to control anything within your computer music system. There is also circuitry to support some hardware hacking with 8 additional analog voltage inputs that with a little soldering can be wired to anything from additional knobs, sliders, pressure pads, light sensors or more. An I2C port is also available which can be used to connect more complex sensors.

**The M.E.A.P. board is**... somewhat limited in terms of audio processing power compared to modern computers. It runs at a sampling rate of 16384Hz using 16-bit PCM audio. You will not be able to run incredibly complex DSP algorithms on it. This limitation is by design, to encourage you to explore the boundaries of the system and think more about what processes are really important from a compositional standpoint. Igor Stravinsky says of composition: "Whatever diminishes constraint, diminishes strength. The more constraints one imposes, the more one frees one’s self of the chains that shackle the spirit.” 
______

## Getting started

### 1. Preparing the Arduino IDE software for ESP32 Board

- Download the latest Arduino IDE software from https://www.arduino.cc/en/Main/Software 

- Start the Arduino IDE software and open its preferences: (go to File > Preferences on Windows or Aduino > Preferences on Mac)

- In the Additional Boards Manager URLs field, enter (or copy-paste): https://dl.espressif.com/dl/package_esp32_index.json and click OK.

- Go to Tools > Board > Boards Manager ...

- Enter “ESP32” in the search field and click Install in the search result “ESP32 by Espressif Systems”

- The board definitions are now downloaded and installed. INSTALLED appears when it is ready.

The Arduino IDE is now prepared to program ESP32 microcontrollers. (See also online guide [here](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/).)

### 2. Install Mozzi library

- Download and unzip Mozzi from https://github.com/sensorium/Mozzi (green "Code" button > Download ZIP)

- In the Arduino IDE, go to File> Preferences

- Look in the "Sketchbook location" field to see the working directory of the Arduino IDE on your system.

- Navigate to this folder with your file browser (File Explorer / Finder). Inside it, enter the folder “libraries”.

- Copy the unzipped Mozzi-master folder to the libraries folder.

- Within Mozzi-master folder locate the file called "AudioConfigESP32.h" and open it with a text editor

- Find the line that says "#define ESP32_AUDIO_OUT_MODE INTERNAL_DAC" and modify it to say "#define ESP32_AUDIO_OUT_MODE PT8211_DAC"

- Find the line that says "#define ESP32_I2S_DATA_PIN 33" and modify it to say "#define ESP32_I2S_DATA_PIN 19"

- Save and close this file

### 3. Install Mulitplexer library

- In Arduino IDE go to Tools > Manage Libraries...

- Type "Analog-Digital Multiplexers" into the search bar and press enter

- The only result should be Analog-Digital Multiplexers by Stefano Chizzolini. Press "Install" and wait for installation to complete

### 4. Prepare M.E.A.P board and serial port for programming

- Connect 9v power supply to M.E.A.P. board 

- Ensure FTDI programmer board is in 3.3V mode. The pins at the bottom of the board should look like the below photo, with the back jumper between the middle and right pins rather than the middle and left pins.
![ftdi_3](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/92c989b7-9862-4fab-939d-e24cca131134)

- Connect FTDI programmer board to FTDI header pins on M.E.A.P. board being sure the pin labelled GND on the FTDI header matches up with the pin labelled GND on the M.E.A.P. board
![ftdi](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/ea869d8e-3e07-486d-bcbd-c2166b377ed8)


- Connect FTDI programmer board to computer using USB cable

- Within Arduino IDE select Tools > Board > ESP32 Arduino > ESP32 Dev Module

- With the USB cable plugged in, you can now select the serial port that the Arduino IDE uses to communicate with the board under Tools > Port. The port names can be cryptic and may change depending on your device so finding the correct port may involve some trial and error. One approach is to check the port menu with the USB cable unplugged and again with it plugged in to see which port was added. Once you think you have found the correct port, attempt to upload sample code as described below. If the upload doesn't work, you may need to try another port. (On my macbook the port is named "/dev/cu.usbserial-A85250BI")

- NOTE: If you are having trouble getting the FTDI device to show up you may need to install FTDI drivers (most computers come with these installed by default but there is a chance they are missing). Follow [this tutorial](https://learn.sparkfun.com/tutorials/how-to-install-ftdi-drivers/all) and install the drivers that correspond with your operating system.

### 5. Upload an example program to the M.E.A.P. board

- Download and unzip the [M.E.A.P. code repository](https://github.com/masonandrewmann/M.E.A.P.) 

- Place this folder in a convenient place on your hard drive, we will be using it for the remainder of the semester.

- Open the "Hardware_Test.ino" file within the examples folder of the M.E.A.P. code repository using the Arduino IDE.

- Place the M.E.A.P. board into programming mode. **NOTE: YOU WILL NEED TO DO THIS EVERY TIME YOU WANT TO UPLOAD A PROGRAM**

  - Hold down the Reset button on the M.E.A.P. board

  - While holding down the reset button press the Program button 

  - Release the Reset button

  - Release the Program button

- The M.E.A.P. board is now listening for the computer to send it a program

- In the Arduino IDE, press the upload button (right-pointing arrow in top left of window). It may take some time to compile and upload.

- Once the console at the bottom of the Arduino window reads "Leaving... Hard resetting via RTS pin..." your program has finished uploading

- Press and release the Reset button on the M.E.A.P. board to exit programming mode

- Turn up the volume knob and you should hear a sine tone from your M.E.A.P. board

- Connect your Capacitive Touch breakout board to the M.E.A.P. board as shown below
![touch](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/240fd673-28ea-40eb-a094-437d5f4f1ecb)


- BONUS: Open the [serial monitor](https://github.com/masonandrewmann/M.E.A.P./wiki/Serial-Monitor-Tutorial) in your arduino window and you should see printouts when you move switches or press touch pads