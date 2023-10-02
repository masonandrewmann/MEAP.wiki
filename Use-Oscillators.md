The first part of your code is your ``#include`` statements. This tells your sketch what libraries, wavetables or additional files you will be using for your sketch. You will always include MozziGuts.h, which contains the core of the Mozzi library, and Mux.h which controls some hardware that allows you to read your DIP switches and touch keyboard. If you want to use certain Mozzi functions you will often need to include their .h files here. For example, if you want to use Mozzi oscillators you need to include Oscil.h too.

```
#include <MozziGuts.h>
#include <Mux.h>
#include <Oscil.h>
```

In this section you can also include any wavetables you plan on using. You can find all your wavetable options in libraries > Mozzi-master > tables.

```
#include <tables/sin8192_int8.h> // loads sine wavetable
```

After your includes, your control rate gets set. This is the number of times per second the updateControl() function executes. The default value is 64, but you can set it to any number here. It is recommended to set it to a power of 2.

```
#include <MozziGuts.h>
#include <Mux.h>
#include <Oscil.h>
```

Next we need to create an oscillator object using this template ``Oscil<table_size, update_rate> osc1(table_data) ``.
Table size is the number of samples in your wavetable. In our case the wavetable sin8192_int8.h has ``8192`` samples. 
This Oscil will be operating as an audio generator, so the update rate will be ``AUDIO_RATE`` (the sampling rate of M.E.A.P.)
The table_data is an array which you can find the name of in the table file included at the top of the sketch. If you look in Mozzi-master/tables/sin2048_int8.h, you’ll find ``SIN2048_DATA``.

```
Oscil<SIN8192_NUM_CELLS, AUDIO_RATE> mySine(SIN8192_DATA);


```