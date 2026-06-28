# FAQ for avrdude 

## Please refer to the following Wiki page about the known limitations and OS support information.

https://github.com/avrdudes/avrdude/wiki/Known-limitations-of-avrdude-and-OS-support-information

## Please also refer to the avrdude documentation here.

https://avrdudes.github.io/avrdude/

## How to report an issue to avrdude project?

1) Create a separate issue for each problem
2) Tell us what exactly the problem is and how you came to experience it
* OS
* Programmer
* Part
* How host, programmer and part are connected/rigged up
* AVRDUDE binary version used (in bash `avrdude -v 2>&1 | grep -i version`)
* Full command line including all options
* Output of the command
* Please try to use the latest released version
* You may be requested to try out git main as well
* What you would have expected to happen
* Sometimes it also helps us if you upload the hex file used (if you are okay to share the hex file)
* It also helps us if you upload a file with the `-vv` or `-vvvv` output. Capture the full debug output using `-l debug.log` and [upload the `debug.log` file](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files). Alternatively, cut and paste the complete debug log into the issue comment box using the details markup and three-backticks section for literal display like so:

````
<details>
<summary> My optional headline </summary>

```
Cut and paste the full log
```

</details>
````


## I do not want to build from source, where can I get the binaries for git main?

Latest binary snapshots are linked here, for Linux, macOS and Windows.
https://github.com/avrdudes/avrdude/wiki/Getting-Nightly-Builds-for-AVRDUDE

## I am new to avrdude and I do not have a programmer, what are the recommended programmers to be used with avrdude?

avrdude supports many programmers. Here are some examples of low cost and well-supported programmers.
1) usbasp, usbtinyisp, stk500v2 clones, AVRISPmkII clones, etc, for classic AVRs
2) AVRISP mkII clones also support xMega AVRs
3) serialupdi for new UPDI parts; jtag2updi can be used as well but it does not support newer UPDI parts.
4) If you prefer official tools from Microchip, then SNAP is also well supported. PICKit 4 is also well supported but it is more expensive and considered EOL by Microchip.

## What is the device driver situation under Windows? 

1) For USB serial port, USB serial ports driver from the Vendor should be installed, except CDC-ACM which has built-in driver from Windows. avrdude mingw64/ucrt64/clang64 binary builds will also support libserialport for automatic recognition of USB serial ports.

MSVC build and arduino-packing builds do not support libserialport yet.

You can refer to this FAQ about how to determine the COM port name under Windows.
https://github.com/avrdudes/avrdude/wiki/Determining-the-COM-port-of-your-AVR-device

2) For USB HID based prorgammers, Windows has built-in HID driver. 

3) For custom USB based programmers, we recommend to use WinUSB driver. Microchip official tools will usually use WinUSB driver (other than USB HID device). Take note Microchip does not support Windows 11 ARM64 version when it comes to custom USB programmers.

4) More about this topic:
https://github.com/avrdudes/avrdude/wiki/The-story-on-libusb-for-Windows

5) Parallel port is not supported.

## What is the device driver situation under macOS? 

1) Parallel port is not supported.

2) PICKit 2 is not supported, pending the port from libusb-0.1 API to hidapi.

## Shall I use HIDAPI or libusb for USB HID device?

We recommend the use of hidapi and not libusb for USB HID programmers. Take note PICkit 2 is still not supported by HIDAPI but rather use low level Windows API under Windows, and libusb-0.1 API under other OS. Therefore it is not supported under macOS.

Unfortunately hidapi may not work well under NetBSD and OpenBSD as of now, so you may have to rely on libusb for now.

Example of USB HID based CMSIS-DAP compliant programmers. There is a known issue #1221 with these programmers when using libusb. You should use hidapi.
1) Atmel ICE and Power Debugger -- high speed USB HID device with HID report and packet size of 512 bytes
2) PIckit 4 in AVR mode-- high speed USB HID device with HID report and packet size of 64 bytes
3) SNAP in AVR mode -- full speed USB HID device with HID reprot and packet size of 64 bytes


## I have got the programmer working. Now I want to try using bootloader. Which bootloader should I use?

Survey of AVR bootloaders:
* https://github.com/avrdudes/avrdude/discussions/1058#discussioncomment-3348868

We recommend urboot for classic AVR chips.

For xmega, you may want to try xboot (AVR109 based)

For UPDI parts, you may want to try optiboot_x and optiboot_dx.

