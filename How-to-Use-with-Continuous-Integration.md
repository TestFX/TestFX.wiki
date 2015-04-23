How to Use with Continuous Integration
======================================

Travis CI
---------

To run TestFX as part of your Travis CI build, first ensure that your unit tests are triggered as part of your build script. Then, add the following to `.travis.yml`:

``` yaml
before_install:
  - "export DISPLAY=:99.0"
  - "sh -e /etc/init.d/xvfb start"
```

TestFX should now run under Travis CI.