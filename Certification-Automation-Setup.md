This is the guide to set up the scripts to automate certification tests by GRL test harness.

Needs
------
1. Several thread `golden devices`, either running OpenThread or other thread implementation supported by GRL harness.
2. Thread `sniffer`, running the sniffer firmware provided by GRL harness.
3. The `DUT`, running OpenThread 1.1
4. Several `USB Hubs` to support about 33 golden devices
5. An computer running Windows, for the harness currently only supports Windows
6. (Optional)An APC PDU, to power off all devices

Steps
------

### Install

1. Latest GRL Thread Harness(Currently R14)
2. Python 2.7
4. Git, With bash support is highly recommended
5. Automation scripts

        git clone https://github.com/openthread/openthread.git

6. Python requirements

        cd tools/harness-automation
        pip install -r requirements.txt

7. (Only when golden devices running OpenThread), [install OpenThread THCI](../tree/master/tools/harness-thci)

### Configure

1. Create configuration file

        cp autothreadharness/settings_sample.py autothreadharness/settings.py

2. Update configuration file according to comments

### Run

1. Create log folder

        mkdir output

2. Test all cases

        ./start.sh

3. Test certain cases

        ./start.sh Router_5_1_1 Leader_5_1_1