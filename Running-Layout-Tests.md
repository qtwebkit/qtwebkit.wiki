# Preparations

- Run the `Tools/Scripts/update-qtwebkit-libs` script (see [JHBuild](https://github.com/annulen/webkit/wiki/JHBuild)) to build all dependencies inside the source tree, in order to get reproducible test results.
- Run `find WebKitBuild/DependenciesQT/Source/ -name '*.debug' -exec cp {} WebKitBuild/DependenciesQT/Root/lib \;` (workaround for bug #402)
- (Re)build QtWebKit with the above content in place using `Tools/Scripts/build-webkit`
- Clone the [test-fonts](https://github.com/qtwebkit/test-fonts) repo and export the `WEBKIT_TESTFONTS` variable to point to it.
- (Optionally) Run `. Tools/qt/set-core-path.sh <path>`, where <path> is a path were core dumps can be written. See "Dealing with test crashes" below.

# Running tests

Normally you should use one of the following commands:
```
# Add --no-show-results when running over SSH!

# Run all tests with Release build
Tools/Scripts/run-webkit-tests --qt -1 --no-new-test-results --child-processes=8 -p

# Run a few (e.g. failed) tests with Release build
Tools/Scripts/run-webkit-tests --qt -1 --no-new-test-results --child-processes=8 -p \
    -v --results-directory=./tmp test1 test2 ...

# Run all tests with Debug build
Tools/Scripts/run-webkit-tests --qt -1 --no-new-test-results --child-processes=8 -p \
    --debug
```

# Dealing with test crashes

When you run `run-webkit-tests` in the same shell where you have sourced `set-core-path.sh`, core dumps are automatically processed with gdb and resulting backtraces are added to test results. However, backtraces are not removed after processing, so you will eventually need to clean up them manually to save space.

You can also run `DumpRenderTree` with gdb directly, but it may be hard to set up in case of network tests or use of xvfb.

When done with core dumps, prevent their creation to avoid disk filling
```
$ ulimit -c 0
```

# Rebasing test expectations

When new test failure occurs, it may be caused by different reasons:
* Bug was introduced by recent change (aka "regression")
* Bug was fixed by recent change, and new results are closer to current standards ("progression")
* Dependency of WebKit or testing infrastructure (e.g., Apache) was updated, causing test output change which is not better or worse than before

When change is not caused by regression, we should update expected results to make test pass again. Visual way to do this is to use `rebaseline-server`:

    Tools/Scripts/webkit-patch rebaseline-server WebKitBuild/Release/layout-test-results

To open rebaseline-server UI in QtWebKit, use

    Tools/Scripts/run-minibrowser --qt http://localhost:8127/

### Other possible invocations with description of options

```
Tools/Scripts/run-webkit-tests --qt -1 --no-new-test-results --child-processes=4 \
    -v -p --debug canvas compositing fast js
```
Here:
* `-1` - Test WebKit 1, not WebKit 2
* `-v` - Print result of every test instead of just failed ones
* `-p` - Enable pixel tests
* `--child-processes=4` - Run 4 tests in parallel. In most cases you want to make it equal or less than CPU cores number (otherwise tests can start timing out because of CPU drain). However, when dealing with test sets with lots of timeout it makes sense to increase number of processes to make more DRTs waiting for nothing in parallel.
* `--no-new-test-results` - Don't create expectations when they are missing
* `--debug` - Use Debug build instead of Release
* `canvas compositing fast js` - run test from these directories only

```
WEBKIT_OUTPUTDIR=$(pwd)/build/qt-clang \
Tools/Scripts/run-webkit-tests \
--qt -1 --no-show-results --no-new-test-results --no-retry-failures
```
Here:
* `WEBKIT_OUTPUTDIR` - same as when you are building QtWebKit, not needed if default (`WebKitBuild`) is used
* `--no-show-results` - Avoid if you want to see results as HTML in a browser
* `--no-retry-failures` - Don't run failed tests once again

Additional options:
* `--debug` - Test Debug build instead of Release
* `--debug-rwt-logging` - Debug testing machinery
* `--results-directory=` - Set different output dir (by default `WEBKIT_OUTPUTDIR/layout-test-results` is used)
* `--compare-port=mac-yosemite` - Use expectations from different port (useful for tests with missing results)
* `--exit-after-n-crashes-or-timeouts=N`
* `--no-ref-tests` - Use when you are doing rebaseline, which is not applicable to ref-tests
* `--skip-failing-tests`
* `--force` - Run tests as all of them are expected to pass

Add new expectations
* `--new-baseline`

After argument list you can pass directory to run tests in (for example, `fast`), or individual test file

Results are produced in `$WEBKIT_OUTPUTDIR/Release/layout-test-results` (or `Debug`)

```
Tools/Scripts/run-webkit-tests --qt -1 --no-new-test-results --child-processes=4 -p --no-ref-tests --no-retry-failures fast
```

### WARNING
run-webkit-tests does not keep unknown environment variables, e.g. `JSC_useJIT=0` is discarded. You need to run DRT manually.

### Why DRT and QtTestBrowser may have different rendering?

* Fonts: `-use-test-fonts` option of QtTestBrowser to the rescue
* Additional objects in JS runtime, for example `window.testRunner`, `window.eventSender`, `window.textInputController`

### Why DRT and run-webkit-tests may produce different results?

* For HTTP tests RWT performs additiona setup, e.g. it brings up Apache server, Websocket server, and maybe something more

### Running manually

```
WebKitBuild/Release/bin/DumpRenderTree -v LayoutTests/fast/shrink-wrap/rect-shrink-wrap.html

# GTK
TEST_RUNNER_TEST_PLUGIN_PATH= TEST_RUNNER_INJECTED_BUNDLE_FILENAME=WebKitBuild/Release/lib/libTestRunnerInjectedBundle.so WebKitBuild/Release/bin/WebKitTestRunner -v -p LayoutTests/fast/shrink-wrap/rect-shrink-wrap.html
```
### Troubleshoot
* With recent Perl versions you must install CGI module explicitly
* Make sure that `/usr/share/hyphen/hyph_en_US.dic` file exists. It's provided by `hyphen-en-us` package on Debian. On Gentoo I had to use `ACCEPT_KEYWORDS=~amd64 USE=l10n_en-US emerge app-dicts/myspell-en`
* To perform builds and/or tests under root (e.g. in container), set `JHBUILD_RUN_AS_ROOT` environment variable to any value. in our docker images it is set by default
* If JHBuild fails in the middle without any error message, it's possible that patch file is missing. You can see error message if you apply this patch
```diff
diff --git a/Tools/jhbuild/jhbuild-wrapper b/Tools/jhbuild/jhbuild-wrapper
index 99043ca2a417..a83c9f45ec23 100755
--- a/Tools/jhbuild/jhbuild-wrapper
+++ b/Tools/jhbuild/jhbuild-wrapper
@@ -124,4 +124,4 @@ if os.environ.has_key('UNDER_JHBUILD') and os.environ.has_key('ACLOCAL_FLAGS'):
 
 ensure_jhbuild(platform)
 
-os.execve(jhbuild_path, [jhbuild_path, '--exit-on-error', '--no-interact', '-f', jhbuildutils.get_config_file_for_platform(platform)] + sys.argv[2:], os.environ)
+os.execve(jhbuild_path, [jhbuild_path, '-f', jhbuildutils.get_config_file_for_platform(platform)] + sys.argv[2:], os.environ)
```
See also https://gitlab.gnome.org/GNOME/jhbuild/-/issues/74
* If RWT hangs after starting first test, or in other case when you suspect there should be error but it's not there, it's possible that subprocess just has its stderr muted. Try something like
```diff
diff --git a/Tools/Scripts/webkitpy/port/xvfbdriver.py b/Tools/Scripts/webkitpy/port/xvfbdriver.py
index 008b97e410fc..caf45b65e3ef 100644
--- a/Tools/Scripts/webkitpy/port/xvfbdriver.py
+++ b/Tools/Scripts/webkitpy/port/xvfbdriver.py
@@ -82,7 +82,7 @@ class XvfbDriver(Driver):
         if self._port._should_use_jhbuild():
             run_xvfb = self._port._jhbuild_wrapper + run_xvfb
         with open(os.devnull, 'w') as devnull:
-            self._xvfb_process = self._port.host.executive.popen(run_xvfb, stderr=devnull, env=environment)
+            self._xvfb_process = self._port.host.executive.popen(run_xvfb, env=environment)
             display_id = self._xvfb_read_display_id(read_fd)
 
         self._xvfb_close_pipe((read_fd, write_fd))
```

# Running JSC tests

```
Tools/Scripts/run-javascriptcore-tests --qt --root=WebKitBuild/Release --no-build \
    --make-runner --child-processes=8
```

Test results can be found in `$root/bin/jsc-stress-results` - note that unlike layout tests they are in `bin` subdir.

* `--filter` - regexp to filter tests


### Windows
* Add `perl` before the script name
* Add `c:\msys64\usr\bin` to `PATH` (for `make` and `sh`)
Note: in qtwebkit-dev it's also possible to use ruby runner instead of make, though it's probably slower

### run-layout-jsc

Following command runs only a small subset of tests, but quite representative. Can run on device in busybox shell, no other dependencies:

```Tools/Scripts/run-layout-jsc -t LayoutTests/ -j build/qt-jsc/Release/bin/jsc -r results```

#### More info
* http://trac.webkit.org/wiki/QtWebKitContrib#Runningthetests
* http://trac.webkit.org/wiki/WebKitGtkLayoutTests
* http://trac.webkit.org/wiki/TestExpectations
* http://trac.webkit.org/wiki/NewRunWebKitTests
