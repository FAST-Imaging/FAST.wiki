After the framework has been compiled you can download the test data and run the unit and system tests to make sure the framework is working properly on your system.

Download and install test data
----------------------------------------------------------
To be able to run all the tests you must download the public test data from:

[http://www.idi.ntnu.no/~smistad/FAST_Test_Data.zip](http://www.idi.ntnu.no/~smistad/FAST_Test_Data.zip)

Extract the folder TestData into the FAST folder so that you have /somepath/FAST/TestData/.

Running the tests
-----------------------------------------------------------------------
The test framework used is called Catch and here are some examples of how to use it:

```bash
# Run all tests
./Tests/testFAST

# See a list of all tests available
./Tests/testFAST -l

# Run tests with a specific tag
./Tests/testFAST [SliceRenderer]
```