XPENology Kernel has some critical `CONFIG_*` for CE53xx SOC.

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
