## Add a GPG key to Git(hub)

First, make sure that your Github account has a GPG key associated with
it. You can use a pre-existing key or make a new one specifically for
tagging TestFX releases. Here is a [good guide](https://help.github.com/articles/generating-a-gpg-key/)
for generating and/or adding a GPG key to Github. Make sure to [tell
git about your API key](https://help.github.com/articles/telling-git-about-your-gpg-key/)
if you created a new one specifically for TestFX releases.

## Github API token
Next generate a Github API token [here](https://github.com/settings/tokens/new?description=GitHub%20Changelog%20Generator%20token).
No scopes need to be checked.

## Make the Release
Next execute the following commands in to your shell of choice replacing
${GITHUB_TOKEN} with the Github API token you generated, and ${BINTRAY_USERNAME}}
and ${BINTRAY_API_KEY} with your bintray username and API key respectively.

Here we assume you are issuing a release with version `v4.0.5-alpha`,
that the current working directory is the root of the git repository
of your cloned TestFX fork, and that you have added the upstream
TestFX/TestFX git repository as a remote named "upstream" (i.e.
that you ran `git remote add upstream https://github.com/testfx/testfx`).

```sh
gem install github_changelog_generator
git tag -s v4.0.5-alpha
github_changelog_generator --token ${GITHUB_TOKEN} testfx/testfx --output CHANGES.md --no-issues --future-release v4.0.5-alpha
git push upstream v4.0.5-alpha
./gradlew bintray -PbintrayUsername=${BINTRAY_USERNAME} -PbintrayApiKey=${BINTRAY_API_KEY}
```
