- [Overview](#overview)
- [Certification Progress](#certification-progress)
- [Results Summary](#results-summary)
- [Thread Certification Harness Automation](#thread-certification-harness-automation)
- [Results Details](#results-details)

## Overview

Achieving Thread Certification is a primary goal of the OpenThread project, as it demonstrates functional completeness, correctness, and interoperability with other Thread implementations.  This page documents our current Thread Certification status and results.

## Certification Progress

![thread 1 1 certification status trend Dec 5](https://cloud.githubusercontent.com/assets/19245360/20912966/c03df85c-bbae-11e6-9952-c4efe3d84145.png)


## Results Summary

Thread Certification Test Plan (v1.1 Alpha 45, Dec 5, 2016)
* Total Scenarios: 152
  * Pass: 152

* Core Network Features: 96
  * Pass: 96
  * Fail: 0

* Commissioning: 13
  * Pass: 13
  * Fail: 0

* Dataset and New Features: 43
   * Pass: 43
   * Fail: 0

## Thread Certification Harness Automation

OpenThread implements the Thread Certification Harness [THCI](https://github.com/openthread/openthread/tree/master/tools/harness-thci) and [CLIs](https://github.com/openthread/openthread/tree/master/src/cli/) to utilize OpenThread on a reference device.

OpenThread also implements a Selenium-based [Harness Automation Tool](https://github.com/openthread/openthread/tree/master/tools/harness-automation) to allow fully automated Thread Certification Harness executions.  Refer to the [Certification Automation Wiki](https://github.com/openthread/openthread/wiki/Certification-Automation-Setup) for more information.

## Results Details

Test | DUT Role | CommitId | Harness Release | Result | Notes
 ---- | ---------  | -------- | --------------- | ------ |  ----------
5.1.1 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589339/Leader_5_1_1.zip) |  N/A
5.1.1 | Router |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589359/Router_5_1_1.zip)| N/A
5.1.2 | Router |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589360/Router_5_1_2.zip) | N/A
5.1.3 | Router |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589361/Router_5_1_3.zip) | N/A
5.1.4 | Router |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589362/Router_5_1_4.zip) | N/A
5.1.5 | Leader |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589342/Leader_5_1_5.zip) | N/A
5.1.6 | Router |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589363/Router_5_1_6.zip) | N/A
5.1.7 | Router |   5e61cc2 | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/610750/Router_5_1_7.zip) | Large Scale
5.1.8 | Router |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589367/Router_5_1_8.zip) | N/A
5.1.9 | Router |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589366/Router_5_1_9.zip) | N/A
5.1.10 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589365/Router_5_1_10.zip) | N/A
5.1.11 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589368/Router_5_1_11.zip) | N/A
5.1.12 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589369/Router_5_1_12.zip) | N/A
5.1.13 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589343/Leader_5_1_13.zip) | N/A
5.1.13 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589370/Router_5_1_13.zip) | N/A
5.2.1 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589372/Router_5_2_1.zip) | N/A
5.2.3 | Leader | [PR#1009](https://github.com/openthread/openthread/pull/1009) | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/610629/Leader_5_2_3.zip) | Large Scale
5.2.4 | REED |   [PR#1011](https://github.com/openthread/openthread/pull/1011) | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/611530/REED_5_2_4.zip) | Large Scale
5.2.5 | REED |   9de7f12 | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/602539/REED_5_2_5.zip) | Large Scale
5.2.6 | Router |  c12c95f | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/608300/Router_5_2_6.zip) | Large Scale
5.2.7 | REED   |  5e61cc2 | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/610930/REED_5_2_7.zip)   |  Large Scale
5.3.1 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589372/Router_5_2_1.zip) | N/A
5.3.2 | Router |  [PR1049](https://github.com/openthread/openthread/pull/1049) | V1.1 R32 | [Pass](https://github.com/openthread/openthread/files/635601/Router_5_3_2.zip) | N/A
5.3.3 | Router |   ac26b87 | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/612739/Router_5_3_3.zip) | N/A
5.3.4 | Router |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589375/Router_5_3_4.zip) | N/A
5.3.5 | Router |  [PR1034](https://github.com/openthread/openthread/pull/1034)  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/626801/Router_5_3_5.zip) | N/A
5.3.6 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589344/Leader_5_3_6.zip) | [DEV-1019](https://threadgroup.atlassian.net/browse/DEV-1019)
5.3.7 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589346/Leader_5_3_7.zip) | N/A
5.3.8 | Leader |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589347/Leader_5_3_8.zip) | 
5.3.9 | Router |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589376/Router_5_3_9.zip) | [DEV-1019](https://threadgroup.atlassian.net/browse/DEV-1019)
5.3.10 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589377/Router_5_3_10.zip) | [DEV-1019](https://threadgroup.atlassian.net/browse/DEV-1019)
5.3.11 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589378/Router_5_3_11.zip) | N/A
5.5.1 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589345/Leader_5_5_1.zip) | N/A
5.5.1 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589379/Router_5_5_1.zip) | N/A
5.5.2 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589348/Leader_5_5_2.zip) | N/A
5.5.2 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589380/Router_5_5_2.zip) | N/A
5.5.3 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589349/Leader_5_5_3.zip) | N/A
5.5.3 | Router | [PR#1013](https://github.com/openthread/openthread/pull/1013) | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/619237/Router_5_5_3.zip) | N/A
5.5.4 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589350/Leader_5_5_4.zip) | N/A
5.5.4 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589381/Router_5_5_4.zip) | N/A
5.5.5 | REED | [PR#1013](https://github.com/openthread/openthread/pull/1013) | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/619238/REED_5_5_5.zip) | Large Scale
5.5.7 | Leader |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589351/Leader_5_5_7.zip) | N/A
5.5.7 | Router |   353c3af | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/626457/Router_5_5_7.zip) | N/A
5.6.1 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589383/Router_5_6_1.zip) | N/A
5.6.2 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589352/Leader_5_6_2.zip) | N/A
5.6.3 | Router |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589385/Router_5_6_3.zip) | N/A
5.6.4 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589353/Leader_5_6_4.zip) | N/A
5.6.5 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589354/Leader_5_6_5.zip) | N/A
5.6.6 | Leader |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589355/Leader_5_6_6.zip) | [DEV-1019](https://threadgroup.atlassian.net/browse/DEV-1019)
5.6.7 | REED |   7846200 | V1.1 R31 | [Pass]([REED_5_6_7.zip](https://github.com/openthread/openthread/files/628966/REED_5_6_7.zip)) | Large Scale, RF shield
5.6.9 | Router | [PR1049](https://github.com/openthread/openthread/pull/1049) | V1.1 R32 | [Pass](https://github.com/openthread/openthread/files/635615/Router_5_6_9.zip) | N/A
5.7.1 | Router |  [PR1030](https://github.com/openthread/openthread/pull/1030)  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/624187/Router_5_7_1.zip) | N/A
5.8.2 | Router | ca04d4e | V1.1 R31  | [Pass](https://github.com/openthread/openthread/files/589388/Router_5_8_2.zip) | N/A
5.8.3 | Router | ca04d4e | V1.1 R31  | [Pass](https://github.com/openthread/openthread/files/589389/Router_5_8_3.zip) | N/A
5.8.4 | Leader | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596658/Leader_5_8_4.zip) | N/A
6.1.1 | ED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589324/ED_6_1_1.zip) | N/A
6.1.1 | SED | ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589393/SED_6_1_1.zip) | N/A
6.1.2 | ED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589325/ED_6_1_2.zip) | N/A
6.1.2 | SED | ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589395/SED_6_1_2.zip) | N/A
6.1.3 | ED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589327/ED_6_1_3.zip) | N/A
6.1.3 | SED | ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589396/SED_6_1_3.zip) | N/A
6.1.4 | ED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/531700/ED_6_1_4.zip) | N/A
6.1.4 | SED | ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589397/SED_6_1_4.zip) | N/A
6.1.5 | ED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589326/ED_6_1_5.zip) | N/A
6.1.5 | SED | ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589398/SED_6_1_5.zip) | N/A
6.1.6 | ED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589330/ED_6_1_6.zip) | N/A
6.1.6 | SED | ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589399/SED_6_1_6.zip) | N/A
6.1.7 | FED | ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589341/FED_6_1_7.zip) | N/A
6.2.1 | ED |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589329/ED_6_2_1.zip) | N/A
6.2.1 | SED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589400/SED_6_2_1.zip) | N/A
6.2.2 | ED |    ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589331/ED_6_2_2.zip) | N/A
6.2.2 | SED |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589401/SED_6_2_2.zip) | N/A
6.3.1 | ED |    ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589332/ED_6_3_1.zip) | N/A
6.3.1 | SED |    ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589402/SED_6_3_1.zip) | N/A
6.3.2 | MED |  c2598bf | V1.1 Beta v1.0 | [Pass](https://github.com/openthread/openthread/files/620787/MED_6_3_2.zip) |  RF shield
6.3.2 | SED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589403/SED_6_3_2.zip) |  N/A
6.4.1 | ED |  ca04d4e | V1.1 R31| [Pass](https://github.com/openthread/openthread/files/589335/ED_6_4_1.zip) | N/A
6.4.1 | SED | ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589404/SED_6_4_1.zip) | N/A
6.4.2 | ED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589333/ED_6_4_2.zip) | N/A
6.4.2 | SED | ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589405/SED_6_4_2.zip) | N/A
6.5.1 | ED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589334/ED_6_5_1.zip) | N/A
6.5.1 | SED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589406/SED_6_5_1.zip) | N/A
6.5.2 | ED |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589336/ED_6_5_2.zip) | N/A
6.5.2 | SED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589407/SED_6_5_2.zip) | N/A
6.5.3 | ED |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589337/ED_6_5_3.zip) | N/A
6.5.3 | SED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589408/SED_6_5_3.zip) | N/A
6.6.1 | ED |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589338/ED_6_6_1.zip) | N/A
6.6.1 | SED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589409/SED_6_6_1.zip) | N/A
6.6.2 | ED |   ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589340/ED_6_6_2.zip) | N/A
6.6.2 | SED |  ca04d4e | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589410/SED_6_6_2.zip) | N/A
7.1.1 | Leader |  ca04d4e | V1.1 R31  | [Pass](https://github.com/openthread/openthread/files/589356/Leader_7_1_1.zip) | N/A
7.1.2 | Router |  ca04d4e | V1.1 R31  | [Pass](https://github.com/openthread/openthread/files/589390/Router_7_1_2.zip) | N/A
7.1.3 | Leader |  ca04d4e | V1.1 R31  | [Pass](https://github.com/openthread/openthread/files/589357/Leader_7_1_3.zip) | N/A
7.1.4 | Router |  ca04d4e | V1.1 R31  | [Pass](https://github.com/openthread/openthread/files/589391/Router_7_1_4.zip) | N/A
7.1.5 | Router |   ca04d4e | V1.1 R31  | [Pass](https://github.com/openthread/openthread/files/589392/Router_7_1_5.zip) | N/A
7.1.8 | Router |  ca04d4e | V1.1 R31  | [Pass](https://github.com/openthread/openthread/files/589394/Router_7_1_8.zip) | N/A
8.1.1 | Commissioner | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596659/Commissioner_8_1_1.zip) |
8.1.1 | Joiner | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596666/Joiner_8_1_1.zip) |
8.1.2 | Commissioner | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596660/Commissioner_8_1_2.zip) |
8.1.6 | Commissioner | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596661/Commissioner_8_1_6.zip) |
8.1.6 | Joiner | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596667/Joiner_8_1_6.zip)  |
8.2.1 | Commissioner | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596662/Commissioner_8_2_1.zip) |
8.2.1 | Joiner Router| fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596668/Router_8_2_1.zip) |
8.2.2 | Commissioner | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596665/Commissioner_8_2_2.zip) |
8.2.2 | Joiner Router| fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596670/Router_8_2_2.zip) |
8.2.5 | Commissioner | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596664/Commissioner_8_2_5.zip) |
8.2.5 | Joiner Router| fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596669/Router_8_2_5.zip) |
8.3.1 | Commissioner | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596663/Commissioner_8_3_1.zip) |
8.3.1 | Leader | 1dfa508 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/610743/Leader_8_3_1.zip) |
9.2.1 | Leader | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609206/Leader_9_2_1.zip) |
9.2.1 | Commissioner | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609207/commissioner_9_2_1.zip) |
9.2.2 | Leader | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609211/Leader_9_2_2.zip) |
9.2.2 | Commissioner | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609212/commissioner_9_2_2.zip)  |
9.2.3 | Leader | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609214/Leader_9_2_3.zip) |
9.2.3 | Commissioner | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609215/commissioner_9_2_3.zip) |
9.2.4 | Leader | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609216/Leader_9_2_4.zip) |
9.2.4 | Commissioner | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609217/commissioner_9_2_4.zip) |
9.2.5 | Leader | 70255e9  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609219/Leader_9_2_5.zip) |
9.2.6 | Leader | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609220/Leader_9_2_6.zip) |
9.2.6 | Router | c2598bf | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/618205/Router_9_2_6.zip) | 
9.2.6 | SED | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609222/SED_9_2_6.zip) | 
9.2.6 | ED | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609223/ED_9_2_17.zip) | 
9.2.7 | Leader | 46be5b4 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612841/Leader_9_2_7.zip) |
9.2.8 | Router | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596672/Router_9_2_8.zip) | 
9.2.8 | ED | fc73bc3 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/596671/ED_9_2_8.zip) |
9.2.8 | SED |  dc6ad5b  | V1.1 R28 | [Pass](https://github.com/openthread/openthread/files/563698/SED_9_2_8.zip) | [TESTPLAN-299](https://threadgroup.atlassian.net/browse/TESTPLAN-299) 
9.2.9 | Leader |  b11b644  | V1.1 R33 | [Pass](https://github.com/openthread/openthread/files/630001/Leader_9_2_9.zip) | 
9.2.9 | Router | b11b644 | V1.1 R33 | [Pass](https://github.com/openthread/openthread/files/630002/Router_9_2_9.zip) | 
9.2.10 | Router | 2bc7921  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589101/Router_9_2_10.zip) |
9.2.10 | ED | 2bc7921 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589102/ED_9_2_10.zip) |
9.2.10 | SED | 2bc7921  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/589103/SED_9_2_10.zip) |
9.2.11 | Leader | 46be5b4 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612842/Leader_9_2_11.zip) |
9.2.11 | Router | 46be5b4 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612847/Router_9_2_11.zip) |
9.2.11 | ED | 46be5b4  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612848/ED_9_2_11.zip) |
9.2.11 | SED | 46be5b4  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612849/SED_9_2_11.zip) |
9.2.12 | Leader |  46be5b4  | V1.1 R31  | [Pass](https://github.com/openthread/openthread/files/612850/Leader_9_2_12.zip) |
9.2.12 | Router |  46be5b4  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612851/Router_9_2_12.zip) |
9.2.12 | MED |  46be5b4  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612852/MED_9_2_12.zip) |
9.2.13 | Router | 46be5b4   | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612503/Router_9_2_13.zip) |
9.2.13 | MED |  46be5b4  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612504/MED_9_2_13.zip) | 
9.2.13 | SED |  46be5b4  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612506/SED_9_2_13.zip) | 
9.2.13 | FED |  46be5b4  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612505/FED_9_2_13.zip) | 
9.2.14 | Router | 46be5b4   | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612507/Router_9_2_14.zip) |
9.2.14 | Commissioner | 46be5b4 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612508/commissioner_9_2_14.zip) |
9.2.15 | Router |  ac26b87  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/618047/Router_9_2_15.zip) |
9.2.16 | Router |  15008f0  | V1.1 R29 | [Pass](https://github.com/openthread/openthread/files/568596/Router_9_2_16.zip) | [DEV-1156](https://threadgroup.atlassian.net/browse/DEV-1156)
9.2.17 | ED | 70255e9 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609223/ED_9_2_17.zip) | 
9.2.17 | SED | 70255e9  | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/609224/SED_9_2_17.zip) |
9.2.18 | Leader | 46be5b4 | V1.1 R31| [Pass](https://github.com/openthread/openthread/files/612855/Leader_9_2_18.zip) |
9.2.18 | Router | 46be5b4 | V1.1 R31| [Pass](https://github.com/openthread/openthread/files/612856/Router_9_2_18.zip) |
9.2.18 | ED | 46be5b4 | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/612857/ED_9_2_18.zip) |
9.2.18 | SED | c2598bf | V1.1 R31 | [Pass](https://github.com/openthread/openthread/files/618528/SED_9_2_18.zip) | 