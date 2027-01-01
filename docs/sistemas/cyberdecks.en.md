---
layout: default
permalink: /sistemas/cyberdecks.html
---

# Cyberdecks

## Clockwork uConsole { #uconsole }

### Links

* [uConsole - Official Repository](https://github.com/clockworkpi/uConsole/): Contains official system images as well as board schematics.
* Firmware:
    * [Official](https://github.com/clockworkpi/uConsole?tab=readme-ov-file#uconsole-os-images)
    * [Bookworm 6.12.y for the uConsole and DevTerm](https://forum.clockworkpi.com/t/bookworm-6-12-y-for-the-uconsole-and-devterm/15847)
    * [Trixie 6.12.y for the uConsole and DevTerm](https://forum.clockworkpi.com/t/trixie-6-12-y-for-the-uconsole-and-devterm/19457)
    * [RetroPie 6.12.y for uConsole and DevTerm CM4](https://forum.clockworkpi.com/t/retropie-6-12-y-for-uconsole-and-devterm-cm4/13572)
* [10 things to do after you get your ClockworkPi uConsole](https://github.com/cjstoddard/Clockworkpi-uConsole)
* [Just received my uConsole, now what? A list of links of interest](https://forum.clockworkpi.com/t/just-received-my-uconsole-now-what-a-list-of-links-of-interest/15322)
* [uConsole micro antenna 0.2 mount](https://www.printables.com/model/735257-uconsole-micro-antenna-02-mount)
* [Forum](https://forum.clockworkpi.com/c/uconsole/30):
    * [RTL-SDR Extension Board with USB HUB and RTC](https://forum.clockworkpi.com/t/rtl-sdr-extension-board-with-usb-hub-and-rtc/14804)
* Expansion Modules:
    * [μHub](https://github.com/dotcypress/uhub): μHub is a USB hub expansion card.
    * [μPico](https://github.com/dotcypress/upico): μPico is a RP2040 powered expansion card.
    * [uConsole AIO V2](https://hackergadgets.com/products/uconsole-aio-v2). [Board setup Guide](https://hackergadgets.com/pages/hackergadgets-uconsole-rtl-sdr-lora-gps-rtc-usb-hub-all-in-one-extension-board-setup-guide).
* Components/Parts:
    * [Trackball](https://es.aliexpress.com/item/32809078191.html)

### Applications

* [Tar1090](https://forum.clockworkpi.com/t/tar1090-for-uconsole-monitor-live-planes-in-your-area/17562): Web interface for displaying nearby aircraft on a map in real time using ADS-B data from decoders such as readsb or dump1090-fa.

## CardputerZero

### Links

- [CardputerZero Guide](https://docs.m5stack.com/en/compute/cardputerzero/usage)
- [CardputerZero Application Development Guidelines](https://cardputer.cc/#/documents/cp0-dev)

### Applications

- [Store catalog](https://cardputer.cc/): Online catalog of applications for the CardputerZero.
- [Ground0](https://github.com/Irak4t0n/Ground0): An alternative home screen for the CardputerZero that lets you search for apps, browse them by category, and update them individually.
- [RaspyJack](https://github.com/7h30th3r0n3/Raspyjack): A portable toolkit for auditing network security from a Raspberry Pi or a CardputerZero.
- [Ultimate Remote for Cardputer ADV / ZERO](https://github.com/geo-tp/Ultimate-Remote): A universal infrared remote with an extensive database of remote profiles and support for Flipper-IRDB files.

### Distributions

- [Gh0st OS](https://github.com/therezor/CardPuterZeroOS): An alternative operating system for the CardputerZero, with a redesigned interface and support for its applications.

## Raspad

### Links

* SunFounder Wiki

    * [Replace HDMI cable tutorial](http://wiki.sunfounder.cc/index.php?title=Replace_HDMI_cable_tutorial)
    * [Replace power USB cable tutorial](http://wiki.sunfounder.cc/index.php?title=Replace_power_USB_cable_tutorial)
    * [The touch screen does not work properly FAQ](http://wiki.sunfounder.cc/index.php?title=The_touch_screen_does_not_work_properly_FAQ)
    * [Install the fan for Raspad](http://wiki.sunfounder.cc/index.php?title=Install_the_fan_for_Raspad): [Alternative STL files](https://www.thingiverse.com/thing:3074407).

* Installing Android

    * [Install Android on his Raspberry Pi](https://howtoraspberrypi.com/install-android-raspberry-pi/)

* Screen calibration

    * [https://www.facebook.com/groups/192987478051513/permalink/233950007288593/](https://www.facebook.com/groups/192987478051513/permalink/233950007288593/)

* Right-click

    * [Raspberry Ri Touch Screen setup right click with twofing – Raspbian Jessie](https://maker-tutorials.com/en/raspberry-ri-touch-screen-setup-right-click-with-twofing/)

### Setup

#### Base system

[Raspbian](https://downloads.raspberrypi.org/raspbian_latest)

#### Touchscreen digitizer

The factory firmware for the touchscreen digitizer has issues. Follow the update instructions on the SunFounder wiki: [The touch screen does not work properly FAQ](http://wiki.sunfounder.cc/index.php?title=The_touch_screen_does_not_work_properly_FAQ)

#### On-screen keyboard

Install the `matchbox-keyboard` package.

#### Right-click

To emulate a right mouse click, follow these steps (sources: [1](https://maker-tutorials.com/en/raspberry-ri-touch-screen-setup-right-click-with-twofing/) y [2](https://www.diskiopi.com/forum/viewtopic.php?id=30)):

1. Install the following packages:
    ``` bash
    $ sudo apt-get update && sudo apt-get install build-essential libx11-dev libxtst-dev libxi-dev x11proto-randr-dev libxrandr-dev xserver-xorg-input-evdev xinput-calibrator
    ```
2. Download and extract the twofing source code:
    ``` bash
    $ wget http://plippo.de/dwl/twofing/twofing-0.1.2.tar.gz
    $ tar -xvzf twofing-0.1.2.tar.gz
    $ cd twofing-0.1.2
    ```
3. Build and install twofing:
    ``` bash
    $ make && sudo make install
    ```
4. Create `/etc/udev/rules.d/70-touchscreen-ilitek.rules` with the following contents:
    ```
    SUBSYSTEMS=="usb",ACTION=="add",KERNEL=="event*",ATTRS{idVendor}=="222a",ATTRS{idProduct}=="0001",SYMLINK+="twofingtouch",RUN+="/bin/chmod a+r /dev/twofingtouch"
    KERNEL=="event*",ATTRS{name}=="ILITEK Multi-Touch-V3000",SYMLINK+="twofingtouch",RUN+="/bin/chmod a+r /dev/twofingtouch"
    ```
5. Create `/usr/share/X11/xorg.conf.d/90-touchinput.conf` with the following contents:
    ```
    Section "InputClass"
    Identifier "calibration"
    Driver "evdev"
    MatchProduct "ILITEK ILITEK-TP"
    MatchDevicePath "/dev/input/event*"
    Option "Emulate3Buttons" "True"
    Option "EmulateThirdButton" "1"
    Option "EmulateThirdButtonTimeout" "750"
    Option "EmulateThirdButtonMoveThreshold" "30"
    EndSection
    ```
6. Create `/etc/udev/rules.d/ 99-input-tagging.rules` with the following contents:
    ```
    ACTION=="add", KERNEL=="event*", SUBSYSTEM=="input", TAG+="systemd", , ENV{SYSTEMD_ALIAS}+="/sys/subsystem/input/devices/$env{ID_SERIAL}"
    ```
7. Create `~/.config/autostart/twofing.desktop` with the following contents:
    ```
    [Desktop Entry]
    Type=Application
    Name=Twofing
    Exec=twofing
    StartupNotify=false
    ```

## Pi-top

### Links

* [pi-top-install](https://github.com/rricharz/pi-top-install): Scripts for controlling Pi-top hardware such as the screen brightness keys and power button on official Raspbian.
* [pi-top-battery-status](https://github.com/rricharz/pi-top-battery-status): Shows the Pi-top battery status on Raspbian.
* [Pi-Top battery firmware / battery issues](https://www.riscosopen.org/forum/forums/5/topics/8989)

## Crankshaft

### Updating the distribution

1. Download the latest version from the [releases page](https://github.com/opencardev/crankshaft/releases).
2. Copy the ZIP archive or, preferably, the extracted .img and .md5 files to the root of a FAT32-formatted USB drive.
3. Connect the USB drive to the Raspberry Pi before booting.
4. The update process (described in the [upgrade instructions](https://github.com/opencardev/crankshaft/wiki/Installing-and-Updating#upgrade-via-usb-stick)) takes a while and requires several reboots. Wait for the system to finish booting.
5. Install the Mausberry Car Switch script:

    1. Save the following script as `/etc/switch.sh`:

        ```bash
        #!/bin/bash

        #this is the GPIO pin connected to the lead on switch labeled OUT
        GPIOpin1=23

        #this is the GPIO pin connected to the lead on switch labeled IN
        GPIOpin2=24

        #Enter the shutdown delay in minutes
        delay=0

        echo "$GPIOpin1" > /sys/class/gpio/export
        echo "in" > /sys/class/gpio/gpio$GPIOpin1/direction
        echo "$GPIOpin2" > /sys/class/gpio/export
        echo "out" > /sys/class/gpio/gpio$GPIOpin2/direction
        echo "1" > /sys/class/gpio/gpio$GPIOpin2/value
        let minute=$delay*60
        SD=0
        SS=0
        SS2=0
        while [ 1 = 1 ]; do
        power=$(cat /sys/class/gpio/gpio$GPIOpin1/value)
        uptime=$(</proc/uptime)
        uptime=${uptime%%.*}
        current=$uptime
        if [ $power = 1 ] && [ $SD = 0 ]
        then
        SD=1
        SS=${uptime%%.*}
        fi

        if [ $power = 1 ] && [ $SD = 1 ]
        then
        SS2=${uptime%%.*}
        fi

        if [ "$((uptime - SS))" -gt "$minute" ] && [ $SD = 1 ] && [ $power = 1 ]
        then
        poweroff
        SD=3
        fi

        if [ "$((uptime - SS2))" -gt 20 ] && [ $SD = 1 ]
        then
        SD=0
        fi

        sleep 1
        done
        ```

    2. Make the script executable.
    3. Add the following to the end of `/etc/rc.local`, immediately before `exit 0`, to run the script at boot:

        ```
        /etc/switch.sh &
        ```
