This page is compact list of concepts and glossary used in FAST.

* **Process object** - A pipeline object (PO) which performs processing on zero or more input data and generates zero or more output data.
* **Pipeline** - A set of process objects connected together to form an execution graph.
* **Renderer** - A process object which draws the input data on screen using OpenGL shaders
* **Importer** - A process object which imports some data, for instance reading an image from disk. Usually have zero input ports, and one output port.
* **Exporter** - A process object which exports some data, for instance storing an image to disk. Usually have one input port, and zero output ports.
* **Streamer** - A special process object which inherits from Streamer, and generates data asynchronously. This can for instance be streaming data from an ultrasound scanner in real-time or from disk.
* **View** - An object that represents a scene/viewport. It has a list of renderers, which it calls upon to draw its scene sequentially in order.
* **Text pipeline** - A pipeline defined in a text file, uses the extension .fpl (fast pipeline). It can be executed with the runPipeline executable.
* **Output port** - A process object may have 0 or more output ports which provides data when executed. Identified by an unsigned integer starting at 0.