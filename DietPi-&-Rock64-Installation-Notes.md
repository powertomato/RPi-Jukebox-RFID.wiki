# Dietpi Install-Wizard

## Dietpi-Config
 - Wifi-Settings: Nothing special, depending on home setup
 - Audio Settings: Sound Card: Choose "Analog ..."
 - SSH-Server: OpenSSH (for convenience, SFTP file transfer, Dropbear is ok if SFTP is not needed)

## DietPi-Software to install:
 - ALSA: Advanced Linux Sound Architecture (5)
 - Python 3: Runtime system, pip package installer and development headers (130)
 - Git: Clone and manage Git repositories locally (17)
 - MPD: music player daemon (128)

   DO NOT INSTALL (even if you want to use the autohotspot feature):  "WiFi Hotspot: turn your device into a WiFi hotspot"

# After installation

## Package installation
 apt install
  - libpam-systemd
  - gcc
  - python3.11-venv

 optionally: 
  - any text editor for configuration editing (emacs, nano, vim)

## System settings
Required as it is disabled for headless installations.
 - Unmask login daemon: `systemctl unmask systemd-logind`
 - `apt-daily` services are masked in dietpy, but the setup checks if they're in state "disabled":
    ```.sh
    $ sudo systemctl unmask apt-daily.service apt-daily-upgrade.service apt-daily.timer apt-daily-upgrade.timer
    $ sudo systemctl disable apt-daily.service apt-daily-upgrade.service apt-daily.timer apt-daily-upgrade.timer
    ```
 - `reboot`

## User setup
As user root
 - Create the user `useradd -m -s /bin/bash pi`
 - Set a password `passwd pi`
 - Add to audio group `gpasswd -a pi audio`
 - Add  `pi` to sudoers list: `echo "pi ALL=(ALL:ALL) NOPASSWD: ALL" > /etc/sudoers.d/pi`
 - Test sound with `speaker-test -Dhw -c2 -twav`

TODO: the follwing might only be a Rock64 issue:
 - `alsamixer` should display a device. If it doesn't: Configure audio device in file `/etc/asound.conf`, and reboot:
    ```
    # https://alsa.opensrc.org/How_to_use_softvol_to_control_the_master_volume
    pcm.softvol {
            type    softvol
            slave {
                    pcm     "hw"
            }
            control {
                    name    "Master"
                    card    0
            }
    }

    pcm.!default {
            type    plug
            slave.pcm       "softvol"
    }
    ```
## Hotspot Settings (WIP, does not work yet)

 - Make sure Wifi is working
 - Make a backup copy of `/etc/network/interfaces`
 - run `dietpi-software`, install Wifi-Hotspot
 - `systemctl disable hostapd`
 - `systemctl disable isc-dhcp-server`
 - `systemctl enable wpa-supplicant`
 - restore `/etc/network/interfaces`

# Some pitfalls:
 - Automatic hotspot (hostapd) does not seem to work
 - Had to disable 64bit check
 - Setting of static IP does not work (`/etc/network/interface` remains untouched, `/etc/dhcpcd.conf` is written correctly but seems to be ignored on dietPi)
 - GPIO is RaspberryPi specific. I had success using `https://github.com/fadedreamz/R64.GPIO` as an in-place replacement in version 2, Have not finished a version 3 module yet.

# SPI on Rock64 

Should be possible, but its not straight forward:
https://lorenz.brun.one/spi-on-rock64/