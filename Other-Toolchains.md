# Overview #

One goal of OpenThread is to be toolchain agnostic.  The primary supported toolchain relies on `autotools`.  This page is a collection of helpful tips for building OpenThread without using `autotools`.

### openthread-config.h ###

`autoconf` will automatically generate an `include/openthread-config.h` header file as part of the configure step.  OpenThread relies on having an `include/openthread-config.h` header file for a couple of macros:
* `PACKAGE_NAME`: defined to `"OPENTHREAD"`
* `PACKAGE_VERSION`: defined to the output of
```bash
$ third_party/nlbuild-autotools/repo/scripts/mkversion -b `cat .default-version` .
```
