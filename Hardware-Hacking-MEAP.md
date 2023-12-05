# Extra GPIO Pins

In the top left of the MEAP Board is a row of holes that were added for an abandoned SD card slot. These pins will not work for an SD card but several of them can be repurposed as general purpose digital input/output pins.

![gpiofff](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/d19d8175-e02b-4fa4-8242-77e7564ba5bf)

### You can use pins 5, 23 and 18 as inputs as follows:

1. Define the pin as an input in your setup() function:
```
pinMode(5, INPUT); // configures pin 5 to be an input pin
```

2. Read the pins in your updateControl() function:
```
int myVal = digitalRead(5); //reads the signal on pin 5: result will be 1 (or HIGH) when 3.3V is present and 0 (or LOW) when 0V is present
```


### You can use pins 5, 23 and 18 as outputs as follows:

1. Define the pin as an output in your setup() function:
```
pinMode(5, OUTPUT); // configures pin 5 to be an output pin
```

2. Set the pin to output either 0V or 3.3V in your updateControl() function (or elsewhere in your code)
```
digitalWrite(5, HIGH); // sets pin 5 to output 3.3V
digitalWrite(5, LOW); // sets pin 5 to output 0V
```



# Auxiliary Multiplexer Inputs

In the bottom right of the MEAP board is a row of holes that connect to a CD4051 multiplexer which allows you to read eight more inputs to your board. These inputs can be analog or digital meaning you could connect buttons, potentiometers or any device that outputs a voltage between 0 and 3.3V to these inputs.

NOTE: Unfortunately the ESP32 has a limited number of analog pins. To allow this auxiliary multiplexer to connect to the board we need to sacrifice one of the touch pads on the capacitive touch board. YOU CANNOT USE BOTH PAD #3 AND THE AUXILIARY MULTIPLEXER SIMULTANEOUSLY. To make use of the multiplexer inputs you will need to desolder the pad that connects Pad #3 to the ESP32 and solder the pad that connects the multiplexer to the board. These pads are labelled T9 and A_mux respectively and are located in the top left corner of the board just above the touch pad cable connector. 

![muxPad](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/f6da0e3b-0c4d-450b-92c1-a86221efc392)

One the pad-swap has taken place, you can use the multiplexer pads as extra inputs and solder whatever you want on to them.

![auxMux](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/1b640545-7949-4c26-90b3-2bf62a7938d9)

### Analog Multiplexer

The following is an example of code to read analog signals (varying between 0v and 3.3v) from the multiplexer. It reads all 8 inputs and stores them in the array auxVals[]. Refer to the labels next to each pin on the circuit board for that pin's location in the array, note that they are not in numerical order. For example, if you wanted to retrieve the value of the bottom-most pin, you would use `auxVals[3]`

```
// -----THESE LINES SHOULD BE PLACED AT THE TOP OF YOUR CODE NEAR THE OTHER MUX DEFINITION-------
Mux aux(Pin(32, INPUT, PinType::Analog), Pinset(16, 17, 12)); // this creates a new multiplexer object, tells your program which pins it is connected to, and specifies that it is being read as an analog signal
int auxVals[] = {0, 0, 0, 0, 0, 0, 0, 0}; // an array to store the value of each multiplexer input


// -----THIS LINE SHOULD BE PLACED AT THE TOP OF YOUR updateControl() FUNCTION----
readAux();


// -----THIS FUNCTION SHOULD BE PLACED AT THE BOTTOM OF YOUR CODE, BELOW THE readPots() FUNCTION

void readAux(){
  //Read DIP values using mux
  for (int i = 0; i < 8; i++) {
    aux.read(i); //read once and throw away result (for reliability)
    aux.read(i);
    auxVals[i] = aux.read(i);
  }
}
```

### Digital Multiplexer

If, instead of connecting analog signals to the multiplexer, we wanted to connect digital signals (either 0 or 3.3v) such as extra buttons or switches, the following approach might be useful. This approach is similar to how we read the dip switches or touch pads; it defines a function with editable blocks of code that execute whenever a signal goes high or low.

