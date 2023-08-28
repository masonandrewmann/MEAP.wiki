The easiest way to upload audio samples to M.E.A.P. is to convert them to a form that can be directly included in the code uploaded by the Arduino IDE. We could manually write out the data for each sample in an array in our .ino file, but a practical way to accomplish the same thing is to use a python script included in the Mozzi library which will do this for us and store it in a ".h" (header) file which can then be linked to our main .ino file in much the same way we include a library.

## Converting your sample

- First find a sample you want to upload to your M.E.A.P. board. Note that the board has limited memory and can only store short samples. If you try to upload too large of a sample, the Arduino IDE will give you an error when you try to upload your program.

- Use Audacity to convert your sample to the correct format
  - Open sample in Audacity
  - Change your project sample rate to 16384Hz. In version 3.3.3 go to Audacity > Preferences and click on the Audio Settings sub-menu. Click on the Project Sample Rate menu and select Other...  In the text box to the right, type in 16384.
  - Export your file in raw 8-bit PCM format
    -ff

