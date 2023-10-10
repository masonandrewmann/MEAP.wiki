There are several ways to control the volume of a sound in M.E.A.P. and all require at least a basic understanding of data-types.

Suppose that we have an oscillator that we want to control the volume of. This oscillator outputs full-scale 8-bit audio (numbers between +/-127). 

The simplest way to control the audio of this oscillator is to divide each sample by some number. Maybe we want the oscillator to be half the volume of its default value. We might have a line that looks like the following within our updateAudio() function.

```
  return MonoOutput::from8Bit(mySine.next() / 2);
```

This approach will be successful in decreasing the volume of our sine wave, but it also effectively reduces its bitrate, causing us to lose fidelity. Once we divide by two, the sine wave's values will be between +/-63, essentially turning this 8-bit sine wave into a 4-bit sine wave, which will be introduce noise and distortion into the signal.


If we want to preserve the fidelity of our signal, a better approach is to upscale our signal. This approach involves the multiplication of our 8-bit sine wave by another 8-bit number, resulting in a 16-bit number (when an x-bit number and a y-bit number are multiplied, the resulting number has a bitrate of x + y). We can use an unsigned 8-bit value for this volume scalar (define your variable with type "int") and give it a value between 0 and 255).

```
int myVolume = 127; // volume with 0 being silence and 255 being full volume
int myOutput = mySine.next() * myVolume;
```

Because our output value is no longer 8-bit we can't use the MonoOutput::from8bit() function we used before. It is best to use the MonoOutput::fromAlmostNbit() function. This allows you to set an arbitrary bitrate for your output value and the program will take care of converting it to the bitrate required by the DAC. In our case, we multiplied two 8-bit numbers together, therefore we have a 16-bit result so we need to tell this to the function. The function takes two inputs; first the bitrate of your signal, and second the signal itself.

```
return MonoOutput::fromAlmostNBit(myOutput);
```


