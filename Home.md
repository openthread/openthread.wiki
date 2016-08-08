Welcome to the openthread wiki.

OpenThread is a highly-portable library designed to run on a wide array of chipsets, development boards and software platforms. 

### Known Platforms 

Here are examples of the known platforms that can run OpenThread:
* Texas Instruments CC2538
   * Baremetal running on the CC2538DK in the [examples/](https://github.com/openthread/openthread/tree/master/examples/platforms/cc2538) directory
   * Zolertia [RE-Mote](https://github.com/Zolertia/Resources/wiki/RE-Mote) and their [Zoul](https://github.com/Zolertia/Resources/wiki/The-Zoul-module) core module. Zolertia is an ultra low power consumption IoT development platform based on the CC2538 and is already ported to Contiki and RioT operative systems. Head over to their Github to [learn more](https://github.com/Zolertia/Resources/wiki/OpenThread).
* Dialog’s [OpenThread Sandbox Development kit](http://www.dialog-semiconductor.com/openthread-sandbox-development-kit) based on their SmartBond™ SoC family. Check out their [blog](http://www.dialog-semiconductor.com/press-release/dialog-semiconductor-launches-industry-first-openthread-sandbox-development-platform) for more information and links to purchase.
* Riot OS, the friendly Operating System for the Internet of Things, has a port of OpenThread for their platfrom working on an [Atmel SAM R21](https://github.com/RIOT-OS/RIOT/pull/5552).
* Posix emulation through our [CLI example](https://github.com/openthread/openthread/tree/master/examples/apps/cli)

### OpenThread at Google I/O

Watch the [OpenThread video](https://photos.google.com/share/AF1QipOd1AZzZaZWgw5KzT6ZcGWfw6IfE8TAYn_fC5NZN5AYGN062elPitqcCpwtpBpx2A?key=eG1rTW0ybXJTc3dQc0UxS2gxWkM5ZTZ4MmNTaTRB) from Google I/O 2016. 

## wapantund

Also see [wapantund](https://github.com/openthread/wpantund), a user-space network interface driver/daemon that provides a native IPv6 network interface to a low-power wireless Network Co-Processor (or NCP). 

wapantund was written and developed by Nest Labs to make supporting Thread connectivity on Unix-like operating systems more straightforward. wpantund is designed to marshall all access to the NCP, ensuring that it always remains in a consistent and well-defined state.