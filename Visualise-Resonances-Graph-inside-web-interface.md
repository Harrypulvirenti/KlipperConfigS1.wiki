One of the amazing features of Klipper is for sure Input Shaper but to use it we first need to measure the resonance of our printers and use the generated values to configure the Input Shaper properly.

This process can be quite long because not only involves a lot of preparation for the accelerometer mount and wiring but also require the execution of several commands.

Usually, we first need to run the resonance test on an axe using a command inside the Klipper console.
This command will generate a csv file containing all the data coming from the accelerometer and after this, we will use another command via SSH to generate the resonance graph that will be useful to understand if there is some problem with the printer.
The generated graph will be available to be downloaded via FTP.

This is a long and complicated process that can be simplified using the macro described in this guide.