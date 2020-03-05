## Making a release of QtWebKit

This document describes the steps towards making a release.

### 1. Update Conan dependencies if needed

* Check with https://github.com/qtwebkit/qtwebkit/wiki/Conan if dependencies are up to date
* If they aren't, build new packages and commit new manifests to `qt5` repo, as described on Conan page

### 2. The last commit before release

* In qtwebkit-stable: update version number in ​`Source/cmake/OptionsQt.cmake`
* Add changelog file?
* In qtwebkit-5.212: merge qtwebkit-stable

### 3. Run final tests before release

* Run layout tests in release and debug
* Run jsc tests

### 4. Integrate snapshot of qtwebkit-5.212 into snaposhots repo
Follow steps of https://github.com/qtwebkit/qtwebkit/wiki/How-to-make-new-snapshot-and-build-it-with-Coin
* On step 3 make sure that Qt modules are used from oficially released Qt tag

### 5. Download QA archive from Bintray and do some manual testing

https://bintray.com/qtproject/qtwebkit-qa

### 6. Create release on GitHub, upload binaries and source tarball to it

TODO: Make script or CI job that automates this step, using changelog text and reuploading artifacts from download.qt.io

### 7. Push tag to GitHub and to snapshots repo

If there is an error on any of steps, it needs to be fixed and then procedure repeated from the start.


***
Old content of the page goes below this line
***


### Make tarball

In snapshots repository:

    Tools/qt/make-release.pl <version>

Example:

    Tools/qt/make-release.pl 5.212.0-alpha3

NB: We used different procedure (see below), however make-dist.py is used when making snapshots, and we should use contents of snapshot repo exactly as what was tested by CI. This also saves us from possibility of inclusion of stray files.


### Make tarball (old way)

```
Tools/gtk/make-dist.py -t qtwebkit -p Qt --version tp3 -c Tools/qt/manifest.txt
```

* `-t` sets base name of tarball
* `-c` option unpacks generated `.tar` file and builds it
* You may need to set environment variables when running `make-dist.py`, if default build options are not suitable, e.g.
```
CMAKE_PREFIX_PATH=/opt/Qt5.4.0/5.4/gcc_64 CC=/usr/bin/clang CXX=/usr/lib/ccache/clang++ Tools/gtk/make-dist.py ...
```

### Binaries

Mirror all artifacts from particular Coin build

    wget -r -np -nH --cut-dirs=4 --reject="index.html*,*.mirrorlist" http://download.qt.io/snapshots/ci/qtwebkit/5.212/1567633290/