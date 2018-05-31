I would like to express thanks to the following:
* The OUYA dev team. (https://github.com/ouya)
* Kulve (https://github.com/kulve/)
* Enjens (https://github.com/EnJens/)
* Matt Merhar
* Stéphan Kochen (https://github.com/stephank/)
* Dmitry Osipenko (https://github.com/digetx)
* Stephen Warren (https://github.com/swarren)

The following changes were made to the source code:

* Trusted Foundations support for the L2 cache controller.
* Cpufreq support for the T30 series. (This has been merged into the T20 driver in mainline.
* GPT sector forced searching for eMMC support.

The following limitations are known:

* Kernel is unstable, it has been known to panic.
* eMMC may be unstable, I'm running it slightly hotter than original, but within spec, let me know if you have issues.
* Bluetooth is enabled, but loads with a random MAC address, it will pair, but I haven't gotten services to play nice yet.
* Audio is enabled, but I haven't gotten it working yet.
* Video support is hit or miss, and there is very little graphics acceleration.
* Ethernet chip loads with a random MAC address.
* There is no power management to speak of.
* Power off does not work, but reboot does.

The following does work:

* Wifi (Need the OUYA firmware binaries, the open source ones do not work)
* eMMC
* Cpufreq
* RTC
* USB
* Ethernet
* Video (With Caveats)