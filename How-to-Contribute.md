## How You Can Help

- Join the mailing list ([20+ members](https://groups.google.com/d/forum/testfx-discuss))
- Contribute to Stack Overflow ([40+ questions](http://stackoverflow.com/search?q=testfx))
- Report bugs ([10+ reporters](https://github.com/TestFX/TestFX/issues?state=open))
- Patch the core ([15+ committers](https://github.com/TestFX/TestFX/graphs/contributors))

## Pull Requests

You can contribute changes by issuing a pull request. Pull requests will be reviewed, and we will give feedback we expect to see corrected before pulling.

**Git commits:**

- Target the pull request to TestFX's `master` branch.
- `git rebase` or `git merge` your local changes with the `master` branch. Resolve any conflicts.
- Focus your pull request on a single issue at a time. Remove unrelated changes.

**Regression tests:**

- Run the full test suite with `gradle test`.
- Include regression tests for your code.

**Code style:**

- Run the full check suite with `gradle check`.
- Follow code style conventions.
- Add the license header to your files.
- **Checkstyle Tip:** since the Checkstyle tests are excessive, if you use IntelliJ IDEA IDE, use the [checkstyle-idea plugin](https://github.com/jshiell/checkstyle-idea) and set up a profile of rules by selecting the checkstyle rules file `TestFX/gradle/checkstyle.xml`. Then you can run Checkstyle against the current file, or even the entire project.

## Commit Message Format

Inspired by https://github.com/angular/angular and https://github.com/iron/iron.

~~~
(<type>) <subject>
~~~

**Examples:**

~~~
(test) Add regression tests for ScrollRobotImpl.
~~~

~~~
(fix) Calls to Point2D#add() incompatible with Java 7.
~~~

### Type

The type must be one of the following:

- **feature**: A complete new feature.
- **fix**: A bug fix.
- **refactor**: A code change that neither fixes a bug or adds a feature.
- **doc**: A code change to the documentation.
- **cleanup**: A code change that does not affect the meaning of the code (e.g. whitespace, formatting, missing semicolons).
- **speedup**: A code change that improves performance.
- **test**: A code change to the tests.
- **chore**: Changes to the build process or auxiliary tools and libraries such as documentation generation.
- **release**: A change to the version number and update of distributed content.

### Subject

The subject contains a brief description of the change.

- Use the imperative, present tense: "change" not "changed" nor "changes".
- Write a complete sentence that starts with a capital letter and ends with a dot.
