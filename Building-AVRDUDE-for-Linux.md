## Prerequisites

To build AVRDUDE for Linux, you need to install the following packages. Minimum required version for CMake is 3.14. Early version do not work with `-B` and `build.sh` will not work. 

```console
gcc g++ git cmake flex bison libelf libusb libhidapi libftdi1 readline
```

> Note that you may need to adapt the code depending on the different Linux distribution you are using.

For instance, for Debian based systems, you would run:

```console
sudo apt-get install build-essential git cmake flex bison libelf-dev libusb-dev libhidapi-dev libftdi1-dev libreadline-dev
```

For RPM based systems, you would run:

```console
sudo dnf install gcc-c++ git cmake flex bison elfutils-libelf-devel libusb-devel hidapi-devel libftdi-devel readline-devel
```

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
