If you prefer to use [Cygwin](https://www.cygwin.com/) as your development environment, you may build AVRDUDE directly in Cygwin.

> The Cygwin stock libraries, such as libusb-1.0, libusb-win32, or libftdi do not support the entire USB driver functionality, as the custom libraries of the [MSVC builds](https://github.com/avrdudes/avrdude/wiki/Building-AVRDUDE-for-Windows-using-Visual-Studio) do. If you have trouble connecting to your USB devices, see [Troubleshooting USB devices in Windows](https://github.com/avrdudes/avrdude/wiki/Troubleshooting-USB-devices-in-Windows).

> The Cygwin build is not recommended in general as it has not good support for libusb (unmaintained). Avoding using the Cygwin build unless you have to use it.

> The recommended way to build avrdude under Windows is to use [Visual Studio](https://github.com/avrdudes/avrdude/wiki/Building-AVRDUDE-for-Windows-using-Visual-Studio).

## Prerequisites

To build AVRDUDE in Cygwin, you need the following packages installed:

- make
- gcc
- git
- cmake
- flex
- bison
- libelf-devel
- libusb-devel
- libusb1.0-devel
- libhidapi-devel
- libftdi1-devel
- libreadline-devel

## Build Instructions

To build AVRDUDE for Cygwin, run the following commands:

```console
git clone https://github.com/avrdudes/avrdude
cd avrdude
cmake -G"Unix Makefiles" -D CMAKE_BUILD_TYPE=RelWithDebInfo -B build_cygwin
cmake --build build_cygwin
```
