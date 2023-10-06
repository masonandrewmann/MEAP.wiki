The ESP32 has both a pseudorandom number generator and a random seed generator, giving us true random number generation! Behind the scenes the ESP32 uses its wifi sensor to sense a random signal strength and uses that as a seed to its pseudorandom number generator.

The default ESP32 random number generator function is a very slow function which may disrupt the audio rate so the Mozzi library provides us with another random number generator that executes faster.

The process for setting this up is as follows:
- generate a random seed using ESP32 randomSeed() function.
- generate a random number using ESP32 random() function
- use this random number to seed the Mozzi random function: xorshiftSeed()
- generate your random numbers using Mozzi's random number generator xorshift96()