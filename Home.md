I would like to express thanks to the following:
* The OUYA dev team. (https://github.com/ouya)
* Kulve (https://github.com/kulve/)
* Enjens (https://github.com/EnJens/)
* Matt Merhar
* Stéphan Kochen (https://github.com/stephank/)
* Dmitry Osipenko (https://github.com/digetx)
* Stephen Warren (https://github.com/swarren)

Necessary Hardware Drivers for the Ouya board.
* TPS6591X


I Know it has the following:
* TPS6591X

I think it has the following:
* PL330 DMA engine
* MAX77663 Power Regulator
* MPU3050 GYRO?


Notes from the 3.1 source:
* All of the unused devices were simply nulled out in the configs.
* Number of I2C devices is set to 3 vice 4.
* There is a reference about 2 VIC devices instead of 1.
* There is a reference about using the internal GIC for init.
* APBIO sets the timeout to 400 vice 50, and DMA select is hard coded to 0.
* Don't even get me started on the memory maps x.x, there is also references to DDR GPIO AD4 or AD5.
* HDMI is hard coded in, everything else is void.
* HDMI seems to always be on, following HDMI GPIOs are voided:
* vdd_hdmi_con
* avdd_hdmi
* avdd_hdmi_pll

Pinmux:
* PEX_L1_RST_N is pullup vice normal.
* GMI_CS1_N is new in defaults, removed from PM.
* GMI_AD4,  RSVD1 is for DDR strapping reading.
* PIN_GPIO_LPM("LCD_PWR0", TEGRA_GPIO_PB2, 0, 1) is new in PM.

PM298 Power Rails:
* avdd_usb_pll is nulled.

MAX77663:
* SD1 no longer on at boot.
* SD2 no longer on at boot.
* SD3 no longer on at boot.
* LDO0 no longer on at boot.
* LDO1 no longer on at boot.
* LDO3 no longer on at boot.
* LDO4 no longer on at boot.
* LDO6 no longer on at boot.
* LDO8 no longer on at boot.
* Apparently it has a RTC enabled?
* VPP_FUSE is nulled.
* VPP_FUSE is renamed from VDD_FUSE.
* vdd_vbus_micro_usb is renamed from tegra-ehci.0 and nulled.
* vdd_vbus_typea_usb is renamed from tegra-ehci.2 and nulled.

Board-cardhu-power.c:
* Tegra Speedo regulator is upped to 10000 from 6000.
* Charger is gone.

Board-cardhu-sensors.c:
* vdd_2v8_cam1 is nulled.
* vdd_1v8_cam1 is nulled.

Board-cardhu.c:
* WM8903 TEGRA_GPIO_SPKR_EN and TEGRA_GPIO_HP_DET are set to -1.
* raydium? is moved from SPI IRQ to TEGRA_GPIO_PH4 and TEGRA_GPIO_PH6. (atmel)
* PH4 is now atmel-irq
* PH6 is now atmel-reset
* hsic_platform reset_gpio and enable_gpio changed from -1 to 0.
* VDD_VBUS_TYPEA_USB added to ehci3_utmi
* VDD_VBUS_MICRO_USB added to ehci1_utmi
* SMSC-RESET is TEGRA_GPIO_PDD5, trigger low for 1 second to reset.

Board-cardhu.h:
* TDIODE_OFFSET is 10000 millicelsius.

Thermal stuff:
* 	THERMAL_DEVICE_ID_NULL = 0x0,
* 	THERMAL_DEVICE_ID_NCT_EXT = 0x1, (This is the one Stephan is using)
* 	THERMAL_DEVICE_ID_NCT_INT = 0x2,
* 	THERMAL_DEVICE_ID_TSENSOR = 0x4,
* 	THERMAL_DEVICE_ID_SKIN = 0x8,