The M.E.A.P. board has a package of 8 dip switches in the blue switch box near the power jack.

They are labelled as Switche #1 on the left through Switch #8 on the right

If you want to use the DIP switches, be sure that the readDIP() function from MEAP_Hardware_Test is included at the bottom of your program and that it is called within updateControl() by including the following line:

```
readDip();
```