FAST has a system for defining pipelines using simple text files. This enables you to create processing and visualization pipelines without programming and compiling, making it very easy to test pipelines with different parameters and input data.

## Running pipelines

### From the command line
To run a pipeline use the executable **runPipeline** in FAST like this:
```bash
./runPipeline /path/to/pipeline.fpl [parameters]
```
### From a program
Here is a minimal example of how you can run a text defined pipeline with a window:
```C++
Pipeline pipeline("/path/to/pipeline.fpl");
pipeline.parsePipeline();

auto window = MultiViewWindow::New();
for(auto&& view : pipeline.getViews())
    window->addViews(view);

window->start();
```

## Text Pipeline Syntax
The FAST text pipeline syntax aims to be simple and is without symbols such as :, (), [] and {} to simplify writing and readability. 
To start off here is a very simple pipeline which only reads an image from a file and then renders it on screen:
<pre>
<b>PipelineName</b> "Simple image pipeline"
<b>PipelineDescription</b> "Import a single image from disk and visualize it on screen"

<b>ProcessObject</b> importer ImageFileImporter
<i>Attribute</i> filename /path/to/some/image.png

<b>Renderer</b> renderer ImageRenderer
<i>Input</i> 0 importer 0

<b>View</b> view renderer
<i>Attribute</i> 2Dmode true
</pre>

Here is a more complex pipeline with multiple process objects, renderers and views:
<pre>
<b>PipelineName</b> "Non Local Means"
<b>PipelineDescription</b> "Non Local Means speckle filtering with colormap and reject"

<i># Processing chain</i>
<b>ProcessObject</b> streamer ImageFileStreamer
<i>Attribute</i> fileformat /path/to/some/sequence/data/frame_#.mhd

<b>ProcessObject</b> filter NonLocalMeans
<i>Attribute</i> block-size 3
<i>Attribute</i> search-size 11
<i>Attribute</i> smoothing 0.15
<i>Input</i> 0 streamer 0

<b>ProcessObject</b> enhance UltrasoundImageEnhancement
<i>Attribute</i> reject 25
<i>Input</i> 0 filter 0

<i># Renderers</i>
<b>Renderer</b> renderer ImageRenderer
<i>Input</i> 0 enhance 0

<b>Renderer</b> renderer2 ImageRenderer
<i>Input</i> 0 streamer 0

<i># Define views</i>
<b>View</b> view renderer
<i>Attribute</i> 2Dmode true
<i>Attribute</i> background-color black

<b>View</b> view2 renderer2
<i>Attribute</i> 2Dmode true
<i>Attribute</i> background-color black
</pre>