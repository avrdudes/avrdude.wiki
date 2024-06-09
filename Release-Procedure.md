<h1>1. Prepare the release</h1>

<h2>Update version info</h2>

*  `CMakeLists.txt` – for CMake
*  `NEWS` – "changes since <oldvers>" => "changes in <newvers>"
*  `git commit -a`

<h2>Check autotools build</h2>

* `cd src`
* `./bootstrap`
* `./configure --enable-doc` – also prepare for docs
* `make distcheck` – on *BSD, use GNU make (or run `make -k`)
* result: `avrdude-`_version_`.tar.gz`

<h2>Build docs</h2>

*  `cd [src/]doc`
*  `make` – on *BSD, use GNU make
*  result: `avrdude.pdf`, `avrdude-html/`
*  keep them somewhere for later

<h2>run CMake build</h2>

*  `cd ../..`
*  `./build.sh`
*  this is already tested by CI anyway

<h1>2. Do the release</h2>

If all went well so far:

<h2>Tag and push it</h2>

* `git tag v`_newvers_ – always start with a lowercase letter `v`, followed by major number dot minor number
* `git push --tags`
* CI should prepare Github release now, and publish it

<h1>3. Post-release actions</h1>

<h2>Update version info for post-release</h2>

* `src/configure.ac` (add date tag after release name)
* `NEWS`: add template lines for "changes since <newvers>"
* `git commit -a`
* `git push`

<h2>Update docs</h2>

Official documentation is located on Github pages, and automatically updated
there from a branch named `onlinedocs`.


* `git checkout onlinedocs`
* `git merge main`
* `cp LICENSE docs/LICENSE.txt; git commit -a` – in case `LICENSE` has changed
* `mkdir docs/`_newrelease_ – no `v` here, just major dot minor number
* `cd docs/`_newrelease_
* `cp ../../src/doc/avrdude-html/* .` – the docs previously built
* `cp ../../src/doc/avrdude.pdf .`
* `cd ..`
* `$EDITOR index.html`
* add links to new _newvers_`/avrdude.html` and _newvers_`/avrdude.pdf`
* `git add` _newvers_
* `git add index.html`
* `git commit`
* `git push`
* `cd ..`
* `git checkout main` – just don't forget to switch away from the docs branch

<h2>Verify and sign the release archives</h2>

* download source archives (`.tar.gz` and `.zip`) from Github release area
* verify they are correct (unpack, and compare against local tree ...)
* `gpg --sign --detach` for both archives
* include GPG signatures in release assets

<h2>Increment libavrdude version</h2>

 * `$EDITOR src/CMakeLists.txt` # for VERSION and SOVERSION
 * `$EDITOR src/Makefile.am`    # for libavrdude_la_LDFLAGS
 * `git commit src/CMakeLists.txt src/Makefile.am -m"Increment libavrdude version"`
 * `git push`