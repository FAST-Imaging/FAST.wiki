The neural network module depends on a specific fork of Caffe, which depends on the following libraries: 
* Google logging library (glog)
* Google protobuf
* Atlas

On Ubuntu you may install these libraries with the following packages:
```
sudo apt-get install libprotobuf-dev protobuf-compiler libgoogle-glog-dev libatlas-base-dev
```

In addition, Caffe also need ViennaCL. Caffe and ViennaCL are both git submodules of FAST and are thus downloaded and compiled automatically as part of FAST. If you are missing these submodules in the FAST/source directory, initialize and update the FAST repo submodules:
```
git submodule init
git submodule update
```