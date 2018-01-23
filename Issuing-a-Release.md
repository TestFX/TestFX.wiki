## Create a TestFX GPG Key

Create a GPG key specifically for TestFX releases.
Make sure it has `(TestFX)` in the name. Here is an example
key:

```
jschmo@UberComputer:/mnt/c/wsl-terminal$ gpg --list-keys
/home/jschmo/.gnupg/pubring.gpg
--------------------------------
pub   4096R/64D8EF83 2016-12-18
uid                  Joe Schmo (TestFX) <joe.schmo@gmail.com>

```

Here is a [good guide](https://help.github.com/articles/generating-a-gpg-key/)
for generating a GPG key by Github.

## Create Github API Token

Next [generate a Github API token](https://github.com/settings/tokens/new?description=TestFX%Release%20token).
No scopes need to be checked.

## Local Git Repository Setup

Make sure that you have forked the TestFX git repository and that
you have added the TestFX upstream repository as a remote. This
can be accomplished via:

```sh
git remote add upstream https://github.com/testfx/testfx
```

This will create a remote named "upstream" that points to the
upstream TestFX repository. You can name it anything you wish,
the release script will find it automatically.

## Make the Release

Run the `./scripts/release.sh` shell script from the root directory
of your local TestFX fork git repository. The script is interactive and will
automate the release process. The script will open a PR for the release
commit.

## Travis CI Auto-Deployment
After merging the PR containing the release commit, push the tag:

```sh
git push upstream v4.0.11-alpha
```

Travis CI will see that the new release commit has a version tag
and will take care of uploading the release artifacts to Bintray
and syncing them to Maven Central.