_part of [[Coding Style]]_

When moving code, try to maintain the git history of those lines.

If you're moving an entire file, `git mv` will suffice.

If you're moving segments of one file to another, you'll need to use the octopus merge strategy:

- [How do I split a file into two while preserving git line history?](https://devblogs.microsoft.com/oldnewthing/20190916-00/?p=102892)

However please note that you will need to use the `automerge:no-update` and `bypass:linear-history` labels to merge such a PR.

----
_category: [[Coding Style]]_