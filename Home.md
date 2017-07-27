- [What is OpenThread?](#what-is-openthread-)
- [IEEE 802.15.4 Platforms](#ieee-802154-platforms)
- [Desktop Platforms](#desktop-platforms)
- [OpenThread at Google I/O](#openthread-at-google-i-o)

## What is OpenThread?

OpenThread is...
<a href="http://threadgroup.org/technology/ourtechnology#certifiedproducts">
<img src="https://cdn.rawgit.com/openthread/openthread/ab4c4e1e/doc/images/certified.svg" alt="Thread Certified Component" width="150px" align="right">
</a>

**...an open-source implementation of the [Thread](http://threadgroup.org/technology/ourtechnology) networking protocol.** Nest has released OpenThread to make the technology used in Nest products more broadly available to developers to accelerate the development of products for the connected home.

**...OS and platform agnostic**, with a narrow platform abstraction layer and a small memory footprint, making it highly portable.

**...a Thread Certified Component**, implementing all features defined in the [Thread 1.1.1 specification](http://threadgroup.org/technology/ourtechnology#specifications). This specification defines an IPv6-based reliable, secure and low-power wireless device-to-device communication protocol for home applications.

More information about Thread can be found on [threadgroup.org](http://threadgroup.org/).

## IEEE 802.15.4 Platforms 

OpenThread is known to run on the following platforms:
* [Dialog OpenThread Sandbox Development Kit](http://www.dialog-semiconductor.com/openthread-sandbox-development-kit)
* [Nordic Semiconductor nRF52840](https://www.nordicsemi.com/eng/Products/nRF52840)
* [NXP KW41Z](http://www.nxp.com/products/microcontrollers-and-processors/arm-processors/kinetis-cortex-m-mcus/w-series-wireless-m0-plus-m4/kinetis-kw41z-2.4-ghz-dual-mode-ble-and-802.15.4-wireless-radio-microcontroller-mcu-based-on-arm-cortex-m0-plus-core:KW41Z)
* [Qorvo GP712](http://www.qorvo.com/products/p/GP712)
* [Silicon Labs EFR32](http://www.silabs.com/products/wireless/mesh-networking/efr32mg-mighty-gecko-zigbee-thread-soc)
* [Synopsys ARC EMSK with Microchip MRF24J40](https://github.com/openthread/openthread/wiki/Platforms#synopsys-arc-em-with-microchip-mrf24j40)
* [Texas Instruments CC2538](http://www.ti.com/product/CC2538)
* [Texas Instruments CC2650](http://www.ti.com/product/CC2650)
* [Texas Instruments CC2652](http://www.ti.com/tool/simplelink-cc26x2-sdk)
* [Zolertia Firefly](http://zolertia.io/product/hardware/firefly)
* [Zolertia RE-Mote](https://github.com/Zolertia/Resources/wiki/RE-Mote)
* [POSIX emulation](https://github.com/openthread/openthread/tree/master/examples/platforms/posix)

View the [[platforms page|Platforms]] for more information.

## Desktop Platforms

* **Unix-like:** [wpantund](https://github.com/openthread/wpantund) is a user-space network interface driver/daemon that provides a native IPv6 network interface to a low-power wireless Network Co-Processor (or NCP).  It was written and developed by Nest Labs to make supporting [Thread](http://www.threadgroup.org/) connectivity on Unix-like operating systems more straightforward.

* **Windows 10:** OpenThread defines the universal drivers necessary for Windows 10 to interface with devices running OpenThread. See more details on [OpenThread on Windows](https://github.com/openthread/openthread/wiki/OpenThread-on%C2%A0Windows).

## OpenThread at Google I/O

Watch the [OpenThread video](https://photos.google.com/share/AF1QipOd1AZzZaZWgw5KzT6ZcGWfw6IfE8TAYn_fC5NZN5AYGN062elPitqcCpwtpBpx2A?key=eG1rTW0ybXJTc3dQc0UxS2gxWkM5ZTZ4MmNTaTRB) from Google I/O 2016.