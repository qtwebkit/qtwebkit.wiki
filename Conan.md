Conan (https://conan.io/) is a package manager that we are using on Windows to install 3rd party libraries in Coin.

## Maintenance dashboard

Package | Coin version | Bintray version | Latest version
------- | ------------ | --------------- | --------------
[icu](https://github.com/qtwebkit/conan-icu) | 65.1 | [![Bintray](https://api.bintray.com/packages/qtproject/conan/icu%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/icu%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/icu.svg)](https://repology.org/project/icu/versions)
[libxml2](https://github.com/qtwebkit/conan-libxml2) | 2.9.10 | [![Bintray](https://api.bintray.com/packages/qtproject/conan/libxml2%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/libxml2%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/libxml2.svg)](https://repology.org/project/libxml2/versions)
[libxslt](https://github.com/qtwebkit/conan-libxslt) | 1.1.34 | [![Bintray](https://api.bintray.com/packages/qtproject/conan/libxslt%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/libxslt%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/libxslt.svg)](https://repology.org/project/libxslt/versions)
[libjpeg-turbo](https://github.com/qtwebkit/conan-libjpeg-turbo) | 2.0.5 | [![Bintray](https://api.bintray.com/packages/qtproject/conan/libjpeg-turbo%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/libjpeg-turbo%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/libjpeg-turbo.svg)](https://repology.org/project/libjpeg-turbo/versions)
[zlib](https://github.com/qtwebkit/conan-zlib) | 1.2.11 | [![Bintray](https://api.bintray.com/packages/qtproject/conan/zlib%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/zlib%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/zlib.svg)](https://repology.org/project/zlib/versions)
[libgpg-error](https://github.com/qtwebkit/conan-libgpg-error) | - | [![Bintray](https://api.bintray.com/packages/qtproject/conan/libgpg-error%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/libgpg-error%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/libgpg-error.svg)](https://repology.org/project/libgpg-error/versions)
[libgcrypt](https://github.com/qtwebkit/conan-libgcrypt) | - | [![Bintray](https://api.bintray.com/packages/qtproject/conan/libgcrypt%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/libgcrypt%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/libgcrypt.svg)](https://repology.org/project/libgcrypt/versions)
[libtasn1](https://github.com/qtwebkit/conan-libtasn1) | - | [![Bintray](https://api.bintray.com/packages/qtproject/conan/libtasn1%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/libtasn1%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/libtasn1.svg)](https://repology.org/project/libtasn1/versions)
[brotli](https://github.com/qtwebkit/conan-brotli) | - | [![Bintray](https://api.bintray.com/packages/qtproject/conan/brotli%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/brotli%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/brotli.svg)](https://repology.org/project/brotli/versions)
[woff2](https://github.com/qtwebkit/conan-woff2) | - | [![Bintray](https://api.bintray.com/packages/qtproject/conan/woff2%3Aqtproject/images/download.svg) ](https://bintray.com/qtproject/conan/woff2%3Aqtproject/_latestVersion) | [![Repology](https://repology.org/badge/latest-versions/woff2.svg)](https://repology.org/project/woff2/versions)

## Overview

1. For each dependency we have a separate git repository with conan recipe
2. Conan builds binary packages from this recipe. We need to build separate package for every compiler version which is used in Coin to build Qt modules
3. Conan uploads all binary packages to Bintray repository
4. Coin, when doing *provisioning* for each Windows VM image, executes Conan and downloads appropriate packages, required by particular conanfile. Conan Manifests (checksum files) are used to ensure integrity of downloaded data
5. Now builds of QtWebKit can use these libraries

## Conan recipes

Use links in dasboard above.

Note that libxslt recipe is original, and libxml2 configuration is heavily customized.

## Compilers and versions

We need to match https://wiki.qt.io/Qt_5.13_Tools_and_Versions

For Qt 5.13:
* MSVC2015 (x86_64)
* MSVC2017 (x86, x86_64)
* MinGW 7.3 (i686-7.3.0-release-posix-dwarf-rt_v5-rev0, x86_64-7.3.0-release-posix-seh-rt_v5-rev0)

## Bintray Repository

https://bintray.com/qtproject/conan/

## Conan in Coin

All files mentioned below are extracted to https://github.com/qtwebkit/coin-provisioning. AppVeyor is used to test changes before submitting them into qt5, and to generate manifest updates (produced as build artifact).

### Installation and setup of Conan

https://github.com/qt/qt5/blob/5.13/coin/provisioning/common/windows/03-conan.ps1#L3-L8

### Conanfiles

These determine which Conan packages are installed into Coin's VMs

* https://github.com/qt/qt5/tree/5.13/coin/provisioning/qtci-windows-10-x86/conanfiles (only MSVC)
* https://github.com/qt/qt5/tree/5.13/coin/provisioning/qtci-windows-10-x86_64/conanfiles (only MSVC)
* https://github.com/qt/qt5/tree/5.13/coin/provisioning/qtci-windows-7-x86/conanfiles (only MinGW)

### Where these conanfiles are used

https://github.com/qt/qt5/blob/5.13/coin/provisioning/common/windows/03-conan.ps1#L43-L45

Configurations:

* https://github.com/qt/qt5/blob/5.13/coin/provisioning/qtci-windows-10-x86/03-conan.ps1
* https://github.com/qt/qt5/blob/5.13/coin/provisioning/qtci-windows-10-x86_64/03-conan.ps1
* https://github.com/qt/qt5/blob/5.13/coin/provisioning/qtci-windows-7-x86/03-conan.ps1

### Manifests

Manifests are used to compare checksums of all files in a package with reference.

https://github.com/qt/qt5/tree/5.13/coin/provisioning/common/windows/conan_manifests

When Conan builds binary package, it produces manifests, which should be copied to qt5 repository. To update package in coin we should change required package versions in all conan files, and also update all mainfests.

### Updating packages

* Make necessary changes in conan-* repositories
* Add new tag in each repository (otherwise CI doesn't upload resulting packages)
* If necessary create new branch in coin-provisioning:
    * E.g. from 5.14 branch `git checkout -b 5.15`
    * Remove "provisioning" patches which were upstreamed to qt5
    * Run sync_code.sh and sync_conanfiles.sh
    * cherry-pick MODIFICATION patch
* Change package versions in all qtwebkit.txt files
* Update generate_conan_wiki.pl and regenerate table for this wiki page
* Push changes to coin-provisioning
* If everything is ok, make tag and push it
* Download new manifests from Appveyor and replace old manifests in qt5 repo with new ones


### Troubleshoot: provisioning errors in Coin

If provisioning error happens, it's likely caused by one of two reasons:
* Package in Bintray was overwritten and checksums in manifests don't match, or
* there is an error when installing Conan from pip

If package was written, quick fix is to download matching archive from https://bintray.com/qtproject/coin-provisioning, extract it's contents to ~/.conan/data and ... (describe steps, or better make a script which installs conan to virtualenv and reuploads)
