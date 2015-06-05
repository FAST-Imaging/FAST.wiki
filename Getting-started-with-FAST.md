Before getting started, make sure that you are able to build the framework on your operating system:
* [Linux (Ubuntu)](http://github.com/smistad/FAST/wiki/Linux-instructions)
* [Windows](http://github.com/smistad/FAST/wiki/Windows-instructions)
* [Mac OS X](http://github.com/smistad/FAST/wiki/Mac-OS-X-instructions)

**Contents**
* [Importing data](#importing-data)
* [Execute an algorithm](#execute-an-algorithm)
* [Export data](#export-data)
* [Visualize data](#visualize-data)
* [Complete example of a simple pipeline](#complete-example-of-a-simple-pipeline)
* [Streaming data through a pipeline](#streaming-data-through-a-pipeline)
* [More examples](#more-examples)
* [Extending FAST](#extending-fast)

***

Importing data
--------------------------------

Image data is imported to FAST using importer objects. Below is an example of importing an image stored on disk as a metaimage (.mhd). The same method can be used to import images stored as png, jpg and bmp.

```C++
ImageFileImporter::pointer importer = ImageFileImporter::New();
importer->setFilename("path/image.mhd");
```
The first line creates a new ImageFileImporter object and a smart pointer (::pointer) to that object and the second line sets the filename of the file to open.
The image is not actually imported from disk to memory until the update method on the importer object is called.

Execute an algorithm
--------------------------------

The following example executes the Gaussian smoothing filter algorithm which blurs an image.
The algorithm has two parameters: standard deviation of the Gaussian and the mask size to use for the convolution.
In addition, the algorithm needs an input image.

```C++
GaussianSmoothingFilter::pointer filter = GaussianSmoothingFilter::New();
filter->setStandardDeviation(1.5);
filter->setMaskSize(3);
filter->setInputConnection(importer->getOutputPort());
```

Export data
--------------------------------

Image data in FAST can also be exported:

**Image (.jpg, .png etc)**
```C++
ImageExporter::pointer exporter = ImageExporter::New();
exporter->setFilename("image.jpg");
exporter->setInputConnection(filter->getOutputPort());
exporter->update();
```

**MetaImage (.mhd)**
```C++
MetaImageExporter::pointer exporter = MetaImageExporter::New();
exporter->setFilename("image.mhd");
exporter->setInputConnection(filter->getOutputPort());
exporter->update();
```

Visualize data
--------------------------------

Visualizing image data in FAST is done using renderer objects and these renderer objects have to be added to a view. The window object SimpleWindow has only one view. Renderers can be added to this view with the addRenderer method.
Here is an example of creating a ImageRenderer object (for rendering 2D images) and a SimpleWindow object:

```C++
ImageRenderer::pointer renderer = ImageRenderer::New();
renderer->addInputConnection(filter->getOutputPort());

SimpleWindow::pointer window = SimpleWindow::New();
window->addRenderer(renderer);
window->start();
```

The final call, start will make the renderers draw their images in the window several times a second and also listen to any keyboard or mouse input.
Any code after the start call will not execute until the window has been closed (which can be done by pressing Q or Escape).

Complete example of a simple pipeline
--------------------------------
Below is a complete example of a program with a simple pipeline with three steps: Import data, filter data using Gaussian smoothing and finally visualize the filtered image.
First, all the needed header files are included.
Next is the line which tells the program to use the namespace fast which all objects in FAST are created in.
Below that is the main method which sets up the pipeline.
Note that there are no explicit update calls here. 
The runMainLoop method will call update on the pipeline which will trigger the execution of the whole pipeline.
Also note that instead of creating separate image objects for each step, the output of the previous step is set as the input for the next step directly (filter->setInput(importer->getOutput())).

```C++
#include "FAST/Importers/ImageFileImporter.hpp"
#include "FAST/Algorithms/GaussianSmoothingFilter/GaussianSmoothingFilter.hpp"
#include "FAST/Visualization/ImageRenderer/ImageRenderer.hpp"
#include "FAST/Visualization/SimpleWindow.hpp"

using namespace fast;

int main() {
    // Import image
    ImageFileImporter::pointer importer = ImageFileImporter::New();
    importer->setFilename("someimage.jpg");

    // Filter the image
    GaussianSmoothingFilter::pointer filter = GaussianSmoothingFilter::New();
    filter->setStandardDeviation(1.5);
    filter->setInputConnection(importer->getOutputPort());

    // Render filtered image
    ImageRenderer::pointer renderer = ImageRenderer::New();
    renderer->setInputConnection(filter->getOutputPort());
    SimpleWindow::pointer window = SimpleWindow::New();
    window->addRenderer(renderer);
    window->start();
}
```

Streaming data through a pipeline
--------------------------------

FAST also supports executing a pipeline on streams of data.
Data streams in this context can be real-time images from an ultrasound probe or a series of images stored on disk.
Streams of images are created using Streamer objects which creates a DynamicData object which can be sent to algorithms and renderers.

In the example below, MetaImage images with the name image_0.mhd, image_1.mhd, image_2.mhd and so on will be streamed, then processed with the GaussianSmoothingFilter and visualized with the ImageRenderer.

```C++
// Set up streamer
ImageFileStreamer::pointer streamer = ImageFileStreamer::New();
streamer->setFilenameFormat("image_#.mhd");

// Filter the image
GaussianSmoothingFilter::pointer filter = GaussianSmoothingFilter::New();
filter->setStandardDeviation(1.5);
filter->setInputConnection(streamer->getOutputPort());

// Render filtered image
ImageRenderer::pointer renderer = ImageRenderer::New();
renderer->setInputConnection(filter->getOutputPort());
SimpleWindow::pointer window = SimpleWindow::New();
window->addRenderer(renderer);
window->start();
}
```
More examples
--------------------------------
More code examples can be found on the [examples page](http://github.com/smistad/FAST/wiki/Examples).

Extending FAST
--------------------------------
* [Create your own algorithm in FAST](http://github.com/smistad/FAST/wiki/Create-your-own-algorithm-in-FAST)
* [Create your own data importer in FAST](http://github.com/smistad/FAST/wiki/Create-your-own-data-importer-in-FAST)
* [Create your own data exporter in FAST](http://github.com/smistad/FAST/wiki/Create-your-own-data-exporter-in-FAST)
* [Create your own renderer in FAST](http://github.com/smistad/FAST/wiki/Create-your-own-renderer-in-FAST)
