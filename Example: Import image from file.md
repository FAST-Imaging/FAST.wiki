```C++
/**
 * Examples/DataImport/importImageFromFile.cpp
 *
 * If you edit this file, please also update the wiki.
 */
#include "ImageFileImporter.hpp"
#include "ImageRenderer.hpp"
#include "SimpleWindow.hpp"

using namespace fast;

int main() {
    // Import image from file using the ImageFileImporter
    ImageFileImporter::pointer importer = ImageFileImporter::New();
    importer->setFilename(std::string(FAST_TEST_DATA_DIR)+"/US-2D.jpg");

    // Renderer image
    ImageRenderer::pointer renderer = ImageRenderer::New();
    renderer->addInput(importer->getOutput());
    SimpleWindow::pointer window = SimpleWindow::New();
    window->addRenderer(renderer);
    window->setTimeout(5*1000); // automatically close window after 5 seconds
    window->runMainLoop();
}
```
