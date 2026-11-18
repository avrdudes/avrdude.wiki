
# Known issues for test-avrdude tool

1. Only bash is supported. Please install bash if your OS does not ship with bash by default.
2. Please specify `-t .` or `-t c:/tmp` if you use MSYS2 bash or git bash under Windows.

# Known issues for test8 tool

Only bash is supported. Please install bash if your OS does not ship with bash by default.

# Known issues for programmers.

1. CH341A:
Not working with MSVC build: https://github.com/avrdudes/avrdude/discussions/1441
Not working with lower speed AVRs: https://github.com/avrdudes/avrdude/discussions/1440

2. STK600
Missing TPI, JTAG and UPDI support: https://github.com/avrdudes/avrdude/issues/1047

3. ftdi_syncbb
Under Windows if you use D2XX driver (MSVC build), the speed will be quite slow compared to using libftdi (MinGW build).
* https://github.com/avrdudes/avrdude/issues/1253

4. PICkit 2 does not work under macOS -- we need to migrate the code to use HIDAPI in order to support macOS
* https://github.com/avrdudes/avrdude/issues/883

5. Parallel port based programmer will nork under Windows and macOS. The old version of avrdude ships with giveio.sys driver which may work under Windows XP but not later version of Windows. It was removed in the following PR.

* https://github.com/avrdudes/avrdude/pull/769

6. HIDAPI based programmer will not work under OpenBSD/NetBSD/Solaris as it is not supported on those platforms. If you rebuild your kernel to block the kernel HID driver, they may work under OpenBSD/NetBSD.

7. CH340 based serialupdi programmer does not work under FreeBSD due to the limitation of FreeBSD CH340 driver. This has been fixed in FreeBSD 14.4 and 15.0/15.1.

* https://github.com/avrdudes/avrdude/discussions/1639

8. Atmel ICE and Power Debugger TPI does not work under macOS.

* https://github.com/avrdudes/avrdude/discussions/1412

9. AVR-Doper support for avrdude is broken (avrdude 6.4 to 8.0 only)

* https://github.com/avrdudes/avrdude/issues/1626 (fixed in avrdude 8.1)

10) Knows limitation of the Windows MSVC build and MinGW with regard to programmers.

**Known limitation for the above MSVC build**

* https://github.com/avrdudes/avrdude/issues/1552 (no libserialport support)
* https://github.com/avrdudes/avrdude/issues/1253 (slow speed when using arduino-ft232r or similar programmer)
* https://github.com/avrdudes/avrdude/issues/968 (not working with USB Composite Device programer like USBASP with the FW from https://github.com/dioannidis/usbasp). The workaround is to use Zadig to install WinUSB driver to replace the Windows USB Composite Parent driver.
* https://github.com/avrdudes/avrdude/discussions/1440 (no support of CH341A)
* https://github.com/avrdudes/avrdude/discussions/1956#discussioncomment-13017813 (no support of PICkit 5)

Known limitation of the above MSYS2 mingw build

* You will have to use Zadig to swtich the FTDI vendor driver if you use libftdi based programmer (eg: ft232h, ft2232h, arduino-ft232r)
* https://github.com/avrdudes/avrdude/issues/1271 (timeout may be more likely to happen for urclock in terminal mode)
* https://github.com/avrdudes/avrdude/issues/1594 (not working with SNAP and PICKit 4 under Windows 7)

11) pkobn_updi may have stability issues under FreeBSD. You may need to unplug and plug to get it working.

* https://github.com/avrdudes/avrdude/issues/2011

12) ATtiny416 Xplained Nano and similar boards may have stability issues under FreeBSD. Retry after failed runs may fix the issue. You may want to unplug and plug too if you encounter issues.

* https://github.com/avrdudes/avrdude/issues/2010

# Known issues for bootloaders.

## General limitation
1) Bootloader can not program fuse bits

## Known limitation of specific bootloaders

Recommendation from avrdude project is to use [urboot bootloader](https://github.com/stefanrueger/urboot) to replace the Optiboot and stk500v2 bootloader for Classic AVR parts. It is well supported by avrdude using `-c urclock`.

1) Arduino version of optiboot for Uno/Nano/etc is very old (4.4) and does not support EEPROM
* https://github.com/avrdudes/avrdude/issues/1377

2) Optiboot may have issues with EEPROM support.

