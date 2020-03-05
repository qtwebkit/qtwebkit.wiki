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
* On step 1 make sure that Qt modules are used from oficially released Qt tag
* Do optional steps 3, 4, 5

### 5. Create release on GitHub, upload binaries and source tarball to it

TODO: Make script or CI job that automates this step, using changelog text and reuploading artifacts from download.qt.io

Mirror all artifacts from particular Coin build:

    wget -r -np -nH --cut-dirs=4 --reject="index.html*,*.mirrorlist" http://download.qt.io/snapshots/ci/qtwebkit/5.212/1567633290/

### 6. Push tag to GitHub and to snapshots repo

### 7. After the release

* Send a message to announce the new release to webkit-qt@lists.webkit.org, maybe with a copy to interest@qt-project.org
* Update links in IRC topic

***

If there is an error on any of steps, it needs to be fixed and then procedure repeated from the start.
