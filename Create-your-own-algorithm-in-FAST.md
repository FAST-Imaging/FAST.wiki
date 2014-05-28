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

    // Add input as a parent to the DoubleFilter
    addParent(mInput);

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

/*
 * This function performs the filter serially on the Host using plain old C++.
 * It is templated so that it can support images of different data types.
 */
template<class T>
void executeAlgorithmOnHost(Image::pointer input, Image::pointer output) {
    ImageAccess inputAccess = input->getImageAccess(ACCESS_READ);
    ImageAccess outputAccess = output->getImageAccess(ACCESS_READ_WRITE);

    T * inputData = (T*)inputAccess.get();
    T * outputData = (T*)outputAccess.get();

    unsigned int nrOfElements = input->getWidth()*input->getHeight()*input->getDepth()*input->getNrOfComponents();
    for(unsigned int i = 0; i < nrOfElements; i++) {
        outputData[i] = 2.0*inputData[i];
    }
}

void DoubleFilter::execute() {
    if(!mInput.isValid()) {
        throw Exception("No input supplied to GaussianSmoothingFilter");
    }
    if(!mOutput.lock().isValid()) {
        // output object is no longer valid, do nothing
        return;
    }

    Image::pointer input = mInput;
    Image::pointer output = mOutput;
    // Initialize output image
    if(input->getDimensions() == 2) {
        output->create2DImage(input->getWidth(),
            input->getHeight(),
            input->getDataType(),
            input->getNrOfComponents(),
            mDevice);
    } else {
         output->create3DImage(input->getWidth(),
            input->getHeight(),
            input->getDepth(),
            input->getDataType(),
            input->getNrOfComponents(),
            mDevice);
    }

    if(mDevice->isHost()) {
        // Execution device is Host, use the executeAlgorithmOnHost function with the given data type
        switch(input->getDataType()) {
            // This macro creates a case statement for each data type and sets FAST_TYPE to the correct C++ data type
            fastSwitchTypeMacro(executeAlgorithmOnHost<FAST_TYPE>(input, output));
        }
    } else {
        // Execution device is an OpenCL device
        OpenCLDevice::pointer device = boost::static_pointer_cast<OpenCLDevice>(mDevice);

        // Set build options based on the data type of the data
        std::string buildOptions = "";
        switch(input->getDataType()) {
        case TYPE_FLOAT:
            buildOptions = "-DTYPE=float";
            break;
        case TYPE_INT8:
            buildOptions = "-DTYPE=char";
            break;
        case TYPE_UINT8:
            buildOptions = "-DTYPE=uchar";
            break;
        case TYPE_INT16:
            buildOptions = "-DTYPE=short";
            break;
        case TYPE_UINT16:
            buildOptions = "-DTYPE=ushort";
            break;
        }

        // Compile the code
        int programNr = device->createProgramFromSource(std::string(FAST_ROOT_DIR) + "Tests/Algorithms/DoubleFilter.cl", buildOptions);
        cl::Kernel kernel = cl::Kernel(device->getProgram(programNr), "doubleFilter");

        // Get global size for the kernel
        cl::NDRange globalSize(input->getWidth()*input->getHeight()*input->getDepth()*input->getNrOfComponents());

        // Set the arguments for the kernel
        OpenCLBufferAccess inputAccess = input->getOpenCLBufferAccess(ACCESS_READ, device);
        OpenCLBufferAccess outputAccess = output->getOpenCLBufferAccess(ACCESS_READ_WRITE, device);
        kernel.setArg(0, *inputAccess.get());
        kernel.setArg(1, *outputAccess.get());

        // Execute the kernel
        device->getCommandQueue().enqueueNDRangeKernel(
                kernel,
                cl::NullRange,
                globalSize,
                cl::NullRange
        );
    }

    // Update timestamp of the output data
    output->updateModifiedTimestamp();
}
```

And the OpenCL code for the filter (DoubleFilter.cl):
```C
__kernel void doubleFilter(
        __global TYPE * input,
        __global TYPE * output
        ) {
    output[get_global_id(0)] = input[get_global_id(0)]*2;
}
```

Extending the filter to also handle dynamic image data
--------------------------------------------------------
TODO