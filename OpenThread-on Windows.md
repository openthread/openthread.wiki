- [Architecture](#architecture)
- [Building OpenThread on Windows](#building-openthread-on-windows)
- [Windows Test Image](#windows-test-image)
- [Installing OpenThread on Windows](#installing-openthread-on-windows)
- [Command Line Tool Usage](#command-line-tool-usage)
- [Sample Universal App](#sample-universal-app)
- [Running Python Certification Tests](#running-python-certification-tests)

# Architecture

Details on the architecture can be found [here](https://github.com/openthread/openthread/blob/master/examples/drivers/windows/README.md).

# Building OpenThread on Windows

More information on how to build everything locally can be found [here](https://github.com/openthread/openthread/wiki/Building-on-Windows).

# Windows Test Image

## How to Download

Microsoft has made available a test VHD specifically modified for virtually testing OpenThread. To get access, please email `nibanks` via his `@microsoft.com` email address.

## Windows VHD Setup

Once the Windows VHD is loaded and the user has gone through OOBE, there are additional instructions on how to set everything up, under `C:\OpenThread\readme.txt`.

# Installing OpenThread on Windows

* **Note 1:** Since none of the binaries below are production signed; you will need to enable test signing on the machine:

```
bcdedit /set testsigning on
```

* Since most of these drivers are still under development, it is recommended to have a kernel debugger configured for the test machine.

* **Note 2:** All these binaries require at least Windows 10.

## otlwf.sys & otapi.dll

This filter driver `otlwf.sys` exposes the IOCTL interface that `otapi.dll` uses and houses the bulk of the actual Thread logic. `otapi.dll` exposes the C interface for user mode applications to use to control the Thread interfaces.

* Download the latest binaries ([x86](https://ci.appveyor.com/api/projects/jwhui/openthread/artifacts/release.zip?job=Configuration%3A+Release%3B+Platform%3A+x86), [x64](https://ci.appveyor.com/api/projects/jwhui/openthread/artifacts/release.zip?job=Configuration%3A+Release%3B+Platform%3A+x64), [arm](https://ci.appveyor.com/api/projects/jwhui/openthread/artifacts/release.zip?job=Configuration%3A+Release%3B+Platform%3A+arm)).

* Extract the files to a temporary location.

* Open an admin command prompt in the temporary location.

* Run the `install_otlwf.cmd` file.

* On **non-IoT platforms**, install the [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)

* **Note:** A reboot is required, but can be done after all installation is complete.

## ottmp.sys (Miniport for Serial Devices)

This miniport driver `ottmp.sys` binds to serial devices on the machine and exposes them to `otlwf.sys`. It is only needed if you are connecting to an actual device (such as the TI CC2538 or Nordic Semiconductor nRF52840 device).

* Open an admin command prompt (same location as above).

* Run the `install_ottmp.cmd` file.

* **Note:** A reboot is required, but can be done after all installation is complete.

* After the test machine boots, and the serial device is connected, you must manually restart the miniport so that it can find the serial device. **Note:** this will have to be done for every reboot:

```
devcon.exe restart *ottmp*
```

# Command Line Tool Usage

The command line tool `otCli.exe` exposes many of the APIs in `otApi.dll` via the command line. It is included with the same release binaries downloaded above. See the [CLI example README](https://github.com/openthread/openthread/blob/master/examples/apps/cli/README.md) for more details.

The main differences between `otCli.exe` on Windows and the `ot-cli` on Linux, are the following:

* On Linux, the CLI runs the actual OpenThread stack in-proc. On Windows, it just provides an interface to control the OpenThread stack running either in the installed driver or on the physical device.
* On Windows, the CLI supports multiple interfaces simultaneously via the `instance` and `instancelist` commands:

The `instance` command allows for getting/setting the current instance that the rest of the commands act on.

```
> instance 0
Done
> instance
[0] {01234567-89AB-CDEF-0123-4567890ABCDE} (Compartment 1)
```

The `instancelist` command allows for querying all available instances/interfaces on the machine.

```
> instancelist
1 instances found:
[0] {01234567-89AB-CDEF-0123-4567890ABCDE} (Compartment 1)
```

# Sample Universal App

The latest build of the sample universal app can be downloaded from ([x86](https://ci.appveyor.com/api/projects/jwhui/openthread/artifacts/build/bin/app.zip?job=Configuration%3A+Release%3B+Platform%3A+x86), [x64](https://ci.appveyor.com/api/projects/jwhui/openthread/artifacts/build/bin/app.zip?job=Configuration%3A+Release%3B+Platform%3A+x64), [arm](https://ci.appveyor.com/api/projects/jwhui/openthread/artifacts/build/bin/app.zip?job=Configuration%3A+Release%3B+Platform%3A+arm)).

# Running Python Certification Tests

The Python certification tests approximate the testing done for real certification. On Windows
they are run using virtual OpenThread devices. To set the environment up, you must do the following:

1. Install Python 3.6 to C:\Python36 for all users. Make sure to add the install path to PATH.
2. Install the Python crypto libraries: `python.exe C:\Python36\Scripts\pip.exe install pycryptodome==3.4.3`
3. Copy Python cert scripts to the machine (to a 'scripts' folder).

To run all the tests, run the following:

```
otTestRunner.exe scripts Cert_* parallel:4 retry:2
```