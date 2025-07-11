Two installer projects are available for generating MSI packages for the Windows platform.

* **mlutil_package**: MSI package containing Release artifacts and header files
* **mlutil_debug_package**: MSI package containing Debug artifacts and header files

These projects are included in the mlutil Visual Studio 2022 Solution.

# Build mlutil Release Package

Build the Release package by right-clicking on the _mlutil_package_ Visual Studio 2022 project and selecting **Build**.

The Release **mlutil_package.msi** file will be found in the _util/win32/build/msvc17/mlutil_package/Release_ directory.

# Build mlutil Debug Package

Build the Debug package by right-clicking on the _mlutil_debug_package_ Visual Studio 2022 project and selecting **Build**.

The Debug **mlutil_debug_package.msi** file will be found in the _util/win32/build/msvc17/mlutil_debug_package/Debug_ directory.