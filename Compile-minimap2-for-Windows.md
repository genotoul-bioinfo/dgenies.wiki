## On Windows itself

Original author: Floréal Cabanettes (@florealcab)

We use MSYS2 to do that.


### Install MSYS2

[Download](http://www.msys2.org/) MSYS2 and install it.

Run MSYS2 executable. It may take a while. Upgrade the system:

    pacman -Syu

If needed, close MSYS2, run it again from Start menu. Update the rest with:

    pacman -Su


### Install dependencies

With pacman, install gcc, make, base-devel, zlib and zlib-devel:

    pacman -S gcc make base-devel zlib zlib-devel

Check if `ad.exe` (and other files present in the `usr/x86_64-pc-msys/bin` folder inside the msys install folder) are also present in `usr/bin`. Else copy them (and rename `ld.bfd.exe` `ld.exe` inside the usr/bin folder). This problem occurs on fat system. NTFS should not cause it.

### Get minimap2

Download and extract minimap2 zip file from the repository

### Compilation

Start MSYS2 console, go to minimap2 source folder.

Launch:

    make

Copy `minimap2.exe` file in a folder. Copy in the same folder `msys-2.0.dll` and `msys-z.dll` files from the `usr/bin` folder of the MSYS2 install folder.

That's right! Always keep minimap2.exe in the same folder as the dll files.

## WIP: On Linux (cross compilation)

Tested on `manjaro` with `minimap-2.24`.

### Install MinGW

On `arch`-like linux:

    sudo pacman -Su mingw-w64
    yay -S mingw-w64-zlib

### Get minimap2

Download and extract minimap2 zip file from the repository

### Compilation

In a terminal, go to minimap2 source folder.

Launch:

    make CC=x86_64-w64-mingw32-gcc CXX=x86_64-w64-mingw32-g++

Copy `minimap2.exe` file in a folder. Also copy in the same folder `/usr/i686-w64-mingw32/bin/libwinpthread-1.dll` and `/usr/i686-w64-mingw32/bin/zlib1.dll`.
