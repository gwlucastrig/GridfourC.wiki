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

We also built and tested the GvrsC library on an Amazon t4g.nano which uses a CPU
with an ARM architecture and comes with 0.5 gigabytes of memory. The GvrsC code
compiled and linked under both Linux variants without code modifications or special
compiler macros.


> **Note:** A running ec2 instance consumes resources even after you log out
> of an Amazon AWS sesssion.  So, as a courtesy when you are using the free tier,
> you should stop your ec2 instance when it is going to be idle for an extended period.
> Of course, there is also a practical reason for doing that. The 12-month free
> tier allocates a total of 720 hourse of run time for your ec2 sessions. If you don't
> stop your ec2 when you are not using it, you can burn through those 720 hours very quickly.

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

## Building the library using cmake
The zlib library was not installed "out of the box" when we created the Linux t2.micro instance. So at this point,
it was not yet available to our development environment. Before installing zlib, we built a version of
the GVRS C API using the following:

    cd ~/work/GridfourC-main/GvrsC
    cmake -DCMAKE_BUILD_TYPE=Release .
    cmake --build . --target install

These steps compiled the GVRS source code and created a library named libGvrsC.a in the subdirectory include/lib64.

## Linking a test executable
The GVRS distribution includes a small set of example programs.  The "GvrsRead" example opens a GVRS file,
prints a summary of its structural data, and then reads its content.  To build and run GvrsRead, we used the
following:

    cd examples
    gcc -o GvrsRead -O3 -I../include GvrsRead.c ../install/lib64/libGvrsC.a -lm
    ./GvrsRead ~/data/ETOPO1_v1.0.4_comp_huffman.gvrs

Under some Linux variants, you make find that the path to libraries under the install directory
is a little different.  For example, under Raspberry PI, we used ../install/lib/libGvrsC.a
as shown below:

    gcc -o GvrsRead -O3 -I../include GvrsRead.c ../install/lib/libGvrsC.a -lm

## Adding support for zlib
To add support for zlib, we downloaded the source for zlib from the [zlib Home Site](https://zlib.net/).
The zlib project uses cmake for its build. So we installed it using cmake.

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
    cmake -DCMAKE_BUILD_TYPE=Release .
    cmake --build . --config Release --target install

    cd examples
    gcc -o GvrsRead -O3 -I../include GvrsRead.c ../install/lib64/libGvrsC.a -lm -lz
    ./GvrsRead ~/data/ETOPO1_v1.0.4_comp.gvrs

## Building under Debian Linux
To test the GvrsC library under an altrnate version of Linux, we configured a t2.micro with one of
the Debian images provided by Amazon. The procedure was generally the same, except that we had
to use Debian's "apt" utility rather than "yum".  Starting from a fresh instance, the first thing
we needed to do was perform an _apt update_ in order to initialize apt's catalog of available
software modules.

    sudo apt update

We were then able to install utilities as needed with the following commands:

    sudo apt install unzip
    sudo apt install gcc
    sudo apt install cmake
    sudo apt install wget

With those utilities in place, the build proceded as described above. 
 
# Building under Windows
There are a lot of choices for developing code under Windows.  So far, the Gridfour
team has relied on Visual Studio for development. Visual Studio does include templates
for cmake. For most of our development _so far_ we have just set up a simple C/C++
solution and imported code as appropriate. When we needed to use cmake (as when
building static library files), we did so outside of Visual Studio by
using cmake from the system command window.

## Using zlib under windows
If zlib is not available on your windows machine, you may download the source code from
the [zlib Home Site](https://zlib.net/). The zlib library source distribution uses cmake.
To build it, you will need a version of cmake installed on your system. If you have configured
your Visual Studio installation with the cmake project template you should be able to
find the cmake executable under the Visual Studio installation space. Look for cmake.exe under

    c:\Program Files\Microsoft Visual Studio

To build and install zlib, you may use the following sequence from a .bat script or
from a Windows command window

    set PATH=%PATH%;<path to cmake installation space on your system>
    cd <main zlib source code folder>
    cmake .
    cmake --build . --config Release --target install

The cmake build will attempt to store a static library zlibstatic.lib in C:\Program Files(x86)\zlib\lib and will create an include folder 
under C:\Program Files(x86)\zlib\include. You will need to configure your Visual Studio solution to find them.

To install under the C:\Program Files(x86), you make require Administrative privilege. If you prefer, you can omit the install target
in your build

    cmake --build . --config Release

That command will create the zlib resources under the zlib source tree folder.

Finally, the GVRS code depends on the compiler preprocessor definition **GVRS_ZLIB** to know whether it should build code using zlib.
For your Visual Studio project, you should open your Project Property Page, C/C++ menu, Preprocessor and add GVRS_ZLIB to the Preprocessor Definitions.

## Using cmake to build GVRS libraries on Windows

You can use cmake to build GVRS libraries under Windows. But, if you wish to use zlib, there is one caveat.
The cmake build looks for zlib resources under the standard C:\Program Files folder hierarchies.  So before
you can build the GVRS C API with support for zlib, you need to ensure that zlib is available on your system.

The sequence for building using cmake is:

    cd <the GvrsC folder in the GridfourC hierarchy)
    cmake .
    cmake --build . --config Release

or

    cmake --build . --config Release --target install


    
