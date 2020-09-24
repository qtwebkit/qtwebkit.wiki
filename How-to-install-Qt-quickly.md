You need scripts from https://github.com/qtwebkit/release-tests

Adjust --output to desired location

## Linux

### Base Qt modules

    3rdparty/qt-downloader linux desktop 5.15.1 gcc_64 --output /mnt/storage/Qt5.15.1 \
      --qt_modules="qtbase qtdeclarative qtlocation qtmultimedia qtsensors qtwebchannel icu"

### QtWebKit

    QTDIR=/mnt/storage/Qt5.15.1/5.15.1/gcc_64 QTWEBKIT_BRANCH=5.212 QTWEBKIT_BUILD_NUMBER=1600797502 \
      ./install-qtwebkit RHEL_7_6-GCC-Linux-RHEL_7_6-X86_64

## Windows/MinGW

### Python deps

     python -m pip install requests semantic_version lxml

### Base Qt modules + MinGW toolchain

    python 3rdparty/qt-downloader windows desktop 5.15.1 win32_mingw81 --output /c/Qt5.15.1 \
      --qt_modules="qtbase qtdeclarative qtlocation qtmultimedia qtsensors qtwebchannel qtwinextras" \
      --mingw win32_mingw810

### QtWebKit

    QTDIR=/c/Qt5.15.1/5.15.1/mingw81_32 QTWEBKIT_BRANCH=5.212 QTWEBKIT_BUILD_NUMBER=1600797502 \
      ./install-qtwebkit Windows_7-Mingw-Windows-Windows_7-X86



## Windows/MinGW x86_65

### Python deps

     python -m pip install requests semantic_version lxml

### Base Qt modules + MinGW toolchain

    python 3rdparty/qt-downloader windows desktop 5.15.1 win64_mingw81 --output /c/Qt5.15.1 \
      --qt_modules="qtbase qtdeclarative qtlocation qtmultimedia qtsensors qtwebchannel qtwinextras" \
      --mingw win64_mingw810

### QtWebKit

    QTDIR=/c/Qt5.15.1/5.15.1/mingw81_64 QTWEBKIT_BRANCH=5.212 QTWEBKIT_BUILD_NUMBER=1600797502 \
      ./install-qtwebkit Windows_10-Mingw-Windows-Windows_10-X86_64
