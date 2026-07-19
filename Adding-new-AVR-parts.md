## Note for developers when [adding new parts](https://github.com/avrdudes/avrdude/pull/2150) for avrdude

The following points need to be taken care of, especially when a new family of AVR chips are added.
1) `avrintel.c` needs to be updated by script
2) `pickit5_lut_*` related files need to be updated by script
3) Python GUI tables may need to be updated by hand: run
```
# Number of fuses per part
for p in $(avrdude -p*/d | grep = | cut -f2 -d\'); do
  echo $(avrdude -qqp$p/At | grep -P 'fuse(?!s)[^\t]*\tsize\t' | wc -l) $p
done | sort -n | tail
8 AVR64DU28
8 AVR64DU32
10 AVR16LA14
10 AVR16LA20
10 AVR16LA28
10 AVR16LA32
10 AVR32LA14
10 AVR32LA20
10 AVR32LA28
10 AVR32LA32
```
to identify the max number of fuses in list. If that is more than 10 then `memories.ui` needs to be edited to make space for more than ten fuses.
