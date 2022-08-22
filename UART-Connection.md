USB is the most common way of communication between our Raspberry Pi and the Mainboard of the 3D Printer but there is another possibility.
It is possible to connect the Mainboard of the 3D Printer with the Raspberry directly via UART using a couple of wires.
This will allow us to integrate the Raspberry inside the printer and have the connection cable running inside the printer instead of using the external USB Connection.

## Prerequisites
- 3 Wires to connect the Mainboard to the Raspberry GPIO pins
- Connectors

## Preparation of the Raspberry Pi

### Step 1 - Enable the Serial communication

To allow the Raspberry Pi to communicate with the Mainboard we need to enable the UART communication.
To do so connect in ssh with your Pi and digit the following command:

```Shell
sudo raspi-config
```

You should see now a configuration interface like the following one in which you have to select `Interfacing Options`

![](https://i.imgur.com/njWC3hO.png)

After you have to select the `Serial` option

![](https://i.imgur.com/Di5Q0EL.png)

Now you will be asked for the login shell to be accessible over Serial, select No shown as follows

![](https://i.imgur.com/kTs5za9.png)

And as last question press yes when asked to enable the Serial port

![](https://i.imgur.com/tteUGE1.png)

Reboot the Pi to apply the changes.

### Step 2 - Mapping the right UART protocol to the GPIO Pins

To put it simply The Raspberry Pi have two UART Protocols built-in: `PL011 UART` and `mini UART`.
We want to use the first one with our serial connection because it has better performance so we need to check that this protocol is assigned to the GPIO pins instead of being used for Bluetooth as per default.

If we run the following command

```Shell
ls -l /dev
```

And we look for `serial0` and `serial1` we should find something like this:

![](https://i.imgur.com/2mdpTRt.png)
