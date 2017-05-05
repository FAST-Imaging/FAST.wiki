The neural network module depends on a specific fork of Tensorflow. To enable this module set FAST_MODULE_NeuralNetwork in CMake, and reconfigure and compile. Tensorflow will then be downloaded, configured and built automatically when you build FAST. Note that Tensorflow is a big library and compiling it takes a long time, especially on Windows.

## Troubleshoot

If you get "compiler out of heap space" c1060 error on windows when compiling tensorflow; use the 64 bit version of MSBuild.exe. It can be found in C:/Program Files (x86)/MSBuild/14.0/Bin/**amd64**/.