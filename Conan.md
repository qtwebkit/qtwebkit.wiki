Conan (https://conan.io/) is a package manager that we are using on Windows to install 3rd party libraries in Coin.

### Overview

1. For each dependency we have a separate git repository with conan recipe
2. Conan builds binary packages from this recipe. We need to build separate package for every compiler version which is used in Coin to build Qt modules
3. Conan uploads all binary packages to Bintray repository
4. Coin, when doing *provisioning* for each Windows VM image, executes Conan and downloads appropriate packages, required by particular conanfile. Conan Manifests (checksum files) are used to ensure integrity of downloaded data
5. Now QtWebKit builds can use these libraries


### Conan recipes

### Compilers and versions

### Bintray Repository

### Conanfiles and manifests, used by Coin