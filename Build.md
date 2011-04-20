Sources have been successfully built on Windows, Mac and Linux platforms.

## Windows

Projects for Visual and Borland can be found in the `adm` subdirectory.

* Tested with Borland compiler versions 5.6 (builder 6) and 5.8 (bds 2006) on Win32.
* Tested with MSVC 2010 sp1(express), Win32 with FTGL 2.1.3rc5.
* Tested with Mingw as a cross-compiler on Linux targeted to Win32.  Everything but visualization builds fine.

## Mac OS

* Tested on Mac OS X 10.6.

## Linux

* Tested on Debian GNU/Linux 64-bits, but other distributions should also work.

```sh
autoreconf -fi
mkdir build
cd build
../configure --prefix=$HOME/OCE \
    --with-freetype=/usr \
    --with-ftgl=/usr \
    --with-freeimage=/usr \
    --with-gl2ps=/usr
make
make install
```
