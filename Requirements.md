Make sure you have installed the following before using FAST. **Note that these requirements are for the releases, if you want to build FAST yourself, there are additional requirements.**

Data for examples and tests
=====================================

If you want to run the examples and tests in FAST, you need to [download the public test data.](https://github.com/smistad/FAST/wiki/Test-data)

Mandatory requirements
=====================================

FAST requires two system libraries: OpenCL and OpenGL. These have to be downloaded and installed separately.
There are many implementations of these two libraries, usually you want to install the one distributed by the company that made the GPU on your machine. See below for more specific instructions.

Linux
--------------------------------

**AMD** 
Install the ROCm stack

**NVIDIA**
Install CUDA

**Intel**
[Install the OpenCL NEO driver](https://github.com/intel/compute-runtime/releases)

Also you need to install the following dependencies openslide, libusb:
```
sudo apt install libopenslide0 libusb-1.0-0
```

Windows
--------------------------------

On Windows, OpenGL and OpenCL are usually installed when you install the graphics driver for your system. Make sure OpenCL.dll is located in your PATH environment variable.

The windows binaries are compiled using MSVC 2017/2019. Therefore you have to install the [Microsoft Visual C++ Redistributable 2015-2019 (64bit/x64)](https://aka.ms/vs/16/release/vc_redist.x64.exe).

Optional requirements
--------------------------------
* For TensorRT inference: CUDA 10.0, cuDNN 7.X and TensorRT 5.1.
* For TensorFlow CUDA inference: CUDA 10.0 + cuDNN 7.X
* For OpenVINO inference: OpenVINO 2019 R2