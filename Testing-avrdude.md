# Testing avrdude

## Using different OS and toolchain

avrdude supports different OS and the toolchains associated with the OS. For Windows, that means mainly Microsoft MSVC and MSYS2 mingw64/clang64 toolchains. For other operating systems, typically it will be either gcc or clang.

avrdude is using cross-platform libraries like libserialport, libusb, libftdi and hidapi. But these libraries may have some different behaviors under different operating systems. avrdude also has some platform dependent codes.

## Using different programmers and different chips

avrdude supports many programmers and almost all AVR chips (with exceptions of most of the AVR32 chips). We will rely on the community for some of the less known programmers.

## using different binary files

You can use real word binary files to test avrdude, or you can use tools like srecord to generate testing binaries to carry out the tests.

## Using test8 tool

test8 tool is developed to make the testing more consistent.

Here the recommended way to test (*progammer*, *part*) combinations with the [tools/test8 tool](https://github.com/avrdudes/avrdude/blob/main/tools/test8):

 - Optional backup of *part* contents: `avrdude -c <programmer> -p <part> -U all:r:backup-file.hex:i`
 - Preparation: `tools/test8 -r1 <programmer> <part>`
    + Prepares *part* with non-trivial random contents
    + Random contents is also written to file `bak-<programmer>-<part>.hex`
    + The random contents is designed to be benign, that is,
      * Excludes flash opcodes that access I/O memories, SRAM or flash
      * Fuse changes are on reversible bits only
    + Options`-r1`, `-r2`, `-r3`, ... create different contents each, but the same `-r`n option will create the same 
 - Test with different programmers
    + `tools/test8 <programmer_1> <part>`
    + `tools/test8 <programmer_2> <part>`
    + ...
    + `tools/test8 <programmer_n> <part>`
       * Each test writes a file `bak-<programmer>-<part>.hex` with the part contents at the beginning of the test
       * When a test fails a log file is produced: `log-<programmer>-<part>.hex`
       * Go to the preparation step again when a test fails
 - Optional restore of *part* contents: `avrdude -c <programmer> -p <part> -U all:w:backup-file.hex:i`

Reference for the testing of avrdude 8.2 release.
https://github.com/avrdudes/avrdude/discussions/2129

## using test-avrdude tool

For a new programmer, it is also good to test with test-avrdude tool. It also provide the benchmark function.


