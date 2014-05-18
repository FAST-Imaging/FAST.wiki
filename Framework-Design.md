This page contains a detailed description of the design of FAST.

Overall design
======================================

The framework will consist of six main layers as illustrated with colors in figure X.
The first bottom layer consist of the actual hardware, i.e. the CPUs and GPUs with all of its memory.
The second layer consist of drivers for this hardware and are provided by the hardware manufacturers.
Next is the library layer in turquoise which consist of several libraries that are needed in the framework.
The libraries in this layer consist of:
* OpenCL - Enables parallel programming of heterogeneous systems
* OpenGL - Enables cross-platform visualization
* OpenCL Utility Library - Ease the use of OpenCL
* GLEW - Ease the use of OpenGL
* Qt - Cross-platform GUI for visualization


The execution pipeline
======================================

Data organization on heterogeneous devices
======================================

Concurrent data streaming
======================================

Visualization
======================================
