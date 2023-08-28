Welcome to the M.E.A.P. wiki!



The M.E.A.P. board is... 




______

## Getting started

### 1. Preparing the Arduino IDE software for ESP32 Board

- Download the latest Arduino IDE software from https://www.arduino.cc/en/Main/Software 

- Start the Arduino IDE software and go to File > Preferences

- In the Additional Boards Manager URLs field, enter (or copy-paste): https://dl.espressif.com/dl/package_esp32_index.json and click OK.

- Go to Tools > Board > Boards Manager ...

- Enter “ESP32” in the search field and click Install in the search result “ESP32 by Espressif Systems”

- The board definitions are now downloaded and installed. INSTALLED appears when it is ready.

The Arduino IDE is now prepared to program ESP32 microcontrollers. (See also online guide [here](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/).)

### 2. Install Mozzi library

- Download and unzip Mozzi from https://github.com/sensorium/Mozzi (green "Code" button > Download ZIP)

- In the Arduino IDE, go to File> Preferences

- Look in the "Sketchbook location" field to see the working directory of the Arduino IDE on your system.

- Go to this folder with your file browser (File Explorer / Finder). Inside it go to the folder “libraries”.

- Copy the unzipped Mozzi-master folder to the libraries folder.

- MAYBE MODIFY OUTPUT FILE FOR PT8211!!!!!!!!