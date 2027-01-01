---
layout: default
permalink: /sistemas/cyberdecks.html
---

# Cyberdecks

## Clockwork uConsole { #uconsole }

### Enlaces

* [uConsole - Repositorio oficial](https://github.com/clockworkpi/uConsole/): Contiene las imágenes de sistema oficiales así como esquemáticos de las placas.
* Firmware:
    * [Oficial](https://github.com/clockworkpi/uConsole?tab=readme-ov-file#uconsole-os-images)
    * [Bookworm 6.12.y for the uConsole and DevTerm](https://forum.clockworkpi.com/t/bookworm-6-12-y-for-the-uconsole-and-devterm/15847)
    * [Trixie 6.12.y for the uConsole and DevTerm](https://forum.clockworkpi.com/t/trixie-6-12-y-for-the-uconsole-and-devterm/19457)
    * [RetroPie 6.12.y for uConsole and DevTerm CM4](https://forum.clockworkpi.com/t/retropie-6-12-y-for-uconsole-and-devterm-cm4/13572)
* [10 things to do after you get your ClockworkPi uConsole](https://github.com/cjstoddard/Clockworkpi-uConsole)
* [Just received my uConsole, now what? A list of links of interest](https://forum.clockworkpi.com/t/just-received-my-uconsole-now-what-a-list-of-links-of-interest/15322)
* [uConsole micro antenna 0.2 mount](https://www.printables.com/model/735257-uconsole-micro-antenna-02-mount)
* [Forum](https://forum.clockworkpi.com/c/uconsole/30):
    * [RTL-SDR Extension Board with USB HUB and RTC](https://forum.clockworkpi.com/t/rtl-sdr-extension-board-with-usb-hub-and-rtc/14804)
* Módulos de expansión:
    * [μHub](https://github.com/dotcypress/uhub): μHub es una tarjeta de expansión USB hub.
    * [μPico](https://github.com/dotcypress/upico): μPico es una tarjeta de expansión basada en RP2040.
    * [uConsole AIO V2](https://hackergadgets.com/products/uconsole-aio-v2). [Board setup Guide](https://hackergadgets.com/pages/hackergadgets-uconsole-rtl-sdr-lora-gps-rtc-usb-hub-all-in-one-extension-board-setup-guide).
* Componentes/Repuestos:
    * [Trackball](https://es.aliexpress.com/item/32809078191.html)

### Aplicaciones interesantes

* [Tar1090](https://forum.clockworkpi.com/t/tar1090-for-uconsole-monitor-live-planes-in-your-area/17562): Interfaz web para visualizar en un mapa y en tiempo real los aviones cercanos a partir de datos ADS-B de decodificadores como readsb o dump1090-fa.

## CardputerZero

### Enlaces

- [CardputerZero Guide](https://docs.m5stack.com/en/compute/cardputerzero/usage)
- [CardputerZero Application Development Guidelines](https://cardputer.cc/#/documents/cp0-dev)

### Aplicaciones

- [Catálogo de la Store](https://cardputer.cc/): Catálogo en línea de aplicaciones para el CardputerZero.
- [Ground0](https://github.com/Irak4t0n/Ground0): Pantalla de inicio alternativa para el CardputerZero que permite buscar aplicaciones, explorarlas por categorías y actualizarlas individualmente.
- [RaspyJack](https://github.com/7h30th3r0n3/Raspyjack): Conjunto de herramientas portátil para auditar la seguridad de redes desde una Raspberry Pi o un CardputerZero.
- [Ultimate Remote for Cardputer ADV / ZERO](https://github.com/geo-tp/Ultimate-Remote): Mando a distancia universal por infrarrojos con una amplia base de perfiles y compatibilidad con archivos de Flipper-IRDB.

### Distribuciones

- [Gh0st OS](https://github.com/therezor/CardPuterZeroOS): Sistema operativo alternativo para CardputerZero, con una interfaz rediseñada y compatibilidad con sus aplicaciones.

## Raspad

### Enlaces

* SunFounder Wiki

    * [Replace HDMI cable tutorial](http://wiki.sunfounder.cc/index.php?title=Replace_HDMI_cable_tutorial)
    * [Replace power USB cable tutorial](http://wiki.sunfounder.cc/index.php?title=Replace_power_USB_cable_tutorial)
    * [The touch screen does not work properly FAQ](http://wiki.sunfounder.cc/index.php?title=The_touch_screen_does_not_work_properly_FAQ)
    * [Install the fan for Raspad](http://wiki.sunfounder.cc/index.php?title=Install_the_fan_for_Raspad): [STL's alternativos](https://www.thingiverse.com/thing:3074407).

* Instalación de Android

    * [Install Android on his Raspberry Pi](https://howtoraspberrypi.com/install-android-raspberry-pi/)

* Calibración de pantalla

    * [https://www.facebook.com/groups/192987478051513/permalink/233950007288593/](https://www.facebook.com/groups/192987478051513/permalink/233950007288593/)

* Clic derecho

    * [Raspberry Ri Touch Screen setup right click with twofing – Raspbian Jessie](https://maker-tutorials.com/en/raspberry-ri-touch-screen-setup-right-click-with-twofing/)

### Configuración

#### Sistema base

[Raspbian](https://downloads.raspberrypi.org/raspbian_latest)

#### Digitalizador de pantalla

El equipo recién instalado lleva un firmware bastante deficiente en el digitalizador táctil de la pantalla. Hay que actualizarlo siguiendo los pasos del siguiente artículo del wiki de SunFounder: [The touch screen does not work properly FAQ](http://wiki.sunfounder.cc/index.php?title=The_touch_screen_does_not_work_properly_FAQ)

#### Teclado en pantalla

Instalar el paquete: `matchbox-keyboard`

#### Clic secundario

Para conseguir emular el clic derecho del ratón procedemos como sigue (fuentes: [1](https://maker-tutorials.com/en/raspberry-ri-touch-screen-setup-right-click-with-twofing/) y [2](https://www.diskiopi.com/forum/viewtopic.php?id=30)):

1. Instalamos los siguientes paquetes:
    ``` bash
    $ sudo apt-get update && sudo apt-get install build-essential libx11-dev libxtst-dev libxi-dev x11proto-randr-dev libxrandr-dev xserver-xorg-input-evdev xinput-calibrator
    ```
2. Descargamos el código de twofing y lo extraemos:
    ``` bash
    $ wget http://plippo.de/dwl/twofing/twofing-0.1.2.tar.gz
    $ tar -xvzf twofing-0.1.2.tar.gz
    $ cd twofing-0.1.2
    ```
3. Compilamos:
    ``` bash
    $ make && sudo make install
    ```
4. Creamos el fichero `/etc/udev/rules.d/70-touchscreen-ilitek.rules` con el siguiente contenido:
    ```
    SUBSYSTEMS=="usb",ACTION=="add",KERNEL=="event*",ATTRS{idVendor}=="222a",ATTRS{idProduct}=="0001",SYMLINK+="twofingtouch",RUN+="/bin/chmod a+r /dev/twofingtouch"
    KERNEL=="event*",ATTRS{name}=="ILITEK Multi-Touch-V3000",SYMLINK+="twofingtouch",RUN+="/bin/chmod a+r /dev/twofingtouch"
    ```
5. Creamos el fichero `/usr/share/X11/xorg.conf.d/90-touchinput.conf` con el siguiente contenido:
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
6. Creamos el fichero `/etc/udev/rules.d/ 99-input-tagging.rules` con el siguiente contenido:
    ```
    ACTION=="add", KERNEL=="event*", SUBSYSTEM=="input", TAG+="systemd", , ENV{SYSTEMD_ALIAS}+="/sys/subsystem/input/devices/$env{ID_SERIAL}"
    ```
7. Creamos el fichero `~/.config/autostart/twofing.desktop` con el siguiente contenido:
    ```
    [Desktop Entry]
    Type=Application
    Name=Twofing
    Exec=twofing
    StartupNotify=false
    ```

## Pi-top

### Enlaces

* [pi-top-install](https://github.com/rricharz/pi-top-install): Scripts para controlar el hardware del Pi-top (teclas brillo pantalla, power off, etc.) sobre Raspbian oficial.
* [pi-top-battery-status](https://github.com/rricharz/pi-top-battery-status): Muestra el estado de la batería del Pi-top en Raspbian.
* [Pi-Top battery firmware / battery issues](https://www.riscosopen.org/forum/forums/5/topics/8989)

## Crankshaft

### Actualización distribución

1. Descargar la última versión de la [página de descarga](https://github.com/opencardev/crankshaft/releases).
2. Copiar el zip o mejor el contenido (.img y .md5) a la raíz de un pendrive con formato FAT32.
3. Conectar el pendrive a la Raspberry antes de arrancar.
4. El proceso de actualización (descrito en [esta página](https://github.com/opencardev/crankshaft/wiki/Installing-and-Updating#upgrade-via-usb-stick)) es lento y requiere varios reinicios. Esperar pues hasta terminar de ver el sistema correctamente arrancado.
5. Instalar el script del Mausberry Car Switch:

    1. Copiar el siguiente script en la ruta `/etc/switch.sh`:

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

    2. Darle permisos de ejecución.
    3. Añadir lo siguiente al final del fichero `/etc/rc.local` (justo antes del `exit 0`) para que se ejecute en el arranque:

        ```
        /etc/switch.sh &
        ```
