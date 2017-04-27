# Porting OpenThread to New Hardware Platforms

- [1. Overview and Scope](#1-overview-and-scope)
- [2. Hardware Platform Requirements](#2-hardware-platform-requirements)
- [3. OpenThread Platform Abstraction Layer](#3-openthread-platform-abstraction-layer)
- [4. Porting Instructions](#4-porting-instructions)
- [4.1 Set up the build environment](#41-set-up-the-build-environment)
   - [4.1.1 GNU Autoconf](#411-gnu-autoconf)
   - [4.1.2 GNU Automake](#412-gnu-automake)
      - [4.1.2.1 Linker script configuration](#4121-linker-script-configuration)
      - [4.1.2.2 Subdirectory configuration](#4122-subdirectory-configuration)
      - [4.1.2.3 Toolchain startup code](#4123-toolchain-startup-code)
- [4.2 Implement Platform Abstraction Layer APIs](#42-implement-platform-abstraction-layer-apis)
   - [4.2.1 Alarm](#421-alarm)
   - [4.2.2 UART (optional, but highly recommended)](#422-uart-optional-but-highly-recommended)
   - [4.2.3 Radio](#423-radio)
   - [4.2.4 Misc/Reset](#424-miscreset)
   - [4.2.5 Random](#425-random)
   - [4.2.6 Non-volatile storage](#426-non-volatile-storage)
   - [4.2.7 Logging (optional)](#427-logging-optional)
   - [4.2.8 Platform-specific](#428-platform-specific)
   - [4.2.9 README](#429-readme)
- [4.3 Implement advanced features](#43-implement-advanced-features)
   - [4.3.1 Auto Frame Pending](#431-auto-frame-pending)
   - [4.3.2 Energy Scan/Detect with Radio (optional)](#432-energy-scandetect-with-radio-optional)
   - [4.3.3 Hardware Acceleration for mbedTLS Library (optional)](#433-hardware-acceleration-for-mbedtls-library-optional)
      - [4.3.3.1 Hardware Acceleration for AES module](#4331-hardware-acceleration-for-aes-module)
      - [4.3.3.2 Hardware Acceleration for SHA256 module](#4332-hardware-acceleration-for-sha256-module)
      - [4.3.3.3 Hardware Acceleration for ECC functions](#4333-hardware-acceleration-for-ecc-functions)
- [4.4 Validate the port](#44-validate-the-port)
   - [4.4.1 General validation steps](#441-general-validation-steps)
   - [4.4.2 Thread Certification](#442-thread-certification)
- [5 OpenThread Porting Example — SiLabs EFR32 SoC](#5-openthread-porting-example-—-silabs-efr32-soc)

# 1. Overview and Scope

This document provides guidelines on how to develop and implement an OpenThread [example build](https://github.com/openthread/openthread/tree/master/examples/platforms) for a new hardware platform.

Porting the OpenThread stack to a new hardware platform consists of four steps:

1. [Set up the build environment](#41-set-up-the-build-environment)
1. [Implement Platform Abstraction Layer APIs](#42-implement-platform-abstraction-layer-apis)
1. [Implement advanced features (Hardware Abstraction Layer)](#43-implement-advanced-features)
1. [Validate the port](#44-validate-the-port)

# 2. Hardware Platform Requirements

OpenThread requires the following platform services:

-  [IEEE 802.15.4-2006](https://standards.ieee.org/findstds/standard/802.15.4-2006.html) 2.4 GHz radio
   -  Sends/receives IEEE 802.15.4 frames
   -  Generates IEEE 802.15.4 Acknowledgment frames
   -  Provides Received Signal Strength Indicator (RSSI) measurements on received frames
-  A millisecond-resolution free-running timer with alarm
-  Non-volatile storage for storing network configuration settings
-  A true random number generator (TRNG)

# 3. OpenThread Platform Abstraction Layer

OpenThread is OS and platform agnostic, with a narrow Platform Abstraction Layer (PAL).  This PAL defines (white blocks in Figure 1):

-  [Alarm interface for free-running timer with alarm](#421-alarm)
-  [Bus interfaces (UART, SPI) for communicating CLI and Spinel messages](#422-uart-optional-but-highly-recommended)
-  [Radio interface for IEEE 802.15.4-2006 communication](#423-radio)
-  [GCC-specific initialization routines](#424-miscreset)
-  [Random interface for pseudo- and true- random number generation](#425-random)
-  [Settings service for non-volatile configuration storage](#426-non-volatile-storage)
-  [Logging interface for delivering OpenThread log messages](#427-logging-optional)
-  [Platform-specific initialization routines](#428-platform-specific)

All APIs should be implemented based on the underlying Hardware Abstraction Layer (HAL) Build Support Package (BSP).

![image](insert_image_url_here)

_Figure 1_

# 4. Porting Instructions

In all below path and code examples, always replace `<platform-name>` with the name of your new platform example.  Note that many of the examples use a platform name of `efr32`.

# 4.1 Set up the build environment

To promote free and open development, OpenThread uses GNU Autotools in the build toolchain. Currently, this toolchain is required for porting OpenThread to a new hardware platform.

Other build toolchains may be supported in the future, but are currently not in the scope of this porting guide.

## 4.1.1 GNU Autoconf

The [Autoconf](https://www.gnu.org/software/autoconf/autoconf.html) script contains the basic system configuration options, including specific platform-relative macro definitions.  These macros can be exposed for conditional compilation in other Makefiles during the pre-compiling phase.

The OpenThread Autoconf script is located at: `[/openthread/configure.ac](https://github.com/openthread/openthread/blob/master/configure.ac)`

Update the script as follows:

1. In the `AC_ARG_WITH` macro, add the new hardware platform example name. Platform example name should be added in alphabetical order.

Example:

    AC_ARG_WITH(examples,

         [AS_HELP_STRING([--with-examples=TARGET],

             [Specify the examples from one of: none, posix, cc2538, cc2650, da15000, efr32, nrf52840 @<:@default=none@:>@.])],
         [
             case "${with_examples}" in
 
             none|posix|cc2538|cc2650|da15000|efr32|nrf52840)
                 ;;
             *)
                 AC_MSG_ERROR([Invalid value ${with_examples} for --with-examples])
                 ;;
             esac
         ],
         [with_examples=none])

1. Define a platform-specific C preprocessor symbol for the platform example and expose it. 

Example:

<table>
<tbody>
<tr>
<td><em>case ${with_examples} in</em><br>
<em>    efr32)</em><br>
<em>           OPENTHREAD_EXAMPLES_EFR32=1</em><br>
<em>             AC_DEFINE_UNQUOTED([OPENTHREAD_EXAMPLES_EFR32],[${OPENTHREAD_EXAMPLES_EFR32}],[Define to 1 if you want to use efr32 examples])</em><br>
<em>esac</em><br>
<br>
<em>AC_SUBST(OPENTHREAD_EXAMPLES_EFR32)</em><br>
<em>([OPENTHREAD_EXAMPLES_EFR32], [test "${OPENTHREAD_EXAMPLES}" = "efr32"])</em></td>
</tr>
</tbody>
</table>

> The platform-specific C preprocessor symbol will be exposed at `include/openthread-config.h`. By including the symbol in this header file, we can leverage it in our source code for preprocessor conditional compilation cases.

1. In the `AC_CONFIG_FILES` macro, add a Makefile output directory for the platform example.

	Example:

<table>
<tbody>
<tr>
<td><em>AC_CONFIG_FILES ([</em><br>
<em>       examples/platforms/efr32/Makefile</em><br>
<em>])</em></td>
</tr>
</tbody>
</table>

## 4.1.2 GNU Automake

In this step, create and modify [Automake](https://www.gnu.org/software/automake/) files to support the new platform example.

The following platform-specific Automake files need to be created:

-  `/openthread/examples/Makefile-<platform-name>
`-  `/openthread/examples/platforms/<platform-name>/Makefile.am`

See the `[Makefile-efr32](https://github.com/openthread/openthread/blob/master/examples/Makefile-efr32)` and `[/platforms/efr32/Makefile.am](https://github.com/openthread/openthread/blob/master/examples/platforms/efr32/Makefile.am)` files in the `/openthread/examples` directory for sample implementations.

Existing Automake files that need to be modified:

-  `[/openthread/examples/apps/cli/Makefile.am](https://github.com/openthread/openthread/blob/master/examples/apps/cli/Makefile.am)
`-  `[/openthread/examples/apps/ncp/Makefile.am](https://github.com/openthread/openthread/blob/master/examples/apps/ncp/Makefile.am)`
-  `[/openthread/examples/platforms/Makefile.am](https://github.com/openthread/openthread/blob/master/examples/platforms/Makefile.am)`

The sections below step through each creation and modification.

### 4.1.2.1 Linker script configuration

The [GNU Linker](http://www.ece.ufrgs.br/~fetter/eng04476/manuals/ld.pdf) script describes how to map all sections in the input files (`.o` "object" files generated by the GNU Compiler Collection (GCC)) to the final output file (for example, `.elf`). It also determines the storage location of each segment of an executable program, as well as the entry address.  The platform-specific linker script is often provided with the platform's BSP.

Configure the `ld` tool to point to the platform-specific linker script using the `-T` option of the `LDADD_COMMON` variable.

Modify the following files to configure the linker:

-  `[/openthread/examples/apps/cli/Makefile.am](https://github.com/openthread/openthread/blob/master/examples/apps/cli/Makefile.am)
`-  `[/openthread/examples/apps/ncp/Makefile.am](https://github.com/openthread/openthread/blob/master/examples/apps/ncp/Makefile.am)`

Example:	

<table>
<tbody>
<tr>
<td><em>if OPENTHREAD_EXAMPLES_EFR32</em><br>
<br>
<em>     LDADD_COMMON                                                      +=                        \</em><br>
<em>$(top_builddir)/examples/platforms/efr32/libopenthread-efr32.a       \           $(top_srcdir)/third_party/silabs/gecko_sdk_suite/v1.0/platform/radio/rail_lib/autogen/librail_release/librail_efr32xg12_gcc_release.a \</em><br>
<em>$(NULL)</em><br>
<br>
<em>    LDFLAGS_COMMON                                                   +=                        \</em><br>
<em>           -T     $(top_srcdir)/third_party/silabs/gecko_sdk_suite/v1.0/platform/Device/SiliconLabs/EFR32MG12P/Source/GCC/efr32mg12p.ld                                                                     \</em><br>
<em>           $(NULL)</em><br>
<br>
<em>endif # OPENTHREAD_EXAMPLES_EFR32</em></td>
</tr>
</tbody>
</table>

### 4.1.2.2 Subdirectory configuration

Modify `[/openthread/examples/platforms/Makefile.am](https://github.com/openthread/openthread/blob/master/examples/platforms/Makefile.am)` to configure the package subdirectories for the new platform example. Add the new name in alphabetical order.

	Example:

<table>
<tbody>
<tr>
<td><em>Add platform subdirectory name at below list for 'make dist'</em><br>
<br>
<em># Always package (e.g. for 'make dist') these subdirectories.</em><br>
<em> </em><br>
<em> DIST_SUBDIRS                      = \</em><br>
<em>     cc2538                                    \</em><br>
<em>     cc2650                                    \</em><br>
<em>     da15000                                  \</em><br>
<em>     efr32                                        \</em><br>
<em>     nrf52840                                  \</em><br>
<em>     posix                                        \</em><br>
<em>     utils                                          \</em><br>
<em>     $(NULL)</em><br>
<em> </em><br>
<em># Always build (e.g. for 'make all') these subdirectories.</em><br>
<br>
<em>Append platform subdirectory name to SUBDIRS variable</em><br>
<br>
<em>if OPENTHREAD_EXAMPLES_EFR32</em><br>
<em>    SUBDIRS                           += efr32</em><br>
<em>Endif</em><br>
<br>
<em>Add platform subdirectory name at below list for 'make pretty'</em><br>
<br>
<em># Always pretty (e.g. for 'make pretty') these subdirectories.</em><br>
<em> </em><br>
<em> PRETTY_SUBDIRS                = \</em><br>
<em>     cc2538                                    \</em><br>
<em>     cc2650                                    \</em><br>
<em>     da15000                                  \</em><br>
<em>     efr32                                        \</em><br>
<em>     nrf52840                                  \</em><br>
<em>     posix                                        \</em><br>
<em>     utils                                          \</em><br>
<em>     $(NULL)</em></td>
</tr>
</tbody>
</table>

### 4.1.2.3 Toolchain startup code

Toolchain startup code is often provided along with the platform's BSP.  This code typically:

1. Implements the entry function (`Reset_Handler`) of the executable program
1. Defines the interrupt vector table
1. Initializes the Heap and Stack
1. Copies the `.data` section from non-volatile memory to RAM
1. Jumps to the application main function to execute the application logic

The startup code (C or assembly source code) must be added to the platform-specific `Makefile.am`, otherwise some key variables used in the linker script cannot be quoted correctly:

-  `/openthread/examples/platforms/<platform-name>/Makefile.am`

Example:

<table>
<tbody>
<tr>
<td>libopenthread_efr32_a_SOURCES   =                                                                                                                \<br>
@top_builddir@/third_party/silabs/gecko_sdk_suite/v1.0/hardware/kit/common/bsp/bsp_bcc.c                                     \<br>
@top_builddir@/third_party/silabs/gecko_sdk_suite/v1.0/hardware/kit/common/bsp/bsp_stk.c                                       \              @top_builddir@/third_party/silabs/gecko_sdk_suite/v1.0/platform/Device/SiliconLabs/EFR32MG12P/Source/system_efr32mg12p.c      \    @top_builddir@/third_party/silabs/gecko_sdk_suite/v1.0/platform/Device/SiliconLabs/EFR32MG12P/Source/GCC/startup_efr32mg12p.c \</td>
</tr>
</tbody>
</table>

**Note:** Any non-original derivative code (for example, linker script or toolchain startup code) must be contained in `[/openthread/third_party](https://github.com/openthread/openthread/tree/master/third_party).`

# 4.2 Implement Platform Abstraction Layer APIs

All Platform Abstraction Layer APIs must be implemented as mandatory components, according to the definitions in each API header file, unless otherwise noted as "optional."

API files should be placed in the following directories:

<table>
<tbody>
<tr>
<td>Platform-specific PAL implementation</td>
<td><p><pre>
/openthread/examples/platforms/<platform-name>
</pre></p>

</td>
</tr>
<tr>
<td>Header files — Non-volatile storage API</td>
<td><p><pre>
/openthread/examples/platforms/utils
</pre></p>

</td>
</tr>
<tr>
<td>All other header files</td>
<td><p><pre>
/openthread/include/openthread/platform
</pre></p>

</td>
</tr>
<tr>
<td>HAL BSP</td>
<td><p><pre>
/openthread/third_party/<platform-name>
</pre></p>

</td>
</tr>
</tbody>
</table>

## 4.2.1 Alarm

API declaration:

```
/openthread/include/openthread/platform/alarm.h
```

The Alarm API provides fundamental timing and alarm services for the upper layer timer implementation.

## 4.2.2 UART (optional, but highly recommended)

API declaration:

```
/openthread/include/openthread/platform/uart.h
```

The UART API implements fundamental serial port communication via the UART interface.

**Note:** While the OpenThread [CLI](https://github.com/openthread/openthread/tree/master/examples/apps/cli) and [NCP](https://github.com/openthread/openthread/tree/master/examples/apps/ncp) add-ons depend on the UART interface to interact with the host side, UART API support is optional. However, even if you do not plan to use these add-ons on your new hardware platform example, we highly recommend you add support for a few reasons:

-  The CLI is useful for validating that the port works correctly
-  The Harness Automation Tool uses the UART interface to control OpenThread for testing and certification purposes

If the target hardware platform supports a USB CDC module rather than UART, make sure to:

-  Install the correct USB CDC driver on the host side
-  Replace the UART API implementation with the USB CDC driver (along with BSP) on the OpenThread side, using the same function prototypes

## 4.2.3 Radio

API declaration:

```
/openthread/include/openthread/platform/radio.h
```

The Radio API defines all necessary functions called by the upper IEEE 802.15.4 MAC layer. The Radio chip must be fully compliant with the 2.4GHz IEEE 802.15.4-2006 specification.

Due to its enhanced low power feature, OpenThread requires all platforms to implement auto frame pending (indirect transmission) by default, and the source address match table should also be implemented in the `radio` source file.

However, if your new hardware platform example is resource limited, the source address table can be defined as zero length. See [Auto Frame Pending](#431-auto-frame-pending) for more information.

**Note:** The `otPlatRadioGetIeeeEui64` Radio API MUST return a unique administered factory-assigned IEEE EUI-64 that includes the manufacturer's OUI. The hash MAC Address (Joiner ID), which is calculated based on this unique IEEE EUI-64 value, is used to match to steering data during the Joiner Discovery phase.

## 4.2.4 Misc/Reset

API declaration:

```
/openthread/include/openthread/platform/misc.h
```

The Misc/Reset API provides a method to reset the software on the chip, and query the reason for last reset.

## 4.2.5 Random

API declaration:

```
/openthread/include/openthread/platform/random.h
```

**Implementation of this API is required in every port of OpenThread.**

The Random API provides a true random number generator (TRNG) for the upper layer, which is used to maintain security assets for the entire OpenThread network. The API should guarantee that a new random number is generated for each function call. Security assets affected by the TRNG include:

-  AES CCM nonce
-  Random delayed jitter
-  Devices' extended address
-  The initial random period in the trickle timer
-  CoAP token/message IDs

Note that many platforms have already integrated a random number generator, exposing the API in its BSP package. In the event that the target hardware platform does not support TRNG, consider leveraging ADC module sampling to generate a fixed-length random number. Sample over multiple iterations if necessary to meet the TRNG requirements (uint32_t).

When the macro `MBEDTLS_ENTROPY_HARDWARE_ALT` is set to `1`, this API should also provide a method to generate the hardware entropy used in the mbedTLS library.

## 4.2.6 Non-volatile storage

API declaration:

```
/openthread/include/openthread/platform/utils/flash.h
```

The Non-volatile storage API provides settings and functions for an underlying flash operation implementation to the upper layer.

This API exposes to the upper layer:

-  The available non-volatile storage size used to store application data (for example, active/pending operational dataset, current network parameters and thread devices' credentials for reattachment after reset)
-  Read, write, erase, and query flash status operations

## 4.2.7 Logging (optional)

API declaration:

```
/openthread/include/openthread/platform/logging.h
```

The Logging API implements OpenThread's logging and debug functionality, with multiple levels of debug output available.  This API is optional if you do not plan to utilize OpenThread's logging on your new hardware platform example.

The highest and most detailed level is `OPENTHREAD_LOG_LEVEL_DEBG`, which will print out all raw packet information and log lines through the serial port or on the terminal. Choose a debug level that best meets your needs.

## 4.2.8 Platform-specific

API declaration:

```
/openthread/include/openthread/platform/platform.h
```

The Platform-specific API primarily provides initialization and deinitialization operations for the selected hardware platform. You can also implement the initialization of other modules (for example, UART, Radio, Random, Misc/Reset) in this source file.

## 4.2.9 README

A detailed README is necessary to demonstrate how to build and run OpenThread on a new hardware platform. See the [EFR32 `README.md](https://github.com/openthread/openthread/blob/master/examples/platforms/efr32/README.md)` for an example.

# 4.3 Implement advanced features

Some advanced features are optional, depending on whether or not they are supported on the target hardware platform.

## 4.3.1 Auto Frame Pending

IEEE 802.15.4 defines two kinds of data transmission methods between parent and child: direct transmission and indirect transmission. The latter is designed primarily for sleepy end devices (SEDs) which sleep most of the time, periodically waking to poll the parent for queued data.  

-  **Direct Transmission** — parent sends a data frame directly to the end device  

-  **Indirect Transmission **— parent holds data until requested by its intended end device

In the Indirect case, a child end device must first poll the parent to determine whether any data is available for it. To do this, the child sends a data request, which the parent acknowledges. The parent then determines whether it has any data for the child device; if so, it sends a data packet to the child device, which acknowledges receipt of the data.

If the radio supports dynamically setting the Frame Pending bit in outgoing acknowledgments to SEDs, the drivers must implement the [source address match](https://github.com/openthread/openthread/blob/master/include/openthread/platform/radio.h#L288) API to enable this capability. OpenThread uses this API to tell the radio which SEDs to set the Frame Pending bit for.

If the radio does not support dynamically setting the Frame Pending bit, the radio may stub out the source address match API to return `kThreadError_NotImplemented`.

## 4.3.2 Energy Scan/Detect with Radio (optional)

The Energy Scan/Detect feature requires the radio chip to sample energy presenting on selected channels and return the detected energy value to the upper layer.

If this feature is not implemented, alternatively the IEEE 802.15.4 MAC layer will send/receive a Beacon Request/Response packet to evaluate the current energy value on the channel.

If the radio chip supports Energy Scan/Detect, make sure to disable software energy scanning logic by setting the macro `OPENTHREAD_CONFIG_ENABLE_SOFTWARE_ENERGY_SCAN` to `0`.

## 4.3.3 Hardware Acceleration for mbedTLS Library (optional)

mbedTLS defines several macros in the main configuration header file, `[mbedtls-config.h](https://github.com/openthread/openthread/blob/fdcdbddb62dab0292a79b1760c61d78eb3105dbd/third_party/mbedtls/mbedtls-config.h)`, to allow users to enable alternative implementations of AES, SHA1, SHA2, and other modules, as well as individual functions for the Elliptic curve cryptography (ECC) over GF(p) module. See [mbedTLS hardware acceleration](https://docs.mbed.com/docs/mbed-os-handbook/en/latest/advanced/tls_hardware_acceleration/) for more information.

OpenThread does not enable those macros, therefore the symmetric crypto algorithms, hash algorithms and ECC functions all utilize software implementations by default. These implementations require considerable memory and computational resources. For optimal performance and a better user experience, we recommend enabling hardware acceleration instead of software to implement the above operations.

To enable hardware acceleration within OpenThread, the following mbedTLS configuration header files should be added to the compile option flags in the platform example's Makefile:

-  Main configuration, which defines all necessary macros used in OpenThread: `/openthread/third-party/mbedtls/mbedtls-config.h
`-  User-specific configuration, which defines alternate implementations of modules and functions: `/openthread/examples/platforms/<platform-name>/crypto/<platform-name>-mbedtls-config.h`

Example:

<table>
<tbody>
<tr>
<td><em>EFR32_MBEDTLS_CPPFLAGS   = -DMBEDTLS_CONFIG_FILE='\"mbedtls-config.h\"'</em><br>
<em>EFR32_MBEDTLS_CPPFLAGS += -DMBEDTLS_USER_CONFIG_FILE='\"efr32-mbedtls-config.h\"'</em></td>
</tr>
</tbody>
</table>

Commented macros in `mbedtls-config.h` are not mandatory, and can be enabled in the user-specific configuration header file for hardware acceleration.  
For a complete example user-specific configuration, see the `[efr32-mbedtls-config](https://github.com/openthread/openthread/blob/master/examples/platforms/efr32/crypto/efr32-mbedtls-config.h).h` file.

### 4.3.3.1 Hardware Acceleration for AES module

OpenThread Security applies AES CCM (Counter with CBC-MAC) crypto to encrypt/decrypt the IEEE 802.15.4 or MLE messages and validates the message integration code. Hardware acceleration should at least support basic AES ECB (Electronic Codebook Book) mode for AES CCM basic functional call.

To utilize an alternative AES module implementation:

1. Define the `MBEDTLS_AES_ALT` macro in the user-specific mbedTLS configuration header file
1. Indicate the path of the `aes_alt.h` file using the `MBEDTLS_CPPFLAGS` variable

### 4.3.3.2 Hardware Acceleration for SHA256 module

OpenThread Security applies HMAC and SHA256 hash algorithms to calculate the hash value for master key management and PSKc generation according to the Thread Specification. 

To utilize an alternative basic SHA256 module implementation:

1. Define the `MBEDTLS_SHA256_ALT` macro in the user-specific mbedTLS configuration header file
1. Indicate the path of the `sha256_alt.h` file using the `MBEDTLS_CPPFLAGS` variable

### 4.3.3.3 Hardware Acceleration for ECC functions

Since mbedTLS currently only supports hardware acceleration for parts of ECC functions, rather than the entire module, you can choose to implement some functions defined in `<path-to-mbedtls>/library/ecp.c` to accelerate ECC point multiplication.

Curve secp256r1 is used in the key exchange algorithm of the [ECJPAKE](https://tools.ietf.org/html/draft-cragie-tls-ecjpake-00) draft. Hence, hardware acceleration should at least support the secp256r1 short weierstrass curve operation. See [SiLabs CRYPTO Hardware Acceleration for mbedTLS](https://siliconlabs.github.io/Gecko_SDK_Doc/mbedtls/html/group__sl__crypto.html) for an example.

# 4.4 Validate the port

Basic validation is necessary to verify that OpenThread has been successfully ported to a new hardware platform example.

## 4.4.1 General validation steps

1. Demonstrate a successful build by compiling the example OpenThread applications for the target platform.

	Example (compile OpenThread CLI application example):

<table>
<tbody>
<tr>
<td><em>$ ./bootstrap</em><br>
<em>$ make -f examples/Makefile-efr32 COMMISSIONER=1 JOINER=1</em></td>
</tr>
</tbody>
</table>

1. Demonstrate successful OpenThread execution and UART capability by interacting with the CLI.

	Example:

<table>
<tbody>
<tr>
<td><em>Open terminal to `/dev/ttyACM0` (serial port settings: 115200 8-N-1). Type `help` for a list of commands.</em><br>
<em>  > help</em><br>
<em>  help</em><br>
<em>  channel</em><br>
<em>  childtimeout</em><br>
<em>  contextreusedelay</em><br>
<em>  extaddr</em><br>
<em>  extpanid</em><br>
<em>  ipaddr</em><br>
<em>  keysequence</em><br>
<em>  leaderweight</em><br>
<em>  masterkey</em><br>
<em>  mode</em><br>
<em>  netdataregister</em><br>
<em>  networkidtimeout</em><br>
<em>  networkname</em><br>
<em>  panid</em><br>
<em>  ping</em><br>
<em>  prefix</em><br>
<em>  releaserouterid</em><br>
<em>  rloc16</em><br>
<em>  route</em><br>
<em>  routerupgradethreshold</em><br>
<em>  scan</em><br>
<em>  start</em><br>
<em>  state</em><br>
<em>  stop</em><br>
<em>  whitelist</em></td>
</tr>
</tbody>
</table>

1. Demonstrate successful protocol timers by forming a Thread Network and verifying the node has transitioned to the Leader state.

	Example:

<table>
<tbody>
<tr>
<td><em>> panid 0xface</em><br>
<em>Done</em><br>
<em>> ifconfig up</em><br>
<em>Done</em><br>
<em>> thread start</em><br>
<em>Done</em><br>
<em> </em><br>
<em>wait a couple of seconds...</em><br>
<em> </em><br>
<em>> state</em><br>
<em>leader</em><br>
<em>Done</em></td>
</tr>
</tbody>
</table>

1. Demonstrate successful radio communication by attaching a second node to the newly-formed Thread Network.

	Example:

<table>
<tbody>
<tr>
<td><em>> panid 0xface</em><br>
<em>Done</em><br>
<em>> routerselectionjitter 1</em><br>
<em>Done</em><br>
<em>> ifconfig up</em><br>
<em>Done</em><br>
<em>> thread start</em><br>
<em>Done</em><br>
<em> </em><br>
<em>wait a couple of seconds...</em><br>
<em> </em><br>
<em>> state</em><br>
<em>router</em><br>
<em>Done</em></td>
</tr>
</tbody>
</table>

1. Demonstrate successful data path communication by sending/receiving ICMPv6 Echo request/response messages.

	Example:

<table>
<tbody>
<tr>
<td><em>List all IPv6 addresses of Leader.</em><br>
<br>
<em>> ipaddr</em><br>
<em>fdde:ad00:beef:0:0:ff:fe00:fc00</em><br>
<em>fdde:ad00:beef:0:0:ff:fe00:800</em><br>
<em>fdde:ad00:beef:0:5b:3bcd:deff:7786</em><br>
<em>fe80:0:0:0:6447:6e10:cf7:ee29</em><br>
<em>Done</em><br>
<br>
<em>Send an ICMPv6 ping from Router to Leader's Mesh-EID IPv6 address.</em><br>
<em>> ping fdde:ad00:beef:0:5b:3bcd:deff:7786</em><br>
<em>8 bytes from fdde:ad00:beef:0:5b:3bcd:deff:7786: icmp_seq=1 hlim=64 time=24ms</em></td>
</tr>
</tbody>
</table>

1. Demonstrate non-volatile functionality by resetting the device and validating its reattachment to the same network without user intervention.

> Example:
<table>
<tbody>
<tr>
<td><em>Start a Thread Network</em><br>
<em>> panid 0xface</em><br>
<em>> ifconfig up</em><br>
<em>> thread start</em><br>
<br>
<em>Wait a couple of seconds …</em><br>
<br>
<em>Verify that the active dataset has been stored in non-volatile storage.</em><br>
<br>
<em>> dataset active</em><br>
<em>Active Timestamp: 0</em><br>
<em>Channel: 11</em><br>
<em>Channel Mask Page 0: e0ff1f00                                                                 </em><br>
<em>Ext PAN ID: 12e7b0df163a1459                                                                  </em><br>
<em>Mesh Local Prefix: fd12:e7b0:df16:0/64                                                        </em><br>
<em>Master Key: 00112233445566778899aabbccddeeff                                                  </em><br>
<em>Network Name: Test Network                                                                    </em><br>
<em>PAN ID: 0x1eff</em><br>
<em>PSKc: 00000000000000000000000000000000</em><br>
<em>Security Policy: 672, onrcb</em><br>
<em>Done</em><br>
<br>
<em>Reset device and then reattach to the Thread network without user intervention.</em><br>
<br>
<em>> reset</em><br>
<em>> ifconfig up</em><br>
<em>Done</em><br>
<em>>thread start</em><br>
<em>Done</em><br>
<br>
<em>Wait a couple of seconds and verify the device has reattached to network successfully</em><br>
<br>
<em>> panid</em><br>
<em>0xface</em><br>
<em>Done</em><br>
<em>> state</em><br>
<em>Router</em><br>
<em>Done</em></td>
</tr>
</tbody>
</table>

1. Demonstrate random number generation by executing the `factoryreset` command and verifying a new random extended address.

	Example:

<table>
<tbody>
<tr>
<td><em>> extaddr</em><br>
<em>a660421703f3fdc3</em><br>
<em>Done</em><br>
<br>
<em>> factoryreset</em><br>
<br>
<em>Wait a couple seconds…</em><br>
<br>
<em>> extaddr</em><br>
<em>9a8ed90715a5f7b6</em><br>
<em>Done</em></td>
</tr>
</tbody>
</table>

## 4.4.2 Thread Certification

To achieve Thread Certification, the port must be tested against the official [Thread Harness](http://graniteriverlabs.com/thread/) and pass all scenarios listed in the Thread Certification Test Plan.

For more information, see [Thread Certification](https://github.com/openthread/openthread/wiki/Thread-Certification).

# 5 OpenThread Porting Example — SiLabs EFR32 SoC

For a complete end-to-end example of how to port OpenThread from scratch, see the [Add support for EFR32](https://github.com/openthread/openthread/pull/1592) pull request.