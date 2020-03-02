Warning: this page is a work in progree (as well as described infrastructure)

### Development repository

Git repository at https://github.com/qtwebkit/qtwebkit is primary place where development of Qt port happens. It's a full clone of upstream WebKit git repository, and thus is very large and has deep history going down to 2001. See ReadMe.md for description of branches which are important to Qt port.

It has Travis-CI attched which runs check-webkit-style on pull requests. For now there is no actual CI which would build code and/or run tests.

### Snapshots ("end-user") repository

It's hosted by The Qt Company in the same way as other Qt modules and related project. Read-only mirror can be found at http://code.qt.io/cgit/qt/qtwebkit.git. This repository includes only subset of files and history of development repository. See https://github.com/qtwebkit/qtwebkit/wiki/Releasing#snapshots for information on how snapshots are created.

Snapshots repository is managed by Gerrit in the same way as with other Qt modules. Gerrit is sometimes used to accept contributions from Qt project members, which are then cherry-picked to stable branch of development repository.

Patches approved in Gerrit are built and tested by Qt CI system - Coin.

### Coin

Coin is CI system developed and managed by The Qt Company. Sources are closed, however it's sometimes possible to persuade developers to get feature request implemented. It's less configurable then public CI services and relies a lot of pre-configured build stages, however it becomes more configurable over time.

We are relying on Coin for following things:
* Ensure successful compilation of code over platform and configurations supported by Qt
* Run QtWebKit API tests on all those platforms (WIP for WK2 API)
* Produce snapshot and release binaries compatible with officially distibuted Qt binaries

After successful build, Coin uploads binaries for platforms with Packaing flag to http://download.qt.io/snapshots/ci/qtwebkit/

### WebKit SVN mirror

https://github.com/qtwebkit/webkit-mirror - it's a full mirror of WebKit SVN repository. While its `master` branch is exactly the same as `master` of WebKit git repo, it has additional branches used by WebKitGTK and Safari teams for making stable releases. It could be used for tracking backported changes, and importing adjusted patches when patch from master doesn't apply cleanly.