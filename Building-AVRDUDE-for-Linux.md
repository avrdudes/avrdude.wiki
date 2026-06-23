## Prerequisites

To build AVRDUDE for Linux, you need to install the following packages. 

```console
gcc g++ git cmake pkg-config flex bison libelf libusb libhidapi libftdi1 readline libserialport
```

Minimum required version for CMake is 3.14.

> Note that you may need to adapt the code depending on the different Linux distribution you are using.

For instance, for Debian based systems (eg: Ubuntu and Linux Mint), you would run:

```console
sudo apt-get install build-essential git cmake flex bison pkg-config libelf-dev libusb-dev libhidapi-dev libftdi1-dev libreadline-dev libserialport-dev
```

For RPM based systems using dnf (eg: Fedora), you would run:

```console
sudo dnf install gcc-c++ git cmake flex bison pkg-config elfutils-libelf-devel libusb-compat-0.1-devel hidapi-devel libftdi-devel readline-devel libserialport-devel
```

For openSUSE (including Tumbleweed), you would run:

```console
sudo zypper in gcc-c++ git cmake pkg-config flex bison libelf-devel libusb-compat-devel libhidapi-libusb0 libhidapi-hidraw0 libhidapi-devel readline-devel libserialport-devel libftdi1-devel
```

For Python binding, you will need swig and Python development packages. There is also a run-time dependency on the PySide2 or PySide6 to run `avrdude-gui`.

## Build Instructions

To build AVRDUDE for Linux, run the following commands:

```console
git clone https://github.com/avrdudes/avrdude.git
cd avrdude
./build.sh
```

If you want to enable `LINUXGPIO` or `LINUXSPI` support, add the CMake options `-DHAVE_LINUXGPIO=1` and `-DHAVE_LINUXSPI=1`:

```console
cmake -D CMAKE_BUILD_TYPE=RelWithDebInfo -D HAVE_LINUXGPIO=1 -D HAVE_LINUXSPI=1 -B build_linux
cmake --build build_linux
```

Take note `build.sh` will take care of this for embedded Linux system with `arm` or `aarch` architecture.


## Installation

To install a local build on your system, run the following commands:

```console
sudo cmake --build build_linux --target install
```
