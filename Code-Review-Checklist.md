_WIP. An initial draft based on a new team member's emerging understanding._

We delegate several checks to continuous integration tools:
  - unit testing
  - style, type annotation checking (lint)

But some aspects of house style are not automated:

 - [ ] Object Capability Discipline - minimizing, if not eliminating, ambient authority ([#2160](https://github.com/Agoric/agoric-sdk/issues/2160))
 - [ ] release notes; each package may use one of two styles:
   - CHANGELOG.md is auto-generated from [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)
   - NEWS.md is manual
 - [ ] care with interleaving points (`await`)

See also: [code-style](https://github.com/Agoric/agoric-sdk/issues?q=label%3Acode-style+) issue label.