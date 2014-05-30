Before getting started, make sure that you are able to build the framework on your operating system:
* [Linux (Ubuntu)](http://github.com/smistad/FAST/wiki/Linux-instructions)
* [Windows](http://github.com/smistad/FAST/wiki/Windows-instructions)
* [Mac OS X](http://github.com/smistad/FAST/wiki/Mac-OS-X-instructions)

**Contents**
* [Importing data](#importing-data)
* [Execute an algorithm](#execute-an-algorithm)
* [Device manager](#device-manager)
* [Export data](#export-data)
* [Visualize data](#visualize-data)
* [Complete example of a simple pipeline](#complete-example-of-a-simple-pipeline)
* [Streaming data through a pipeline](#streaming-data-through-a-pipeline)
* [Extending FAST](#extending-fast)
* [Running the tests](https://github.com/smistad/FAST/wiki/Running-the-tests)

***

Importing data
--------------------------------

Image data is imported to FAST using importer objects.

Below is one example of importing an image stored as a metaimage (.mhd):

```C++
MetaImageImporter::pointer importer = MetaImageImporter::New();
importer->setFilename("xx");
Image::pointer image = importer->getOutput();
importer->update();
```
The first line creates a new MetaImageImporter object and a smart pointer (::pointer) to that object and the second line sets the filename of the file to open.
The third line retrieves a smart pointer to the image which the importer creates after being executed.
Finally, the last line importer->update() triggers the execution of the pipeline which in this case only consist of one import operation.

Below are examples of using the other importers in FAST.

**Image (.jpg, .png etc.)**
```C++
ImageImporter::pointer importer = ImageImporter::New();
importer->setFilename("xx");
Image::pointer image = importer->getOutput();
importer->update();
```

**VTK Image**
```C++
VTKImageImporter::pointer importer = VTKImageImporter::New();
importer->setInput(vtkImage);
Image::pointer image = importer->getOutput();
importer->update();
```
where the variable vtkImage is a VTK image.

**ITK Image**
```C++
ITKImageImporter<ImageType>::pointer importer = ITKImageImporter<ImageType>::New();
importer->setInput(itkImage);
Image::pointer image = importer->getOutput();
importer->update();
```


Execute an algorithm
--------------------------------

The following example executes the Gaussian smoothing filter algorithm which blurs an image.
The algorithm has two parameters: standard deviation of the Gaussian and the mask size to use for the convolution.
In addition, the algorithm needs an input image.

```C++
GaussianSmoothingFilter::pointer filter = GaussianSmoothingFilter::New();
filter->setStandardDeviation(1.5);
filter->setMaskSize(3);
filter->setInput(image);
Image::pointer filteredImage = filter->getOutput();
filter->update();
```

Device manager
--------------------------------
A device is a processor (CPU or GPU) and its memory on a given system.
All image data has to be stored on some device and all algorithms have to be executed on a device.
When no device is specified to the importers or algorithms, the device manager is used to request a default device.
The default device can also be changed.
This is done using the DeviceManager object which is a singleton like this:

```C++
// Get a GPU device and set it as the default device
DeviceManager& deviceManager = DeviceManager::getInstance();
deviceManager.setDefaultDevice(deviceManager.getOneGPUDevice());
```

Which device is to be used for a processing object in a pipeline can also be set explicitly like this:

```C++
DeviceManager& deviceManager = DeviceManager::getInstance();
ExecutionDevice::pointer device = deviceManager.getOneGPUDevice());

GaussianSmoothingFilter::pointer filter = GaussianSmoothingFilter::New();
filter->setDevice(device); // Specify the device which the filter should be executed on
filter->setInput(image);
Image::pointer filteredImage = filter->getOutput();
filter->update();
```

Export data
--------------------------------

Image data in FAST can also be exported:

**Image (.jpg, .png etc)**
```C++
ImageExporter::pointer exporter = ImageExporter::New();
exporter->setFilename("image.jpg");
exporter->setInput(image);
exporter->update();
```

**MetaImage (.mhd)**
```C++
MetaImageExporter::pointer exporter = MetaImageExporter::New();
exporter->setFilename("image.mhd");
exporter->setInput(image);
exporter->update();
```

**VTK**

```C++
vtkSmartPointer<VTKImageExporter> vtkExporter = VTKImageExporter::New();
vtkExporter->SetInput(image);
vtkSmartPointer<vtkImageData> vtkImage = vtkExporter->GetOutput();
vtkExporter->Update();
```

where the variable image is an Image::pointer from FAST.

**ITK**

TODO

Visualize data
--------------------------------

Visualizing image data in FAST is done using renderer objects and these renderer objects have to be added to a window.
Here is an example of creating a ImageRenderer object (for rendering 2D images) and a SimpleWindow object:

```C++
ImageRenderer::pointer renderer = ImageRenderer::New();
renderer->setInput(image);

SimpleWindow::pointer window = SimpleWindow::New();
window->addRenderer(renderer);
window->runMainLoop();
```

The final call, runMainLoop will make the renderers draw their images in the window several times a second and also listen to any keyboard or mouse input.
Any code after the runMainLoop call will not execute until the window has been closed (which can be done by pressing Q or Escape).


Below are examples of using the other renderers in FAST.

**SliceRenderer**

This object renders an orthogonal slice of 3D image. 
Which plane and which slice to renderer get be set with the methods setSlicePlane() and setSliceToRender().

```C++
SliceRenderer::pointer renderer = SliceRenderer::New();
renderer->setInput(image);
renderer->setSlicePlane(PLANE_Z);
renderer->setSliceToRender(20);

SimpleWindow::pointer window = SimpleWindow::New();
window->addRenderer(renderer);
window->runMainLoop();
```

**SurfaceRenderer**

The SurfaceRenderer performs the marching cubes algorithm to create a surface of objects in a 3D image.
This is done using a threshold value which can be set through the setThreshold() method.
Any voxels which has an intensity value below the threshold is considered to be inside the object and voxels with intensity above is considered to be outside.
A surface is then created between voxels which are inside and outside of the object.

```C++
SurfaceRenderer::pointer renderer = SurfaceRenderer::New();
renderer->setInput(image);
renderer->setThreshold(50);

SimpleWindow::pointer window = SimpleWindow::New();
window->addRenderer(renderer);
window->runMainLoop();
```

**VolumeRenderer**

TODO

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
#include "ImageImporter.hpp"
#include "GaussianSmoothingFilter.hpp"
#include "ImageRenderer.hpp"
#include "SimpleWindow.hpp"

using namespace fast;

int main() {
    // Import image
    ImageImporter::pointer importer = ImageImporter::New();
    importer->setFilename("someimage.jpg");

    // Filter the image
    GaussianSmoothingFilter::pointer filter = GaussianSmoothingFilter::New();
    filter->setStandardDeviation(1.5);
    filter->setInput(importer->getOutput());

    // Render filtered image
    ImageRenderer::pointer renderer = ImageRenderer::New();
    renderer->setInput(filter->getOutput());
    SimpleWindow::pointer window = SimpleWindow::New();
    window->addRenderer(renderer);
    window->runMainLoop();
}
```

Streaming data through a pipeline
--------------------------------

FAST also supports executing a pipeline on streams of data.
Data streams in this context can be real-time images from an ultrasound probe or a series of images stored on disk.
Streams of images are created using Streamer objects which creates a DynamicImage object which can be sent to algorithms and renderers.

In the example below, MetaImage images with the name image_0.mhd, image_1.mhd, image_2.mhd and so on will be streamed to the default device, then processed with the GaussianSmoothingFilter and visualized with the ImageRenderer.
```C++
// Set up streamer
MetaImageStreamer::pointer streamer = MetaImageImporter::New();
streamer->setFilenameFormat("image_#.mhd");
DynamicImage dynamicImage = streamer->getOutput();

// Filter the image
GaussianSmoothingFilter::pointer filter = GaussianSmoothingFilter::New();
filter->setStandardDeviation(1.5);
filter->setInput(dynamicImage);

// Render filtered image
ImageRenderer::pointer renderer = ImageRenderer::New();
renderer->setInput(filter->getOutput());
SimpleWindow::pointer window = SimpleWindow::New();
window->addRenderer(renderer);
window->runMainLoop();
}
```

Extending FAST
--------------------------------
* [Create your own algorithm in FAST](http://github.com/smistad/FAST/wiki/Create-your-own-algorithm-in-FAST)
* [Create your own data importer in FAST](http://github.com/smistad/FAST/wiki/Create-your-own-data-importer-in-FAST)
* [Create your own data exporter in FAST](http://github.com/smistad/FAST/wiki/Create-your-own-data-exporter-in-FAST)
* [Create your own renderer in FAST](http://github.com/smistad/FAST/wiki/Create-your-own-renderer-in-FAST)
