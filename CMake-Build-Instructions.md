The _**libmlutil**_ Magic Lantern Utility Library may now be built using CMake.

>[!Note]
> This is now the preferred way to build _libmlutil_. The autoconf process will soon be deprecated (TBD).

# Run CMake

To generate a build environment with UNIX Makefiles do the following:

~~~~~
cd $MLE_HOME/Core/mlert/linux
cmake -Hbuild -Bbuild_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**.