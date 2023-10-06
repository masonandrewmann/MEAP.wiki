The ESP32 has both a pseudorandom number generator and a random seed generator, giving us true random number generation! Behind the scenes the ESP32 uses its wifi sensor to sense a random signal strength and uses that as a seed to its pseudorandom number generator.

The default ESP32 random number generator function is a very slow function which may disrupt the audio rate so the Mozzi library provides us with another random number generator that executes faster.

The process for setting this up is as follows:
- include the mozzi random library
- generate a random seed using ESP32 randomSeed() function.
- generate a random number using ESP32 random() function
- use this random number to seed the Mozzi random function: xorshiftSeed()
- generate your random numbers using Mozzi's random number generator xorshift96()


```
#include <MozziGuts.h>
#include <mozzi_rand.h>

void setup() {
randomSeed(10); // this line will generate a random seed for the ESP32 random function

xorshiftSeed((long)random(1000));  // this line generates a random number using ESP32's random function and uses it as a seed for Mozzi's random algorithm

Serial.println(xorshift96()); // this will generate one true random number and print it to the serial monitor
}
```
