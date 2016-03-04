FAST has also support for Python. The Python wrapper is generated using [SWIG](http://swig.org/) and a set of interface files (.i) found throughout the repository. In order to expose a specific FAST class in the Python wrappers, you need to create an interface file. Instructions on how to do this can be found [below](#writing-interface-files).

Building the Python wrappers
-------------------------------
To build the Python wrappers you will need to install SWIG on your system. For Ubuntu linux you can install the swig3.0 package:
```bash
sudo apt-get install swig3.0
```

For Windows you should download SWIG binaries from the [SWIG homepage](http://www.swig.org/download.html).

CMake will try to automatically find SWIG on your system, and if it's found it will build the Python wrappers automatically. If CMake can't find SWIG after you installed it, set the SWIG_EXECUTABLE variable manually. On Ubuntu the executable is installed at /usr/bin/swig3.0

Using the Python wrappers
-------------------------------
After building the Python wrappers, a _fast.so library file and a fast.py Python file will appear in the build directory. These two files constitutes the Python wrappers for FAST. In order to use the wrappers you may start the Python interpreter in this folder and type "import fast" to start. Since all FAST objects are encapsulated in smart pointers you need to create each object using the static New method:
```Python
import fast
importer = fast.ImageFileImporter.New()
importer.setFilename("somefile.png")
```

Writing interface files
-------------------------------

