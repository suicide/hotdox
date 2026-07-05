## flash

Install qmk from nixpkgs

Get / create firmware at <https://config.qmk.fm/#/hotdox/LAYOUT_ergodox>

`qmk setup` will download some stuff

Press the tiny bootloader mode button under the right part of hotdox with a pin

`lsusb` from `usbutils` will show `Atmel Corp. atmega32u4 DFU bootloader`

`qmk flash <path_to.hex>`

Done
