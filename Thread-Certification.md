- [Overview](#overview)
- [Results Summary](#results-summary)
- [Thread Certification Harness Automation](#thread-certification-harness-automation)
- [Results Details](#results-details)

## Overview

Achieving Thread Certification is a primary goal of the OpenThread project, as it demonstrates functional completeness, correctness, and interoperability with other Thread implementations.  This page documents our current Thread Certification status and results.

## Results Summary

Thread Certification Test Plan (v1.1 Alpha 45, 11 Oct 2016)
* Total Scenarios: 153
  * Pass: 131

* Core Network Features: 97
  * Pass: 91
  * Fail: 6

* Commissioning: 13
  * Pass: 13
  * Fail: 0

* Dataset and New Features: 43
   * Pass: 27
   * Fail: 2
   * To-Be-Tested: 14

## Thread Certification Harness Automation

OpenThread implements the Thread Certification Harness [THCI](https://github.com/openthread/openthread/tree/master/tools/harness-thci) and [CLIs](https://github.com/openthread/openthread/tree/master/src/cli/) to utilize OpenThread on a reference device.

OpenThread also implements a Selenium-based [Harness Automation Tool](https://github.com/openthread/openthread/tree/master/tools/harness-automation) to allow fully automated Thread Certification Harness executions.  Refer to the [Certification Automation Wiki](https://github.com/openthread/openthread/wiki/Certification-Automation-Setup) for more information.

## Results Details

Test | DUT Role | CommitId | Harness Release | Result | Notes
 ---- | ---------  | -------- | --------------- | ------ |  ---------------
5.1.1 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429884/Leader_5_1_1.zip) |  N/A
5.1.1 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429885/Router_5_1_1.zip)| N/A
5.1.2 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429889/Router_5_1_2.zip) | N/A
5.1.3 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429890/Router_5_1_3.zip) | N/A
5.1.4 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429891/Router_5_1_4.zip) | N/A
5.1.5 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429892/Leader_5_1_5.zip) | N/A
5.1.6 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429893/Router_5_1_6.zip) | N/A
5.1.7 | Router |   3ebef25 | V1.1 R26.0 | [Pass](https://github.com/openthread/openthread/files/518141/Router_5_1_7.zip) | [DEV-941](https://threadgroup.atlassian.net/browse/DEV-941)
5.1.8 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429895/Router_5_1_8.zip) | N/A
5.1.9 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429894/Router_5_1_9.zip) | N/A
5.1.10 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429898/Router_5_1_10.zip) | N/A
5.1.11 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429896/Router_5_1_11.zip) | N/A
5.1.12 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429897/Router_5_1_12.zip) | N/A
5.1.13 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/520928/Leader_5_1_13.zip) | N/A
5.1.13 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429899/Router_5_1_13.zip) | N/A
5.2.1 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429902/Router_5_2_1.zip) | N/A
5.2.3 | Leader |   04564ac | V1.1 R18.0 | [Fail](https://github.com/openthread/openthread/files/466293/REED_5_2_3.zip)| [DEV-957](https://threadgroup.atlassian.net/browse/DEV-957)
5.2.4 | REED |   04564ac | V1.1 R18.0 | [Pass](https://github.com/openthread/openthread/files/456355/REED_5_2_4.zip) | N/A
5.2.5 | REED |   04564ac | V1.1 R18.0 | [Fail](https://github.com/openthread/openthread/files/456356/REED_5_2_5.zip) | [#459](https://github.com/openthread/openthread/issues/459)
5.2.6 | Router |   04564ac | V1.1 R18.0 | [Fail](https://github.com/openthread/openthread/files/456364/Router_5_2_6.zip) | [DEV-797](https://threadgroup.atlassian.net/browse/DEV-797)
5.2.7 | Router |   04564ac | V1.1 R18.0 | [Pass](https://github.com/openthread/openthread/files/456365/Router_5_2_7.zip) |  N/A
5.2.7 | REED   |   04564ac | V1.1 R18.0 | [Pass](https://github.com/openthread/openthread/files/456357/REED_5_2_7.zip)   |  N/A
5.3.1 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429905/Router_5_3_1.zip) | N/A
5.3.2 | Router |   [PR#685](https://github.com/openthread/openthread/pull/685) | V1.1 R23.0 | [Pass](https://github.com/openthread/openthread/files/492739/Router_5_3_2.zip) | [#460](https://github.com/openthread/openthread/issues/460)
5.3.3 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429906/Router_5_3_3.zip) | N/A
5.3.4 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429909/Router_5_3_4.zip) | N/A
5.3.5 | Router |   04564ac | V1.1 R17.0 | [Pass](https://github.com/openthread/openthread/files/444932/Router_5_3_5.zip) |[DEV-846](https://threadgroup.atlassian.net/browse/DEV-846)
5.3.6 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429910/Leader_5_3_6.zip) | N/A
5.3.7 | Leader |   1e9d3c1 | V1.1 R19.0 | [Pass](https://github.com/openthread/openthread/files/456340/Router_5_3_7.zip) | [DEV-777](https://threadgroup.atlassian.net/browse/DEV-777)
5.3.8 | Leader |   7629974 | V1.1 R14.0 | [Fail](https://github.com/openthread/openthread/files/429912/Leader_5_3_8.zip) | [TSTBED-24](https://threadgroup.atlassian.net/browse/TSTBED-24),[#459](https://github.com/openthread/openthread/issues/459)
5.3.9 | Router |   7629974 | V1.1 R14.0 | [Fail](https://github.com/openthread/openthread/files/429915/Router_5_3_9.zip) | [#459](https://github.com/openthread/openthread/issues/459)
5.3.10 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429914/Router_5_3_10.zip) | N/A
5.3.11 | Router |   72bd784 | V1.1 R18.0 | [Pass](https://github.com/openthread/openthread/files/446822/Router_5_3_11.zip) |[DEV-824](https://threadgroup.atlassian.net/browse/DEV-824)
5.5.1 | Leader |   04564ac | V1.1 R17.0 | [Pass](https://github.com/openthread/openthread/files/444930/Leader_5_5_1.zip) | [DEV-760](https://threadgroup.atlassian.net/browse/DEV-760)
5.5.1 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429927/Router_5_5_1.zip) | N/A
5.5.2 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430315/Leader_5_5_2.zip) | N/A
5.5.2 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429929/Router_5_5_2.zip) | N/A
5.5.3 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429931/Leader_5_5_3.zip) | N/A
5.5.3 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429930/Router_5_5_3.zip) | N/A
5.5.4 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430354/Leader_5_5_4.zip) | N/A
5.5.4 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430312/Router_5_5_4.zip) | N/A
5.5.5 | REED |   04564ac | V1.1 R18.0 | [Pass](https://github.com/openthread/openthread/files/471198/REED_5_5_5.zip) | N/A
5.5.7 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429933/Leader_5_5_7.zip) | N/A
5.5.7 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429934/Router_5_5_7.zip) | N/A
5.6.1 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429935/Router_5_6_1.zip) | N/A
5.6.2 | Leader |   04564ac | V1.1 R17.0 | [Pass](https://github.com/openthread/openthread/files/444931/Leader_5_6_2.zip) | [DEV-792](https://threadgroup.atlassian.net/browse/DEV-792)
5.6.3 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429940/Router_5_6_3.zip) | N/A
5.6.4 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429941/Leader_5_6_4.zip) | N/A
5.6.5 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429942/Leader_5_6_5.zip) | N/A
5.6.6 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429943/Leader_5_6_6.zip) | N/A
5.6.7 | REED |   04564ac | V1.1 R18.0 | [Pass](https://github.com/openthread/openthread/files/456362/REED_5_6_7.zip) | N/A
5.6.9 | Router | 33dba76 | V1.1 R23.0 | [Pass](https://github.com/openthread/openthread/files/495052/Router_5_6_9.zip) | [PR#451](https://github.com/openthread/openthread/pull/451), [DEV-826](https://threadgroup.atlassian.net/browse/DEV-826)
5.7.1 | Router |  [PR#652](https://github.com/openthread/openthread/pull/652) | V1.1 R23.0 | [Pass](https://github.com/openthread/openthread/files/492741/Router_5_7_1.zip) |[#540](https://github.com/openthread/openthread/issues/540)
5.8.2 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/429950/Router_5_8_2.zip) | N/A
5.8.3 | Router |   72bd784 | V1.1 R18.0 | [Pass](https://github.com/openthread/openthread/files/447128/Router_5_8_3.zip) | [DEV-852](https://threadgroup.atlassian.net/browse/DEV-852)
5.8.4 | Leader |   | V1.1 R26.0 | [Fail](https://github.com/openthread/openthread/files/521834/Leader_5_8_4.zip) | 
6.1.1 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430086/ED_6_1_1.zip) | N/A
6.1.1 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430140/SED_6_1_1.zip) | N/A
6.1.2 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430087/ED_6_1_2.zip) | N/A
6.1.2 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430139/SED_6_1_2.zip) | N/A
6.1.3 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430089/ED_6_1_3.zip) | N/A
6.1.3 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430142/SED_6_1_3.zip) | N/A
6.1.4 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430088/ED_6_1_4.zip) | N/A
6.1.4 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430144/SED_6_1_4.zip) | N/A
6.1.5 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430091/ED_6_1_5.zip) | N/A
6.1.5 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430143/SED_6_1_5.zip) | N/A
6.1.6 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430090/ED_6_1_6.zip) | N/A
6.1.6 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430141/SED_6_1_6.zip) | N/A
6.1.7 | FED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430092/ED_6_1_7.zip) | N/A
6.2.1 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430093/ED_6_2_1.zip) | N/A
6.2.1 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430145/SED_6_2_1.zip) | N/A
6.2.2 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430094/ED_6_2_2.zip) | N/A
6.2.2 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430146/SED_6_2_2.zip) | N/A
6.3.1 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430095/ED_6_3_1.zip) | N/A
6.3.1 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430147/SED_6_3_1.zip) | N/A
6.3.2 | MED |   97cbae2 | V1.1 R16.0 | [Pass](https://github.com/openthread/openthread/files/436089/MED_6_3_2.zip) |  N/A
6.3.2 | SED |   97cbae2 | V1.1 R16.0 | [Pass](https://github.com/openthread/openthread/files/436090/SED_6_3_2.zip) |  N/A
6.4.1 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430096/ED_6_4_1.zip) | N/A
6.4.1 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430149/SED_6_4_1.zip) | N/A
6.4.2 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430097/ED_6_4_2.zip) | N/A
6.4.2 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430150/SED_6_4_2.zip) | N/A
6.5.1 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430098/ED_6_5_1.zip) | N/A
6.5.1 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430168/SED_6_5_1.zip) | N/A
6.5.2 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430099/ED_6_5_2.zip) | N/A
6.5.2 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430320/SED_6_5_2.zip) | N/A
6.5.3 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430100/ED_6_5_3.zip) | N/A
6.5.3 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430355/SED_6_5_3.zip) | N/A
6.6.1 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430101/ED_6_6_1.zip) | N/A
6.6.1 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430310/SED_6_6_1.zip) | N/A
6.6.2 | ED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430102/ED_6_6_2.zip) | N/A
6.6.2 | SED |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430311/SED_6_6_2.zip) | N/A
7.1.1 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430112/Leader_7_1_1.zip) | N/A
7.1.2 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430113/Router_7_1_2.zip) | N/A
7.1.3 | Leader |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430307/Leader_7_1_3.zip) | N/A
7.1.4 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430308/Router_7_1_4.zip) | N/A
7.1.5 | Router |   7629974 | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/430114/Router_7_1_5.zip) | N/A
7.1.8 | Router |  eaf22f6  | V1.1 R14.0 | [Pass](https://github.com/openthread/openthread/files/438634/Router_7_1_8.zip) | [PR#457](https://github.com/openthread/openthread/pull/457)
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
9.2.4 | Commissioner | 0754ac7 | V1.1 R20 | Fail | [Issue #778](https://github.com/openthread/openthread/issues/778)
9.2.4 | Leader | 0754ac7 | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/521177/Leader_9_2_4.zip) |
9.2.5 | Leader | ef4ebfa  | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/494495/Leader_9_2_5.zip) |
9.2.6 | Leader  | ef4ebfa | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/520863/Leader_9_2_6.zip) | 
9.2.6 | Router | 10f9204 | V1.1 R26 | Fail | [TESTPLAN-272](https://threadgroup.atlassian.net/browse/TESTPLAN-272))
9.2.6 | SED | ef4ebfa | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/520883/SED_9_2_6.zip) | 
9.2.6 | ED | ef4ebfa | V1.1 R20 |  [Pass](https://github.com/openthread/openthread/files/520862/ED_9_2_6.zip)| 
9.2.7 | Leader   | 3ebef25  | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/520803/Leader_9_2_7.zip) |
9.2.8 | Router |    |  | Not Tested |
9.2.8 | ED |    |  | Not Tested |
9.2.8 | SED |    |  | Not Tested | 
9.2.9 | Router |    |  | Not Tested |
9.2.9 | Leader |    |  | Not Tested |
9.2.10 | Router |    |  | Not Tested |
9.2.10 | ED |    |  | Not Tested |
9.2.10 | SED |    |  | Not Tested |
9.2.11 | Leader | 0754ac7 | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/521631/Leader_9_2_11.zip) |
9.2.11 | Router | 0754ac7 | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/521633/Router_9_2_11.zip) |
9.2.11 | ED | 0754ac7  | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/521634/ED_9_2_11.zip) |
9.2.11 | SED | 0754ac7  | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/521635/SED_9_2_11.zip) |
9.2.12 | Leader |  [PR#821](https://github.com/openthread/openthread/pull/821)  | V1.1 R26  | [Pass](https://github.com/openthread/openthread/files/531570/Leader_9_2_12.zip) |
9.2.12 | Router |  [PR#821](https://github.com/openthread/openthread/pull/821)  | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/531571/Router_9_2_12.zip) |
9.2.12 | MED |    |  | Not Tested |
9.2.13 | Router | b851e92   | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/495145/Router_9_2_13.zip) |
9.2.13 | MED |  b851e92  | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/495144/MED_9_2_13.zip) | 
9.2.13 | SED |  b851e92  | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/495147/SED_9_2_13.zip) | 
9.2.13 | FED |  b851e92  | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/495143/FED_9_2_13.zip) | 
9.2.14 | Router | 537f0fd   | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/501155/Router_9_2_14.zip) |
9.2.14 | Commissioner | 537f0fd   | V1.1 R20 | [Pass](https://github.com/openthread/openthread/files/501154/Commissioner_9_2_14.zip) |
9.2.15 | Router |    |  | Not Tested |
9.2.16 | Router |    |  | Not Tested |
9.2.17 | ED |   |  | Not Tested |
9.2.17 | SED |    |  | Not Tested |
9.2.18 | Leader | [PR785](https://github.com/openthread/openthread/pull/785) | V1.1 R26| [Pass](https://github.com/openthread/openthread/files/526012/Leader_9_2_18.zip) |
9.2.18 | Router | [PR785](https://github.com/openthread/openthread/pull/785) | V1.1 R26| [Pass](https://github.com/openthread/openthread/files/526013/Router_9_2_18.zip) |
9.2.18 | ED | [PR785](https://github.com/openthread/openthread/pull/785) | V1.1 R26 | [Pass](https://github.com/openthread/openthread/files/526014/ED_9_2_18.zip) |
9.2.18 | SED |  |  | Not Tested | 