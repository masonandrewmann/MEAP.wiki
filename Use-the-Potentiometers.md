The M.E.A.P. board has two general purpose potentiometers that can be programmed to control whatever you want, typically parameters that have continuously changing values such as volume, frequency, modulation amount etc.

The potentiometer nearest to the power plug is referred to as Pot #2 and the one further away as Pot #1.

If you want to use the potentiometers, be sure that the readPots() function from MEAP_Hardware_Test is included at the bottom of your program and that it is called within updateControl() by including the following line:

```
readPots();
```

Also be sure that the potVals[] array is declared at the top of your code.
```
int potVals[] = {0, 0};
```

All of this is done in the MEAP_Hardware_Test example so it is usually best to just use that program as a template.

This function will continuously read the value of the potentiometers and store the results within the potVals[] array.

If you want to use the values of the potentiometers, you just need to retrieve the values from these arrays:

```
int val1 = potVals[0]; // retrieving the value of Pot #1 and storing it in an arbitrary variable val1

int val2 = potVals[1]; // retrieving the value of Pot #2 and storing it in an arbitrary variable val2
```


Once you have retrieved this number, it is time to do something with it. The number will be a value between 0 when the pot is turned fully counter-clockwise and 4095 when it is turned fully clockwise. In most cases we will want to translate these numbers to a different range. For example we may want this pot to control the pitch of an oscillator from 100Hz when turned fully counterclockwise to 1000Hz when turned fully clockwise. Luckily there is a convenient arduino function called **map()** ([documented in the arduino API here](https://www.arduino.cc/reference/en/language/functions/math/map/))that will take care of this for us!

This function takes in a number in one range, translates it to another range and returns the result.

The map() function has 5 arguments. 

```
map(in_val, in_min, in_max, out_min, out_max)
```

The first argument is the value that we want to map to another range. In our case this will typically be the output value of our potentiometer; potVals[0] or potVals[1].

The second and third arguments are the minimum and maximum values of the input range. When using this function with potentiometers, these values will almost always be 0 and 4095 respectively.

The fourth and fifth arguments are the minumum and maximum values of the desired output range. In our example scenario the minumum value will be 100 and the maximum will be 1000.

The function will return a number in this new range. The following line of code will map the raw output from Pot #1 to be within a range of 100 to 1000. It then uses the result to control the frequency of an oscillator.

```
int myFreq = map(potVals[0], 0, 4095, 100, 1000);
mySine.setFreq(myFreq);
```

NOTE: The map function only deals with integers, giving decimal values to the function or expecting decimal results (such as setting the output range between 0 and 1) will likely give unexpected results.