## To add driver to kernel sources

* I copied  aircrack-ng/rtl8812au to kernel folder: drivers/net/wireless/realtek/rtlwifi/
* I add line to drivers/net/wireless/realtek/rtlwifi/Makefile:  obj-$(CONFIG_88XXAU)		+= rtl8812au/
* I add lines to drivers/net/wireless/realtek/rtlwifi/Kconfig:
```
config 88XXAU
	tristate "Realtek RTL8812AU USB Wireless Network Adapter"
	depends on USB
	select RTLWIFI
	select RTLWIFI_USB
	help
	This is the driver for Realtek RTL8812AU USB
```
* I replaced line in file rtl8812au/Makefile : export CONFIG_88XXAU = m
with: export CONFIG_88XXAU = y
