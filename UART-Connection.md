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

In this case, `serial0` is representing our GPIO UART connection and `serial1` is our Bluetooth serial connection.
`ttyS0` is the `mini UART` protocol and `ttyAMA0` is the `PL011 UART` protocol.

As we can notice from the image above our `serial0` is mapped to `ttyS0` so we need to change this setting too.

To swap the UART ports, open file config.txt as shown below:

```Shell
sudo nano /boot/config.txt
```

After this add one of the following settings in the configuration file if you are using a Raspberry Pi 3:

```Shell
dtoverlay = pi3-miniuart-bt
```

or

```Shell
dtoverlay = pi3-disable-bt
```

or if you are using a Raspberry Pi 4 the following one

```Shell
enable_uart=1
dtoverlay=disable-bt
```

Save with `Ctrl+O` and reboot your Pi.

After the reboot, run again the following command to check the mapping of our UART Protocols:

```Shell
ls -l /dev
```

If you see an output like the following one it means that you successfully assigned the right protocol to the GPIO Pins UART connection:

![](https://i.imgur.com/rQVlH7P.png)

> Note:
Is also possible that you find the UART Protocol correctly configured from the beginning.
If you find that the output of the `ls -l /dev` is like the one shown above you are already good to go.

More details about the Raspberry Pi 3 UART protocol can be found [here](https://www.electronicwings.com/raspberry-pi/raspberry-pi-uart-communication-using-python-and-c)

### Step 3 - Update the Klipper printer.cfg file

This step is straightforward as we just need to update our printer.cfg configuration file with the following settings for the mcu

```Shell
[mcu]
# Previously was serial: /dev/serial/by-id/usb-1a86_USB_Serial-if00-port0
serial: /dev/ttyAMA0
restart_method: command
```
## Wiring

For this step, we need 3 wires to connect the Raspberry with the Motherboard of the printer.
In general, is recommended to have the shorter possible cables but, in case you need to place the Raspberry far away from the printer, is possible to use shield cables.
This is because a long cable is more prone to suffer from interference that can cause errors of communication between the Raspberry and the Printer.

I strongly recommend to use some good quality USB cable, cut it and replace the USB connectors with some female Dupont ones.

These are the parts that we need:

<img src="https://i.imgur.com/aXgETdf.jpg" alt="connector" height="600"/>

<img src="https://i.imgur.com/ECkMKmc.jpg" alt="cable" height="600"/>

### Step 4 - Wiring the Raspberry Pi

Now let's start with the preparation of the connection for the Raspberry side.

This is the pinout of a Raspberry Pi

<img src="https://i.imgur.com/hRAUWa1.png" alt="cable" height="600"/>


We need to use pins 6, 8 and 10 so in this case since the pins are aligned I suggest preparing a Dupont connector with at least 3 slots like the following one:

<img src="https://i.imgur.com/3thpIYS.jpg" alt="cable" height="600"/>


I also suggest using black wire as the ground one so it will be easier to understand how to plug the connector to the Raspberry Pi later on.

<img src="https://i.imgur.com/WuuX4En.jpg" alt="cable" width="600"/>

### Step 5 - Wiring the Printer Motherboard

Now is time to connect the Raspberry to the Printer Motherboard and for this step you need to locate the TX and RX pins inside your motherboard.

We need to connect the TX of the Raspberry Pi with the RX of the Motherboard and the RX of the Raspberry Pi with the TX of the Motherboard.
We will also need to connect the ground pin of the Raspberry Pi with the ground pin of the Motherboard.

For our Creality Ender 3 S1 stock motherboard the pins that we need are located inside the display connector so in this case we just need the pinout of this cable instead of the pinout of the entire motherboard.

Prepare your cable cutting it to be as short as possible and as Dupont connector, I suggest using the single pin ones.

Route your cable to the motherboard as shown:

<img src="https://i.imgur.com/RqH1hkZ.jpg" alt="cable" width="600"/>

And connect the pins to the motherboard display connector as shown:

![](https://i.imgur.com/EzUxsaa.png =600x)

<img src="https://i.imgur.com/EzUxsaa.png" alt="cable" height="600" width="auto"/>

<img src="https://i.imgur.com/N4kvNGv.jpg" alt="cable" height="600"/>

Done!

## Updating the Motherboard firmware

### Step 6 - Flash the motherboard

We have one last step, update the printer motherboard firmware to be able to communicate via serial communication instead of USB.

To prepare the firmware correctly use update the configuration using the `make menuconfig` command and change the following settings:

- Select "Enable extra low-level configuration options"
- Serial (on USART2 PA3/PA2)

Now we just need to build the firmware, flash it and enjoy your printer!