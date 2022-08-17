On this page, we will describe in detail how to setup correctly the backup functionality built-in in this Klipper setup.
This functionality allows you to perform the backup of your `klipper_config` folder to a remote git repository in a manual way or also schedule a periodic backup of the configuration if changes are detected.

## Prerequisites

- Git installed on your pi
- [G-Code Shell Command Extension](https://github.com/th33xitus/kiauh/blob/master/docs/gcode_shell_command.md) installed via Kiauh on your pi

## How to setup the remote backup

The configuration of the remote backup functionality can be split into two parts.
In the first one, we will perform all the steps to correctly configure a Klipper macro to manually trigger the backup of the `klipper_config` folder.
In the second one, we will configure the pi to schedule a service that will automate the backup at a specific time of the day.

If you don't want to configure the auto backup and have a macro to trigger manually the remote backup is enough for you you can just skip the second part of the configuration.

### Remote backup via Klipper macro

This part of the configuration is the mandatory one so make sure to follow all the steps in the correct order.

**Step 1**

