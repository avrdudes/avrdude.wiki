If you prefer to use [Cygwin](https://www.cygwin.com/) as your development environment, you may build AVRDUDE directly in Cygwin.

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

## Build Instructions

To build AVRDUDE for Cygwin, run the following commands:

```console
git clone https://github.com/avrdudes/avrdude
cd avrdude
cmake -G"Unix Makefiles" -D CMAKE_BUILD_TYPE=RelWithDebInfo -B build_cygwin
cmake --build build_cygwin
```
