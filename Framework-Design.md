This page contains a detailed description of the design of FAST.

Overall design
------------------------------------

The framework will consist of six main layers as illustrated with colors in figure X.
The first bottom layer consist of the actual hardware, i.e. the CPUs and GPUs with all of its memory.
The second layer consist of drivers for this hardware and are provided by the hardware manufacturers.
Next is the library layer in turquoise which consist of several libraries that are needed in the framework.
The libraries in this layer consist of:

* OpenCL - Enables parallel programming of heterogeneous systems
* OpenCL Utility Library - Ease the use of OpenCL
* OpenGL - Enables cross-platform visualization
* GLEW - Ease the use of OpenGL
* Qt - Cross-platform GUI for visualization
* Boost - C++ utility library


Next is the core of the framework which enables all of the described features in the previous section.
The framework is split into several groups:

* Data objects - Objects for image (both static and dynamic) and tracking data which enables the synchronized processing of these data on a set of heterogeneous devices.
* Importers/Exporters - Data import and export adapters for different formats such as metaimage, raw, ITK and VTK.
* Streamers - Objects that enable streaming of data
* Algorithms - A set of commonly used algorithms.
* Visualization - A set of renderers such as surface, volume and slice renderers.
* Benchmarks - Mechanisms for measuring, assimilating and reporting the runtime of all operations in the framework.
* Tests - A set of tests for the framework which ensures that all parts of the framework are working properly.

Finally, on top is the application.
The framework may be both a 1) stand-alone application which enables benchmarking and tests of a heterogeneous system and 2) an external library/framework for another medical image computing application.


The execution pipeline
------------------------------------

FAST uses a demand-driven execution pipeline similar to what is used in ITK and VTK.
This entails that each processing step is first linked together to form a pipeline and that it does not execute until some object requests data through an update call on one of the processing objects. This can currently be done in two ways:
* Explicitly by calling the update method on a object in the pipeline.
* Implicitly with a visualization/renderer which will call update on its input data repeatedly several times per second given by its framerate.

Data organization on heterogeneous devices
------------------------------------

Concurrent data streaming
------------------------------------

Visualization
------------------------------------

One window can contain many views which may contain several renderers.
