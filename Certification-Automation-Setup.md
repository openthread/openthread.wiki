This is the guide to set up the scripts to automate certification tests by GRL test harness.

Prerequisites
-------------
1. 32 thread `golden devices`, either running OpenThread or other thread implementation supported by GRL harness. Here we use 32 CC2538 boards running OpenThread 1.1.
2. 1 NXP(Freescale) `Sniffer` USB-KW24D512, running the sniffer firmware provided by GRL harness.
3. The `DUT`, a CC2538 board running OpenThread 1.1
4. Several `USB Hubs` to support about 33 golden devices
5. An computer running Windows, for the harness currently only supports Windows
6. (Optional)An PDU, to reset all devices

Steps
------

### Install

1. Latest GRL Thread Harness(Currently R40)
2. Python 2.7
4. Git, With bash support is highly recommended
5. Automation scripts

        git clone https://github.com/openthread/openthread.git

6. Python requirements

        cd tools/harness-automation
        pip install -r requirements.txt

7. Install [Google Chrome](https://www.google.com/chrome/) and [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/)

### Configure

1. Create configuration file

        cp autothreadharness/settings_sample.py autothreadharness/settings.py

2. Update configuration file according to comments

3. In harness configuration file, `C:\GRL\Thread1.1\Config\Configuration.ini`

```
BrowserAutoNavigate = False
```

### Run

`start.sh` must be run in bash, which is bundled with git for windows.

`start.bat` is a version for windows command line.

* Test all cases

        # bash
        ./start.sh

        # cmd
        ./start.bat

* Test certain cases, (case-sensitive)

        # bash
        ./start.sh Router_5_1_1 Leader_5_1_1

        # cmd
        ./start.bat Router_5_1_1 Leader_5_1_1