3) Optiboot may be prone to timeout in terminal mode. You may want to use `-c urclock` to help here.

4) Arduino version of stk500v2 bootloader has EEPROM bug
* https://github.com/arduino/ArduinoCore-avr/pull/24

5) Even with the above EEPROM fix, the Arduino stk500v2 does not support page erase and has some limitations.
https://github.com/avrdudes/avrdude/issues/1379

6) urboot is usually good not to time out in terminal mode, but under Windows there may still timeout issues (Windows limitations).

7) Urboot autobaud FW for Arduino Uno/Mega with ATmegaxxU2 based USB Serial FW may not work well under OpenBSD. Adding `-x strict` may fix the issue.

* https://github.com/avrdudes/avrdude/issues/2012

8) Optiboot may have issues with more difficult hex files, like those with holes inside.

* https://github.com/avrdudes/avrdude/issues/1898

9) Optiboot may not work for Arduino Uno/Mega with ATmegaxxU2 based USB Serial FW under OpenBSD.

* https://github.com/avrdudes/avrdude/issues/2012

# OS Support limitations for avrdude 7.0 and above 

1) usually OS up to 5 years old should work fine even though you may need to upgrade certain dependencies (build tools and libraries) in order to build from the source codes.

2) OS up to 10 years old may still work fine but you may need to upgrade the dependencies involved in order to build from source codes. 

3) Certain feature of avrdude may not work if the underlying library used are not supported in the OS (eg: hidapi, libserialport, libusb, libftdi, GNU Readline or libedit).

**Windows:** Windows 11 and later are officially supported. 

Take note Microsoft does not support Windows 7/8.1/10 as of Nov 2026. Windows 7 was released on October 22, 2009 and its official end of support on January 14, 2020. Windows 10 was released on July 29, 2015 and its official end of support on October 14, 2025.

However, avrdude should still work under Windows 10. We will try to fix issues related to Windows 10.

avrdude might still work under Windows 7/8.1 if you build from source, even though they are not tested for release. Pull requests may be accepted to fix issues related to Windows 7/8.1 if passing the reviews from the maintainers.

Note: official Windows MSVC builds use Visual Studio 2026 which only supports Windows 10/11 or later. Official MSYS2 UCRT64/CLANG64 build only supports Windows 10/11 or later.

**Linux:** Ubuntu 16.04 and later (older version may still work). Exception: linuxgpio is only supported from Ubuntu 20.04.
* https://github.com/avrdudes/avrdude/discussions/1433

You may need pretty recent version of libgpiod if you want to get Linux GPIO to work with git main.
* https://github.com/avrdudes/avrdude/issues/1446

**macOS**: Mac OS X Yosemite (version 10.10) and later on x64 and Apple Silicon are supported by macPorts. Take note Apple only support macOS Sequoia 15 and later now. Same that Homebrew Tier 1 supports macOS Sequoia 15 and later on Apple Silicon. For Homebrew Tier 3, Apple Intel support is scheduled to end on September 1, 2027
https://ports.macports.org/port/avrdude/details/
https://docs.brew.sh/Installation)

**FreeBSD**: Take note FreeBSD project only supports supports a few most recent releases.
https://www.freebsd.org/releases/

**OpenBSD**: HIDAPI based programmer will not work. Take note OpenBSD project only supports a few most recent releases. libserialport based features may not work either.
https://endoflife.date/openbsd

**NetBSD**: HIDAPI based programmer will not work. Take note NetBSD project now only supports a few most recent releases. libserialport based features may not work either.
https://www.netbsd.org/releases/formal.html

**Solaris/Open Solaris based OS**: not supported. HIDAPI based programmer will not work. libserialport based features may not work either.

**DragonFly BSD**: not supported. Mainline git and avrdude 7.3 release will not work under DragonFly BSD (PR is welcome to fix the issue). DragonFly BSD have avrdude 7.2 DPorts.

https://github.com/DragonFlyBSD/DPorts/tree/master/devel/avrdude

**Haiku**: not supported. Mainline git and avrdude 7.3 release will not build under Haiku (PR is welcome to fix the issue). Haiku has avrdude 7.0 port.

https://depot.haiku-os.org/#!/pkg/avrdude/haikuports/haikuports_x86_64/7/0/-/-/2/x86_64?bcguid=bc156-BTPG