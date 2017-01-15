**The build instructions for Mac has not been updated for the current version of FAST, but will be updated soon.**

***

This has been tested on Mac OS X Mavericks (10.9)

**Install dependencies**

First, install brew, which is a package manager for OS X (http://brew.sh) using:

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Then, run brew doctor and install boost, GLEW and Eigen:
```
brew doctor
brew install boost
brew install glew
brew install eigen
brew install homebrew/dupes/zlib # Optional, for compressing/decompressing raw files
```

Download and run the Qt 5 Mac installer from [http://qt-project.org/downloads#qt-lib](http://qt-project.org/downloads#qt-lib)

Download and install CMake from [http://www.cmake.org/cmake/resources/software.html](http://www.cmake.org/cmake/resources/software.html).

Download and install Xcode from the App store.
Open Xcode once to make sure it is set up.
Then run the following command in your terminal to install the command line tools:
```
xcode-select --install
```

**Download the code**
```
git clone https://github.com/smistad/FAST.git
cd FAST
git submodule init
git submodule update
# Create a build directory
mkdir build
```

**Compile**

Open CMake and set the source folder to where you put FAST and the build folder to the build folder that was created inside the FAST folder. Press configure.

Most likely CMake will not be able to find boost so you will have to set the BOOST_ROOT path manually.
To find out where boost is installed type in the command "brew info boost" in the terminal.
The path on my system was /usr/local/Cellar/boost/1.53.0.
In CMake, choose add entry, set name to BOOST_ROOT, type to PATH and set value to the path to where boost is installed. Run configure again.

Next, find out where glew is installed by typing "brew info glew" then set the GLEW_INCLUDE_PATH and GLEW_LIBRARY. On my system they where set to /usr/local/Cellar/glew/1.9.0/include and /usr/local/Cellar/glew/1.9.0/lib/libGLEW.1.9.0.dylib respectively.

If Qt is not found, set the CMAKE_PREFIX_PATH to build directory of Qt. For example: /Users/fast/Qt/5.3/clang_64/

Finally, press configure again and make sure there are no more errors, then press generate.

Now go to the build directory and compile the code:
```
cd build
make -j8
```

**Optional: Install and use VTK and ITK with FAST**

Use brew to install ITK and VTK:
```
brew install homebrew/install/insighttoolkit
```

Configure cmake with FAST_VTK_INTEROP and FAST_ITK_INTEROP ON and compile.

**Running the tests**

Next, you should run the tests to make sure the framework is working properly on your system. Instructions on how to do this can be found [here](https://github.com/smistad/FAST/wiki/Running-the-tests).