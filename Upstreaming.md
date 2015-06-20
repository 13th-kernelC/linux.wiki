Recently there has been a focused effort to lay the ground work for a future switch from ARCH_BCM2708 to ARCH_BCM2835.
This document has been updated to reflect the current status of using ARCH_BCM2835 downstream.

The official Raspberry Pi kernels support dual booting with Device Tree and with ATAGS. The bootloader inspects the kernel image for a trailing tag to determine if it should boot with Device Tree ([mkknlimg](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/scripts/mkknlimg)). This can be overridden in [/boot/config.txt](https://www.raspberrypi.org/documentation/configuration/config-txt.md).  
So a switch to ARCH_BCM2835 necessitates dropping ATAGS support (no roadmap is known).

[raspberrypi/linux:rpi-4.0.y](https://github.com/raspberrypi/linux/tree/rpi-4.0.y) currently works with all drivers on ARCH_BCM2835 except dwc_otg and lirc_rpi.  
Further work to close in on mainline will happen in the [rpi-4.1.y branch](https://github.com/raspberrypi/linux/tree/rpi-4.1.y).

Another status page: http://elinux.org/RPi_Upstreaming

### VideoCore bootloader
The boot loader can now boot ARCH_BCM2835 directly. The kernel has to be tagged with the [mkknlimg](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/scripts/mkknlimg) utility.


### Default config

[bcm2835_defconfig](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/arch/arm/configs/bcm2835_defconfig) has been changed to match the options in [bcmrpi_defconfig](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/arch/arm/configs/bcmrpi_defconfig).


### [DMA Engine](https://www.kernel.org/doc/Documentation/dmaengine.txt)
Mainline: [bcm2835-dma](http://lxr.free-electrons.com/source/drivers/dma/bcm2835-dma.c)  
Downstream: [bcm2708_dma](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/dma/bcm2708-dmaengine.c)

bcm2708-dmaengine has to be used for 2 reasons:
- bcm2708_fb needs the legacy DMA API for DMA memcpy.
- bcm2835-dma is missing slave_sg support needed by the mmc driver: [[PATCH v2] dmaengine: bcm2835: Add slave dma support](http://lists.infradead.org/pipermail/linux-rpi-kernel/2015-April/001568.html)


### [Mailbox](https://www.kernel.org/doc/Documentation/mailbox.txt)
linux-next: [bcm2835-mailbox](https://git.kernel.org/cgit/linux/kernel/git/next/linux-next.git/tree/drivers/mailbox/bcm2835-mailbox.c)  
Downstream: [bcm2708-vcio](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/mailbox/bcm2708-vcio.c)

bcm2708-vcio is used because several drivers depends on it's legacy API: bcm2835_thermal, bcm2835-cpufreq, rpi-ft5406, bcm2708-power, bcm2708_fb and vchiq.

Eric Anholt has a made a firmware driver that provides an API for the mailbox property channel: [dt/bindings: Add binding for the Raspberry Pi firmware driver](http://lists.infradead.org/pipermail/linux-rpi-kernel/2015-June/001855.html).

Even with this driver, the legacy API is still needed, because bcm2708_fb and vchiq use their own mailbox channels, not the property channel.


### Thermal
Donwstream: [bcm2835_thermal](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/thermal/bcm2835-thermal.c)

Depends on the legacy mailbox API (property), can use the firmware driver API. The thermal driver will be sent upstream when the firmware driver lands in linux-next.


### CPU Frequency
Downstream: [bcm2835-cpufreq](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/cpufreq/bcm2835-cpufreq.c)

Depends on the legacy mailbox API (property).

[[PATCH v3 1/7] dt/bindings: Add binding for the Raspberry Pi clock provider](http://lists.infradead.org/pipermail/linux-rpi-kernel/2015-June/001871.html) adds an 'arm' clock. This is the clock that the cpufreq driver uses. This cpufreq driver will be sent upstream when the clock driver is in.


### Touchscreen driver for pi LCD display
Downstream: [rpi-ft5406](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/input/touchscreen/rpi-ft5406.c)

Depends on the legacy mailbox API (property).


### Power Domain
Donwstream: [bcm2708-power](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/soc/bcm2835/bcm2708-power.c)

All power domains except USB is turned on by the firmware. bcm2708-power turns on USB power. It uses it's own mailbox channel, but could also have used the property channnel.

Eric Anholt had power domain functionality in his first firmware driver patch: [[PATCH 2/3] ARM: bcm2835: Add the Raspberry Pi firmware driver](http://lists.infradead.org/pipermail/linux-rpi-kernel/2015-April/001638.html)
This was pulled out becuause the PD susbsystem could not handle deferred probing. The USB driver is probed before the firmware driver and without deferred probing the USB driver loads without power turned on.


### MMC
Mainline: [sdhci-bcm2835](http://lxr.free-electrons.com/source/drivers/mmc/host/sdhci-bcm2835.c)  
Downstream: [bcm2835-mmc](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/mmc/host/bcm2835-mmc.c)

bcm2835-mmc has increased throughput.


### Framebuffer
Mainline: [simplefb](http://lxr.free-electrons.com/source/drivers/video/fbdev/simplefb.c)  
Donwstream: [bcm2708_fb](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/video/fbdev/bcm2708_fb.c)

Depends on the legacy DMA API for DMA memcpy and the legacy mailbox API.


### VCHIQ
Downstream: [vchiq](https://github.com/raspberrypi/linux/tree/rpi-4.0.y/drivers/misc/vc04_services)

Kernel to VideoCore communication interface.


### Onboard audio
Donwstream: [sound/arm/bcm2835.c](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/sound/arm/bcm2835.c)

Depends on vchiq.


### USB controller
Mainline: [dwc2](http://lxr.free-electrons.com/source/drivers/usb/dwc2/)  
Downstream: [dwc_otg](https://github.com/raspberrypi/linux/tree/rpi-4.0.y/drivers/usb/host/dwc_otg)

The downstream driver uses FIQ resulting in increased performance.  
ARCH_BCM2835 currently does not support FIQ. However there's a patch trying to rectify that: [[PATCH] irqchip: bcm2835: Add FIQ support](http://lists.infradead.org/pipermail/linux-rpi-kernel/2015-June/001910.html)


### GPIO LIRC
Downstream: [lirc_rpi](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/staging/media/lirc/lirc_rpi.c)

Homebrew GPIO Port Receiver/Transmitter for the RaspberryPi

Does not work with ARCH_BCM2835 because it depends on some ARCH_BCM270x code.


### Videocore Memory
Downstream: [vc-mem](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/char/broadcom/vc_mem.c)

Helper for videocore memory access and total size allocation.

Example:
```
$ sudo vcdbg log msg 2>&1 | grep Loading
000913.584: Loading 'kernel.img' from SD card
```


### Videocore CMA
Downstream: [vc_cma](https://github.com/raspberrypi/linux/blob/rpi-4.0.y/drivers/char/broadcom/vc_cma/vc_cma.c)

Helper for videocore CMA access.


### VMCS Shared Memory
Downstream: [vc-sm](https://github.com/raspberrypi/linux/tree/rpi-4.0.y/drivers/char/broadcom/vc_sm)

Support for the VC shared memory on the Broadcom reference design. Uses the VCHIQ stack.


## Poweroff
Currently poweroff/halt leads to reboot.

The restart/poweroff code is being moved to the watchdog driver (linux-next): [ARM: bcm2835: Move the restart/power_off handling to the WDT driver](https://git.kernel.org/cgit/linux/kernel/git/next/linux-next.git/commit/drivers/watchdog/bcm2835_wdt.c?id=33a9f5bc1547b563b072b8ac1c453d861aeef0b8)

This acked patch fixes the poweroff problem: [[PATCH v3] watchdog: bcm2835: Fix poweroff behaviour](http://lists.infradead.org/pipermail/linux-rpi-kernel/2015-June/001925.html)


### Revision & Serial numbers
Downstream commit: [ARM: bcm2835: Set Serial number and Revision](https://github.com/raspberrypi/linux/commit/493b7b5c56b4afd21bd980e38deb0f9d7d06061c)

Several Pi specific applications depend on the Revision and Serial numbers in /proc/cpuinfo:
```
$ cat /proc/cpuinfo
Revision        : 000e
Serial          : 000000004939788f
```


### GPIO
Mainline: [pinctrl-bcm2835](http://lxr.free-electrons.com/source/drivers/pinctrl/pinctrl-bcm2835.c)

Downstream patches:
- [pinctrl-bcm2835: bcm2835_gpio_direction_output must set the value](https://github.com/raspberrypi/linux/commit/4ff8b4c54db8215c8daa7a1d70c623b642143f16)
- [pinctrl-bcm2835: Fix interrupt handling for GPIOs 28-31 and 46-53 ](https://github.com/raspberrypi/linux/commit/92765161f74e60edf1eb2c752f2cd3ea9d531d14)
- [pinctrl-bcm2835: Only request the interrupts listed in the DTB](https://github.com/raspberrypi/linux/commit/d1f5e57c873c1acf3be524693888af970a08f4fb)


### SPI
Mainline: [spi-bcm2835](http://lxr.free-electrons.com/source/drivers/spi/spi-bcm2835.c)


### I2C
Mainline: [i2c-bcm2835](http://lxr.free-electrons.com/source/drivers/i2c/busses/i2c-bcm2835.c)


### I2S
Mainline: [bcm2835-i2s](http://lxr.free-electrons.com/source/sound/soc/bcm/bcm2835-i2s.c)

Various downstream audio cards: https://github.com/raspberrypi/linux/tree/rpi-4.0.y/sound/soc/bcm
