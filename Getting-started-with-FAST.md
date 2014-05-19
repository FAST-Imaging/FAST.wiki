Before getting started, make sure that you are able to build the framework on your operating system:
* [Linux (Ubuntu)](https://github.com/smistad/FAST/wiki/Linux-instructions)
* [Windows](https://github.com/smistad/FAST/wiki/Windows-instructions)
* [Mac OS X](https://github.com/smistad/FAST/wiki/Mac-instructions)

**Contents**
* [Importing data](#importing-data)
* [Execute an algorithm](#execute-an-algorithm)
* [Device manager](#device-manager)
* [Export data](#export-data)
* [Visualize data](#visualize-data)
* [A simple pipeline](#a-simple-pipeline)
* [Streaming data through a pipeline](#streaming-data-through-a-pipeline)
* [Extending FAST](#extending-fast)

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

Export data
--------------------------------

```C++
ImageExporter::pointer exporter = ImageExporter::New();
exporter->setFilename("image.jpg");
exporter->setInput(filteredImage);
exporter->update();
```

Visualize data
--------------------------------

Visualizing image data in FAST is done using renderer objects and these renderer objects have to be added to a window.
Here is an example of creating a ImageRenderer object (for rendering 2D images) and a SimpleWindow object:

```C++
ImageRenderer::pointer renderer = ImageRenderer::New();
renderer->setInput(filteredImage);

SimpleWindow::pointer window = SimpleWindow::New();
window->addRenderer(renderer);
window->runMainLoop();
```

The final call, runMainLoop will make the renderers draw their images in the window several times a second and also listen to any keyboard or mouse input.
Any code after the runMainLoop call will not execute until the window has been closed (which can be done by pressing Q or Escape).

A simple pipeline
--------------------------------
Below is a simple pipeline with three steps: Import data, filter data using Gaussian smoothing and finally visualize the filtered image.
Note that there are no explicit update calls here. 
The runMainLoop method will call update on the pipeline which will trigger the execution of the whole pipeline.
Also note that instead of creating separate image objects for each step, the output of the previous step is set as the input for the next step directly (filter->setInput(importer->getOutput())).

```C++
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
```


Streaming data through a pipeline
--------------------------------

Extending FAST
--------------------------------
* Create your own algorithm in FAST
* Create your own data importer in FAST
* Create your own data exporter in FAST
* Create your own renderer in FAST
