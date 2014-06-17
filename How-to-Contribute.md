## Pull Requests

You can contribute changes by issuing a pull request. Pull requests will be reviewed, and we will give feedback we expect to see corrected before pulling.

Git commits:

- Target the pull request to TestFX's `master` branch.
- `git rebase` or `git merge` your local changes with the `master` branch. Resolve any conflicts.
- Focus your pull request on a single issue at a time. Remove unrelated changes.

Regression tests:

- Run the full test suite with `gradle test`.
- Include regression tests for your code.

Code style:

- Run the full check suite with `gradle check`.
- Follow code style conventions.
- Add the license header to your files.
