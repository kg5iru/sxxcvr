# Writing HAT identification EEPROM

If your HAT already has its EEPROM written and up to date, you do not
have to do anything here. If not, follow these instructions:

## Install eepromutils and other tools

```
sudo apt-get install --no-install-recommends git make gcc device-tree-compiler alsa-utils
cd
git clone "https://github.com/raspberrypi/hats.git"
cd hats/eepromutils
make
sudo make install
```

## Make and write EEPROM image

`cd` to this directory:
```
cd dts
make clean
```

Depending on the version of your HAT:
```
# For hardware version 1.0:
make HAT_VERSION=0x0100
# For hardware version 1.1:
make HAT_VERSION=0x0101
# For hardware version 1.2:
make HAT_VERSION=0x0102
```

Disable EEPROM write protection by placing a jumper between WP pins
on the board. Then write the EEPROM:
```
sudo make write_eeprom
```

Reboot your Raspberry Pi:
```
sudo reboot
```

After reboot, you can check that HAT ID data and audio device are found:
```
ls -l /proc/device-tree/hat
aplay -L|grep SX1255
arecord -L|grep SX1255
```

# Radxa Cubie A7Z (Allwinner A733)

The Radxa Cubie A7Z has a Raspberry Pi compatible 40-pin header but cannot
read the HAT EEPROM, and its SPI, I2S and GPIO controllers differ from the
Raspberry Pi. Each HAT therefore has its own device-tree overlay, which also
adds a `/sx1255-hat-wiring` node that SoapySX reads for its default SPI,
ALSA and GPIO settings. Arguments passed to SoapySX still override it.

| Overlay | HAT | Reset | TX switch | RX switch |
| --- | --- | --- | --- | --- |
| `sx1255_cubie_a7z.dtbo` | SXceiver hardware 1.1 and later | pin 29 (PB2) | pin 15 (PL7) | pin 16 (PJ24) |
| `sx1255_v1_0_cubie_a7z.dtbo` | SXceiver 1.0, Z32IT LittlePA/BigPA (SX1255-Tetra-TMO-HS-HAT) | pin 29 (PB2) | pin 32 (PM5) | pin 33 (PM3) |
| `sx1255_m17_cubie_a7z.dtbo` | M17 Project SX1255 HAT | pin 22 (PL5) | none | none |

All three route I2S to I2S0 (pins 12, 35, 38 and 40) with the SX1255 as the
clock provider, and SPI to SPI1 CS0 (pins 19, 21, 23 and 24, `/dev/spidev1.0`).
The sound card is named `SX1255` and has a single full-duplex PCM, so both
`alsa_rx` and `alsa_tx` default to `hw:CARD=SX1255,DEV=0`.

Build the overlays:
```
make cubie-a7z-overlays
```

Install one of them as a third-party overlay. On a Radxa OS image the overlay
directory is `/boot/dtbo`, and `rsetup` can do the same from
*Overlays → Install 3rd party overlay*:
```
sudo cp build/sx1255_v1_0_cubie_a7z.dtbo /boot/dtbo/
sudo u-boot-update
sudo reboot
```

After reboot:
```
ls /proc/device-tree/sx1255-hat-wiring
aplay -l | grep SX1255
ls -l /dev/spidev1.0
SoapySDRUtil --find="driver=sx"
SoapySDRUtil --probe="driver=sx"
```
