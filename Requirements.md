Make sure you have installed the following before using FAST. **Note that these requirements are for the releases, if you want to build FAST yourself, there are additional requirements.**

## Mandatory requirements

FAST requires two system libraries: OpenCL and OpenGL. These have to be downloaded and installed separately.
There are many implementations of these two libraries, usually you want to install the one distributed by the company that made the GPU on your machine. See below for more specific instructions.

### Linux

**AMD** 
Install the ROCm stack:

**NVIDIA**
Install CUDA

Also you need to install openslide:
```
sudo apt install libopenslide0
```

### Windows

On Windows, OpenGL and OpenCL are usually installed when you install the graphics driver for your system.
The windows binaries are compiled using MSVC 2017. Therefore you have to install the Microsoft Visual C++ Redistributable 2017 (64bit/x64).
Make sure OpenCL.dll is located in your PATH environment variable.

## Optional requirements
* For TensorRT inference: CUDA, cuDNN and TensorRT.
* For TensorFlow CUDA inference: CUDA + cuDNN
* For OpenVINO inference: OpenVINO