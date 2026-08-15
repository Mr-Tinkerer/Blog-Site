---
date: 2026-08-14T00:00:00
title: Automatic Laptop Battery Management
slug: Automatic-laptop-battery-management
description: Manually configuring the laptop battery is for losers. Let the system (bash script) do it for you.
tags:
  - Automation
  - Bash Script
  - Laptop
  - Linux
toc: true
---
## The Problem
Whenever I unplug my laptop, there is always some manual steps that I have to perform to optomize my laptop battery life. However, because they are done manually, I will usually forget to undo them when plugging in. Since my laptop is on Linux (CachyOS), I can automate this, I think. I haven't really plan this out yet. All I know for sure is that I want the plug/unplug scripts to automate the following:

- Changing power plan ([DMS](https://danklinux.com/) already handles this for me, but sometimes it doesn't work 100% of the times.)
- changing my laptop monitor brightness
- setting my laptop monitor refresh rate. (depending on the window manager used. For me, it's [Niri](https://github.com/niri-wm/niri))

There might be more I want it to do, but this will work for now.
## How to do this?
I got a plan, but I got to find a way to execute this. A quick search online leads me to [this answer](https://unix.stackexchange.com/a/227967) by [Klaatu von Schlacker](https://unix.stackexchange.com/users/101622/klaatu-von-schlacker). What he suggest is to create a udev rule that will detect the change. To do this, I will have to first see what udev sees by running `sudo udevadm monitor`. This will output every device actions that udev monitors. So this is what udev sees when I unplug my laptop:

```
KERNEL[3785.000713] change   /devices/pci0000:00/0000:00:1f.0/ACPI0003:00/power_supply/ACAD (power_supply)
UDEV  [3785.050583] change   /devices/pci0000:00/0000:00:1f.0/ACPI0003:00/power_supply/ACAD (power_supply)
KERNEL[3786.035605] change   /devices/LNXSYSTM:00/LNXSYBUS:00/PNP0A08:00/device:05/PNP0C0A:00/power_supply/BAT1 (power_supply)
UDEV  [3786.045258] change   /devices/LNXSYSTM:00/LNXSYBUS:00/PNP0A08:00/device:05/PNP0C0A:00/power_supply/BAT1 (power_supply)
```

And this is what it sees when I plug in my laptop:

```
KERNEL[3792.641768] change   /devices/pci0000:00/0000:00:1f.0/ACPI0003:00/power_supply/ACAD (power_supply)
UDEV  [3792.656955] change   /devices/pci0000:00/0000:00:1f.0/ACPI0003:00/power_supply/ACAD (power_supply)
KERNEL[3793.640399] change   /devices/LNXSYSTM:00/LNXSYBUS:00/PNP0A08:00/device:05/PNP0C0A:00/power_supply/BAT1 (power_supply)
UDEV  [3793.641370] change   /devices/LNXSYSTM:00/LNXSYBUS:00/PNP0A08:00/device:05/PNP0C0A:00/power_supply/BAT1 (power_supply)
```

Now while this does seem like a whole bunch of garabge, the importent part is the last bit. Specifically the `/power_supply/ACAD (power_suppply)` and the `/power_supply/BAT1 (power_supply)`.  They are the udev  devices I will need to get more info on via `sudo udevadm info --path=/sys/class/power_supply/ACAD` and `sudo udevadm info --path=/sys/class/power_supply/BAT1`.  This is what they looked like:

```
sudo udevadm info --path=/sys/class/power_supply/BAT1
P: /devices/LNXSYSTM:00/LNXSYBUS:00/PNP0A08:00/device:05/PNP0C0A:00/power_supply/BAT1
M: BAT1
R: 1
J: +power_supply:BAT1
U: power_supply
T: power_supply
E: DEVPATH=/devices/LNXSYSTM:00/LNXSYBUS:00/PNP0A08:00/device:05/PNP0C0A:00/power_supply/BAT1
E: DEVTYPE=power_supply
E: POWER_SUPPLY_NAME=BAT1
E: POWER_SUPPLY_TYPE=Battery
E: POWER_SUPPLY_STATUS=Discharging
E: POWER_SUPPLY_PRESENT=1
E: POWER_SUPPLY_TECHNOLOGY=Li-ion
E: POWER_SUPPLY_CYCLE_COUNT=54
E: POWER_SUPPLY_VOLTAGE_MIN_DESIGN=15560000
E: POWER_SUPPLY_VOLTAGE_NOW=17246000
E: POWER_SUPPLY_CURRENT_NOW=1577000
E: POWER_SUPPLY_CHARGE_FULL_DESIGN=4890000
E: POWER_SUPPLY_CHARGE_FULL=4610000
E: POWER_SUPPLY_CHARGE_NOW=4603000
E: POWER_SUPPLY_CAPACITY=100
E: POWER_SUPPLY_CAPACITY_LEVEL=Normal
E: POWER_SUPPLY_MODEL_NAME=GAD-640
E: POWER_SUPPLY_MANUFACTURER=COSMX40
E: POWER_SUPPLY_SERIAL_NUMBER=2128
E: SUBSYSTEM=power_supply

❯ sudo udevadm info --path=/sys/class/power_supply/ACAD
P: /devices/pci0000:00/0000:00:1f.0/ACPI0003:00/power_supply/ACAD
M: ACAD
J: +power_supply:ACAD
U: power_supply
T: power_supply
E: DEVPATH=/devices/pci0000:00/0000:00:1f.0/ACPI0003:00/power_supply/ACAD
E: DEVTYPE=power_supply
E: POWER_SUPPLY_NAME=ACAD
E: POWER_SUPPLY_TYPE=Mains
E: POWER_SUPPLY_ONLINE=0
E: SUBSYSTEM=power_supply
```

While they also look like gibberish, the important lines are the ones that start with `E:`, as they're the enviorment variables lines. So after keeping an eye on both of those content while plugging/unplugging the charger, I found the enviorment variable to use. The `POWER_SUPPLY_ONLINE`, inisde the `/power_supply/ACAD`, was the one that set to `0` when unplugged, and `1` when plugged in. 

## Create and test the system.
Now that I know what system watches the charger status, and what to watch for, now I can connect something to it. To do that, I would have to create a new udev rule. The rule will be based on the info from the `sudo udevadm info --path=/sys/class/power_supply/ACAD` output. Now I can just piggyback the rule in the answer I found, which is `SUBSYSTEM=="power_supply", ENV{POWER_SUPPLY_STATUS}=="Charging", RUN+="/path/to/some/script.sh"`. I would just need to change the enviorment variable to be `POWER_SUPPLY_ONLINE`, and the `RUN` to make a temporary file. That would make the command be `SUBSYSTEM=="power_supply", ENV{POWER_SUPPLY_ONLINE}==1, RUN+="touch /tmp/charging"`. 

Now I would just need to put this into a file called `80.power.rules` inside the `/etc/udev/rules.d`. But I don't know how to apply the new rule. But a quick  search shows that [the answer](https://unix.stackexchange.com/a/39371) from [Ignacio Vazquez-Abrams](https://unix.stackexchange.com/users/9785/ignacio-vazquez-abrams), which is `sudo udevadm control --reload-rules && sudo udevadm trigger`. However, unplugging and plugging in the power cable did nothing. That's when I realized that `RUN` is trying to execute a file, not a command. So I changed it to `RUN+="/bin/sh -c 'touch /tmp/charging'"`. But that still didnt work. I did ran `/bin/sh -c 'touch /tmp/charging'`  inside a normal shell, and it worked, so something is wrong with the rule now. Turns out that the `1` has to be a string (`"1"`).

So the working udev rule is `SUBSYSTEM=="power_supply", ENV{POWER_SUPPLY_ONLINE}=="1", RUN+="/bin/sh -c 'touch /tmp/charging'"`. But that's only for when the charger is plugged in. What about being unplugged? Well, I can just append the `80.power.rules` file to include a new udev. The new rule is the opposite of the previous one. `SUBSYSTEM=="power_supply", ENV{POWER_SUPPLY_ONLINE}=="0", RUN+="/bin/sh -c 'touch /tmp/charging-NO'"`. Unsurprisingly, that one worked as well. 

## Commands Prep
With the udev rules ready, the next thing is to write the script. However, before I can do that, I need to get all of the commands working properly first. The first command on that controls the power plan. To get that, I need to know what power system that [DMS](https://danklinux.com/) is using.  A quick search on [their docs](https://danklinux.com/docs/dankmaterialshell/cli-doctor?_highlight=power#power-profiles-daemon) shows that it's either `power-profiles-daemon` or `tuned`, with `power-profiles-daemon` being the one that's installed.

Running `powerprofilesctl list` shows the three power profiles on my system.

```
powerprofilesctl list
* performance:
    CpuDriver:	intel_pstate
    Degraded:   no

  balanced:
    CpuDriver:	intel_pstate
    PlatformDriver:	placeholder

  power-saver:
    CpuDriver:	intel_pstate
    PlatformDriver:	placeholder
```

To manually set one, I can run `powerprofilesctl set <PROFILE>`. So if I want to set it to power saving mode, for example, the command would be `powerprofilesctl set power-saver`. Running `powerprofilesctl get` shows the current profiles. That makes changing the power plan crossed of the list.
- ~~Changing power plan ([DMS](https://danklinux.com/) already handles this for me, but I still want to script to do it incase I migrate away from it)~~

The next thing on the list is the display brightness. Going back to the [DMS Wiki](https://danklinux.com/docs/dankmaterialshell/cli-brightness) shows me that there is a section for controling the brightness via the cli. Running `dms brightness list` shows me that there are two devices I can control the brightness of. 

```
dms brightness list
Device                       Class         Name               Brightness
─────────────────────────────────────────────────────────────────────────────
leds:phy0-led                leds          phy0-led           100%
backlight:intel_backlight    backlight     intel_backlight    100%
```

Now I can read the wiki to find out what ech one means, or I can guess. To control them, I run `dms brightness set <DEVICE_NAME> <BRIGHTNESS PERCENTAGE>`. So I ran `dms brightness set leds:phy0-led 50` and saw that nothing changed. I then reran it with `backlight:intel_backlight` and saw my laptop monitor dimmed. So that one can now be crossed off the list.
- ~~changing my laptop monitor brightness~~

The next one is the display refresh rate. To do that, I would need to modify the niri config file. The problem with that is that DMS handles the output in a seperate way for controling profiles. So it would be best to use DMS to handle that instead. The best way to do that is by creating seperate profiles in the DMS GUI. One profile would be for the plugged in mode, and the other will be for the unplugged mode. 

I have already created profiles simillar to this, but with a different idea in mode, hence the different name.  But my unplugged mode is `dms ipc outputs setProfile "Single Laptop Mode"`, and my plugged mode is `dms ipc outputs setProfile "Dual Monitors"`.  Now I can cross that one off the list.
- ~~setting my laptop monitor refresh rate. (depending on the window manager used. For me, it's [Niri](https://github.com/niri-wm/niri))~~

## Script Writing time
Since the script will just be running three commands, it won't be anything speical. Both of the scripts will be living at `/opt/scripts`.

This is the script for when the charger is unplugged.
```bash
#!/bin/bash

#set the power profile to be power saving
powerprofilesctl set power-saver

#set the monitor brightness and refresh rate
dms ipc outputs setProfile "Single Laptop Mode"
dms brightness set backlight:intel_backlight 40
```

And this is the script for when the charger is plugged.
```bash
#!/bin/bash

#set the power profile to be performance
powerprofilesctl set performance

#set the monitor brightness and refresh rate to be better
dms ipc outputs setProfile "Dual Monitors"
dms brightness set backlight:intel_backlight 100
```

now I just need to update the udev rule to point to these scripts.

```
SUBSYSTEM=="power_supply", ENV{POWER_SUPPLY_ONLINE}=="1", RUN+="/opt/scripts/auto_plugged.sh"
SUBSYSTEM=="power_supply", ENV{POWER_SUPPLY_ONLINE}=="0", RUN+="/opt/scripts/auto_unplugged.sh"
```

But it didn't worked. Turns out that the commands don't like it when it's being run by root. so I need to automatically switch to the current login user. So I made this string of pipes to filter out the username of the user login, excluding root `who | grep -v "root" | awk '{print $1}'`.  Then I resued the `run_as_user` function from the [[Creating an (Almost) Friction-less Gaming VM in Linux]] script to run the commands as teh current user. This made the script worked properly, kinda. Now the problem is that some of the commands won't be trigger properly. 

I couldn't figure out how to deal with that properly, so I looked for another option that all runs in the user level. I couldn't find one, so I just gave up and instead ask Google's Gemini to write the script for me. This is what it wrote:

```bash
#!/bin/bash

## Ensure the script is run at the user level (not as root)
if [ "$EUID" -eq 0 ]; then
    echo "Error: This script must be run at the user level, not as root." >&2
    exit 1
fi

plugged_actions () {
    echo "Charger plugged in. Applying performance settings..."
    # Set power level to performance
    powerprofilesctl set performance

    # Set brightness to 100
    dms brightness set backlight:intel_backlight 100

    # Set display profile to dual
    dms ipc outputs setProfile 'Dual Monitors'
}

unplugged_actions () {
    echo "Charger unplugged. Applying power-saving settings..."

    # Set power level to power saving
    powerprofilesctl set power-saver

    # Set brightness to 50
    dms brightness set backlight:intel_backlight 50

    # Set display profile to single
    dms ipc outputs setProfile 'Single Laptop Mode'
}

## Check initial charger state and run actions once on startup
LINE_POWER_PATH=$(upower -e | grep 'line_power' | head -n 1)
LAST_STATE=""

if [ -n "$LINE_POWER_PATH" ]; then
    IS_ONLINE=$(upower -i "$LINE_POWER_PATH" | grep "online:" | awk '{print $2}')
    LAST_STATE="$IS_ONLINE"

    echo "Initial charger state: online = $IS_ONLINE"
    if [ "$IS_ONLINE" = "yes" ]; then
        plugged_actions
    elif [ "$IS_ONLINE" = "no" ]; then
        unplugged_actions
    fi
fi

echo "Starting advanced charger monitor... Listening for power state changes."

## Monitor power supply events using upower
upower --monitor | while read -r line; do
    if echo "$line" | grep -q "line_power"; then
        LINE_POWER_PATH=$(upower -e | grep 'line_power' | head -n 1)

        if [ -n "$LINE_POWER_PATH" ]; then
            IS_ONLINE=$(upower -i "$LINE_POWER_PATH" | grep "online:" | awk '{print $2}')

            # Only trigger if the state actually changed
            if [ "$IS_ONLINE" != "$LAST_STATE" ]; then
                LAST_STATE="$IS_ONLINE"

                if [ "$IS_ONLINE" = "no" ]; then
                    unplugged_actions

                elif [ "$IS_ONLINE" = "yes" ]; then
                    plugged_actions
                fi
            fi
        fi
    fi
done

```

I have set Niri to autolaunch this script every time I log in. Since then, I haven't had any issues with it so far.