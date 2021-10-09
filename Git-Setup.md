See also https://trac.webkit.org/wiki/UsingGitWithWebKit. You may also be interested in [[Git Tricks]].

### Use latest version of git

Performance of git is being constantly improved, in particular on huge repositories like WebKit's, so to make work more comfortable you should make sure you are using latest release (instead of e.g. one shipped by your Linux distro)

For example, on Ubuntu you can use PPA at https://launchpad.net/~git-core/+archive/ubuntu/ppa.

### Consider using sparse checkout

If you are not working with layout tests, you can save a lot of space and speed up git operation by excluding them from working copy. For example, when cloning qtwebkit from scratch you can do:

        mkdir qtwebkit
        cd qtwebkit
        git init
        git remote add origin git@github.com:qtwebkit/qtwebkit.git
        git config core.sparseCheckout true
        echo '/*' >> .git/info/sparse-checkout
        echo '!LayoutTests' >> .git/info/sparse-checkout
        git pull origin qtwebkit-dev-wip

### Use git-worktree to work with multiple branches in parallel

Switching branches leads to full recompilation of the project. So, it's a better idea to have a separate `git worktree` for each branch you are working with. All worktrees share the same `.git` repository, so it's not duplicated

### Visualize intraline differences in output of `git diff`, `git log -p` etc.

* Install [diffr](https://github.com/mookid/diffr)
* Follow https://github.com/mookid/diffr#integration-with-git

### Further reduce duplication of data by using reflinks (Linux)

Currently there are two Linux filesystems which support copy-on-write deduplication (aka reflinks): Btrfs and XFS (the latter requires special option when creating filesystem initially). Using
```
duperemove -dr <path>
```
allows to deduplicate as much files as possible between separate worktrees and/or build directories. There is no possibility of breaking anything because when file is modififed, it's detached from its other references (unlike hardlinks when modifying shared file modifies it everywhere it's linked from)

### Miscellaneous options
```
git config --global pull.ff only
```
Disables automatic merge on pull. Use pull --rebase when updating your local work, or merge explicitly if you really need that.
```
git config --global rebase.autoSquash true
```
Automatically moves commits created with `git commit --fixup` or `git commit --squash`, i.e. enabled `--autosquash` option by default.
```
git config --global protocol.version 2
```
Reduces amount of network transmissions when possible, default since git 2.26
```
git config --global gui.spellingdictionary en_US
```
Use English spellchecker in Git GUI.

**For Windows users:**
```
git config --global core.autocrlf input
```
Automatically convert CRLF (Windows) line endings to LF (Unix) when committing files to git.