One of the amazing features of Klipper is for sure Input Shaper but to use it we first need to measure the resonance of our printers and use the generated values to configure the Input Shaper properly.

This process can be quite long because not only involves a lot of preparation for the accelerometer mount and wiring but also require the execution of several commands.

Usually, we first need to run the resonance test on an axe using a command inside the Klipper console.
This command will generate a csv file containing all the data coming from the accelerometer and after this, we will use another command via SSH to generate the resonance graph that will be useful to understand if there is some problem with the printer.
The generated graph will be available to be downloaded via FTP.

This is a long and complicated process that can be simplified using the macro described in this guide.

## Prerequisites

- Basic knowledge of shell commands
- Python3 installed and tested on your pi
- [G-Code Shell Command Extension](https://github.com/th33xitus/kiauh/blob/master/docs/gcode_shell_command.md) installed via Kiauh on your pi

## What this macro will do

As described before, the goal of this macro is to simplify the process of generating and visualising the resonance graph of the axe that you just tested.
After finishing the setup the macro will perform 3 actions:

- Home all the axis
- Launch the resonance test command on the provided axe to generate the csv file
- Run a python script that will generate the graph for us and move both the csv and the generated graph into this path `~/klipper_config/resonances`

Since both the csv and the graph will be in a path that is accessible via the web interface of MainsailOS of Fluidd it will be also possible to download or visualise both files without the need of connecting in FTP to the Raspberry Pi.


