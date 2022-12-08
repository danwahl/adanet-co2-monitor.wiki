Firmware can be updated via Arduino/VS Code, but it may be more convenient to use [esptool.py](https://github.com/espressif/esptool) directly, or for non-developers to use the [Espressif Flash Download Tool](https://www.espressif.com/en/support/download/other-tools) (Windows only).

First, download the .zip containing the binary files from the desired [release](https://github.com/danwahl/adanet-co2-monitor/releases) and unzip into a folder (e.g. adanet-co2-monitor-vX.Y.Z). Then put the Adanet in ROM bootloader mode as described [here](https://learn.adafruit.com/adafruit-esp32-s2-feather/factory-reset). Finally, do one of the following:

# Using esptool.py

Run the following commands, substituting `{PORT}` for the one assigned to the Adanet (e.g. `/dev/ttyACM0`):

```sh
$ pip install esptool
$ cd adanet-co2-monitor-vX.Y.Z
$ esptool.py --chip esp32s3 --port {PORT} --baud 921600 --before default_reset --after hard_reset \
  write_flash -z --flash_mode dio --flash_freq 80m --flash_size 4MB \
  0x0 adanet-co2-monitor.ino.bootloader.bin \
  0x8000 adanet-co2-monitor.ino.partitions.bin \
  0xe000 boot_app0.bin \
  0x10000 adanet-co2-monitor.ino.bin \
  0x2d0000 tinyuf2.bin
```

# Using the Flash Download Tool (Windows only)

1. Download the tool from [Espressif](https://www.espressif.com/en/support/download/other-tools) (tested with v3.9.3)
2. Adjust the settings as shown below (selecting the correct COM port) and press START:

![image](https://user-images.githubusercontent.com/6494265/204671085-768b1eee-31d9-4004-a140-58e5a49204fd.png)
