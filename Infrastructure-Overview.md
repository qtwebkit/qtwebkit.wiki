**Warning**: this page is a work in progree (as well as described infrastructure)

### Development repository

Git repository at https://github.com/qtwebkit/qtwebkit is primary place where development of Qt port happens. It's a full clone of upstream WebKit git repository, and thus is very large and has deep history going down to 2001. See ReadMe.md for description of branches which are important to Qt port.

There are 2 CI services attached to this repo:
1. Travis-CI runs check-webkit-style on pull requests, without any compilation
2. GitHub Actions is doing complete build on macOS, more configurations to come

### Snapshots ("end-user") repository

It's hosted by The Qt Company in the same way as other Qt modules and related project. Read-only mirror can be found at http://code.qt.io/cgit/qt/qtwebkit.git. This repository includes only subset of files and history of development repository. See [[Releasing#snapshots|https://github.com/qtwebkit/qtwebkit/wiki/Releasing#snapshots]] for information on how snapshots are created.

Snapshots repository is managed by Gerrit in the same way as with other Qt modules. Gerrit is sometimes used to accept contributions from Qt project members, which are then cherry-picked to stable branch of development repository.

Patches approved in Gerrit are built and tested by Qt CI system - Coin.

### Coin

Coin is CI system developed and managed by The Qt Company. Sources are closed, however it's sometimes possible to persuade developers to get feature request implemented. It's less configurable then public CI services and relies a lot of pre-configured build stages, however it becomes more configurable over time.

See https://wiki.qt.io/CI_Overview for some info.

Configuration of Coin:
* [qt5 repository](https://code.qt.io/cgit/qt/qt5.git) AKA "product repo":
    * coin/provisioning - scripts which install stuff to "tier1" VM images, resulting images are then used for builds
    * coin/platform_configs - controls which platforms, compilers, and Qt configure flags are in use. Currently `default.yaml` and `qtwebkit.yaml` affect QtWebKit.
    * Branches: wip/qtwebkit/5.212 of qt/qt5.git controls building of 5.212 branch of qt/qtqwebkit.git. It's may have customizations not included in official Qt branches, but differences should be as little as possible. `dev` branch of qt5 is used to build `dev` of qtwebkit.
    * Submodule hashes in used branch of product repo control which hashes of Qt modules are used. 
* Now Coin supports [some configuration on the side of module repo](https://testresults.qt.io/coin/doc/configuration.html#qt-ci-for-module-maintainers), see `dependencies.yaml` and `module_config.yaml`, but these aren't used yet.

**Warning**: https://testresults.qt.io/coin/ is not updated in real time, you can see build status and logs only after build finishes! Employees of The Qt Company should be reached when this information is urgently required.

We are relying on Coin for following things:
* Ensure successful compilation of code over platform and configurations supported by Qt
* Run QtWebKit API tests on all those platforms (WIP for WK2 API)
* Produce snapshot and release binaries compatible with officially distibuted Qt binaries

After successful build, Coin uploads binaries for platforms with Packaing flag to http://download.qt.io/snapshots/ci/qtwebkit/

### Juggling with wip/qtwebkit/* branches

When new patch is staged in `$branchname` of `qtwebkit`, Coin looks at special branch named like `wip/qtwebkit/$branchname` in `qt5` repo. For example, it looks at `wip/qtwebkit/5.212` for integration on `5.212` branch. Tip of `wip/qtwebkit/5.212` is moved with force push by means of `Tools/qt/update-wip-qtwebkit-refs` script, which also creates a tag on move target and pushes it to https://github.com/qtwebkit/qt5. Name of created tag is `qtwebkit-$branchname-$timestamp`. Also, Coin prints hash of qt5 to build log.

**Moving wip/qtwebkit/5.212 is the only way to build a single branch of QtWebKit against different Qt versions**

QtWebKit-specific branches of qt5 can also be found in https://github.com/qtwebkit/qt5.

### release-tests

https://github.com/qtwebkit/release-tests - this is helper repository which uses Travis CI to do smoke checks on binaries produced by Coin.

### Conan

Conan is currently used to install some QtWebKit dependencies on Windows in Coin. It also can be used by end-users for [[building on Windows|Building-QtWebKit-on-Windows-(Conan)]], and plan is to make it more convenient, and ditch other way with precompiled archive. It's also planned to support Conan as the only way of using [[static QtWebKit|Building-static-libraries]] so that even novice users could do it without issues (debugging static setups over IRC or GitHub is extremely hard). 

See [[Conan]] for more info. All repositories named as `qtwebkit/conan-*`, as well as `qtwebkit/coin-provisioning`, are related to this topic.

### WebKit SVN mirror

https://github.com/qtwebkit/webkit-mirror - it's a full mirror of WebKit SVN repository. While its `master` branch is exactly the same as `master` of WebKit git repo, it has additional branches used by WebKitGTK and Safari teams for making stable releases. It could be used for tracking backported changes, and importing adjusted patches when patch from master doesn't apply cleanly.