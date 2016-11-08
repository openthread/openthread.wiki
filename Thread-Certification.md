- [Overview](#overview)
- [Certification Progress](#certification-progress)
- [Results Summary](#results-summary)
- [Thread Certification Harness Automation](#thread-certification-harness-automation)
- [Results Details](#results-details)

## Overview

Achieving Thread Certification is a primary goal of the OpenThread project, as it demonstrates functional completeness, correctness, and interoperability with other Thread implementations.  This page documents our current Thread Certification status and results.

## Certification Progress

![thread 1 1 certification status trend nov 3](https://cloud.githubusercontent.com/assets/19217991/19955721/edd15b4c-a1be-11e6-8f3a-54b68ffaeb38.png)


## Results Summary

Thread Certification Test Plan (v1.1 Alpha 45, 3 Nov 2016)
* Total Scenarios: 152
  * Pass: 143

* Core Network Features: 96
  * Pass: 93
  * Fail: 3

* Commissioning: 13
  * Pass: 13
  * Fail: 0

* Dataset and New Features: 43
   * Pass: 37
   * Fail: 6

## Thread Certification Harness Automation

OpenThread implements the Thread Certification Harness [THCI](https://github.com/openthread/openthread/tree/master/tools/harness-thci) and [CLIs](https://github.com/openthread/openthread/tree/master/src/cli/) to utilize OpenThread on a reference device.

OpenThread also implements a Selenium-based [Harness Automation Tool](https://github.com/openthread/openthread/tree/master/tools/harness-automation) to allow fully automated Thread Certification Harness executions.  Refer to the [Certification Automation Wiki](https://github.com/openthread/openthread/wiki/Certification-Automation-Setup) for more information.

## Results Details

Test | DUT Role | CommitId | Harness Release | Result | Notes
 ---- | ---------  | -------- | --------------- | ------ |  ----------
5.1.1 | Leader |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531711/Leader_5_1_1.zip) |  N/A
5.1.1 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531726/Router_5_1_1.zip)| N/A
5.1.2 | Router |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531681/Router_5_1_2.zip) | N/A
5.1.3 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531727/Router_5_1_3.zip) | N/A
5.1.4 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531731/Router_5_1_4.zip) | N/A
5.1.5 | Leader |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531713/Leader_5_1_5.zip) | N/A
5.1.6 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531729/Router_5_1_6.zip) | N/A
5.1.7 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531728/Router_5_1_7.zip) | Large Scale
5.1.8 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531732/Router_5_1_8.zip) | N/A
5.1.9 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531730/Router_5_1_9.zip) | N/A
5.1.10 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531733/Router_5_1_10.zip) | N/A
5.1.11 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531734/Router_5_1_11.zip) | N/A
5.1.12 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531735/Router_5_1_12.zip) | N/A
5.1.13 | Leader |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531712/Leader_5_1_13.zip) | N/A
5.1.13 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531736/Router_5_1_13.zip) | N/A
5.2.1 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531768/Router_5_2_1.zip) | N/A
5.2.3 | Leader |   04564ac | V1.1 R18.0 | [Fail](https://github.com/openthread/openthread/files/466293/REED_5_2_3.zip) | Large Scale, [DEV-957](https://threadgroup.atlassian.net/browse/DEV-957)
5.2.4 | REED |   75e7882 | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531678/REED_5_2_4.zip) | Large Scale
5.2.5 | REED |   04564ac | V1.1 R18.0 | [Fail](https://github.com/openthread/openthread/files/456356/REED_5_2_5.zip) | Large Scale, [#459](https://github.com/openthread/openthread/issues/459)
5.2.6 | Router |   04564ac | V1.1 R18.0 | [Fail](https://github.com/openthread/openthread/files/456364/Router_5_2_6.zip) | Large Scale, [DEV-797](https://threadgroup.atlassian.net/browse/DEV-797)
5.2.7 | REED   |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531722/REED_5_2_7.zip)   |  Large Scale
5.3.1 | Router |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531737/Router_5_3_1.zip) | N/A
5.3.2 | Router |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531680/Router_5_3_2.zip) | N/A
5.3.3 | Router |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531682/Router_5_3_3.zip) | N/A
5.3.4 | Router |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531683/Router_5_3_4.zip) | N/A
5.3.5 | Router |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531738/Router_5_3_5.zip) | N/A
5.3.6 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429910/Leader_5_3_6.zip) | [DEV-1019](https://threadgroup.atlassian.net/browse/DEV-1019)
5.3.7 | Leader |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531676/Leader_5_3_7.zip) | N/A
5.3.8 | Leader |   [PR#884](https://github.com/openthread/openthread/pull/884) | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/552036/Leader_5_3_8.zip) | [TSTBED-24](https://threadgroup.atlassian.net/browse/TSTBED-24),[#459](https://github.com/openthread/openthread/issues/459)
5.3.9 | Router |   dc6ad5b | V1.1 R29.0 | [Pass](https://github.com/openthread/openthread/files/566395/Router_5_3_9.zip) | [DEV-1019](https://threadgroup.atlassian.net/browse/DEV-1019)
5.3.10 | Router |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531684/Router_5_3_10.zip) | N/A
5.3.11 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531739/Router_5_3_11.zip) | N/A
5.5.1 | Leader |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531715/Leader_5_5_1.zip) | N/A
5.5.1 | Router |   c28042c | V1.1 R26.0| [Pass](https://github.com/openthread/openthread/files/531743/Router_5_5_1.zip) | N/A
5.5.2 | Leader |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531716/Leader_5_5_2.zip) | N/A
5.5.2 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531741/Router_5_5_2.zip) | N/A
5.5.3 | Leader |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531717/Leader_5_5_3.zip) | N/A
5.5.3 | Router |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531685/Router_5_5_3.zip) | N/A
5.5.4 | Leader |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531721/Leader_5_5_4.zip) | N/A
5.5.4 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531740/Router_5_5_4.zip) | N/A
5.5.5 | REED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531725/REED_5_5_5.zip) | Large Scale
5.5.7 | Leader |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531677/Leader_5_5_7.zip) | N/A
5.5.7 | Router |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531686/Router_5_5_7.zip) | N/A
5.6.1 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531742/Router_5_6_1.zip) | N/A
5.6.2 | Leader |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531719/Leader_5_6_2.zip) | N/A
5.6.3 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531744/Router_5_6_3.zip) | N/A
5.6.4 | Leader |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531720/Leader_5_6_4.zip) | N/A
5.6.5 | Leader |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531718/Leader_5_6_5.zip) | N/A
5.6.6 | Leader |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531724/Leader_5_6_6.zip) | N/A
5.6.7 | REED |   75e7882 | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531679/REED_5_6_7.zip) | Large Scale
5.6.9 | Router | c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531745/Router_5_6_9.zip) | N/A
5.7.1 | Router |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531746/Router_5_7_1.zip) | N/A
5.8.2 | Router |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531775/Router_5_8_2.zip) | N/A
5.8.3 | Router |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531776/Router_5_8_3.zip) | N/A
5.8.4 | Leader |  PR#948   | V1.1 R29.0 | [Pass](https://github.com/openthread/openthread/files/577798/Leader_5_8_4.zip) | 
6.1.1 | ED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531695/ED_6_1_1.zip) | N/A
6.1.1 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531747/SED_6_1_1.zip) | N/A
6.1.2 | ED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531696/ED_6_1_2.zip) | N/A
6.1.2 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531749/SED_6_1_2.zip) | N/A
6.1.3 | ED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531697/ED_6_1_3.zip) | N/A
6.1.3 | SED | c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531750/SED_6_1_3.zip) | N/A
6.1.4 | ED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531700/ED_6_1_4.zip) | N/A
6.1.4 | SED | c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531748/SED_6_1_4.zip) | N/A
6.1.5 | ED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531698/ED_6_1_5.zip) | N/A
6.1.5 | SED | c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531751/SED_6_1_5.zip) | N/A
6.1.6 | ED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531699/ED_6_1_6.zip) | N/A
6.1.6 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531753/SED_6_1_6.zip) | N/A
6.1.7 | FED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531710/FED_6_1_7.zip) | N/A
6.2.1 | ED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531701/ED_6_2_1.zip) | N/A
6.2.1 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531752/SED_6_2_1.zip) | N/A
6.2.2 | ED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531702/ED_6_2_2.zip) | N/A
6.2.2 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531756/SED_6_2_2.zip) | N/A
6.3.1 | ED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531703/ED_6_3_1.zip) | N/A
6.3.1 | SED |   8bb3d4d | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/531687/SED_6_3_1.zip) | N/A
6.3.2 | MED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531723/MED_6_3_2.zip) |  N/A
6.3.2 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531755/SED_6_3_2.zip) |  N/A
6.4.1 | ED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531704/ED_6_4_1.zip) | N/A
6.4.1 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531754/SED_6_4_1.zip) | N/A
6.4.2 | ED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531706/ED_6_4_2.zip) | N/A
6.4.2 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531757/SED_6_4_2.zip) | N/A
6.5.1 | ED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531707/ED_6_5_1.zip) | N/A
6.5.1 | SED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531758/SED_6_5_1.zip) | N/A
6.5.2 | ED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531705/ED_6_5_2.zip) | N/A
6.5.2 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531759/SED_6_5_2.zip) | N/A
6.5.3 | ED |   c28042c | V1.1 R26.0 | [Pass](hhttps://github.com/openthread/openthread/files/531708/ED_6_5_3.zip) | N/A
6.5.3 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531760/SED_6_5_3.zip) | N/A
6.6.1 | ED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531709/ED_6_6_1.zip) | N/A
6.6.1 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531761/SED_6_6_1.zip) | N/A
6.6.2 | ED |   c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531714/ED_6_6_2.zip) | N/A
6.6.2 | SED |  c28042c | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/531762/SED_6_6_2.zip) | N/A
7.1.1 | Leader |   c28042c | V1.1 R26.0  | [Pass](https://github.com/openthread/openthread/files/531689/BR_Leader_7_1_1.zip) | N/A
7.1.2 | Router |    c28042c | V1.1 R26.0  | [Pass](https://github.com/openthread/openthread/files/531691/BR_Router_7_1_2.zip) | N/A
7.1.3 | Leader |    c28042c | V1.1 R26.0  | [Pass](https://github.com/openthread/openthread/files/531690/BR_Leader_7_1_3.zip) | N/A
7.1.4 | Router |    c28042c | V1.1 R26.0  | [Pass](https://github.com/openthread/openthread/files/531693/BR_Router_7_1_4.zip) | N/A
7.1.5 | Router |    c28042c | V1.1 R26.0  | [Pass](https://github.com/openthread/openthread/files/531692/BR_Router_7_1_5.zip) | N/A
7.1.8 | Router |   c28042c | V1.1 R26.0  | [Pass](https://github.com/openthread/openthread/files/531694/BR_Router_7_1_8.zip) | N/A
8.1.1 | Commissioner | 9a425c1 | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/479535/Commissioner_8_1_1.zip) |
8.1.1 | Joiner | 9a425c1 | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/472722/Joiner_8_1_1.zip) |
8.1.2 | Commissioner | 9a425c1 | V1.1 R23.0 | [Pass](https://github.com/openthread/openthread/files/489828/Commissioner_8_1_2.zip) |
8.1.6 | Commissioner | 9a425c1 | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/481741/Commissioner_8_1_6.zip) |
8.1.6 | Joiner | 9a425c1 | V1.1 R23.0 | [Pass](https://github.com/openthread/openthread/files/495122/Joiner_8_1_6.zip)  |
8.2.1 | Commissioner | 9a425c1 | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/484833/Commissioner_8_2_1.zip) |
8.2.1 | Joiner Router| a6d2f19 | V1.1 R23.0 | [Pass](https://github.com/openthread/openthread/files/506067/Joiner_Router_8_2_1.zip) |
8.2.2 | Commissioner | 9a425c1 | V1.1 R23.0 | [Pass](https://github.com/openthread/openthread/files/489830/Commissioner_8_2_2.zip) |
8.2.2 | Joiner Router| a6d2f19 | V1.1 R23.0 | [Pass](https://github.com/openthread/openthread/files/506069/Joiner_Router_8_2_2.zip) |
8.2.5 | Commissioner | 9a425c1 | V1.1 R20.0 | [Pass](https://github.com/openthread/openthread/files/486354/Commissioner_8_2_5.zip) |
8.2.5 | Joiner Router| 9a425c1 | V1.1 R23.0 | [Pass](https://github.com/openthread/openthread/files/498309/Joiner_Router_8_2_5.zip) |
8.3.1 | Commissioner | 2153e51 | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/524464/Commissioner_8_3_1.zip) |
8.3.1 | Leader | 6bbec68  | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/519253/Leader_8_3_1.zip) |
9.2.1 | Leader | ef4ebfa | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/500950/Leader_9_2_1.zip) |
9.2.1 | Commissioner | ef4ebfa | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/500954/Commissioner_9_2_1.zip) |
9.2.2 | Commissioner | ef4ebfa | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/500956/Commissioner_9_2_2.zip)|
9.2.2 | Leader | ef4ebfa | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/500951/Leader_9_2_2.zip) |
9.2.3 | Commissioner | 0754ac7 | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/520963/Commissioner_9_2_3.zip) |
9.2.3 | Leader | ef4ebfa | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/500953/Leader_9_2_3.zip) |
9.2.4 | Commissioner | 85db896 | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/535770/Commissioner_9_2_4.zip) |
9.2.4 | Leader | 0754ac7 | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/521177/Leader_9_2_4.zip) |
9.2.5 | Leader | ef4ebfa  | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/494495/Leader_9_2_5.zip) |
9.2.6 | Leader  | ef4ebfa | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/520863/Leader_9_2_6.zip) | 
9.2.6 | Router | 10f9204 | V1.1 R26 | Fail | [TESTPLAN-272](https://threadgroup.atlassian.net/browse/TESTPLAN-272)
9.2.6 | SED | ef4ebfa | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/520883/SED_9_2_6.zip) | 
9.2.6 | ED | ef4ebfa | V1.1 R20 |  [Pass](https://github.com/openthread/openthread/files/520862/ED_9_2_6.zip)| 
9.2.7 | Leader   | 3ebef25  | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/520803/Leader_9_2_7.zip) |
9.2.8 | Router |  a21db36  | V1.1 R28 | [Pass](https://github.com/openthread/openthread/files/555820/Router_9_2_8.zip) |
9.2.8 | ED |  a21db36  | V1.1 R28 | [Pass](https://github.com/openthread/openthread/files/555821/ED_9_2_8.zip) |
9.2.8 | SED |  dc6ad5b  | V1.1 R28 | [Pass](https://github.com/openthread/openthread/files/563698/SED_9_2_8.zip) | 
9.2.9 | Leader |  f13a4f8  | V1.1 R29 | [Fail](https://github.com/openthread/openthread/files/561618/Leader_9_2_9.zip) | [DEV-1104](https://threadgroup.atlassian.net/browse/DEV-1104)
9.2.9 | Router |  f13a4f8  | V1.1 R29 | [Fail](https://github.com/openthread/openthread/files/561620/Router_9_2_9.zip) | [DEV-1105](https://threadgroup.atlassian.net/browse/DEV-1105)
9.2.10 | Router | f13a4f8  | V1.1 R29 | [Fail](https://github.com/openthread/openthread/files/561623/Router_9_2_10.zip) |[DEV-1106](https://threadgroup.atlassian.net/browse/DEV-1106)
9.2.10 | ED |  f13a4f8  | V1.1 R29 | [Pass](https://github.com/openthread/openthread/files/561625/ED_9_2_10.zip) |
9.2.10 | SED | f13a4f8  | V1.1 R29 | [Pass](https://github.com/openthread/openthread/files/561626/SED_9_2_10.zip) |
9.2.11 | Leader | 0754ac7 | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/521631/Leader_9_2_11.zip) |
9.2.11 | Router | 0754ac7 | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/521633/Router_9_2_11.zip) |
9.2.11 | ED | 0754ac7  | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/521634/ED_9_2_11.zip) |
9.2.11 | SED | 0754ac7  | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/521635/SED_9_2_11.zip) |
9.2.12 | Leader |  275d22d  | V1.1 R27  | [Pass](https://github.com/openthread/openthread/files/546392/Leader_9_2_12.zip) |
9.2.12 | Router |  275d22d  | V1.1 R27 | [Pass](https://github.com/openthread/openthread/files/546393/Router_9_2_12.zip) |
9.2.12 | MED |  275d22d  | V1.1 R27 | [Pass](https://github.com/openthread/openthread/files/546394/MED_9_2_12.zip) |
9.2.13 | Router | b851e92   | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/495145/Router_9_2_13.zip) |
9.2.13 | MED |  b851e92  | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/495144/MED_9_2_13.zip) | 
9.2.13 | SED |  b851e92  | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/495147/SED_9_2_13.zip) | 
9.2.13 | FED |  b851e92  | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/495143/FED_9_2_13.zip) | 
9.2.14 | Router | 537f0fd   | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/501155/Router_9_2_14.zip) |
9.2.14 | Commissioner | 537f0fd   | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/501154/Commissioner_9_2_14.zip) |
9.2.15 | Router |  15008f0  | V1.1 R29 | [Pass](https://github.com/openthread/openthread/files/568597/Router_9_2_15.zip) |
9.2.16 | Router |  15008f0  | V1.1 R29 | [Pass](https://github.com/openthread/openthread/files/568596/Router_9_2_16.zip) |
9.2.17 | ED |   |  | Fail | [DEV-1090](https://threadgroup.atlassian.net/browse/DEV-1090),[PR#870](https://github.com/openthread/openthread/issues/870)
9.2.17 | SED |   |  | Fail | [DEV-1090](https://threadgroup.atlassian.net/browse/DEV-1090),[PR#870](https://github.com/openthread/openthread/issues/870)
9.2.18 | Leader | [PR785](https://github.com/openthread/openthread/pull/785) | V1.1 R26| [Pass](https://github.com/openthread/openthread/files/526012/Leader_9_2_18.zip) |
9.2.18 | Router | [PR785](https://github.com/openthread/openthread/pull/785) | V1.1 R26| [Pass](https://github.com/openthread/openthread/files/526013/Router_9_2_18.zip) |
9.2.18 | ED | [PR785](https://github.com/openthread/openthread/pull/785) | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/526014/ED_9_2_18.zip) |
9.2.18 | SED | [PR898](https://github.com/openthread/openthread/pull/898) | V1.1 R28 | [Pass](https://github.com/openthread/openthread/files/557934/SED_9_2_18.zip) | 