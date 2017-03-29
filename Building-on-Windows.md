- [Overview](#overview)
- [Visual Studio 2015](#visual-studio-2015)
- [Bash on Ubuntu on Windows](#bash-on-ubuntuon-windows)
    + [Setup](#setup)
    + [Building POSIX](#Building-POSIX)
    + [Building Texas Instruments CC2538](#Building-Texas-Instruments-CC2538)
    + [Building Nordic Semiconductor nRF52840](#Building-Nordic-Semiconductor-nRF52840)
    + [Make Pretty](#make-pretty)

## Overview
OpenThread can be built for a number of platforms:

* Windows
* POSIX
* TI CC2538

To build for the Windows platform Visual Studio 2015 can be used. To build for the POSIX and TI CC2538 platforms, the best way to achieve this on Windows is to use [Bash on Ubuntu on Windows](https://msdn.microsoft.com/en-us/commandline/wsl/about).

All the following steps assume you have already cloned and checked out a branch.

## Visual Studio 2015

To build OpenThread on Windows you will need to install the following:

* Any Visual Studio 2015 edition. The [Community](https://www.microsoft.com/en-us/download/details.aspx?id=48146) edition is free. Generally most of the optional features will be required.
* The [Windows 10 Driver Kit](https://go.microsoft.com/fwlink/p/?LinkId=526733).

Once all these are installed, open the Solution file `etc/visual-studio/openthread.sln`. Then, select the Configuration and Platform (i.e. Release/x64) and then Build All (F6).

## Bash on Ubuntu on Windows

[Bash on Ubuntu on Windows](https://msdn.microsoft.com/en-us/commandline/wsl/about) is a new feature to Windows 10. To set it up, follow the steps [here](https://msdn.microsoft.com/commandline/wsl/install_guide). Other FAQs can be found [here](https://msdn.microsoft.com/en-us/commandline/wsl/faq).

### Setup

Once you have it installed, open the "Bash on Ubuntu on Windows" app. Then you will have to run the following to install everything necessary to build OpenThread.

Make sure line ending are UNIX style

```
git config core.autocrlf false
git rm --cached -r . && git reset --hard
```

Install the compilers

```
apt install gcc
apt install g++
```

Install Python (with pexpect)

```
apt install python
apt install python-pip
pip install pexpect
```

To build the TI CC2538 platform, you will need to install the correct toolchain

```
add-apt-repository ppa:team-gcc-arm-embedded/ppa
apt-get update
apt-get install gcc-arm-embedded
```

Set up your environment to be ready to build

```
./bootstrap
```

### Building POSIX

You can build the POSIX code a number of ways.

Manually configure select features and then build

```
./configure --enable-cli --enable-diag --enable-commissioner --enable-joiner --with-examples=posix
make
```

Build and test the full distribution

```
make -f examples/Makefile-posix distcheck
```

### Building Texas Instruments CC2538

Clean and build the default configuration

```
make -f examples/Makefile-cc2538 clean
make -f examples/Makefile-cc2538
```

Clean and build with commissioning enabled

```
make -f examples/Makefile-cc2538 clean
COMMISSIONER=1 JOINER=1 make -f examples/Makefile-cc2538
```

Generate binary files to be used to flash the TI CC2538 device

```
cd output/cc2538/bin
arm-none-eabi-objcopy -O binary arm-none-eabi-ot-ncp-ftd arm-none-eabi-ot-ncp-ftd.bin
arm-none-eabi-objcopy -O binary arm-none-eabi-ot-cli-ftd arm-none-eabi-ot-cli-ftd.bin
arm-none-eabi-objcopy -O binary arm-none-eabi-ot-ncp-mtd arm-none-eabi-ot-ncp-mtd.bin
arm-none-eabi-objcopy -O binary arm-none-eabi-ot-cli-mtd arm-none-eabi-ot-cli-mtd.bin
cd ../../../
```

See more information and details [here](https://github.com/openthread/openthread/tree/master/examples/platforms/cc2538).

### Building Nordic Semiconductor nRF52840

Clean and build the default configuration

```
make -f examples/Makefile-nrf52840 clean
make -f examples/Makefile-nrf52840
```

Clean and build with commissioning enabled

```
make -f examples/Makefile-nrf52840 clean
COMMISSIONER=1 JOINER=1 make -f examples/Makefile-nrf52840
```

Generate binary files to be used to flash the nRF52840 device

```
cd output/nrf52840/bin
arm-none-eabi-objcopy -O ihex arm-none-eabi-ot-ncp-ftd arm-none-eabi-ot-ncp-ftd.hex
arm-none-eabi-objcopy -O ihex arm-none-eabi-ot-cli-ftd arm-none-eabi-ot-cli-ftd.hex
arm-none-eabi-objcopy -O ihex arm-none-eabi-ot-ncp-mtd arm-none-eabi-ot-ncp-mtd.hex
arm-none-eabi-objcopy -O ihex arm-none-eabi-ot-cli-mtd arm-none-eabi-ot-cli-mtd.hex
cd ../../../
```

See more information and details [here](https://github.com/openthread/openthread/tree/master/examples/platforms/nrf52840).

### Make Pretty

OpenThread has build validation to make sure the code follows certain standards. To automatically reformat the code, you can manually run `make pretty`

```
./configure --enable-cli --enable-diag --enable-commissioner --enable-joiner --with-examples=posix
make pretty
```
