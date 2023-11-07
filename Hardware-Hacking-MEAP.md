# Extra GPIO Pins

In the top left of the MEAP Board is a row of holes that were added for an abandoned SD card slot. These pins will not work for an SD card but several of them can be repurposed as general purpose digital input/output pins.

![gpiofff](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/d19d8175-e02b-4fa4-8242-77e7564ba5bf)



# Auxiliary Multiplexer Inputs

In the bottom right of the MEAP board is a row of holes that connect to a CD4051 multiplexer which allows you to read eight more inputs to your board. These inputs can be analog or digital meaning you could connect buttons, potentiometers or any device that outputs a voltage between 0 and 3.3V to these inputs.

NOTE: Unfortunately the ESP32 has a limited number of analog pins. To allow this auxiliary multiplexer to connect to the board we need to sacrifice one of the touch pads on the capacitive touch board. To make use of the multiplexer inputs you will need to desolder the pad that connects Pad #7 to the ESP32 and solder the pad that connects the multiplexer to the board. These pads are labelled T9 and A_mux respectively and are located in the top left corner of the board just above the touch pad cable connector. 

![muxPad](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/f6da0e3b-0c4d-450b-92c1-a86221efc392)

One the pad-swap has taken place, you can use the multiplexer pads as extra inputs and solder whatever you want on to them.
![auxMux](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/1b640545-7949-4c26-90b3-2bf62a7938d9)



# I2C Port


# Stereo Output 