```

// -----THESE LINES SHOULD BE PLACED AT THE TOP OF YOUR CODE NEAR THE OTHER MUX DEFINITION-------
Mux aux(Pin(32, INPUT, PinType::Digital), Pinset(16, 17, 12)); // this creates a new multiplexer object, tells your program which pins it is connected to, and specifies that it is being read as a digital signal
int auxVals[] = {0, 0, 0, 0, 0, 0, 0, 0}; // an array to store the value of each multiplexer input
int prevAuxVals[] = {0, 0, 0, 0, 0, 0, 0, 0};


// -----THIS LINE SHOULD BE PLACED AT THE TOP OF YOUR updateControl() FUNCTION----
readAuxDigital();


// -----THIS FUNCTION SHOULD BE PLACED AT THE BOTTOM OF YOUR CODE, BELOW THE readPots() FUNCTION
void readAuxDigital(){
  //Read Aux values using mux
  for (int i = 0; i < 8; i++) {
    aux.read(i); //read once and throw away result (for reliability)
    aux.read(i);
    auxVals[i] = aux.read(i);
  }

  //Check if any switches changed position
  for (int i = 0; i < 8; i++){
    switch(i){
      case 0:
        if (auxVals[i] != prevAuxVals[i]){
          if(auxVals[i]){
            Serial.println("Aux 0 HIGH");
          } else {
            Serial.println("Aux 0 LOW");
          }
        }
        break;
      case 1:
        if (auxVals[i] != prevAuxVals[i]){
          if(auxVals[i]){
            Serial.println("Aux 1 HIGH");
          } else {
            Serial.println("Aux 1 LOW");
          }
        }
        break;
      case 2:
        if (auxVals[i] != prevAuxVals[i]){
          if(auxVals[i]){
            Serial.println("Aux 2 HIGH");
          } else {
            Serial.println("Aux 2 LOW");
          }
        }
        break;
      case 3:
        if (auxVals[i] != prevAuxVals[i]){
          if(auxVals[i]){
            Serial.println("Aux 3 HIGH");
          } else {
            Serial.println("Aux 3 LOW");
          }
        }
        break;
      case 4:
        if (auxVals[i] != prevAuxVals[i]){
          if(auxVals[i]){
            Serial.println("Aux 4 HIGH");
          } else {
            Serial.println("Aux 4 LOW");
          }
        }
        break;
      case 5:
        if (auxVals[i] != prevAuxVals[i]){
          if(auxVals[i]){
            Serial.println("Aux 5 HIGH");
          } else {
            Serial.println("Aux 5 LOW");
          }
        }
        break;
      case 6:
        if (auxVals[i] != prevAuxVals[i]){
          if(auxVals[i]){
            Serial.println("Aux 6 HIGH");
          } else {
            Serial.println("Aux 6 LOW");
          }
        }
        break;
      case 7:
        if (auxVals[i] != prevAuxVals[i]){
          if(auxVals[i]){
            Serial.println("Aux 7 HIGH");
          } else {
            Serial.println("Aux 7 LOW");
          }
        }
        break;   
    }
    prevAuxVals[i] = auxVals[i]; // update prevAuxVals array
  }
}
```


# I2C Port

[I2C is a 2-pin serial communication protocol](https://www.wikiwand.com/en/I%C2%B2C) that many sensors can use to communicate with microcontrollers. At the top of the MEAP board is a pair of pins that connect to the I2C SDA (data) and SCL (clock) pins on the ESP32. If you want to connect an I2C compatible sensor to MEAP, you will simply need to solder these pins to the SDA and SCL pins on your sensor (in addition to 3.3V, GND and any other connections that specific sensors may need).

![I2C](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/25d7bb77-5985-4f0c-a1c6-e67950027df3)


Note that the top pin (the circular one with the white box around it) is the SCL pin, while the pin below it (the square pin with the white bottom right corner) is the SDA pin.

Also note that the ESP32 is a 3.3V device. Many sensors designed for the Arduino environment are meant to interact with 5V devices (which most Arduino boards are) so you will need to double check that the sensor you are using is 3.3V (or 3V) compatible.

As far as software, the code for each sensor will be different. Many sensors have custom libraries associated with them that will make it easier to get interact with them. If you buy a sensor from Adafruit or Sparkfun, there will likely be a tutorial with code for how to use the sensor linked on the page you purchase it from.

Also be aware that in some cases the ESP32 handles I2C differently from standard Arduino boards. An overview of the ESP32 I2C specification is [here](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html)


# Stereo Output 

The MEAP board is by default a mono device; a single audio channel is sent to the internal speaker and that same channel is sent to the 1/4" line output. Both the Mozzi library and the MEAP board however do contain the capabilities of outputting stereo audio.

### Hardware for stereo

At the top of your board are two pairs of pins labelled L and R. These are your stereo line outputs. By default L is connected to the built-in 1/4" jack and R is left disconnected. If you want to access the R signal, all you need to do is solder another jack onto the two R pins. Note that the top pin (the circular one with the white box around it) is the ground pin, while the pin below it (the square pin with the white bottom right corner) is the signal pin. On a jack you would typically solder the ground pin to the sleeve connector and the signal pin to the tip connector.

![Stereo](https://github.com/masonandrewmann/M.E.A.P./assets/46476550/56307b65-2fc0-4114-8839-6cc94075f13b)


### Software for stereo

Once you have hooked up a second jack for your right line out, there are some slight changes to make in your software environment.

Firstly, you will need to change a Mozzi configuration file to tell the library that you will be using stereo instead of mono. Every time you switch back and forth you will need to edit this file.

The file you need to modify is called `mozzi_config.h` and is located in the same directory as the file you edited in [Step 2 of installation](https://github.com/masonandrewmann/M.E.A.P./wiki#2-install-mozzi-library)

Likely something like the following file-path: `Documents > Arduino > libraries > Mozzi-master`

Open the file in your text editor of choice and locate the following pair of lines near the bottom of the file.

```
#define AUDIO_CHANNELS MONO
//#define AUDIO_CHANNELS STEREO
```

If you want to use stereo output, you will just need to switch which of those lines is commented out to the following:
```
//#define AUDIO_CHANNELS MONO
#define AUDIO_CHANNELS STEREO
```

Once you have configured for stereo output, now within your program you must send a signal to both outputs. Within your updateAudio() function rather than using a MonoOutput return you will use a [StereoOutput return](https://sensorium.github.io/Mozzi/doc/html/struct_stereo_output.html#a21de1439b838982ab5cb6663bef94498). These functions look the same as the MonoOutput function with an extra argument. 

For example, the following line would send osc1 to the left output and osc2 to the right output.
```
return StereoOutput::from8Bit(osc1.next(), osc2.next());
```