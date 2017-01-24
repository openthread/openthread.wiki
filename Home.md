- [What is OpenThread?](#what-is-openthread-)
- [IEEE 802.15.4 Platforms](#ieee-802154-platforms)
- [Unix-like Operating System Support](#unix-like-operating-system-support)
- [Windows 10 Operating System Support](#windows-10-operatingsystemsupport)
- [OpenThread at Google I/O](#openthread-at-google-i-o)

## What is OpenThread?

OpenThread is an open-source implementation of the [Thread][thread] networking protocol. Nest has released OpenThread to make the technology used in Nest products more broadly available to developers to accelerate the development of products for the connected home.

The Thread specification defines an IPv6-based reliable, secure and low-power wireless device-to-device communication protocol for home applications. More information about Thread can be found on [threadgroup.org](http://threadgroup.org/).

[thread]: http://threadgroup.org/technology/ourtechnology
[ot-repo]: https://github.com/openthread/openthread
[ot-logo]: doc/images/openthread_logo.png
[ot-travis]: https://travis-ci.org/openthread/openthread
[ot-travis-svg]: https://travis-ci.org/openthread/openthread.svg?branch=master

## IEEE 802.15.4 Platforms 

OpenThread is known to run on the following platforms:
* [Texas Instruments CC2538DK](http://www.ti.com/tool/cc2538dk)
* [Dialog OpenThread Sandbox Development Kit](http://www.dialog-semiconductor.com/openthread-sandbox-development-kit)
* [Nordic Semiconductor nRF52840](https://www.nordicsemi.com/eng/Products/nRF52840)
* [Zolertia RE-Mote](https://github.com/Zolertia/Resources/wiki/RE-Mote)
* [Atmel SAM R21 Xplained Pro Evaluation Kit](http://www.atmel.com/tools/ATSAMR21-XPRO.aspx)
* [POSIX emulation](https://github.com/openthread/openthread/tree/master/examples/platforms/posix)

View the [[platforms page|Platforms]] for more information.

## Unix-like Operating System Support

[wpantund](https://github.com/openthread/wpantund) is a user-space network interface driver/daemon that provides a native IPv6 network interface to a low-power wireless Network Co-Processor (or NCP).  It was written and developed by Nest Labs to make supporting [Thread](http://www.threadgroup.org/) connectivity on Unix-like operating systems more straightforward.

## Windows 10 Operating System Support

OpenThread defines the universal drivers necessary for Windows 10 to interface with devices running OpenThread. See more details on [OpenThread on Windows](https://github.com/openthread/openthread/wiki/OpenThread-on%C2%A0Windows).

## OpenThread at Google I/O

Watch the [OpenThread video](https://photos.google.com/share/AF1QipOd1AZzZaZWgw5KzT6ZcGWfw6IfE8TAYn_fC5NZN5AYGN062elPitqcCpwtpBpx2A?key=eG1rTW0ybXJTc3dQc0UxS2gxWkM5ZTZ4MmNTaTRB) from Google I/O 2016.