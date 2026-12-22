
The unit tests of **mlutil.lib**, the Magic Lantern Utility Library, are in the "_util\win32\test_" directory of [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util). They use [Google Test](https://github.com/google/googletest) and run on 64-bit Windows 11. For the Linux platform, see [Linux Unit Tests](Linux-Unit-Tests).

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The tests are built into one program, _mlutilTest.exe_, which is linked with Google Test and the static library, _mlutil.lib_ (Release) or _mlutild.lib_ (Debug). The DLL builds of the library (_ReleaseDSO_ and _DebugDSO_) are not tested. There are three ctest tests:

* `mlutil-test` runs _mlutilTest.exe_, and with it every Google Test case. There are 87 cases in both a Release and a Debug build. One of them, `MlExpandFilenameTest.ExpansionDoesNotLeak`, needs the heap statistics of glibc and is always skipped on Windows.
* `logExample` and `logExampleRelease` run an example of the logging API, built with and without `MLE_DEBUG`, and check the messages that it writes.

These tests are written for Windows. Their sources are in "_util\win32\test\mlutiltest_":

| Test suite | Cases | Source | What it checks |
|------------|------:|--------|----------------|
| `MleWin32PathTest` | 8 | _testMleWin32Path.cxx_ | `MleWin32Path`: an empty path, drive and relative paths from Windows, cross platform paths, a drive path that is set again, a bad path that is refused, paths longer than 260 characters, and the system path |
| `LogFileTest` | 7 | _testLogFile.cxx_ | the `mlLogFile` functions: the descriptor (category, name and tag), opening and closing, one line for each message, appending to a file, cutting off a long message, making the directory, and failing without its parent directory |
| `MlGetoptTest` | 6 | _testMlGetopt.cxx_ | `getopt`, which the library supplies on Windows only: separate and combined options, option arguments, unknown options and missing arguments, and where the options end |
| `MleTemplateTest` | 5 | _testMleTemplate.cxx_ | the template processor: constants, callbacks, local bindings before global ones, a missing section or file, and closing a file that was read by name |
| `MlReadFileTest` | 5 | _testMlReadFile.cxx_ | `mlReadFile` and `mlReadLines`: binary and text mode, a file over the size limit, a missing file, and lines without their line ends |
| `MleDsoLoaderTest`, `MleDsoLoaderDeathTest` | 4 + 1 | _testMleDsoLoader.cxx_ | `MleDSOLoader` with small DLLs that the build makes in "_dso_" (_DsoPlainClass.dll_ and _DsoDebugClassd.dll_): a class in a DLL is loaded and initialized, a DLL with the postfix `d` is loaded in a Debug build only, a class that does not exist is not loaded, and names that are too long are refused |
| `MlAssertTest`, `MlAssertDeathTest` | 3 + 2 | _testMlAssert.cxx_ | the assertion macros: success writes nothing, a warning continues, a failed assert or error ends the program, and an exception is thrown |
| `MlItoaTest` | 3 | _testMlItoa.cxx_ | `mlItoa`: decimal numbers, other bases, and a bad base |

These tests hold for every platform. They are compiled from the Linux sources in "_util/linux/test/libmlutiltest_", so a change to one of them affects both platforms. "_compat\unistd.h_" supplies the POSIX functions that they use.

| Test suite | Cases | Source | What it checks |
|------------|------:|--------|----------------|
| `MleArrayTest` | 12 | _testMleArray.cxx_ | the `MleArray` template: its constructors, copying and assignment, resizing, an index that grows the array, and printing |
| `MlDebugTest` | 10 | _testMlDebug.cxx_ | the debug manager: simple, component and multiple categories, wildcards, comments, levels, the convenience macros, and first use from several threads |
| `MlExpandFilenameTest` | 6 | _testMlExpandFilename.cxx_ | `mlFilenameExpand`: plain and null names, environment variables, and `~` |
| `MlLogTest` | 6 | _testMlLog.cxx_ | the logging API: which messages the filter selects, the console and file output, one line of limited length for each message, and writing from several threads |
| `MlTraceTest` | 4 | _testMlTrace.cxx_ | the trace macros: informative, warning and error messages to a stream and to a file |
| `MlUniqueTest` | 4 | _testMlUnique.cxx_ | `mlUnique`: lists with and without duplicates, runs of duplicates, and elements of any size |
| `MlTimeTest` | 1 | _testMlTime.cxx_ | `mlGetUTC` gives the current time |

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| Visual Studio, with the _Desktop development with C++_ workload | 2022 or greater | building the library and the tests |
| CMake | 3.20 or greater | configuring the build, and ctest |
| Git and an internet connection | | CMake downloads Google Test 1.17.0 when it configures the build |
| **mlutil.lib** | Release or Debug | the library under test, installed in "_%MLE\_ROOT%\lib64\tools_" |

You do not need to install Google Test.

The environment variable **MLE_ROOT** names the directory where the library is installed. The build stops with an error if it cannot find _mlutil.lib_ or _mlutild.lib_ in "_%MLE_ROOT%\lib64\tools_". Build the library first, in the configuration that you want to test, with the [Windows Build Instructions](Windows-Build-Instructions). You can also build it in a _Developer PowerShell for VS 2022_, from the directory of the repository:
~~~~
> msbuild util\win32\build\msvc17\util.vcxproj /p:Configuration=Debug /p:Platform=x64
~~~~

The build installs the library and its header files into `MLE_ROOT`, over the ones that are there.

# Run the Tests Locally

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
> cmake -S util/win32/test -B build/mlutil-test -A x64
> cmake --build build/mlutil-test --config Debug --parallel 4
> ctest --test-dir build/mlutil-test -C Debug --output-on-failure
~~~~

Use `Release` in place of `Debug` for the Release library. Both can use the same build directory.

A successful run ends with:
~~~~
100% tests passed, 0 tests failed out of 3
~~~~

## Running a Subset of the Tests

ctest runs _mlutilTest.exe_ as one test. To run some of the cases, or to see each case in the output, run it from the build directory with a Google Test filter:
~~~~
> cd build\mlutil-test
> .\Debug\mlutilTest.exe --gtest_list_tests
> .\Debug\mlutilTest.exe --gtest_filter='MleDsoLoader*'
~~~~

The trace test writes its file ("_MlTraceTest.log_") in the current directory, so run it in a directory that you can clean up (ctest runs it in the build directory).

# Continuous Integration

The [Unit Tests (Windows 11)](https://github.com/magic-lantern-studio/mle-core-util/actions/workflows/unit-tests-windows-11.yml) workflow runs the tests after the [Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-core-util/actions/workflows/continuous-integration-windows-msvc17.yml) workflow succeeds on the master branch, for the same commit (it can also be started by hand). It downloads the libraries that the build made (the artifacts `mle-core-util-windows-Debug` and `mle-core-util-windows-Release`) into `MLE_ROOT`, builds the tests and runs ctest, as in [Using CMake](#using-cmake). See also [Continuous Integration](Continuous-Integration).

It tests both Debug and Release on two GitHub runners:

| Runner | System | How the x64 tests run |
|--------|--------|-----------------------|
| `windows-11-arm` | Windows 11 on Arm | emulated by Windows |
| `windows-2022` | Windows Server 2022 | natively |

The standard Windows 11 runners of GitHub are Arm only, so the tests also run natively on Windows Server 2022.
