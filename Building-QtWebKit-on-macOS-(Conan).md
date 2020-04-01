### Preparation

You need to install:
* XCode - https://developer.apple.com/downloads
* XCode Command Line Tools - (after you installed XCode) `xcode-select --install`
* Install Qt >= 5.6 (latest release preferred, e.g. you can get 5.14.1 from http://download.qt.io/archive/qt/5.14/5.14.1/)
* Install Conan with command `pip3 install conan`, or with `brew install conan` if you are already using [Homebrew](http://brew.sh)
* Execute following commands:
```sh
conan remote add bincrafters https://api.bintray.com/conan/bincrafters/public-conan
conan remote add qtproject https://api.bintray.com/conan/qtproject/conan
```

### Building

Run

    Tools/qt/build-qtwebkit-conan.py --qt=<path_to_your_Qt_installation> [--install]

Use `--install` to install resulting QtWebKit binaries into Qt after successful build (FIXME).

For example, if you have Qt 5.10 installed in `$HOME/Qt`, then the command to build and install QtWebKit will be:
```sh
Tools/qt/build-qtwebkit-conan.py --qt=$HOME/Qt/5.10/clang_64 --install
```

You can use `Tools/qt/build-qtwebkit-conan.py --help` to find out more about possible arguments. For example, it's possible to pass any custom cmake arguments via `--cmakeargs`, and ninja arguments like `-j N` or `-v` via `ninjaargs`