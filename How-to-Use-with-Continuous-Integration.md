Travis CI
---------

To run TestFX as part of your Travis CI build (Ubuntu Precise, Ubuntu Trusty, and macOS environments):

1. Ensure that your unit tests are triggered as part of your build script.
2. Ensure your `build.gradle` file includes the Monocle dependency for its tests: 

```groovy
dependencies {
    ...
    testCompile "org.testfx:openjfx-monocle:8u76-b04"
    ...
}
```

3. Base your Travis configuration on the following files:

`.travis.yml`
``` yaml
language: java

sudo: false   # Linux OS: run in container

matrix:
  include:
    - os: linux
      dist: precise
      jdk: oraclejdk8
    - os: linux
      dist: trusty
      jdk: oraclejdk8

     # Headless Build: `sudo xvfb` + TestFX does not work on Travis OSX environments (as of 2017-05-24)
     # See https://github.com/TestFX/TestFX/issues/396 for more info
    - os: osx
      osx_image: xcode8.2
      env: _JAVA_OPTIONS="-Djava.awt.headless=true -Dtestfx.robot=glass -Dtestfx.headless=true -Dprism.order=sw -Dprism.text=t2k -Dtestfx.setup.timeout=2500"

# enable Java 8u45+, see https://github.com/travis-ci/travis-ci/issues/4042
addons:
  apt:
    packages:
      - oracle-java8-installer

before_install:
  - chmod +x .ci/before_install.sh
  - .ci/before_install.sh

# skip install
install: true

before_script:
  # Linux OS: Use framebuffer for UI
  # See https://docs.travis-ci.com/user/gui-and-headless-browsers/#Using-xvfb-to-Run-Tests-That-Require-a-GUI
  # Note: exporting DISPLAY in a separate shell file will not grant the script shell file access to it.
  #       To insure it has access, just use the following line.
  - if [[ "${TRAVIS_OS_NAME}" == linux ]]; then export DISPLAY=:99.0; sh -e /etc/init.d/xvfb start; fi

# By default, Travis calls `gradle check` and `gradle check` in its script phase. 
# By listing them here, one can quickly add additional debugging flags
script:
  - gradle assemble
  - gradle check # for better debug output, use "--debug --stacktrace" flags on this line

# If your JVM crashes and you want to debug it, use these lines instead and "script.sh"
#script:
#  - chmod +x .ci/script.sh
#  - .ci/script.sh


# See https://docs.travis-ci.com/user/languages/java/#Caching
before_cache:
  - rm -f  $HOME/.gradle/caches/modules-2/modules-2.lock
  - rm -fr $HOME/.gradle/caches/*/plugin-resolution/
cache:
  directories:
    - $HOME/.gradle/caches/
    - $HOME/.gradle/wrapper/
```
`.ci/before_install.sh`
````bash
#!/usr/bin/env bash

if [[ "${TRAVIS_OS_NAME}" == osx ]]; then
  # If logging JVM crashes
  # brew update
  # brew upgrade

  brew cask install java
  brew install gradle # Note: this will call `brew update`
  brew unlink python # fixes 'run_one_line' is not defined error in backtrace
fi
````

Your TestFX tests should now run as part of your Travis CI build.

### CI Failing Tests

There is a [good article](http://www.jroller.com/aalmiray/entry/running_testfx_tests_in_headless) about what can cause CI tests to fail and the mouse to freeze up.

The solution is to run your tests in headless mode using [Monocle](https://wiki.openjdk.java.net/display/OpenJFX/Monocle).
This can be done fairly easily.

Below is a modified version of the suggested gradle setup in the article.

```groovy
repositories {
    jcenter()
}
dependencies {
    testCompile 'org.testfx:testfx-core:4.0.1-alpha'
    testRuntime 'org.testfx:openjfx-monocle:1.8.0_20'
}
/*
 * Allows you to run the UI tests in headless mode by calling gradle with the -Pheadless=true argument
 */
if (project.hasProperty('headless') ? project.headless : false) {
    println "Running UI Tests Headless"
    test {
        jvmArgs = ['-Djava.awt.headless=true', '-Dtestfx.robot=glass', '-Dtestfx.headless=true', '-Dprism.order=sw', '-Dprism.text=t2k']
    }
}
```

### Debug issues with xvfb/headless mode
There are some useful options for the JVM, that will help debug problems while setting up your CI:
* `-Dprism.verbose=true` - Shows the initialization of the Prism pipeline. You will see missing libraries or other problems during startup.
* `-Dquantum.verbose=true` - Renderer info
* `-Djavafx.verbose=true` - Dirty scenes, layout

Additionally there are also the debug variants (instead of verbose).

### Backtraces for JVM Crashes

`.ci/script.sh`
````bash
#!/usr/bin/env bash

# Adds JVM crash logging
ulimit -c unlimited -S

gradle assemble
gradle check # debug flags can go here: "--debug --stacktrace"

# Print core dumps when JVM crashes.
RESULT=$?
if [[ ${RESULT} -ne 0 ]]; then
  JVMCRASH="$(find . -name "hs_err_pid*.log" -type f -print | head -n 1)"
  if [ -f "$JVMCRASH" ]; then
    echo "======= JVM Crash Log $JVMCRASH ======="
    cat "$JVMCRASH"
  fi

  CORES=''
  if [[ "${TRAVIS_OS_NAME}" == osx ]]; then
    CORES="$(find /cores/ -type f -print)"
  else
    CORES="$(find . -type f -name 'core.*' -print)"
  fi

  if [ -n "${CORES}" ]; then
    for core in ${CORES}; do
    echo "======= Core file $core ======="
    if [[ "${TRAVIS_OS_NAME}" == osx ]]; then
      lldb -Q -o "bt all" -f "$(which java)" -c "${core}"
    else
      gdb -n -batch -ex "thread apply all bt" -ex "set pagination 0" "$(which java)" -c "${core}"
    fi
  done
  fi

  exit ${RESULT}
fi
````