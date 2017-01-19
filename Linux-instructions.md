This is tested on Ubuntu 16.04. If you have any issues, please report it [here](https://github.com/smistad/FAST/issues).

**Install dependencies**

1. First, make sure you have all the tools necessary to download and compile the code: 
```bash
sudo apt-get install cmake g++ git
```

2. Install OpenCL. This is done by downloading the latest display drivers and [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/) (if you have a AMD GPU) or [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) (if you have an NVIDIA GPU).

3. FAST will download and build all other dependencies (Qt5, GLEW, eigen, zlib) automatically.
In order to get fonts to work with Qt, you need to install the fontconfig library: 
```bash
sudo apt-get install libfontconfig1-dev
```

**Compile**

*Important: Don't put the FAST code in a path with spaces, this will currently break the build*

```bash
git clone https://github.com/smistad/FAST.git
cd FAST
mkdir build
cd build
cmake ..
make -j8
```

**Troubleshoot**

When you run cmake, the system may not find the OpenCL library, and you have to set it manually using cmake (e.g. cmake .. -DOpenCL_LIBRARY=/path/to/libOpenCL.so). The library is usually located in /usr/local/cuda/lib64/ for NVIDIA and /opt/amd-gpupro/lib/x864-linux-gnu/ if you use the AMD GPUPRO driver.

If you get the error saying something like "qfontengine_ft_p.h:56:22: fatal error: ft2build.h: No such file or directory" you have to install the fontconfig library "libfontconfig1-dev".

**Running the tests**

Next, you should run the tests to make sure the framework is working properly on your system. Instructions on how to do this can be found [here](https://github.com/smistad/FAST/wiki/Running-the-tests).
