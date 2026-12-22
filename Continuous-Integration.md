[GitHub Actions](https://github.com/magic-lantern-studio/mle-core-util/actions) performs continuous integration for the **mle-core-util** project. The workflows are in the "_.github/workflows_" directory of the repository.

| Workflow | Runs on | When | What it does |
|----------|---------|------|--------------|
| [Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-util/actions/workflows/continuous-integration-ubuntu-24.04.yml) | Ubuntu 24.04 | a push to master, and every pull request | builds _libmlutil_ in Release and Debug, without and with the log4cxx backend |
| [Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-core-util/actions/workflows/continuous-integration-windows-msvc17.yml) | Windows Server 2022 | a push to master, and every pull request | builds _mlutil.lib_ in Release and Debug, and the Release DLL |
| [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-util/actions/workflows/unit-tests-ubuntu-24.04.yml) | Ubuntu 24.04 | after the Ubuntu build of master succeeds | runs the [Linux Unit Tests](Linux-Unit-Tests) |
| [Unit Tests (Windows 11)](https://github.com/magic-lantern-studio/mle-core-util/actions/workflows/unit-tests-windows-11.yml) | Windows 11 on Arm, and Windows Server 2022 | after the Windows build of master succeeds | runs the [Windows Unit Tests](Windows-Unit-Tests) |

Each workflow can also be started by hand, with **Run workflow** on its page. The unit tests do not run for a pull request until it is merged.

# Download a Build

The build workflows keep the libraries and header files that they build as artifacts, for 90 days:

| Artifact | Contents |
|----------|----------|
| `mle-core-util-ubuntu-24.04-Release`, `mle-core-util-ubuntu-24.04-Debug` | _libmlutil_ for Ubuntu 24.04 |
| `mle-core-util-ubuntu-24.04-Release-log4cxx`, `mle-core-util-ubuntu-24.04-Debug-log4cxx` | _libmlutil_ with the log4cxx backend |
| `mle-core-util-windows-Release` | _mlutil.lib_ and the Release DLL |
| `mle-core-util-windows-Debug` | _mlutild.lib_ |

Open a run of the build workflow and choose the artifact at the bottom of its page, or use the [GitHub CLI](https://cli.github.com). Both need you to be signed in to GitHub. For example, this downloads the latest one into the directory "_MagicLantern_":
~~~~
gh run download --repo magic-lantern-studio/mle-core-util --name mle-core-util-windows-Release --dir MagicLantern
~~~~

# AppVeyor [Deprecated]

AppVeyor performed continuous integration before GitHub Actions, and is no longer used. The last packages that it deployed, from July 2025, are in the releases of [mle-ci](https://github.com/magic-lantern-studio/mle-ci/releases). They are obsolete. The history of its builds can be found at
  * Ubuntu 22.04 LTS: https://ci.appveyor.com/project/WizzerWorks/mle-core-util/history
  * Windows: https://ci.appveyor.com/project/WizzerWorks/mle-core-util-windows/history
