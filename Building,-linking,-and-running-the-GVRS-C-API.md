# Obtaining source code and test files
You may obtain the source code for the GVRS C API by browsing to the main project page and clicking
the large green “<>Code” button.  You may either set up a git repository or download a zip file.

The Github folks generously gave us permission to include global-scale elevation and ocean-depth
data files on our original Java project page. You may download the following files from the [Release 1.0.4 page](https://github.com/gwlucastrig/gridfour/releases/tag/v1.0.4):

* ETOPO1_v1.0.4_comp.gvrs
* ETOPO1_v1.0.4_comp_huffman.gvrs

# Project organization
The GVRS C project and source code tree is shown below (some files ommitted). The GvrsC directory includes
a cmake build file, CMakeLists.txt.  The GVRS code base is simple enough that you do not need to use
cmake if an alternate approach is more convenient. However, to build the GvrsC library and executables,
you will require a c/c++ compiler.

    GridfourC-main
    ├── GvrsC
    │   ├── CMakeLists.txt
    │   ├── doxygen
    │   │   └── GvrsDoxyfile.txt
    │   ├── examples
    │   │   ├── GvrsRead.c
    │   │   └── GvrsReadPerformance.c
    │   ├── include
    │   │   ├── Gvrs.h
    │   │   └── [snip...]
    │   ├── src
    │   │   ├── Gvrs.c
    │   │   └── [snip...]

# Dependencies
We are working to minimize the number of external dependencies for the GVRS C API. The API has an optional dependency on the zlib library.
Some of the GVRS data compression variations are based on the use of the Deflate algorithm supported by zlib.
If a program is required to read a GVRS file that was written using one of these variations,
then the program must include the modules related to the zlib library.  Developers wishing to create
a minimal version of the GVRS C API may omit the zlib modules.

At compile time, the cmake project file (CMakeLists.txt) is configured to detect whether zlib is available
on the build platform. If it is, the zlib modules will be compiled and included in the output
library (libGvrsC.a for Linux, or GvrsC.lib for Windows). The zlib library is widely used
in the software community and available in many build environments. If zlib is not available,
the zlib modules will not be included.  Developers who wish to ensure that the GVRS C library
is built without zlib, should modify the CMakeLists.txt file appropriately.

All print functions are restricted to the file GvrsSummarize.c.  None of the core GVRS
functions have dependencies on this file. In cases where print capability is not required,
GvrsSummarize.c may be omitted from the build.

# Building under Linux
Building the GVRS C API under Linux requires the following resources:

1. A C/C++ compiler (such as gcc)
2. The cmake executable
3. Optional zlib library

To test the GVRS C API under Linux, we set up a Linux host under Amazon's AWS cloud,
using their _Elastic Cloud Compute (EC2)_ service which provides a virtual computer.
Because GVRS is a non-funded, volunteer-based development project, we were limited to the
Amazon free tier, 12-month trial subscription.  The free tier provides an entry-level
EC2 compute instance designated the "t2.micro".
The t2.micro is a 64-bit Intel(R) CPU with a 2.3 GHz clock rate and 1 gigabyte of memory.
These resources were more than adequate to build and test the GVRS C API.

## Setting up the build machine
We configured a t2.micro with Amazon's Linux and then installed gcc and cmake using the following:

    sudo yum install -y gcc
    sudo yum install -y cmake

We set up a space for sample data using the following:

    mkdir ~/data
    cd ~/data
    wget https://github.com/gwlucastrig/gridfour/releases/download/v1.0.4/ETOPO1_v1.0.4_comp_huffman.gvrs
    wget https://github.com/gwlucastrig/gridfour/releases/download/v1.0.4/ETOPO1_v1.0.4_comp.gvrs

The Huffman data-compression variation can be accessed without a dependency on the zlib (Deflate) library.
The ETOPO1_v1.0.4_comp.gvrs variation requires zlib.

We set up a work space for the code and downloaded the GVRS C source distribution using the following:

    mkdir ~/work
    cd ~/work
    wget https://github.com/gwlucastrig/GridfourC/archive/refs/heads/main.zip
    unzip main.zip

These steps extracted the GVRS C code tree to a directory called GridfourC-main.  The source
code and header files for the C API is located in a subdirectory called GvrsC.

## Building the libary using cmake
The zlib library was not installed "out of the box" when we created the Linux t2.micro instance. So at this point,
it was not yet available to our development environment. Before installing zlib, we built a version of
the GVRS C API using the following:

    cd ~work/GridfourC-main/GvrsC
    cmake .
    cmake --build . --config Release --target install

These steps compiled the GVRS source code and created a library named libGvrsC.a in the subdirectory include/lib64.

## Linking a test executable
The GVRS distribution includes a small set of example programs.  The "GvrsRead" example opens a GVRS file,
prints a summary of its structural data, and then reads its content.  To build and run GvrsRead, we used the
following:

    cd examples
    gcc -o GvrsRead -O3 -I../include GvrsRead.c ../install/lib64/libGvrsC.a -lm
    ./GvrsRead ~/data/ETOPO1_v1.0.4_comp_huffman.gvrs

## Adding support for zlib
To add support for zlib, we downloaded the source for zlib and installed it using cmake.

    cd ~/work
    wget https://www.zlib.net/current/zlib.tar.gz
    gunzip -cd zlib.tar.gz | tar -xvf -
    cd zlib-1.3.1
    cmake .
    sudo cmake --build . --config Release --target install
    
Note that the cmake "install" operation required root permission, so we used the sudo command to run it.

We could then build and run a zlib-enabled GVRS executable using the following. Note that
we needed to repeat the "cmake ." in order to have the cmake build procedurs recognize
that zlib was available.  Also note that in the gcc link command, we added the "-lz" to include
the zlib dependency in the link.

    cd ~work/GridfourC-main/GvrsC
    cmake --build . --target clean
    cmake .
    cmake --build . --config Release --target install

    cd examples
    gcc -o GvrsRead -O3 -I../include GvrsRead.c ../install/lib64/libGvrsC.a -lm -lz
    ./GvrsRead ~/data/ETOPO1_v1.0.4_comp.gvrs

# Building under Windows
Text to follow.
