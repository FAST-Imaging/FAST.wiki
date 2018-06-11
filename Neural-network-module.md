The neural network module depends on a specific fork of Tensorflow. To enable this module set FAST_MODULE_NeuralNetwork in CMake, and reconfigure and compile. Tensorflow will then be downloaded, configured and built automatically when you build FAST. Note that Tensorflow is a big library and compiling it takes a long time, especially on Windows.

## Examples using the neural network module
* [Neural network segmentation](https://github.com/smistad/FAST/wiki/Example:-Neural-network-segmentation)

## Requirements
* On linux you will need to install [bazel](https://bazel.build), Google's build system. On windows it will use CMake as the rest of FAST.
* For GPU acceleration (linux and nvidia only atm), install both [CUDA toolkit](https://developer.nvidia.com/cuda-downloads) and [cuDNN](https://developer.nvidia.com/cudnn).