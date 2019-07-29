Make sure you have installed the following before using FAST

## Mandatory requirements

FAST requires two system libraries: OpenCL and OpenGL. These have to be downloaded and installed separately.
There are many implementations of these two libraries, usually you want to install the one distributed by the company that made the GPU on your machine. See below for more specific instructions.

### Linux

**AMD** 
Install the ROCm stack:

**NVIDIA**
Install CUDA

* OpenSlide

**Windows**
These two libraries are usually installed when you install a graphics driver for your system (AMD, NVIDIA or Intel):
* OpenCL
* OpenGL

Make sure OpenCL.dll is located in your PATH environment variable.

## Optional requirements
* For TensorRT inference: CUDA, cuDNN and TensorRT.
* For TensorFlow CUDA inference: CUDA + cuDNN
* For OpenVINO inference: OpenVINO