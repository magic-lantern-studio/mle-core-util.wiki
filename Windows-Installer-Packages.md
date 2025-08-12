Three installer projects are available for generating MSI packages for the Windows platform.

* **mlutil_wix_package**: WIX project used to build MSI packages for Release and Debug build artifacts
* **mlutil_package** (Deprecated): Setup project used to build MSI package containing Release artifacts and header files
* **mlutil_debug_package** (Deprecated): Setup project used to build MSI package containing Debug artifacts and header files

These projects are included in the _mlutil_ Visual Studio 2022 _Solution_.

# WIX Project for MSI Packages

This is now the preferred way to build the MSI packages for the mlutil libraries.

## Build mlutil Release Package

Select the **Release** configuration in Visual Studio 2022 mlutil Solution. Build the package by right-clicking on the _mlutil_wix_package_ Visual Studio 2022 project and selecting **Build**. The mlutil Release library will be built and the artifacts will be placed into the MSI package.

The Release **mlutil_wix_package.msi** file will be found in the _%MLE_HOME%\Core\util\win32\build\msvc17\mlutil_wix_package\bin\x64\Release\en-US_ directory.

### Install mlutil Release Package

To install the mlutil SDK, use

~~~~~
msiexec /i "mlutil_package.msi" /qb INSTALLFOLDER="C:\Users\marks\tmp"
~~~~~

This will place the library and header files in the _C:\Users\marks\tmp\MagicLantern_ directory.

## Build mlutild Debug Package

Select the **Debug** configuration in Visual Studio 2022 mlutil Solution. Build the package by right-clicking on the _mlutil_wix_package_ Visual Studio 2022 project and selecting **Build**. The mlutild Debug library will be built and the artifacts will be placed into the MSI package.

The Debug **mlutil_wix_package.msi** file will be found in the _%MLE_HOME%\Core\util\win32\build\msvc17\mlutil_wix_package\bin\x64\Release\en-US_ directory.

### Install mlutild Debug Package

To install the mlutild SDK, use

~~~~~
msiexec /i "mlutil_package.msi" /qb INSTALLFOLDER="C:\Users\marks\tmp"
~~~~~

This will place the library and header files in the _C:\Users\marks\tmp\MagicLantern_ directory.

# Setup Projects for MSI Packages (Deprecated)

## Build mlutil Release Package (Deprecated)

>[!Note]
> Make sure to build the mlutil library first, using the **Release** configuration target. Otherwise, the package builder will
> fail since it won't be able to find the build artifacts.

Build the Release package by right-clicking on the _mlutil_package_ Visual Studio 2022 project and selecting **Build**.

The Release **mlutil_package.msi** file will be found in the _%MLE_HOME%\Core\util\win32\build\msvc17\mlutil_package\Release_ directory.

### Install mlutil Release Package

To install the _mlutil.lib_ library, use a **cmd.exe** shell and execute the following:

~~~~~
cd %MLE_HOME%\Core\util\win32\build\msvc17\mlutil_package\Release
msiexec /a "mlutil_package.msi" /qb TARGETDIR="C:\Users\marks\tmp"
~~~~~

This will install the mlutil library and header files in the TARGETDIR.

## Build mlutil Debug Package (Deprecated)

>[!Note]
> Make sure to build the mlutild library first, using the **Debug** configuration target. Otherwise, the package builder will
> fail since it won't be able to find the build artifacts.

Build the Debug package by right-clicking on the _mlutil_debug_package_ Visual Studio 2022 project and selecting **Build**.

The Debug **mlutil_debug_package.msi** file will be found in the _%MLE_HOME%\Core\util\win32\build\msvc17\mlutil_debug_package\Debug_ directory.

### Install mlutil Debug

To install the _mlutild.lib_ library, use a **cmd.exe** shell and execute the following:

~~~~~
cd %MLE_HOME%\Core\util\win32\build\msvc17\mlutil_debug_package\Debug
msiexec /a "mlutil_debug_package.msi" /qb TARGETDIR="C:\Users\marks\tmp"
~~~~~

This will install the mlutild library and header files in the TARGETDIR.
