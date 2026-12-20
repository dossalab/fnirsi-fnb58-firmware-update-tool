Quick tool to update FNB58's firmware on Linux. Vendor's tool works well with Wine, but this is a simpler alternative if you just want to update and get it over.

## How to build

Run `make`. Building procedure is OS-agnostic - does not matter whether you're on Linux or Mac OS. The Makefile automatically detects the OS and runs appropriate build commands.

Note: Only tested on MacOS 15 and recent Arch Linux. Compatibility is not guaranteed.

### Hidapi dependency

This tool uses `hidapi` library. On MacOS, the Makefile should attempt to install it automatically from `brew`. On Linux you have to install it manually (exact install commands depend on your Linux flavor).

## How to use?

Plug your device into your computer's USB port while pressing 'select' button (navigation wheel). You should see splash screen indicating that you're in DFU mode.

On Linux you might need to add the following udev rule to make sure regular users have access to the device:
```
KERNEL=="hidraw*", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="0038", GROUP="uucp", MODE="0660"
```
Alternatively, you can just run the tool as root.

Then, you can run the tool:
```
./fnirsi-dfu-update Fnb58V0.68.ufn
```

And wait until the process completes:
```
writing 58 byte(s) at index 6467
writing 58 byte(s) at index 6468
writing 58 byte(s) at index 6469
writing 58 byte(s) at index 6470
writing 26 byte(s) at index 6471
all done!
```

## Firmware download links

Firmwares can be downloaded from:
1. https://www.fnirsi.com/pages/manuals-firmwares?category=signal-analysis
2. https://github.com/Rhomboid/fnb58-archive

