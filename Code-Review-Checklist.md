_WIP. See also [[Coding Style]]. An initial draft based on a new team member's emerging understanding._

We delegate several checks to continuous integration tools:
  - `test`: [[unit testing|agoric sdk unit testing]]
  - `lint`: [style](https://github.com/Agoric/agoric-sdk/tree/master/packages/eslint-config), [type annotation checking](http://properjs.org/)

But some aspects of house style are not automated:

 - [ ] Object Capability Discipline - minimizing, if not eliminating, ambient authority ([#2160](https://github.com/Agoric/agoric-sdk/issues/2160))
 - [ ] release notes; each package may use one of two styles:
   - CHANGELOG.md is auto-generated from [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)
   - NEWS.md is manual
 - [ ] care with interleaving points: "The hazard is that, when both writing and reading a program, especially when reading other people's programs, an explicit `await` is not salient enough for people to understand that there's a turn boundary there, and that arbitrary turns interleave at that point, invalidating stateful assumptions." -- [erights Apr 2020](https://github.com/Agoric/Jessie/issues/45#issuecomment-615469084)
 - [ ] exceptions are not for flow control (or "errors are not normal API" or something like that)
 - [ ] use `unknown` rather than `any` in type declarations (or document justification for `any`) [SES-shim/issues/600](https://github.com/Agoric/SES-shim/issues/600)

See also: [code-style](https://github.com/Agoric/agoric-sdk/issues?q=label%3Acode-style+) issue label.

todo:
 - [ ] get review by @erights and @warner (per 11 Feb discussion)
 - [ ] CONTRIBUTING.md : move to or cite from 
 - [ ] [github PR template](https://docs.github.com/en/github/building-a-strong-community/creating-a-pull-request-template-for-your-repository) : move / copy to or cite from 
