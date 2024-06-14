# Build

```
./configure
make all -j8
make check
```

If you need to rebuild, `make clean` is mandatory.

## Build with ASAN

Here we use `clang-12`, but other versions should be supported.

```
CC="ccache clang-12" CXX="ccache clang++-12" CLANG="ccache clang-12" CFLAGS="-fsanitize=address -Og -ggdb -fno-sanitize-recover=all" CXXFLAGS="-fsanitize=address -Og -ggdb -fno-sanitize-recover=all" LDFLAGS="-fsanitize=address" ./configure
make all -j8
make check
```

Here we got the following bug:
```
==727523==ERROR: LeakSanitizer: detected memory leaks
Direct leak of 376 byte(s) in 1 object(s) allocated from:
    #0 0x5250fd in malloc (/home/oseuser/postgres/tmp_install/usr/local/pgsql/bin/postgres+0x5250fd)
    #1 0x11f38d7 in save_ps_display_args /home/oseuser/postgres/src/backend/utils/misc/ps_status.c:190:27
Indirect leak of 67 byte(s) in 3 object(s) allocated from:
    #0 0x5109f4 in strdup (/home/oseuser/postgres/tmp_install/usr/local/pgsql/bin/postgres+0x5109f4)
    #1 0x11f3914 in save_ps_display_args /home/oseuser/postgres/src/backend/utils/misc/ps_status.c:198:21
SUMMARY: AddressSanitizer: 443 byte(s) leaked in 4 allocation(s).
```
## Build with TSAN

```
CC="ccache clang-12" CXX="ccache clang++-12" CLANG="ccache clang-12" CFLAGS="-fsanitize=thread -Og -ggdb -fno-sanitize-recover=all" CXXFLAGS="-fsanitize=thread -Og -ggdb -fno-sanitize-recover=all" LDFLAGS="-fsanitize=thread" ./configure
make all -j8
make check
```

Tests are failed with:
```
Segmentation fault (core dumped)
```

The solution is to build TSAN without `TSAN_CONTAINS_UBSAN`. Not sure, why UBSAN fails during parsing default options, but its disable (in `tsan_defs.h`) helps. 