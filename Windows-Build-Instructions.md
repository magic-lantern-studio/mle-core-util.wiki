The **mlutil.lib** Magic Lantern Utility Library may be built using Visual Studio 2022.

These instructions build the Core utility libraries for the Magic Lantern Studio SDK and tools.

# Dependencies

The following dependencies are required to build these libraries:

* [Environment Variables](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-using-Microsoft-Visual-Studio#environment-variables)

# Visual Studio Build Instructions

Use the **mlutil.sln** Visual Studio Solution

  * Visual Studio 2022 Solution&nbsp;: _"$MLE_HOME\Core\util\win32\build\msvc75\mleutil.sln"_
  * Visual Studio 2017 Solution&nbsp;: _"$MLE_HOME\Core\util\win32\build\msvc15\mleutil.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution&nbsp;: _"$MLE_HOME\Core\util\win32\build\msvc10\mleutil.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution&nbsp;: _"$MLE_HOME\Core\util\win32\build\msvc8\mleutil.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\util\win32\build\msvc6\MleUtil.dsw"_ (**Obsolete**) 

The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlutil.lib**_ | _"$MLE_ROOT\lib64\tools"_ | Magic Lantern Studio (Release) 
_**mlutild.lib**_ | _"$MLE_ROOT\lib64\tools"_ | Magic Lantern Studio (Debug)

# MSBuild Build Instructions

TBD