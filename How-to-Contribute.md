## How You Can Help

- Report issues ([10+ reporters](https://github.com/TestFX/TestFX/issues?state=open))
- Submit a Pull Request (PR) ([20+ committers](https://github.com/TestFX/TestFX/graphs/contributors))
- Contribute to Stack Overflow ([40+ questions](http://stackoverflow.com/search?q=testfx))

## Pull Requests (PRs)

You can contribute changes by issuing a pull request. Pull requests will be reviewed, and we
will give feedback we expect to see corrected before merging.

**Git commits:**

- Target the pull request to TestFX's `master` branch.
- `git rebase` your pull request when necessary to resolve any merge conflicts that may arise (as new commits are added to master after you have opened your pull request).
- Focus your pull request on a single issue at a time. Remove unrelated changes.

**Regression tests:**

- Run the full test suite with `./gradlew test`.
- Include regression tests for your code.

**Code style:**

- We require contributions to pass our extensive [Checkstyle rules](https://github.com/TestFX/TestFX/blob/master/gradle/check/checkstyle.xml). If you
use IntelliJ IDEA it is easy to verify that your code adheres to these rules by using
the [checkstyle-idea plugin](https://github.com/jshiell/checkstyle-idea). With this
plugin you can create a profile that uses our rules by selecting the `gradle/checkstyle.xml`
file. You can then use the plugin to check the current file or the entire project if your
commits span multiple files.
- Run the full check suite with `./gradlew check`.
- Add the license header to your files.


## Commit Message Format

- The commit message (separated from the subject line by an empty line) should have lines no longer
than 80 characters.

~~~
(<type>) <subject>

<commit message - if necessary, used to explain the subject line in more detail>
~~~

**Examples:**

~~~
(test) Add regression tests for ScrollRobotImpl.

Ensure trackpad functionality on macOS remains correct.
~~~

~~~
(fix) Calls to Point2D#add() incompatible with Java 7.

Replace usages of lambdas with anonymous classes.
~~~

~~~
(chore) Update gradle wrapper to v3.2.1.
~~~

### Type

We recommend using one of the following types:

- **feature**: A complete new feature.
- **fix**: A bug fix.
- **refactor**: A code change that neither fixes a bug or adds a feature.
- **doc**: A code change to the documentation.
- **cleanup**: A code change that does not affect the meaning of the code 
        (e.g. whitespace, formatting, missing semicolons).
- **speedup**: A code change that improves performance.
- **test**: A code change to the tests.
- **chore**: Changes to the build process or auxiliary tools and libraries
        such as documentation generation.
- **release**: A change to the version number and update of distributed content.

### Subject

The subject contains a brief description of the change.

- Use the imperative, present tense: "change" not "changed" nor "changes".
- Write a complete sentence that starts with a capital letter and ends with a dot.
- The subject line of the commit should be no more than 72 characters (but strive
for 50 or lower).
- See [this documentation](http://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/Documentation/SubmittingPatches?id=HEAD#n653) from the Linux kernel which explains more about subject lines (they are referred to by the name "summary phrase").