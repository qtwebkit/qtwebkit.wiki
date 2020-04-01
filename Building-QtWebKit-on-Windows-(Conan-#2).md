This instruction requires `windows_ci` branch!

### Preparation

* Install C++ compiler - Visual Studio >= 2015 or MinGW
* Install CMake
* Install latest Python 3.x
* Install Conan with command `pip3 install conan`
* Install Qt >= 5.6 (latest release preferred, e.g. you can get 5.14.1 from http://download.qt.io/archive/qt/5.14/5.14.1/)
* Install [ninja](https://ninja-build.org) 


~~**WARNING:** Building in Cygwin is not supported. Building in MSYS2 shell is possible with 3rd party patches, and only for MinGW compiler. For MSVC, use cmd.exe shell only.~~ - is this still relevant?

### Experimental
* cd Tools/qt/
* py qtwebkit-windows.py -h (To show list of options then run as required)
```
py qtwebkit-windows.py --cmakeargs="-DCMAKE_BUILD_TYPE=DEBUG" --install --qt="C:\Qt\5.13.1\msvc2017_64\lib\cmake\Qt5"

```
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

### Troubleshoot
Some of the errors you might face during building with conan:
1. **Mismatched compiler version**: during conan build if you run into this error it is because MSVC version is not up-to-date. For example, if you are using Visual Studio 15 then MSVC version should be greater than 1910 ( you can find appropriate ranges in conanbuildinfo.cmake ). Update Visual Studio to get rid of this.

~~2. **Missing executables error**: if you get even after marked as resolved by conan. Check if the executable is present in <User_name>/.conan/data/installer/<executable_name>, make sure this location is appended to new %PATH% (after running activate.bat).~~

2. **Missing DLL's**: after successful build when you try to open the executable you may encounter `Missing Qt5Quick.dll` and similar errors. To solve this, add <Your_QT_directory>/msvc20*_64/bin to PATH variable, or use "Qt command line" (FIXME: exact name) link from main menu. You can also run windeployqt (FIXME). By default, 64-bit libraries are built, so make sure you are using 64-bit Qt version both on build steps and when running executables.

FIXME: How to make 32-bit builds?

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
