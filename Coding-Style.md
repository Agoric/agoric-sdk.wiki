(we'll collect our best-practices and guidelines here; note some related material in [[Code Review Checklist]])

## Git Commit "Headlines"

The commit headline (or "subject line") is the first line of the git commit comments, separated from the "body" by a blank line.

Try to keep this line below 80 characters, so it won't wrap when folks use `git log --oneline`, but that's not a hard limit.

We use the "Conventional Commits" [format](https://www.conventionalcommits.org/en/v1.0.0/#summary) for the headline. Automated tools use this information to determine what version number to use when releasing each package, and to assemble release notes.

In short, the subject line needs to be a keyword, followed by an optional exclamation point, followed by an optional package name (in parentheses), followed by a colon and space, followed by anything else you want. Some examples:

* `chore(swingset): refactor GC code`
* `fix(swingset)!: change buildRootObject API`. The `!` marks this as a breaking change, incurring a larger version-number bump. For the `@lerna/conventional-commits` tooling to recognize the breaking change, there must also be a `BREAKING CHANGE: Description of what breaks.` in the body of the commit message, which will get incorporated in the generated `CHANGELOG.md`.
* `fix(zoe): fix dropped-notification bug`
* `feat(ERTP): add split payments`
* `chore: upgrade test runner`

A CI job will check for adherence and complain if the format is not accepted. Some common errors are:

* `fix(zoe,ertp): update calling convention` (the package name field is not a list, and cannot contain commas)
* `fix!(swingset): reload vats correctly` (an exclamation point, if any, must appear after the package name, immediately before the colon)


## Tidy Commit History

Please try to leave the Git history tidy and readable. This helps with `git bisect`, as well as basic human readability.

Some PRs wind up with many tiny commits as feedback issues are addressed. Please consider rewriting or squashing the commits together so the result tells a better story. It's fine to wind up with multiple commits in a PR, and sometimes this is far more readable than if they were all squashed into a single commit (i.e. one commit moves some files around or performs non-behavior-changing refactoring, then the second commit makes the real behavioral changes). Having lots of tiny "fixed typo" commits is noisy and distracting for the later reader. My practice is to address feedback on the branch in-place with new (small) commits, then once approval is received, squash the small commits into the others until the sequence is easy to read, force-push the branch and allow CI to check my work, then land. The code tree on my squashed branch should be exactly the same as the one approved by reviewers.

In a straight-line sequence of commits, each one should move the tree from one functional coherent state to the next (all tests should pass on every commit). When merges occur, the left-most parent of each merge should move the tree from one functional coherent state to the next. It's ok for the changes on the right-hand side to fail tests, e.g. if one commit introduces a new test, and the second commit fixes the bug it revealed.

If a PR is just a single commit, please rebase it to current trunk before landing, to produce a linear commit history. The GitHub "squash" or "rebase" Merge PR buttons will do this as as side-effect. If the branch is up to date with trunk, the "merge commit" button will produce a new merge commit (just like `git merge --no-ff`), which is slightly messy, but not the end of the world. If the branch is not up to date, the "merge commit" will produce a tangled history as it merges the newer trunk commits into the out-of-date branch.

If a PR involves multiple commits, it is even more important to rebase first, because the GitHub "squash" Merge PR button will change the shape of your branch (losing the distinct commits you carefully crafted), and the "rebase" mode will start the new commits in the right place but won't create a merge commit at the end, making it look like each commit was an independent change, not part of a larger PR. The "merge commit" mode will produce a particularly tangled branch.

The GitHub PR page offers an "Update branch" button when your branch is not up to date. Pushing this creates a merge commit with the current trunk as the left-hand parent, and your branch as the right-hand. This is fine to let CI test the updated code, but the result can get tangled if landed as-is, especially if the "Update branch" button is used multiple times. When the PR only contains a single commit, landing it with "squash" or "rebase" will take care of everything. But if it contains multiple commits, the result will be ugly.

If your PR contains multiple commits and is not up-to-date with trunk, please run `git rebase master` locally, which should collapse the history into just the commits you care about, removing all the spurious merges. Then force-push the result to your branch and let CI execute. Once CI is happy and your multi-commit branch is up-to-date, use the GitHub "merge commit" mode to land the PR.

Example of a tidy commit history, with both single-commit and multi-commit PRs:
![tidy history](https://gist.githubusercontent.com/warner/d41b4ec0fbbe443e528f6adba26e699c/raw/5447c0cd4af9579edbdf4ab1f099f1e478779d65/gc-history-good.png)

Example of a tangled commit history, due to merge commits:
![tangled history](https://gist.githubusercontent.com/warner/d41b4ec0fbbe443e528f6adba26e699c/raw/5447c0cd4af9579edbdf4ab1f099f1e478779d65/gc-history-bad.png)
