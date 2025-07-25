Two installer projects are available for generating MSI packages for the Windows platform.

* **mlutil_package**: MSI package containing Release artifacts and header files
* **mlutil_debug_package**: MSI package containing Debug artifacts and header files

These projects are included in the mlutil Visual Studio 2022 _Solution_.

# Build mlutil Release Package

>[!Note]
> Make sure to build the mlutil library first, using the **Release** configuration target. Otherwise, the package builder will
> fail since it won't be able to find the build artifacts.

Build the Release package by right-clicking on the _mlutil_package_ Visual Studio 2022 project and selecting **Build**.

The Release **mlutil_package.msi** file will be found in the _%MLE_ROOT%\Core\util\win32\build\msvc17\mlutil_package\Release_ directory.

## Install mlutil Release

To install the _mlutil.lib_ library, use a **cmd.exe** shell and execute the following:

~~~~~
cd %MLE_HOME%\Core\util\win32\build\msvc17\mlutil_package\Release
msiexec /a "mlutil_package.msi" /qb TARGETDIR="C:\Users\marks\tmp"
~~~~~

This will install the mlutil library and header files in the TARGETDIR.

# Build mlutil Debug Package

>[!Note]
> Make sure to build the mlutild library first, using the **Debug** configuration target. Otherwise, the package builder will
> fail since it won't be able to find the build artifacts.

Build the Debug package by right-clicking on the _mlutil_debug_package_ Visual Studio 2022 project and selecting **Build**.

The Debug **mlutil_debug_package.msi** file will be found in the _%MLE_ROOT%\Core\util\win32\build\msvc17\mlutil_debug_package\Debug_ directory.

## Install mlutil Debug

To install the _mlutild.lib_ library, use a **cmd.exe** shell and execute the following:

~~~~~
cd %MLE_HOME%\Core\util\win32\build\msvc17\mlutil_debug_package\Debug
msiexec /a "mlutil_debug_package.msi" /qb TARGETDIR="C:\Users\marks\tmp"
~~~~~

This will install the mlutild library and header files in the TARGETDIR.
