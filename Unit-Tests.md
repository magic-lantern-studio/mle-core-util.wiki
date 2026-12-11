The unit tests of **libmlutil**, the Magic Lantern Utility Library, are in the "_util/linux/test_" directory of [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util). They use [Google Test](https://github.com/google/googletest) and run on the Linux platform.

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using Makefile.tests](#using-makefiletests)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The tests are built into a shared library, _libmlutiltest_, which the test runner, _exampleProgram_, loads together with Google Test and _libmlutil_. The runner is a single ctest test, `libmlutil-test`, that runs every Google Test case. There are 41 cases in a Release build and 42 in a Debug build.

| Test suite | Cases | Source | What it checks |
|------------|------:|--------|----------------|
| `MleArrayTest` | 12 | _testMleArray.cxx_ | the `MleArray` template: an empty array, the sized, zero-sized and pointer constructors (the pointer constructor takes ownership), the copy constructor and assignment (of empty arrays and to itself), resizing that keeps the elements, an index at the size that grows the array, and `print` |
| `MlExpandFilenameTest` | 6 | _testMlExpandFilename.cxx_ | `mlExpandFilename`: a name with nothing to expand is copied, a null name gives an empty one, an environment variable is expanded, `~` is the home directory (a `~` of an unknown user is kept), and the expansion does not leak memory (measured with `mallinfo2`, so only on glibc 2.33 or later) |
| `MlDebugTest` | 5 | _testMlDebug.cxx_ | the debug manager: creating it, and the construction of simple, component and multiple component categories, and the convenience macros |
| `MlTraceTest` | 4 | _testMlTrace.cxx_ | the trace macros: informative, warning and error messages to a stream, and an informative message to a file |
| `LogFileTest` | 3 | _testLogFile.cxx_ | the `mlLogFile` functions: creating the descriptor (category, name and tag), opening a log file, and printing to it |
| `MlUniqueTest` | 4 | _testMlUnique.cxx_ | `mlUnique`: a list without duplicates is not changed, the first of each value is kept in order, many elements with runs of duplicates, and elements of any size |
| `MleDsoLoaderTest` | 5 | _testMleDsoLoader.cxx_ | `MleDSOLoader`: a class that does not exist is not loaded, class names, file names and directories that are too long are refused or not opened, and class names that fit are still looked for |
| `MleDsoLoaderLibraryTest` | 2 (Release), 3 (Debug) | _testMleDsoLoader.cxx_ | `MleDSOLoader` with small libraries that the build makes in "_dso_" (_DsoPlainClass_, _DsoDebugClass_ and _DsoLibDebugClass_): a library without the postfix `d` is loaded in both builds; a Debug library (with or without the `lib` prefix) is loaded in a Debug build; in a Release build, a Debug library is not loaded |

The Debug cases follow the Debug library: the tests are built for the library that they are linked with (_libmlutild_ in a Debug build, _libmlutil_ in a Release build), because the loader looks for the postfix `d` only in a Debug library.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| A C++17 compiler (GCC or Clang) and `make` | | building the tests (`build-essential` on Ubuntu) |
| CMake | 3.10 or greater | configuring the build, and ctest |
| Google Test | | the test framework (`libgtest-dev` on Ubuntu) |
| POSIX threads and `libdl` | | linked by the runner (part of the C library on Linux) |
| **libmlutil** | Release or Debug | the library under test, installed in "_$MLE\_ROOT/lib_" |

On Ubuntu, install the tools and Google Test with:
~~~~
$ sudo apt-get install build-essential cmake libgtest-dev
~~~~

If Google Test is not packaged for your system, or is in a place that CMake does not search, build it from source and add its install directory to `CMAKE_PREFIX_PATH`. See [Setting up Google Test](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform#setting-up-google-test).

The environment variable **MLE_ROOT** names the directory where _libmlutil_ is installed. If it is not set, the build uses "_/opt/MagicLantern_". The build stops with an error if it cannot find _libmlutil_ (or _libmlutild_) in "_$MLE_ROOT/lib_". Build and install it first, with the [CMake Build Instructions](CMake-Build-Instructions), in the build type that you want to test:
~~~~
$ cd $MLE_HOME/Core/util/linux
$ cmake -Hbuild -Bmlutil_debug -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cd mlutil_debug && make && make install
~~~~

# Run the Tests Locally

The tests are built in a build directory of their own. The build type of the tests chooses the library that they are linked with: a Release build is linked with _libmlutil_, and a Debug build with _libmlutild_ (each falls back on the other if its own is not installed).

## Using Makefile.tests

From "_$MLE_HOME/build/linux_", with the [Makefile.tests](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) of mle-core-env:
~~~~
$ make -f Makefile.tests libmlutil-test          # build, in Release and Debug
$ make -f Makefile.tests libmlutil-test_check    # build and run, in Release and Debug
$ make -f Makefile.tests libmlutil-test_clobber  # remove the build folders
~~~~

Use the `_release` and `_debug` variants of a target (`libmlutil-test_check_release`) to run only one of the builds. The build folders, "_mlutil-test\_release_" and "_mlutil-test\_debug_", are made in "_$MLE\_HOME/Core/util/linux_".

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
$ cmake -S util/linux/test -B build/libmlutil-test \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/libmlutil-test --parallel 4
$ ctest --test-dir build/libmlutil-test --output-on-failure
~~~~

Use `-DCMAKE_BUILD_TYPE=Release` for the Release libraries. The `-S` and `-B` options need CMake 3.13, and `ctest --test-dir` needs CMake 3.20 (in an older version, run `ctest` in the build directory). If Google Test is not installed in a standard place, add its directory to `CMAKE_PREFIX_PATH` (separate the directories with a semicolon).

A successful run ends with:
~~~~
100% tests passed, 0 tests failed out of 1
~~~~

## Running a Subset of the Tests

ctest runs the whole runner as one test. To run some of the cases, or to see each case in the output, run _exampleProgram_ from the build directory with a Google Test filter. The runner finds the small libraries that the loader tests load by the full path of the build directory, so it can run from any directory, but it must be able to find _libmlutil_:
~~~~
$ cd build/libmlutil-test
$ LD_LIBRARY_PATH=$MLE_ROOT/lib ./exampleProgram --gtest_list_tests
$ LD_LIBRARY_PATH=$MLE_ROOT/lib ./exampleProgram --gtest_filter='MleDsoLoader*'
~~~~

The trace test writes its file ("_MlTraceTest.log_") in the current directory, so run it in a directory that you can clean up (ctest runs it in the build directory).

# Continuous Integration

The [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-util/actions/workflows/unit-tests-ubuntu-24.04.yml) workflow runs the tests after the [Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-util/actions/workflows/continuous-integration-ubuntu-24.04.yml) workflow succeeds, for the same commit (it can also be started by hand). It installs `build-essential`, `cmake` and `libgtest-dev`, downloads the Debug _libmlutil_ that the build made (the artifact `mle-core-util-ubuntu-24.04-Debug`) into `MLE_ROOT`, builds the tests in Debug and runs ctest with `--output-on-failure --verbose`, as in [Using CMake](#using-cmake). See also [Continuous Integration](Continuous-Integration). The tests are not run on Windows.
