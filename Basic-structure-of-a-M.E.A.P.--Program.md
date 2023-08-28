Every program you upload to your M.E.A.P. board will have several functions in it.

## Fundamental structure of an Arduino program

There are two functions that form the basis of all Arduino programs: setup() and loop()

### void setup()

The setup() function runs once every time your program is started: ie. when you first upload it, press the reset button, or disconnect and reconnect power. This is where you want to write initialization code that only needs to be run once, such as setting up the serial port, setting initial values to variables or arrays and setting up Mozzi objects such as oscillators or envelopes.

### void loop()

Once the setup() function has run, the loop() function will run repeatedly forever. Code will be executed one line at a time from top to bottom and once the last line of code has run, the program will jump back up to the top of loop() and repeat the process. In a typical Arduino program this is where most of your program will live but within Mozzi, we have another function updateControl(), described below for that purpose. Most of the time the only line of code you will want in loop() is audioHook(); which just keeps the audio processing running.

## Mozzi callback functions

Mozzi contains two callback functions that will automatically run periodically in "parallel" with your loop() code.

### AudioOutput_t updateAudio()

AudioOutput_t updateAudio() is Mozzi's audio callback function which automatically runs at the audio sample rate of 16384Hz. Essentially, every 1/16384th of a second, this function will be called and is responsible for sending the next sample of audio to the output Digital to Analog converter. Whatever number is after the return line at the end of the function will be sent to the DAC. Typically you don't want to do too much math within this function because if it takes more than 1/16384 seconds, it will disrupt your sample rate.


### void updateControl() 
void updateControl()is the control rate twin to updateAudio(). Many control processes within computer music do not need to be run as thousands of times per second and running them less often frees up some processing power for the actual audio processing. For example if we want to sweep the pitch of an oscillator smoothly from C3 to C4 we could update the pitch 16384 times per second but it turns out that if we just update it 64 times per second, the human brain will fill in the gaps and perceive it as an equally smooth glissando. If you want to change the control rate, there is a line at the top of your code that says #define CONTROL_RATE 64, you can change the number to whatever you wish, however it is recommended to keep it as a power of two, and 64Hz should work fine for everything in this class.

## M.E.A.P. functions

These are customizable function skeletons designed specifically for the M.E.A.P. board. They provide an easy way to interact with the various inputs on the board.

### void readDIP()
This function reads the state of the DIP switches and compares them to their states the last time they were read to see if they were moved. This allows you to program certain actions to occur when you move a switch. Within this function is a switch() statement that looks at each of the DIP switches. Within each case is an if() statement that specifies whether the switch was moved up or down. If you want something to occur when the switch is moved up, you will add your code to the "if" block of the switch you want, while if you want something to occur when it is moved down, you will add that code to the "else" block. If you want to access the actual values of the switches (ie. not just detecting state changes), they are stored in the array dipVals[], which is an array of 8 integers that can be accessed through indexing. For example dipVals[2] will retrieve the value of the third DIP switch. The value will be 1 when down and 0 when up.

NOTE: This function depends on the following variables to be defined globally. dipVals[] and prevDipVals[]


### void readTouch()
This function reads the state of the capacitive touch pads and compares them to their states the last time they were read to see if they were moved. This allows you to program certain actions to occur when you touch a pad. Within this function is a switch() statement that looks at each of the pads. Within each case is an if() statement that specifies whether the pressed or released. If you want something to occur when the switch is pressed, you will add your code to the "if" block of the switch you want, while if you want something to occur when it is released, you will add that code to the "else" block. If you want to access the actual values of the touch pads (ie. not just detecting state changes), they are stored in the array touchVals[], which is an array of 8 integers that can be accessed through indexing. For example touchVals[2] will retrieve the value of the third touch pad. The value will be 1 when pressed and 0 when not pressed.

NOTE: This function depends on the following variables to be defined globally. touchVals[] and prevTouchVals[]


### void readPots()
This function reads the two potentiometers on the side of the M.E.A.P. board. This function stores the values of these potentiometers in the array potVals[] which is an array of two integers that can be accessed through indexing. For example potVals[1] will retrieve the value of the second potentiometer. The value will vary between 0 when turned fully counterclockwise and 4095 when turned fully clockwise. 


NOTE: This function depends on the following variables to be defined globally. potVals[]