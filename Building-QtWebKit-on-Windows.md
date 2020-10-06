**Warning**: This instruction works with tip of `qtwebkit-5.212` branch and is not supported for any released versions yet!

### Preparation

* Install C++ compiler - Visual Studio >= 2015 or MinGW
* Install latest Python 3.x
* Install Conan with command `pip3 install conan`
* Install Qt >= 5.6 (latest release preferred, e.g. you can get 5.14.2 from http://download.qt.io/archive/qt/5.14/5.14.2/)

### Build QtWebKit

In cmd.exe window run:
```
py Tools\qt\build-qtwebkit-conan.py --qt=<path_to_your_Qt_installation>
    [--compiler=<name>|--profile=<name>] [--install]
```

If you add `--install` option, resulting QtWebKit binaries will be installed into your Qt path after successful build, and will be available for use in Qt-based projects with no additional configuration. Note that this operation may overwrite existing files in Qt path, in particular if you have different QtWebKit version installed it will be overwritten.

If you add `--build_type=Debug` option, debug configuration of QtWebKit will be built instead of release (default).

`--compiler` option allows to choose compiler. Possible options on Windows are `msvc` (for Visual Studio) and `gcc` (for MinGW). Alternatively, you can specify `--profile` option with name of [Conan profile](https://docs.conan.io/en/latest/reference/profiles.html) to use. If neither `--compiler` not `--profile` options are specified, script will use default Conan profile with autodetected compiler.

For example, if you have Qt 5.14 installed in `C:\Qt`, then the command to build QtWebKit with Visual Studio will be:
```sh
Tools\qt\build-qtwebkit-conan.py --compiler=msvc --qt=C:\Qt\5.14\msvc2017_64 --install
```

You can use `Tools\qt\build-qtwebkit-conan.py --help` to find out more about possible arguments. For example, it's possible to pass any custom cmake arguments via `--cmakeargs`, and ninja arguments like `-j N` or `-v` via `ninjaargs`.

### Build performance on Windows

By default Windows is running Windows Defender services which can dramatically decrease build performance. If you don't have appropriate system tuning yet, you may find following PowerShell script useful:
```powershell
Set-MpPreference -DisableRealtimeMonitoring $true
Set-MpPreference -DisableArchiveScanning $true
Set-MpPreference -DisableBehaviorMonitoring $true
sc.exe config TrustedInstaller start=disabled; sc.exe stop TrustedInstaller
sc.exe config wuauserv start=disabled; sc.exe stop wuauserv
Add-MpPreference -ExclusionPath C:\
Add-MpPreference -ExclusionProcess cmake.exe
Add-MpPreference -ExclusionProcess cl.exe
Add-MpPreference -ExclusionProcess link.exe

Add-MpPreference -ExclusionProcess g++.exe
Add-MpPreference -ExclusionProcess ld.exe
Add-MpPreference -ExclusionProcess mingw32-make.exe
```

Note that it should be used with care, as it can weaken security of your system!

### Troubleshoot
Some of the errors you might face during building with conan:
1. **Mismatched compiler version**: during conan build if you run into this error it is because MSVC version is not up-to-date. For example, if you are using Visual Studio 15 then MSVC version should be greater than 1910 ( you can find appropriate ranges in conanbuildinfo.cmake ). Update Visual Studio to get rid of this.
2. **Missing DLL's**: after successful build when you try to open the executable you may encounter `Missing Qt5Quick.dll` and similar errors. To solve this, add <Your_QT_directory>\msvc20*_64\bin to PATH variable, or use corresponding "Qt <version> <compiler>" item from Start Menu. You can also use windeployqt to copy Qt dll's into your application (see https://doc.qt.io/qt-5/windows-deployment.html for more details). By default, 64-bit libraries are built, so make sure you are using 64-bit Qt version both on build steps and when running executables.
3. **Using pre-installed Python 3 in Windows 10 May 2019 Update**: After May 2019 Update Windows 10 comes with pre-installed Python 3. To use it, you need to install it first. The simplest way to activate it is to launch it: double click on the stubbed executable to open Windows Store where you can install bundled Python.

