This is a work in progress; see https://trac.webkit.org/wiki/WebKitGTK/Releasing for example of good document

* Check with https://github.com/qtwebkit/qtwebkit/wiki/Conan if dependencies are up to date in the latest Coin build

### Make tarball

In snapshots repository:

    Tools/qt/make-release.pl <version>

Example:

    Tools/qt/make-release.pl 5.212.0-alpha3

NB: We used different procedure (see below), however make-dist.py is used when making snapshots, and we should use contents of snapshot repo exactly as what was tested by CI. This also saves us from possibility of inclusion of stray files.

### Snapshots

Currently there are 2 snapshots repositories:
* https://github.com/annulen/qtwebkit-snapshots
* http://code.qt.io/cgit/qt/qtwebkit.git/?h=wip%2Fnext (changes are merged only after they pass CI on all platforms)

When `wip/next` branch is merged into official `dev`, we intend to deprecate first repo and eventually stop updating it.

Snapshots are prepared with `Tools/qt/make-snapshot.pl` script. Run it in target repository being working directory, e.g.:

    ../WebKit/Tools/qt/make-snapshot.pl

where `../WebKit` is path to original non-stripped repo.

### About manifest file

Manifest file controls what files from git repository end up in release tarball (as well as snapshots repositories here on Gihub and at code.qt.io). While simply skipping LayoutTests cuts off most of bloat, approach taken by WebKitGTK port with make-dist.py script allows to reduce size much further, and also get rid of files with dubious license.

You can see current manifest at https://github.com/annulen/webkit/blob/qtwebkit-stable/Tools/qt/manifest.txt, it is loosely based on manifest of GTK port.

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