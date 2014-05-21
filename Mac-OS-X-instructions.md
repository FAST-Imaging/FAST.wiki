This is for Mac OS X Mavericks (10.9)

**Install dependencies**

Install brew (package manager for OS X, http://brew.sh) using:

```
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```

Then install boost and glew using brew:
```
brew install boost
brew install glew
```

Download and run the Qt 4 Mac installer from http://qt-project.org/downloads#qt-lib

Install cmake and Xcode.
Open Xcode once to make sure it is set up.
Run "xcode-select --install" in your terminal to install the command line tools.

**Download the code**
```
git clone https://github.com/smistad/FAST.git
cd FAST
git submodule init
git submodule update
```

**Compile**

Open CMake and set the source folder to where you put FAST. Press configure.
Most likely CMake will not be able to find boost so you will have to set the BOOST_ROOT path manually.
To find out where boost is installed type in the command "brew info boost" in the terminal.
The path on my system was /usr/local/Cellar/boost/1.53.0.
In CMake, choose add entry, set name to BOOST_ROOT, type to PATH and set value to the path to where boost is installed. Run configure again.

If Qt is not found either, set QT_QMAKE_EXECUTABLE to /Developer/Tools/Qt/qmake

Finally, find out where glew is installed by typing "brew info glew" then set the GLEW_INCLUDE_PATH and GLEW_LIBRARY. On my system they where set to /usr/local/Cellar/glew/1.9.0/include and /usr/local/Cellar/glew/1.9.0/lib/libGLEW.1.9.0.dylib respectively.

Finally press configure again and make sure there are no more errors, then press generate.

Now go the the build directory and type make.