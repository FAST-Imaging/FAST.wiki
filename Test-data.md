To be able to run all the tests and examples you must download the public test.
You can either:
* Do this manually: Download from [http://www.idi.ntnu.no/~smistad/FAST_Test_Data.zip](http://www.idi.ntnu.no/~smistad/FAST_Test_Data.zip) and unzip this folder in the FAST base root folder, FAST should then find the data automatically.
* Or you can download it using the downloadTestData executable in the bin folder.
* Or, if you are using the pyFAST python package you can download the test data using the following python code:
```python
import fast
fast.downloadTestDataIfNotExists()
```

[Instructions on how to run the tests in FAST](https://github.com/smistad/FAST/wiki/Running-the-tests)

(Do not delete this wiki page as it is linked to from other external sources.)