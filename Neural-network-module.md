The neural network module depends on a specific fork of Tensorflow. To enable this module set FAST_MODULE_NeuralNetwork in CMake, and reconfigure and compile. Tensorflow will then be downloaded, configured and built automatically when you build FAST. Note that Tensorflow is a big library and compiling it takes a long time, especially on Windows.

## Examples using the neural network module
* [Neural network segmentation](https://github.com/smistad/FAST/wiki/Example:-Neural-network-segmentation)

## Requirements
* On linux you will need to install [bazel](https://bazel.build), Google's build system. On windows it will use CMake as the rest of FAST.
* For GPU acceleration (linux and nvidia only atm), install both [CUDA toolkit](https://developer.nvidia.com/cuda-downloads) and [cuDNN](https://developer.nvidia.com/cudnn).

## Windows instructions

On windows you will probably get "compiler out of heap space" c1060 errors. To fix this you have to build with 64 bit toolset. Do this in the following manner:

Open cmd.exe and run:
```cmd
"C:/Program Files (x86)/Microsoft Visual Studio 14.0/VC/vcvarsall.bat" amd64
```

Then use the msbuild.exe to build the project from the commandline:
```powershell
msbuild.exe ALL_BUILD.vcxproj /p:Configuration=Release
```