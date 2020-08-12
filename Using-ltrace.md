If your system is supported by `ltrace` (e.g., Linux), use it to get quick understanding of what WebKit code is executed when processing particular test case. It may be more productive than setting random prints or breakpoints if you don't know where to start.

```
ltrace -C -e '*WebCore*@libQt5WebKit.so*' -o bad.log \
    WebKitBuild/Release/bin/QtTestBrowser -use-test-fonts \
    LayoutTests/fast/css/pseudo-first-line-border-width.html
```

* `-C` - demangle C++ symbols
* `@libQt5WebKit.so*` - trace calls made from `libQt5WebKit.so` library
* `*WebCore*` - filter out symbols that don't include `WebCore` in their name (here `WebCore` namespace was meant)
* `-o bad.log` - save all output to file for further analysis with `grep` :)


### Filtering by library of implementation

Filter of `-e` (part which follows `@`) selects libraries from which calls are made. To filter libraries where called symbols are implemented use `-l` option.

### Attach to PID

Use `-p PID` to attach to running process


BTW, don't forget that `strace` utility (or similar, like `sysdig`, `dtruss`) is useful if you are interested in syscalls.

### Troubleshoot

For library functions only dynamic symbols (i.e. those shown in `objdump -T` output) can be traced