This is tested on Windows 10 with [Visual Studio 2015 Community Edition which can be downloaded for free.](https://www.visualstudio.com/downloads/)

**Install dependencies**

1. Download and install git [https://git-scm.com/download/win](https://git-scm.com/download/win)

2. Download and install CMake [http://www.cmake.org/download/](http://www.cmake.org/download/)

3. Install OpenCL by downloading the latest display drivers and [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/) (if you have a AMD GPU) or [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) (if you have an NVIDIA GPU).

4. FAST will download and build all other dependencies (Qt5, GLEW, eigen, zlib) automatically when you build.

*SWIG (Optional)*

If you want to build the Python wrappers, you need to download SWIG and python as well.
Download the swigwin version with prebuilt executable for windows from [http://swig.org/download.html](http://swig.org/download.html).
Set the CMake flag SWIG_EXECUTABLE to C:/path/to/swig/swig.exe.
Also, make sure FAST_MODULE_Python is enabled and that PYTHON_LIBRARY_DEBUG, PYTHON_LIBRARY and PYTHON_INCLUDE_DIR are set correctly.
If you get several link errors like: "error LNK2019: unresolved external symbol __imp_PyType_IsSubtype referenced in function ...". Make sure you have downloaded the 64 bit version of python (see [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)).

**Compile**

1. Download the FAST source code.
2. Open CMake and set the source directory to the C:/path/to/where/you/installed/FAST/ directory. Then set the build directory to where you want to create your visual studio project. Press configure and choose Visual Studio 14 2015 **Win64** as the generator if you use Visual Studio 2015. Press generate.
3. The Visual studio project will be located in the build directory. You can now compile and run the project from inside Visual Studio. Remember to select Release before you build.

**Running the tests**

Next, you should run the tests to make sure the framework is working properly on your system. Instructions on how to do this can be found [here](https://github.com/smistad/FAST/wiki/Running-the-tests).