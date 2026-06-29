= Note for developers when adding new parts support for avrdude =

The following points need to be taken care, especially when new family of AVR chips are added.
1) `avrintel.c` needs to be updated
2) `pickit5_lut_*` related files need to be updated.
3) Python GUI tables may need to be updated

Reference:
https://github.com/avrdudes/avrdude/pull/2150