If you use USB AVRs, you may want to try Caterina (AVR109 based) or FLIP1/FLIP2 (Atmel extension to USB DFU).

## Which USB to Serial chips are recommended?

As long as your USB to Serial chips are supported by the OS, they should work with avrdude. Typically the default baud rate for most programmers is 115200. 500K baud or lower are typically a good one to use if you want to go with high speed if the programmer or bootloader supports it.  1M baud or 2M baud may work as well for some programmers/bootloaders. 

Notes:

* FTDI FT232RL -- you may want to change the latency timer from the default 16ms to 1ms. The chip supports up to 3M baud.
* FTDI FT232H/FT2232H -- you may want to  the latency timer from the default 16ms to 1ms. The chip supports up to 12M baud.
* Silabs CP2102 or similar -- the max supported baud rate is 921600.
* Silabs CP2102N -- the max supported baud rate is 3M baud.
* WCH CH340 -- the max supported baud rate recommended by WCH is 500k dual direction. 1M baud will usually work but 2M baud has been known to not work reliably.
* WCH CH343 -- the max supported baud rate recommended by WCH is 3Mbps and HW flow control is required.
* Holtek HT42B534 -- the chip supports up to 3M baud
* Prolific PL2303TA/HXD/GS/GC/GE -- the chip supports up to 12M baud. Older version of PL2303 chip like PL2303HXA/XA are obsoleted and may not work under Windows, so it is better to avoid them.
* Microchip MCP2200 -- the max supported baud rate is 1M baud
* Maxlinear XR21B1420 -- the max supported baud rate is 3M baud
* Infineon (Cypress) CY7C65213/213A1 CY7C65223/D -- the max supported baud rate is 3M baud

It is also good to get USB to TTL adapters which have DTR and/or RTS pin if you work with bootloaders like urboot, Optiboot or Wiring.

## How to change the latency timer of FTDI USB to Serial chips (eg: FT232RL, FT232H, FT2232H) from the default 16ms to 1ms?

Under Windows, go to Device Manager "Ports (COM & LPT)" and find the corresponding USB to Serial Port, in the "Advance Settings", change the latency timer value from 16ms to 1ms.

More details with screenshots.
https://github.com/avrdudes/avrdude/discussions/1022#discussioncomment-8576777

For Linux, run

```
sudo cat /sys/bus/usb-serial/devices/ttyUSB0/latency_timer
echo 1 | sudo tee /sys/bus/usb-serial/devices/ttyUSB0/latency_timer
```

Note: Replace ttyUSB0 with the right port for your system.

These steps make above change permanent:
1. Edit/create the file `/etc/udev/rules.d/99-ftdi-latency.rules` to give it the following contents
   ```
   ACTION=="add", SUBSYSTEM=="usb-serial", DRIVER=="ftdi_sio", ATTR{latency_timer}="1"
   ```
2. Apply the configuration by running these two commands
   ```
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

## How to read the fuse/configuration settings with avrdude 7.0 and later?
* https://github.com/avrdudes/avrdude/issues/965

If you want to do more, try "terminal mode" (-t). You can browse around interactively through your device, including the fuse values. Non-interactively, it would need -U options, like:

`avrdude … -U lfuse:r:-:h -U hfuse:r:-:h -U efuse:r:-:h`

avrdude version 7.2 and later.
```
C:\work\avr\avrdude_bin> .\avrdude.exe -C .\avrdude.conf -c usbasp -p m328p -T config
config sut_cksel=intrcosc_8mhz_6ck_14ck_65ms # 34
config ckout=co_disabled # 1
config ckdiv8=by_8 # 0
config bootrst=application # 1
config bootsz=bs_256w # 3
config eesave=ee_preserved # 0
config wdton=wdt_programmable # 1
config spien=isp_enabled # 0
config dwen=dw_off # 1
config rstdisbl=external_reset # 1
config bodlevel=bod_2v7 # 5
config lb=no_lock # 3
config blb0=no_lock_in_app # 3
config blb1=no_lock_in_boot # 3

