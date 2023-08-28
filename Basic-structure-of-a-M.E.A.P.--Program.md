Every program you upload to your M.E.A.P. board will have several functions in it.

## Fundamental structure of an Arduino program

There are two functions that form the basis of all Arduino programs: setup() and loop()

### setup()

The setup() function runs once every time your program is started: ie. when you first upload it, press the reset button, or disconnect and reconnect power. This is where you want to write initialization code that only needs to be run once, such as setting up the serial port, setting initial values to variables or arrays and setting up Mozzi objects such as oscillators or envelopes.

### loop()

Once the setup() function has run, the loop() function will run repeatedly forever. Code will be executed one line at a time from top to bottom and once the last line of code has run, the program will jump back up to the top of loop() and repeat the process. This is where the meat of your program will live. You may include code here that waits for you to press a button and triggers a note when you do so, or code that randomly changes the frequency of an oscillator twice per second or anything else at all!

## Mozzi callback functions

