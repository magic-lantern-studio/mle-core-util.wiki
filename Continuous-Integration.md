Appveyor is used to perform continuous integration for the **mle-core-util** project.

* https://ci.appveyor.com/project/WizzerWorks/mle-core-util

# AppVeyor Deployments

Package deployments of **mlutil.zip** will be staged at https://github.com/magic-lantern-studio/mle-ci/releases. Currently, all releases are deployed as _Draft_ releases.

The history of deployments can be found at
  * Ubuntu 22.04 LTS Releases: https://ci.appveyor.com/project/WizzerWorks/mle-core-util/deployments
  * Windows 10 Releases: https://ci.appveyor.com/project/WizzerWorks/mle-core-util-windows/deployments

>[!Note]
> Many of these historical package deployments are obsolete. So, you will not be able to find packages in the **mle_ci** repository since they have been removed.

## Download Deployment

To download a CI deployment from the **mle-ci** repository, you can use curl.

### Linux Platform

~~~~~
curl -k -LO https://github.com/magic-lantern-studio/mle-ci/releases/download/mlutil-ubuntu2204-latest/mlutil.zip
~~~~~

### Windows Platform

~~~~~
curl -k -LO https://github.com/magic-lantern-studio/mle-ci/releases/download/mlutil-msvc17-latest/mlutil.zip
~~~~~