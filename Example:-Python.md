The semantics of the python bindings are very similar to C++. Below is an example of how to import an image and display it in a window.

```Python
import fast
importer = fast.ImageFileImporter.New()
importer.setFilename('image.png')

renderer = fast.ImageRenderer.New()
renderer.setInputConnection(importer.getOutputPort())

window = fast.SimpleWindow.New()
window.addRenderer(renderer)
window.start()
```