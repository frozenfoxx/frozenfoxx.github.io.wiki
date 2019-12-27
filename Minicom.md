# Table of Contents
* [Operations](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Minicom#operations)
* [Options](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Minicom#options)
* [Recipes](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Minicom#recipes)
* [Setup](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Minicom#setup)
* [Troubleshooting](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Minicom#troubleshooting)

# Operations
Almost all commands in Minicom are prefixed with the special key sequence [Control-a].

* Connect/Dial: [Control-a][d]
* Exit: [Control-a][x]

# Options
* `-b [rate]`: baud rate
* `-D [path]`: connect to device at [path]
* `-o`: skip initialization mode
* `-s`: setup

# Recipes
* `minicom -b 115200 -o -D /dev/ttyUSB0`: connect at a baud rate of 115200, skip initialization mode, and connect to device at `/dev/ttyUSB0`.

# Setup
To configure minicom, launch with `-s` option (`minicom -s`). Alternatively use [Control-a][z] and select the item you wish to configure.

# Troubleshooting
**Problem**: cannot connect when dialing a UART/USB serial connection.  
**Solution**: Check the following:
* Is Flow control enabled? Disable it if so.
* Are the data bits and stop bits set correctly?
* Are there still modem settings? If so, clear out any settings in the modem section ([Control-a][o], "Modem and dialing," clear out options A-H).

**Problem**: cannot access device.  
**Solution**: check for `root` and/or run `sudo`.