Avrdude done.  Thank you.
```

## optiboot timeout too fast, how to use it effectively in terminal mode?
* https://github.com/avrdudes/avrdude/issues/1129

You can use piping.
```
echo "dump eeprom 0 0x10" | .\avrdude_pr1121v1 -c arduino -P COM4 -b 115200 -t
```

## How to write write all or some ELF sections at once?
* https://github.com/avrdudes/avrdude/issues/1354

Please refer to the above issue for the ways to write all ELF sections at once.
Step 1: to check the unique memory sections.

```
avrdude `avrdude -pATmega328p/At | grep ^.ptmm.A | cut -f3 | uniq | sed "s/.*/-U &:w:blink.elf:a/"`
```
Or
```
$ avrdude -pm32u4/ot|grep write|cut -f3|uniq
eeprom
flash
lfuse
hfuse
efuse
lock
```

Step 2: to write the avrdude command based on the output of Step 1.
```
avrdude -v -pm32u4 -cusbasp -U{eeprom,flash,{l,h,e}fuse,lock}:w:"$1":e "${@:2}"
```

## Flashing boards like Arduino Leonardo can be tricky

Please refer to the following discussion for the tips under different OS.
* https://github.com/avrdudes/avrdude/discussions/1443

PR #1507 has been merged to address this issue. It has been included in avrdude 7.3 release. Take note you need to use MSYS2 mingw binaries with libserialport support under Windows.
* https://github.com/avrdudes/avrdude/pull/1507

## New version 3.8 drivers for CH340 under Windows may cause troubles, please downgrade to version 3.5

Please refer to the following issue. It has the driver attached as well.
* https://github.com/avrdudes/avrdude/issues/1328

## CH340 based serialupdi programmers does not work under FreeBSD due to the driver limitation (fixed in FreeBSD 14.4 and 15.0/15.1).
* https://github.com/avrdudes/avrdude/discussions/1639

## How to troubleshooting a potential programming issue? 

The following is a good example for jtag2updi.
* https://github.com/avrdudes/avrdude/discussions/1666#discussioncomment-8381623

## I have the official STK500 board, shall I run V1 FW or V2 FW?

It is strongly recommended that you upgrade to V2 FW. Some of the classic AVR chips may not be supported by V1 FW (eg: ATmega32U4).

## How do I build avrdude Python binding and GUI under Linux?

Example for Ubuntu 24.04, on top of the normal avrdude build instructions.
```
 sudo apt install python3-venv python3-pip
 python3 -m venv py312venv
 . ./py312venv/bin/activate
 pip install pyside6
 cd avrdude (avrdude local directory)
 ./build.sh
 sudo cmake --build build_linux --target install
 avrdude-gui
```

Example for Fedora 42, on top of the normal avrdude build instructions.
```
  sudo dnf install  python3-devel python3-pip swig
  mkdir build
  cd build/
  git clone https://github.com/avrdudes/avrdude.git
  python3 -m venv py313venv
  . ./py313venv/bin/activate
  cd avrdude/
  pip install pyside6
  ./build.sh 
  sudo cmake --build build_linux --target install
  avrdude-gui 
```

## How do I build avrdude Python binding and GUI under Windows with Visual Studio?

Please refer to the following comments.
https://github.com/avrdudes/avrdude/pull/1971#issuecomment-2803650696
https://github.com/avrdudes/avrdude/issues/1946#issuecomment-3336468843

## My Microchip tools cannot program a new AVR part, what can I do?

You may need to check the FW version of your Microchip tools. You may need to go to Microchip MPLABX to update the FW.
Example:
* https://github.com/avrdudes/avrdude/issues/1995

## The Windows Terminal (PowerShell backend) displays `!=` as `≠`, `<=` as `≤` etc, what can I do?

Indeed, the Windows terminal can make these unwarranted replacements. In most cases these are harmless, but sometimes this can lead to misunderstandings, eg, when AVRDUDE describes a syntax as `<property>=`.You may want to use Windows Console Host as the default terminal to handle Command Line applications such as AVRDUDE. If you know of ways to tell the Windows terminal how to avoid these replacements, please let us know so we can document this.

Reference:
* https://github.com/avrdudes/avrdude/pull/1992

There are other issues as well with PowerShell.
* https://github.com/avrdudes/avrdude/issues/1169
* https://github.com/PowerShell/PowerShell/issues/6291

## AVR JTAGICE mkII and AVR Dragon may have issues programming chips like ATmega328PB, what can I do?

You can try to reduce the ISP clock speed, `-B8` may help.

Reference:
* https://github.com/avrdudes/avrdude/issues/2013

## Any guide to use BusPirate v3, v4 and v5/v6 with avrdude?

You can refer to the following issue discussions.
* https://github.com/avrdudes/avrdude/issues/1616
* https://github.com/avrdudes/avrdude/pull/1733
* https://github.com/avrdudes/avrdude/issues/2043



