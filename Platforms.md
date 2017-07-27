- [OpenThread Example Platforms](#openthread-example-platforms)
    + [Dialog DA15000](#dialog-da15000)
    + [Nordic Semiconductor nRF52840](#nordic-semiconductor-nrf52840)
    + [NXP KW41Z](#nxp-kw41z)
    + [Qorvo GP712](#qorvo-gp712)
    + [Silicon Labs EFR32](#silicon-labs-efr32)
    + [Synopsys ARC EMSK with Microchip MRF24J40](#synopsys-arc-emsm-with-microchip-mrf24j40)
    + [Texas Instruments CC2538](#texas-instruments-cc2538)
    + [Texas Instruments CC2650](#texas-instruments-cc2650)
    + [Texas Instruments CC2652](#texas-instruments-cc2652)
    + [Windows 10](#windows-10)
    + [POSIX Emulation](#posix-emulation)
- [Known Community Projects](#known-community-projects)
    + [RIOT](#riot)
    + [Zolertia RE-Mote](#zolertia-re-mote)

# OpenThread Example Platforms

### Dialog DA15000

The OpenThread Sandbox Development kit, based on Dialog’s new SmartBond SoC family for Smart Home and IoT applications, will enable developers to evaluate the OpenThread protocol stack as available on github.com/openthread. You now have the opportunity to contribute to the OpenThread development using actual Thread capable 802.15.4 silicon.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/da15000)
* [Product Page](http://www.dialog-semiconductor.com/openthread-sandbox-development-kit)
* [Press Release](http://www.dialog-semiconductor.com/press-release/dialog-semiconductor-launches-industry-first-openthread-sandbox-development-platform)

### Nordic Semiconductor nRF52840

The nRF52840 System-on-Chip (SoC) is an advanced, highly flexible, ultra-low power multiprotocol SoC ideally suited for ultra-low power wireless applications. It is particularly well suited for smart home and advanced wearable applications, including wearables for payment and medical purposes, as well as for industrial sensors and other Internet of Things (IoT) devices.

The nRF52840 SoC is built around a 32-bit ARM® Cortex™-M4F CPU with 1 MB flash and 256 kB RAM available on the chip. The embedded 2.4 GHz transceiver supports Bluetooth® low energy (Bluetooth 5), 802.15.4, ANT, and proprietary 2.4 GHz protocols. It is on air compatible with the existing nRF52 Series, nRF51 Series, and nRF24 Series products from Nordic Semiconductor. 

Nordic Semiconductor provides full support for its platform within OpenThread and actively participates in the development of OpenThread by co-authoring the core of this stack.

**Important notice**

Due to legal restrictions, support for hardware-accelerated cryptography utilizing ARM CryptoCell-310 is only available in mbedTLS library (libmbedcrypto.a) provided with the [nRF5 SDK for Thread](https://www.nordicsemi.com/eng/Products/nRF5-SDK-for-Thread). The library available in OpenThread repository does not support hardware acceleration. You can still use it, but the commissioning procedure takes much more time in such case. For the best performance and user experience, use the library provided with the SDK.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/nrf52840)
* [Product Page](https://www.nordicsemi.com/eng/Products/nRF52840)
* [Press Release](https://www.nordicsemi.com/News/News-releases/Product-Related-News/Nordic-Semiconductor-launches-its-first-Thread-networking-solution-via-a-new-Thread-SDK-for-its-nRF52840-multi-protocol-SoC-that-supports-both-Bluetooth-low-energy-and-IEEE-802.15.4)
* [nRF5 SDK for Thread](https://www.nordicsemi.com/eng/Products/nRF5-SDK-for-Thread)

### NXP KW41Z

The KW41Z is an ultra low-power, highly-integrated single-chip device that enables Bluetooth® low energy (BLE) v4.2 and IEEE® 802.15.4 RF connectivity for portable, extremely low-power embedded systems.  The KW41Z MCU integrates a 2.4 GHz transceiver supporting FSK/GFSK and O-QPSK modulations, an ARM® Cortex®-M0+ CPU, up to 512 KB Flash and up to 128 KB SRAM, 802.15.4 packet processor, hardware security and peripherals optimized to meet the requirements of the target applications.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/kw41z)
* [Product Page](http://www.nxp.com/products/microcontrollers-and-processors/arm-processors/kinetis-cortex-m-mcus/w-series-wireless-m0-plus-m4/kinetis-kw41z-2.4-ghz-dual-mode-ble-and-802.15.4-wireless-radio-microcontroller-mcu-based-on-arm-cortex-m0-plus-core:KW41Z)

### Qorvo GP712

The Qorvo GP712 is an IEEE 802.15.4 multi-stack multi-channel communications controller, enabling the development of fully scalable Thread and ZigBee Smart Home and IoT products. It is compliant with IEEE 802.15.4, providing robust spread spectrum data communication with a secure encrypted data flow. The GP712 supports concurrent operation of Thread, ZigBee RF4CE, ZigBee 3.0 (including Green Power) protocols, operating on different channels simultaneously, combined with full antenna diversity support.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/gp712)
* [Product Page](http://www.qorvo.com/products/p/GP712)

### Silicon Labs EFR32

The Mighty Gecko family of SoCs is ideal for designing energy-friendly wireless connected IoT devices. Part of the Wireless Gecko portfolio, the Mighty Gecko supports zigbee and Thread wireless connectivity. Devices in the family also include Bluetooth low energy and 2.4 GHz and Sub-GHz proprietary protocol support. The single-die solution provides industry-leading energy efficiency, ultra-fast wakeup times, a scalable power amplifier, and no-compromise MCU features. The devices are well suited for battery operated applications as well as other systems requiring high performance and low energy consumption.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/efr32)
* [Product Page](http://www.silabs.com/products/wireless/mesh-networking/efr32mg-mighty-gecko-zigbee-thread-soc)

### Synopsys ARC EMSM with Microchip MRF24J40

The DesignWare® ARC® EM Starter Kit (EMSK) is a low-cost, versatile solution enabling rapid software development, software debugging, and profiling for the ARC EM Family of processors, including the EM4, EM6, EM5D, EM7D, EM9D and EM11D cores. The ARC EMSK consists of a hardware platform, including pre-installed FPGA images of different ARC EM processor configurations with peripherals.

The Pmod RF2 adds RF communication through the Microchip® MRF24J40 IEEE 802.15.4™ 2.4GHz RF transceiver module. The 2x6 connector J6 on the ARC EMSK are used to connect Pmod RF2 in the example.

**Important notice**

The platform does not currently feature a True Random Number Generator (TRNG), which is required for certification to the Thread Specification. Users looking to certify the OpenThread implementation for their own ARC-based platforms will need to add a TRNG to their platform and modify our reference implementation based on EMSK accordingly in order to achieve certification for their platform.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/emsk)
* Product Pages
  - [ARC EM Starter Kit](https://www.synopsys.com/dw/ipdir.php?ds=arc_em_starter_kit)
  - [Pmod RF2](https://reference.digilentinc.com/reference/pmod/pmodrf2/start)

### Texas Instruments CC2538

The CC2538 is a wireless microcontroller System-on-Chip (SoC) for Thread, ZigBee, and IEEE 802.15.4 applications. The device combines a powerful ARM Cortex-M3-based MCU system with up to 32KB on-chip RAM and up to 512KB on-chip flash with a robust IEEE 802.15.4 radio. This enables the device to handle complex network stacks with security, demanding applications, and over-the-air download. Thirty-two GPIOs and serial peripherals enable simple connections to the rest of the board. The powerful hardware security accelerators enable quick and efficient authentication and encryption while leaving the CPU free to handle application tasks. The multiple low-power modes with retention enable quick startup from sleep and minimum energy spent to perform periodic tasks. For a smooth development, the CC2538xFnn includes a powerful debugging system and a comprehensive driver library. To reduce the application flash footprint, CC2538xFnn ROM includes a utility function library and a serial boot loader.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/cc2538)
* [Product Page](http://www.ti.com/product/CC2538)

### Texas Instruments CC2650

The CC2650 device is a member of the CC26xx family of cost-effective, ultralow power, 2.4-GHz RF devices. Very low active RF and MCU current and low-power mode current consumption provide excellent battery lifetime and allow for operation on small coin cell batteries and in energy-harvesting applications.

The CC2650 device contains a 32-bit ARM Cortex-M3 processor that runs at 48 MHz as the main processor and a rich peripheral feature set that includes a unique ultralow power sensor controller. This sensor controller is ideal for interfacing external sensors and for collecting analog and digital data autonomously while the rest of the system is in sleep mode. Thus, the CC2650 device is ideal for applications within a whole range of products including industrial, consumer electronics, and medical.

The Bluetooth Low Energy controller and the IEEE 802.15.4 MAC are embedded into ROM and are partly running on a separate ARM Cortex-M0 processor. This architecture improves overall system performance and power consumption and frees up flash memory for the application.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/cc2650)
* [Product Page](http://www.ti.com/product/CC2650)

### Texas Instruments CC2652

The CC2652 devices are part of the SimpleLink™ microcontroller (MCU) platform which consists of Wi-Fi®, Bluetooth® low energy, Sub-1 GHz, Thread, ZigBee, 802.15.4 and host MCUs, which all share a common, easy-to-use development environment with a single core software development kit (SDK) and rich tool set. A one-time integration of the SimpleLink platform enables you to add any combination of the portfolio’s devices into your design, allowing 100 percent code reuse when your design requirements change. For more information, visit www.ti.com/simplelink. This LaunchPad kit supports programming and debugging from Code Composer Studio™ and IAR Embedded Workbench® integrated development environments (IDEs).

With the CC26x2 SDK you can kick start your development of Thread-based application for the CC2652 wireless MCU. The SimpleLink CC26x2 SDK includes tools, application examples, documentation and source code of the Thread 1.1 networking protocol based on openthread. Example applications such as a door lock, window shades, thermostat and temperature sensor applications, based on Constrained Application Protocol (CoAP) running atop of the Thread networking stack are released to kick-start the SW design of end equipment sets. Additionally, the SimpleLink CC26x2 SDK includes a Command-Line Interface (CLI) application and a Network Co-Processor (NCP) implementation, which can be used in combination with a host Thread border-router agent software as a whole Thread border router reference solution.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/cc2652)
* [Product Page](http://www.ti.com/tool/simplelink-cc26x2-sdk)

### Windows 10

OpenThread includes Windows 10 drivers necessary for interfacing with UART NCP devices (such as the TI CC2538).

More Information:
* [OpenThread on Windows](https://github.com/openthread/openthread/wiki/OpenThread-on%C2%A0Windows)

### POSIX Emulation

OpenThread includes example platform drivers that allow emulating OpenThread devices using POSIX processes.

More Information:
* [Example Drivers](https://github.com/openthread/openthread/tree/master/examples/platforms/posix)

# Known Community Projects

### RIOT

The [RIOT](https://github.com/RIOT-OS/) community has added initial OpenThread support with their [2017.07 release](https://github.com/RIOT-OS/RIOT/releases/tag/2017.07) and will be adding more features soon.

More Information:
* [2017.07 Release Notes](https://github.com/RIOT-OS/RIOT/releases/tag/2017.07)
* [OpenThread test in RIOT](https://github.com/RIOT-OS/RIOT/tree/master/tests/openthread)

### Zolertia RE-Mote

The RE-Mote platform is based on the TI CC2538 SoC.

* [Product Page](https://github.com/Zolertia/Resources/wiki/RE-Mote)
* [Wiki Page](https://github.com/Zolertia/Resources/wiki/OpenThread)