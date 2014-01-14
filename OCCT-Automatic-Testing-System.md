OpenCASCADE released their automatic testing system both on their [git repository](http://git.dev.opencascade.org/gitweb/?p=occt.git) and in official releases.
But many input files come from their customers and are confidential, so they are not available.

### Running the testsuite
OpenCASCADE automatic testing system is based on tcl scripts launched in DRAWEXE.  Unlike [[OCE Testing Suite]], there is no need to compile tests, so there is no specific configuration option to build tests.
To run tests, check OCE_USE_TCL_TEST_FRAMEWORK from the cmake-gui frontend, then run:
<pre>$ make occt-tests</pre>

The OCE_USE_TCL_TEST_FRAMEWORK CMake option will generate two files in the build directory:
 * DrawLaunchTests.draw contains DRAWEXE commands to run all tests.  Normally it contains only the following two lines
<pre>
testgrid
return
</pre>

 * DrawLaunchTests.cmake is a CMake script which runs <pre>DRAWEXE -f DrawLaunchTests.draw</pre> after setting several environment variables to tell DRAWEXE where to find libraries and resource files.

When
<pre>$ make occt-tests</pre>
is executed, it runs
<pre>cmake -P DrawLaunchTests.cmake</pre>
so one can also directly type the latter command.

### Layout of tests
There are three levels of tests:
 1. Test case: a single script to test one function (for instance: `caf bugs A1`)
 2. Grid: a grid is a set of individual test cases, to test different inputs of a function (for instance: `caf bugs`)
 3. Group: a group is a set of grids, to test related features (for instance: `demo`)

### Analyzing results
Running testsuite will create in the build directory a directory named results_*branch name*_*date*, for instance `results_master_2014-01-12T2321`; the main report is stored in a file `summary.html`, which contains links to output logs and individual reports.

On Linux, output looks like:

|       | Status      | Description |
| ----: |:-----------:|:----- |
| 157   | BAD         | Known problem |
| 2     | FAILED      | Test failed (regression) |
| 1     | IMPROVEMENT | Possible improvement (expected problem not detected) |
| 4939  | OK          | Test passed OK |
| 11476 | SKIPPED     | Test skipped due to lack of data file |

<pre>
Failed:
  bugs fclasses	bug7287_5
  demo samples

Improvements:
  boolean bopfuse_simple ZP6
</pre>

In the report, there are links to detailed output, so that one can read the error message.  Here, bug7287_5 complains about memory leaks, and samples about missing bottle.tcl sample file.

### Debugging
By default, tests are run in parallel.  One can specify the number of parallel tasks by adding a `-parallel `*n* option to `testgrid` in `DrawLaunchTests.draw`; for instance to run tests sequentially, replace `testgrid` by `testgrid -parallel 1`.  This is the first thing to try in order to see if errors come from parallel execution.
It is also possible to edit `DrawLaunchTests.draw` to run all tests of a given group:
<pre>
testgrid bugs
</pre>
or all tests of a single grid:
<pre>
testgrid demo samples
</pre>

In order to run a single test, the command `testgrid` must be replaced by `test`:
<pre>
test bugs fclasses bug7287_5
</pre>
But test result is then only printed to console, no log file is written in the results directory. 

If you want to run several tests, you will have to specify the output directory, otherwise commands may write output into different build results.  The `-overwrite` flag is then mandatory, because by default tests are run only if output directory does not exist.  For instance, one can create a `DrawLaunchTests.draw` file containing:
<pre>
testgrid -outdir test_foo            -parallel 1 bugs caf
testgrid -outdir test_foo -overwrite -parallel 1 bugs fclasses
testgrid -outdir test_foo -overwrite -parallel 1 demo
</pre>