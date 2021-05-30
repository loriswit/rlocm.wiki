# Building

Using [MinGW-W64 GCC 8.1](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-posix/seh/) and [CMake 3.18](http://cmake.org/download/)

```batch
git clone https://github.com/loriswit/rlocm.git
cd rlocm
md build
cd build
cmake -G "Unix Makefiles" ..
cmake --build . --target rlocm
explorer bin
```