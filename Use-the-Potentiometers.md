The M.E.A.P. board has two general purpose potentiometers that can be programmed to control whatever you want, typically parameters that have continuously changing values such as volume, frequency, modulation amount etc.

The potentiometer nearest to the power plug is referred to as Pot #2 and the one further away as Pot #1.

If you want to use the potentiometers, be sure that the readPots() function from MEAP_Hardware_Test is included at the bottom of your program and that it is called within updateControl() by including the following line:

```
readPots();
```

This function will continuously read the value of the potentiometers and store the results within the potVals[] array.

If you want to use the values of the potentiometers, you just need to retrieve the values from these arrays:

```
int val1 = potVals[0]; // retrieving the value of Pot #1 and storing it in an arbitrary variable val1

int val2 = potVals[1]; // retrieving the value of Pot #2 and storing it in an arbitrary variable val2
```


Once you have retrieved this number, it is time to do something with it. The number will be a value between 0 when the pot is turned fully counter-clockwise and 4095 when it is turned fully clockwise. In most cases we will want to translate these numbers to a different range. For example we may want this pot to control the pitch of an oscillator from 100Hz when turned fully counterclockwise to 1000Hz when turned fully clockwise. Luckily there is a convenient arduino function called **map()** that will take care of this for us!