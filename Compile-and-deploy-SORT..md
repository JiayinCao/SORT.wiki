SORT is a cross-platform project that runs on multiple platforms, including Windows, Mac OS, and Ubuntu.
It is a fully open-source, meaning that everyone can compile it by themselves.

CMake (2.6 or above version) is necessary for compiling SORT. In order to generate the project, which could be Visual Studio, XCode, or simply makefile, it is mandatory to have CMake to generate these.

# Windows
Compiling on Windows with Visual Studio project is relatively easy. Just generate the solution file and open it with the correct version of Visual Studio.

# Mac OS
There are two ways to build the project on Mac OS.
* Generate XCode project. This is similar with the process on Windows except that it only works on Mac.
* Generate makefile. And build it in terminal. It is strongly suggest to use VSCode to build the project because it provides unified working experience on multiple platforms.

# Ubuntu
The same way that we generate makefile can be used to generate SORT on Ubuntu.