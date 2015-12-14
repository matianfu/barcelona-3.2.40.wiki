XPENology Kernel has some critical `CONFIG_*` for CE53xx SOC.

**Kconfig**
```
ma@deb64:~/xpenology-3.x$ grep -r GEN3 $(find . -name Kconfig)
./drivers/gpio/Kconfig:	depends on GPIOLIB && ARCH_GEN3
./drivers/gpio/Kconfig:	depends on PCI && X86 || ARCH_GEN3
./drivers/gpio/Kconfig:	select MFD_CORE if !ARCH_GEN3
./drivers/gpio/Kconfig:	select LPC_SCH if !ARCH_GEN3
./drivers/net/Kconfig:        depends on ARCH_GEN3
./drivers/spi/Kconfig:config GEN3_SPI
./drivers/spi/Kconfig:        depends on SPI && ARCH_GEN3
./drivers/spi/Kconfig:        depends on ARCH_GEN3
./drivers/spi/Kconfig:	depends on SPI_PXA2XX && X86_32 && PCI && GEN3_SPI
./drivers/spi/Kconfig:	depends on ARCH_GEN3
./drivers/usb/host/Kconfig:config GEN3_USB
./drivers/usb/host/Kconfig:        depends on USB_EHCI_HCD && ARCH_GEN3
./drivers/tty/serial/Kconfig:config GEN3_UART
./drivers/tty/serial/Kconfig:	depends on SERIAL_8250 && ARCH_GEN3 
./drivers/i2c/Kconfig:config GEN3_I2C
./drivers/i2c/Kconfig:   	depends on I2C && ARCH_GEN3
./drivers/i2c/busses/Kconfig:	depends on ARCH_GEN3
./drivers/i2c/busses/Kconfig:	depends on ARCH_GEN3
./drivers/i2c/busses/Kconfig:	depends on !ARCH_GEN3
./arch/x86/Kconfig:config ARCH_GEN3
./arch/x86/Kconfig:	depends on ARCH_GEN3
```
**Makefile**
```
ma@deb64:~/xpenology-3.x$ grep -r GEN3 $(find . -name Makefile)
./kernel/Makefile:ifeq ($(CONFIG_ARCH_GEN3),y)
./drivers/pci/Makefile:ifeq ($(CONFIG_ARCH_GEN3),y)
./drivers/gpio/Makefile:ifeq ($(CONFIG_ARCH_GEN3), y)
./drivers/net/Makefile:ifeq ($(CONFIG_ARCH_GEN3),y)
./drivers/spi/Makefile:ifeq ($(CONFIG_ARCH_GEN3),y)
./drivers/spi/Makefile:ifeq ($(CONFIG_ARCH_GEN3),y)
./drivers/char/Makefile:ifeq ($(CONFIG_ARCH_GEN3),y)
./arch/x86/kernel/Makefile:ifeq ($(CONFIG_ARCH_GEN3),y)
./arch/x86/pci/Makefile:obj-$(CONFIG_ARCH_GEN3)         += intel_media_proc_gen3.o
./arch/x86/Makefile:ifeq ($(CONFIG_ARCH_GEN3),y)
```
**.h .c**
```
ma@deb64:~/xpenology-3.x$ grep -rl GEN3 $(find . -name '*.h' -o -name '*.c')
./kernel/irq/chip.c
./kernel/irq/irqdesc.c
./kernel/power/main.c
./kernel/signal.c
./kernel/sys.c
./kernel/pid.c
./net/ipv4/ipconfig.c
./scripts/kconfig/conf.c
./drivers/regulator/mc13892-regulator.c
./drivers/pci/probe.c
./drivers/pci/pci.c
./drivers/pci/pcie/portdrv_pci.c
./drivers/pci/pcie/portdrv.h
./drivers/pci/pcie/portdrv_core.c
./drivers/pci/pci-driver.c
./drivers/gpio/gpio-sch.c
./drivers/gpio/gpiolib.c
./drivers/net/ethernet/emulex/benet/be_cmds.c
./drivers/net/ethernet/emulex/benet/be_cmds.h
./drivers/net/ethernet/emulex/benet/be_main.c
./drivers/net/ethernet/emulex/benet/be.h
./drivers/net/ethernet/broadcom/bnx2x/bnx2x_hsi.h
./drivers/net/ethernet/intel/e1000/e1000_hw.c
./drivers/net/ethernet/intel/e1000/e1000_hw.h
./drivers/net/ethernet/intel/e1000/e1000_main.c
./drivers/net/phy/realtek.c
./drivers/rtc/rtc-cmos.c
./drivers/ata/libata-core.c
./drivers/ata/libahci.c
./drivers/spi/spi-pxa2xx-pci.c
./drivers/spi/spi-pxa2xx.c
./drivers/spi/synoflashmap.h
./drivers/spi/spidev.c
./drivers/spi/spi.c
./drivers/gpu/drm/i915/intel_display.c
./drivers/gpu/drm/i915/i915_dma.c
./drivers/gpu/drm/i915/i915_gem.c
./drivers/gpu/drm/i915/i915_gem_tiling.c
./drivers/gpu/drm/i915/i915_drv.h
./drivers/usb/host/ehci-sched.c
./drivers/usb/host/ehci-pci.c
./drivers/usb/core/devices.c
./drivers/tty/serial/8250_pci.c
./drivers/tty/serial/8250.c
./drivers/mtd/mtd_blkdevs.c
./drivers/mtd/chips/cfi_cmdset_0001.c
./drivers/mtd/mtdblock.c
./drivers/scsi/isci/registers.h
./drivers/scsi/isci/probe_roms.h
./drivers/scsi/isci/phy.c
./drivers/scsi/be2iscsi/be_main.c
./drivers/scsi/be2iscsi/be.h
./drivers/i2c/i2c-dev.c
./drivers/i2c/busses/i2c-pxa-pci.c
./drivers/i2c/busses/i2c-pxa.c
./drivers/base/core.c
./drivers/base/power/main.c
./drivers/hwmon/syno_hddmon.c
./drivers/media/rc/mceusb.c
./include/asm-generic/gpio.h
./include/linux/pxa2xx_ssp.h
./include/linux/mfd/mc13892.h
./include/linux/spi/flash.h
./include/linux/spi/pxa2xx_spi.h
./include/linux/spi/spi.h
# ./include/linux/math64.h
./include/linux/mtd/blktrans.h
./include/linux/rcupdate.h
./include/linux/i2c/pxa-i2c.h
./include/linux/pci_regs.h
./include/linux/i2c.h
./include/linux/i2c-dev.h
./include/linux/tty.h
./include/generated/autoconf.h
# ./lib/div64.c
./arch/x86/kernel/reboot.c
./arch/x86/kernel/setup.c
./arch/x86/kernel/hpet.c
./arch/x86/kernel/tsc.c
./arch/x86/kernel/synology-gpio.c
./arch/x86/kernel/early_printk.c
./arch/x86/boot/compressed/misc.c
./arch/x86/boot/early_serial_console.c
./arch/x86/pci/acpi.c
# ./arch/x86/mm/init_32.c
./arch/x86/include/asm/pci.h
./arch/x86/include/asm/bootparam.h
./arch/x86/include/asm/hpet.h
./arch/x86/include/asm/serial.h
./arch/x86/include/asm/mach_timer.h
# ./arch/arm/mach-omap1/clock_data.c
# ./arch/arm/mach-mx5/mx51_efika.c
```

In 92 source/header files listed above, some of them are obviously irrelevant, a few others are for 32bit architecture only. They are marked and won't be used.

Some files are clearly synology specific. Some of them may be applicable only to synology devices, others may be general optimization for all x86 machines, but we are not interested in optimization here.

The most important observation is that: if we use a standard Debian kernel to boot barcelona, there IS garbage output from serial console, that is to say: the kernel can bring up the cpu but serial port drivers, either tty or uart, malfunctions. 

So we try to patch them first, right after we merge CONFIG_ARCH_GEN3 & GEN3_UART Kconfig options.