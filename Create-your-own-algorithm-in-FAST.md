This page is a tutorial on how to create your own algorithm in FAST. 

The algorithm to be created is very simple, it will double the value of every pixel/voxel in an image and thus we call it DoubleFilter.

First off, we have to define the DoubleFilter class. All algorithms has to extend the ProcessObject class and thus implement a method called execute. This method is used to execute the algorithm and is called when the pipeline is updated. See the [framework design page](https://github.com/smistad/FAST/wiki/Framework-Design#the-execution-pipeline) for details on how the execution pipeline works.

In a file called DoubleFilter.hpp, write the following:
```C++
#ifndef DOUBLEFILTER_HPP
#define DOUBLEFILTER_HPP

#include "ProcessObject.hpp"
#include "Image.hpp"

namespace fast {

class DoubleFilter : public ProcessObject {
    FAST_OBJECT(DoubleFilter)
    public:
        void setInput(Image::pointer image);
        void setDevice(ExecutionDevice::pointer device);
        Image::pointer getOutput();
    private:
        // Constructor
        DoubleFilter();

        // This method will execute the algorithm
        void execute();

        // This is a pointer to the image which will be the input
        Image::pointer mInput;

        // This is a pointer to the image which will be the output
        // Note that we here need both a WeakPointer and a regular pointer (::pointer)
        WeakPointer<Image> mOutput;
        Image::pointer mOutputTemp;

        // This is the device to execute the algorithm on
        ExecutionDevice::pointer mDevice;
};

}; // namespace fast

#endif // DOUBLEFILTER_HPP
```

And here is the implementation of the class (DoubleFilter.cpp):
```C++
#include "DoubleFilter.hpp"
#include "DeviceManager.hpp"

using namespace fast;

DoubleFilter::DoubleFilter() {
    // Get the default computation device from the DeviceManager
    mDevice = DeviceManager::getInstance().getDefaultComputationDevice();

    // Create output data
    mOutputTemp = Image::New();
    mOutput = mOutputTemp;
}

void DoubleFilter::setInput(Image::pointer image) {
    mInput = image;

    // Because a parameter now has changed we mark the object as modified
    mIsModified = true;
}

void DoubleFilter::setDevice(ExecutionDevice::pointer device) {
    mDevice = device;

    // Because a parameter now has changed we mark the object as modified
    mIsModified = true;
}

Image::pointer DoubleFilter::getOutput() {
    // If output has not been returned yet, create a smart pointer and return it
    if(mOutputTemp.isValid()) {
        mOutputTemp->setParent(mPtr.lock());

        Image::pointer newSmartPtr;
        newSmartPtr.swap(mOutputTemp);

        return newSmartPtr;
    } else {
        return mOutput.lock();
    }
}

void DoubleFilter::execute() {

}
```