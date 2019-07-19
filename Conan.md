Conan (https://conan.io/) is a package manager that we are using on Windows to install 3rd party libraries in Coin.

## Maintenance dashboard

Package | Deployed version | Latest version
------- | ------------ | -------------
[ICU](https://github.com/qtwebkit/conan-icu) | 64.2 | [![](https://repology.org/badge/latest-versions/icu.svg)](https://repology.org/project/icu/versions)
[libxml2](https://github.com/qtwebkit/conan-libxml2) | 2.9.9 | [![](https://repology.org/badge/latest-versions/libxml2.svg)](https://repology.org/project/libxml2/versions)
[libxslt](https://github.com/qtwebkit/conan-libxslt) | 1.1.33 | [![](https://repology.org/badge/latest-versions/libxslt.svg)](https://repology.org/project/libxslt/versions)
[libjpeg-turbo](https://github.com/qtwebkit/conan-libjpeg-turbo) | 2.0.2 | [![](https://repology.org/badge/latest-versions/libjpeg-turbo.svg)](https://repology.org/project/libjpeg-turbo/versions)
[zlib](https://github.com/qtwebkit/conan-zlib) | 1.2.11 | [![](https://repology.org/badge/latest-versions/zlib.svg)](https://repology.org/project/zlib/versions)



## Overview

1. For each dependency we have a separate git repository with conan recipe
2. Conan builds binary packages from this recipe. We need to build separate package for every compiler version which is used in Coin to build Qt modules
3. Conan uploads all binary packages to Bintray repository
4. Coin, when doing *provisioning* for each Windows VM image, executes Conan and downloads appropriate packages, required by particular conanfile. Conan Manifests (checksum files) are used to ensure integrity of downloaded data
5. Now builds of QtWebKit can use these libraries

## Conan recipes

* ICU: ~~https://github.com/vitallium/conan-icu, https://github.com/annulen/conan-icu~~ https://github.com/qtwebkit/conan-icu
* libxml2: ~~https://github.com/vitallium/conan-libxml2-qt~~ https://github.com/qtwebkit/conan-libxml2
* libxslt: ~~https://github.com/vitallium/conan-libxslt, https://github.com/annulen/conan-libxslt~~ https://github.com/qtwebkit/conan-libxslt
* zlib (only for MinGW): https://github.com/lasote/conan-zlib

Note that recipe for zlib is taken from Conan upstream. There may be appropriate packages now for ICU, libxml2, and libxslt. However note, that 1) our (vitallium/annulen) recipes support MinGW and 2) our recipes use customized configuration options for libxml2

## Compilers and versions

https://wiki.qt.io/Qt_5.13_Tools_and_Versions

For Qt 5.13:
* MSVC2015 (x86_64)
* MSVC2017 (x86, x86_64)
* MinGW 7.3 (i686-7.3.0-release-posix-dwarf-rt_v5-rev0, x86_64-7.3.0-release-posix-seh-rt_v5-rev0)

## Bintray Repository

https://bintray.com/qtproject/conan/

## Conan in Coin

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