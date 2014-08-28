**Install dependencies**

First, make sure you have all the tools necessary to download and compile the code:
```bash
sudo apt-get install cmake g++ git
```

Install OpenCL. This is done by downloading the latest display drivers and AMD APP SDK (if you have a AMD card) or CUDA Toolkit (if you have an NVIDIA card).

Next, install the other dependencies (these instructions are for Ubuntu 12.04):
```bash
# Install boost, note that the version number in the package names may be different on your system
sudo apt-get install libboost-system1.48-dev libboost-thread1.48-dev libboost-iostreams1.48-dev libboost-chrono1.48-dev

# Install Qt 4
sudo apt-get install libqt4-dev libqt4-opengl-dev

# Install GLEW (in newer versions the package might be called just libglew-dev)
sudo apt-get install libglew1.6-dev 

# Install ITK (Optional)
sudo apt-get install libinsighttoolkit3-dev

# Install VTK (Optional)
sudo apt-get install libvtk5-dev
```

**Compile**

```bash
git clone https://github.com/smistad/FAST.git
cd FAST
git submodule init
git submodule update
mkdir build
cd build
# Change ON to OFF if VTK and ITK interop is not desired
cmake ../source/ -DVTK_INTEROP=ON -DITK_INTEROP=ON 
make -j8
```

**Running the tests**

Next, you should run the tests to make sure the framework is working properly on your system. Instructions on how to do this can be found [here](https://github.com/smistad/FAST/wiki/Running-the-tests).

**Qt 5**

We will be changing from Qt version 4 to 5 soon.
If your linux distro has packages for qt 5 install those. For instance on ubuntu 14:
```bash
sudo apt-get install libqt5widgets5 libqt5opengl5-dev
```
If you have an older linux distro that doesn't have qt 5 packages download Qt manually from http://qt-project.org/downloads, install it and when you run cmake set CMAKE_PREFIX_PATH to where you installed Qt. For instance on my system it was like this:
```bash
mkdir build
cd build
cmake ../source/ -DCMAKE_PREFIX_PATH=/home/smistad/Qt/5.3/gcc_64/
```
You might get an error containing something like this: Qt5Gui_EGL_LIBRARY-NOTFOUND
To fix this error, install EGL and try again:
```bash
sudo apt-get install libegl1-mesa-dev
```
