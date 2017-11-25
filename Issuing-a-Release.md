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
Next execute the following commands using your shell of choice replacing
`${GITHUB_TOKEN}` with the Github API token you generated, and `${BINTRAY_USERNAME}`
and `${BINTRAY_API_KEY}` with your bintray username and API key respectively.

Here we assume you are issuing a release with version `v4.0.5-alpha`,
that the current working directory is the root of the git repository
of your TestFX fork, and that you have added the upstream
TestFX repository as a remote named "upstream" (i.e.
that you ran `git remote add upstream https://github.com/testfx/testfx`).

```sh
git checkout -b v4.0.5-release
# bump version in `gradle.properties`
gem install github_changelog_generator
github_changelog_generator --token ${GITHUB_TOKEN} testfx/testfx --output CHANGES.md --no-issues --future-release v4.0.5-alpha
git add .
git commit -m "(release) TestFX 4.0.5-alpha"
git push origin v4.0.5-release
```

Now open a PR for the `v4.0.5-release` branch and if satisfied, merge it.

Next:

```sh
git fetch upstream
git rebase upstream/master
git push origin v4.0.5-alpha --force # To update your fork (optional)
git tag -s v4.0.5-alpha # write "v4.0.5-alpha" for tag message
git push upstream v4.0.5-alpha
```

## Uploading Artifacts to Bintray

If `$JAVA_HOME` is set to Java 8:

```sh
./gradlew bintray -PbintrayUsername=${BINTRAY_USERNAME} -PbintrayApiKey=${BINTRAY_API_KEY}
# Now we still need to build and publish the Java 9 artifact:
./gradlew :testfx-internal-java9:bintray -PbintrayUsername=${BINTRAY_USERNAME} -PbintrayApiKey=${BINTRAY_API_KEY} -Dorg.gradle.java.home=${PATH_TO_JDK9}
# Use -Dorg.gradle.java.home="%ProgramFiles%\Java\jdk-9" on Windows (and make sure to use cmd.exe not powershell).
```

If `$JAVA_HOME` is set to Java 9:

```sh
./gradlew bintray -PbintrayUsername=${BINTRAY_USERNAME} -PbintrayApiKey=${BINTRAY_API_KEY}
# Now we still need to build and publish the Java 8 artifact:
./gradlew :testfx-internal-java8:bintray -PbintrayUsername=${BINTRAY_USERNAME} -PbintrayApiKey=${BINTRAY_API_KEY} -Dorg.gradle.java.home=${PATH_TO_JDK8}
# Use -Dorg.gradle.java.home="%ProgramFiles%\Java\jdk1.8.0_152" on Windows (and make sure to use cmd.exe not powershell).
```

## Sync with Maven Central

Now the artifacts for each subproject need to be synced with Maven Central. This can be done
by using the bintray.com UI but automating this process using the [bintray API](https://bintray.com/docs/api/#_sync_version_artifacts_to_maven_central) would be a nice-to-have.
