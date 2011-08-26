The OCE testing suite is powered by CMake/CTest/CDash.

### How to I run the testsuite?
From the cmake-gui frontend, check OCE_TESTING, or alternatively:
cmake -DOCE_TESTING=1

then
<pre>$make</pre> as usual to build the project.
To run the tests, just enter:
<pre>$make test</pre>
You should get the following output:
<pre>
$ make test
Running tests...
Test project /Users/thomas/Devel/oce/cmake-build
      Start  1: BRepAlgoAPITestSuite.testCutBox
 1/17 Test  #1: BRepAlgoAPITestSuite.testCutBox ..............   Passed    0.05 sec
      Start  2: BRepAlgoAPITestSuite.testCutCylSphere
 2/17 Test  #2: BRepAlgoAPITestSuite.testCutCylSphere ........   Passed    0.04 sec
      Start  3: BRepGPropTestSuite.testComputeBoxVolume
 3/17 Test  #3: BRepGPropTestSuite.testComputeBoxVolume ......   Passed    0.02 sec
      Start  4: BRepGPropTestSuite.testComputeBoxSurface
 4/17 Test  #4: BRepGPropTestSuite.testComputeBoxSurface .....   Passed    0.02 sec
      Start  5: BRepGPropTestSuite.testComputeSphereVolume
 5/17 Test  #5: BRepGPropTestSuite.testComputeSphereVolume ...   Passed    0.02 sec
      Start  6: BRepOffsetAPITestSuite.testEvolvedShape
 6/17 Test  #6: BRepOffsetAPITestSuite.testEvolvedShape ......   Passed    0.04 sec
      Start  7: BRepPrimAPITestSuite.testCreateBox
 7/17 Test  #7: BRepPrimAPITestSuite.testCreateBox ...........   Passed    0.02 sec
      Start  8: BRepPrimAPITestSuite.testCreateFlatBox
 8/17 Test  #8: BRepPrimAPITestSuite.testCreateFlatBox .......   Passed    0.02 sec
      Start  9: BRepPrimAPITestSuite.testCreateSmallestBox
 9/17 Test  #9: BRepPrimAPITestSuite.testCreateSmallestBox ...   Passed    0.02 sec
      Start 10: gpTestSuite.testgp_PntConstruct
10/17 Test #10: gpTestSuite.testgp_PntConstruct ..............   Passed    0.01 sec
      Start 11: gpTestSuite.testgp_PntDistance
11/17 Test #11: gpTestSuite.testgp_PntDistance ...............   Passed    0.01 sec
      Start 12: gpTestSuite.testBuildThousandsPoints
12/17 Test #12: gpTestSuite.testBuildThousandsPoints .........   Passed    0.01 sec
      Start 13: TestSuite.testNullPointer
13/17 Test #13: TestSuite.testNullPointer ....................   Passed    0.00 sec
      Start 14: TestSuite.testFloatEq
14/17 Test #14: TestSuite.testFloatEq ........................   Passed    0.00 sec
      Start 15: TestSuite.testFloatNeq
15/17 Test #15: TestSuite.testFloatNeq .......................   Passed    0.01 sec
      Start 16: TestSuite.testBoolean
16/17 Test #16: TestSuite.testBoolean ........................   Passed    0.00 sec
      Start 17: TestSuite.testIntegerLighter
17/17 Test #17: TestSuite.testIntegerLighter .................   Passed    0.00 sec

100% tests passed, 0 tests failed out of 17

Total Test time (real) =   0.68 sec
</pre>
You can then check that all tests pass, or if any of the test fail.

### Code coverage
CTest provides a nice feature called 'code coverage'. It tells which lines or the OCE library were executed by the testing suite. It can then allows to figure out 'holes' in the testing suite, and new tests to develop in order to fill in blanks.
For that, just
<pre>$make ExperimentalCoverage</pre>

### Dynamic Analysis
The use of CTest with a dynamic code analyzer enables going deeper into the test results, and study memory usage: potential memory leks, memory leaks etc.
In order to us this feature, you must have either Valgrind [[http://valgrind.org/]] or (TODO: which other software?) installed. Then:
<pre>$make ExperimentalMemCheck</pre>
You should get an output like this:
<pre>

### Sharing reports
One of another useful CTest feature is that you can share your test results with other developers. This dashboard is managed by CDash. CDash is reponsible for gathering the tests/coverage/dynamic analysis results, formatting them, and upload them to a webserver so that they can be browsed.
The OCE team registered an free account of 
