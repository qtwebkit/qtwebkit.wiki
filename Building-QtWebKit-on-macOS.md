**Warning**: This instruction works with tip of `qtwebkit-5.212` branch and is not supported for any released versions yet!

### Preparation

You need to install:
* XCode - https://developer.apple.com/downloads
* XCode Command Line Tools - (after you installed XCode) `xcode-select --install`
* Install Qt >= 5.6 (latest release preferred, e.g. you can get 5.14.1 from http://download.qt.io/archive/qt/5.14/5.14.1/)
* Install Conan with command `pip3 install conan`, or with `brew install conan` if you are already using [Homebrew](http://brew.sh)

### Building

Run

    Tools/qt/build-qtwebkit-conan.py --qt=<path_to_your_Qt_installation> [--install]

If you add `--install` option, resulting QtWebKit binaries will be installed into your Qt path after successful build, and will be available for use in Qt-based projects with no additional configuration. Note that this operation may overwrite existing files in Qt path, in particular if you have different QtWebKit version installed it will be overwritten.

For example, if you have Qt 5.14 installed in `$HOME/Qt`, then the command to build and install QtWebKit will be:
```sh
Tools/qt/build-qtwebkit-conan.py --qt=$HOME/Qt/5.14/clang_64 --install
```

You can use `Tools/qt/build-qtwebkit-conan.py --help` to find out more about possible arguments. For example, it's possible to pass any custom cmake arguments via `--cmakeargs`, and ninja arguments like `-j N` or `-v` via `ninjaargs`.