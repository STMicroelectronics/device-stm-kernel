# stm32mp2-kernel #

This module is used to provide
* prebuilt images of the Linux kernel, modules and device tree for STM32MP2
* scripts to load and build Linux kernel source for STM32MP2

It is part of the STMicroelectronics delivery for Android.

## Description ##

This module targets STM32MP25 in OpenSTDroid v6.2.11.
Please see the release notes for more details.

## Documentation ##

* The [release notes][] provide information on the release.
[release notes]: https://wiki.st.com/stm32mpu/wiki/Android-based_OpenSTDroid_ecosystem_release_note_-_v6.2.11

## Dependencies ##

This module cannot be used alone. It is part of the STMicroelectronics delivery for Android.

## Contents ##

This module contains several files and directories.

**Prebuilt**
* `./prebuilt/kernel-stm32mp2`: prebuilt image of the Linux kernel
* `./prebuilt/dts/*`: prebuilt images of the device tree (.dtb)
* `./prebuilt/modules/*`: prebuilt images of the driver modules (.ko)

**Source**
* `./source/load_kernel.sh`: script used to load Linux kernel source with required patches for STM32MP2
* `./source/build_kernel.sh`: script used to generate/update prebuilt images
* `./source/android_kernelbuild.config`: configuration file used by the build_kernel.sh script
* `./source/kconfig/*`: Linux kernel configuration fragments
* `./source/patch/*`: Linux kernel patches required (not yet upstreamed)

## License ##

This module is distributed under the Apache License, Version 2.0 found in the [Apache-2.0](./LICENSES/Apache-2.0) file.

There are exceptions which are distributed under GPL License, Version 2.0 found in the [GPL-2.0](./LICENSES/GPL-2.0) file:
* all binaries provided in `./prebuilt/` directory
* all .patch files provided in `./source/patch/` directory
