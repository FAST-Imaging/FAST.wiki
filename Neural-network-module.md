The neural network module depends on a specific fork of Tensorflow. To enable this module set FAST_MODULE_NeuralNetwork in CMake, and reconfigure and compile. Tensorflow will then be downloaded, configured and built automatically when you build FAST. Note that Tensorflow is a big library and compiling it takes a long time, especially on Windows. 

## Requirements
* On linux you will need to install [bazel](https://bazel.build), Google's build system. 
* For GPU acceleration (linux only atm), install both [CUDA toolkit](https://developer.nvidia.com/cuda-downloads) and [cuDNN](https://developer.nvidia.com/cudnn).

## Troubleshoot

If you get "compiler out of heap space" c1060 error on windows when compiling tensorflow; use the 64 bit toolset which can use more memory. Do this by running the vcvarsall.bat script with argument amd64:
```powershell
& 'C:/Program Files (x86)/Microsoft Visual Studio 14.0/VC/vcvarsall.bat' amd64
```
Then use the msbuild.exe to build the project:
```powershell
msbuild.exe ALL_BUILD.vcxproj /p:Configuration=Release
```

Or with visual studio IDE:
```powershell
set PreferredToolArchitecture=x64
sbm start "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\devenv.exe" FAST.sln
```