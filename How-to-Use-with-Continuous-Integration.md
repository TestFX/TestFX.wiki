Travis CI
---------

To run TestFX as part of your Travis CI build, first ensure that your unit tests are triggered as part of your build script. Then, add the following to `.travis.yml`:

``` yaml
before_install:
  - "export DISPLAY=:99.0"
  - "sh -e /etc/init.d/xvfb start"
```

TestFX should now run under Travis CI.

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
There are some usefull options for the JavaVM, that will help debug problems while setting up your ci:
* `-Dprism.verbose=true` - Shows the initialization of the Prism pipeline. You will see missing libraries or other problems during atart up.
* `-Dquantum.verbose=true` - Renderer info
* `-Djavafx.verbose=true` - Dirty scenes, layout

Additionally there are also the debug variants (instead of verbose).