This instruction requires `windows_ci` branch!

### Preparation

* Install C++ compiler - Visual Studio >= 2015 or MinGW
* Install CMake
* Install latest Python 3.x
* Install Conan with command `pip3 install conan`
* Install Qt >= 5.6  (latest release preferred, e.g. you can get 5.14.1 from http://download.qt.io/archive/qt/5.14/5.14.1/)
* Install [ninja](https://ninja-build.org) 


~~**WARNING:** Building in Cygwin is not supported. Building in MSYS2 shell is possible with 3rd party patches, and only for MinGW compiler. For MSVC, use cmd.exe shell only.~~ - is this still relevant?

### Optional tools
- significantly increases the compilation speed.

### Build QtWebKit with MSVC

In cmd.exe window with properly[*] set up environment run:
```
mkdir build
cd build
conan remote add bincrafters https://api.bintray.com/conan/bincrafters/public-conan
conan remote add qtproject https://api.bintray.com/conan/qtproject/conan
conan install ../Tools/qt/conanfile.py
activate.bat
set CC=cl
set CXX=cl
cmake -DQT_CONAN_DIR=. -DCMAKE_BUILD_TYPE=Release -GNinja -DQt5_DIR=$your_Qt_path/lib/cmake/Qt5 ..
ninja
```
[*] https://doc.qt.io/qt-5/windows-building.html#step-3-set-the-environment-variables

### Build QtWebKit with MinGW (not tested yet)
In MSYS shell with right gcc and g++ compilers in $PATH run
```
mkdir build
cd build
conan remote add bincrafters https://api.bintray.com/conan/bincrafters/public-conan
conan remote add qtproject https://api.bintray.com/conan/qtproject/conan
conan install ../Tools/qt/conanfile.py
./activate.sh
cmake -DQT_CONAN_DIR=. -DCMAKE_BUILD_TYPE=Release -GNinja -DQt5_DIR=$your_Qt_path/lib/cmake/Qt5 ..
ninja
```
