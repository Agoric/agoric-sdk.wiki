Our best-practices and guidelines include:

- [Hardened JS](https://github.com/Agoric/documentation/blob/js-hardened-intro/main/platform/hardened-js.md) aka Jessie
  - [[Arrow Function Style]]
  - [[No Nested Await]]
- [[OCap Discipline]]
- [[Creating User-friendly Errors]]
- [[unit testing|agoric sdk unit testing]]: `yarn test`
- whitespace etc.: `yarn lint` with [our flavor](https://github.com/Agoric/agoric-sdk/tree/master/packages/eslint-config) of [Airbnb JavaScript Style](https://github.com/airbnb/javascript)
  - [[Set up Agoric lint rules for new projects|Lint]]
  - [[adding globals|Add global variables to ESLint and JSDoc annotations validated by Typescript]]
- [[Typescript using JSDoc]]
- Change Logs and Release Notes  
  Each package may use one of two styles:
   - `CHANGELOG.md` is auto-generated from [[Conventional commits]]
   - `NEWS.md` is manual
- Version control with git
  - commit messages: [[Conventional Commits]]
  - [[Tidy Commit History]]

See also: issues labelled [code-style](https://github.com/Agoric/agoric-sdk/issues?q=label%3Acode-style+).

## vs-code eslint plugin flakiness

_where to put this? under eslint, vs-code, or other?_

symptoms:
```
[Error - 11:42:15 AM] ESLint stack trace:
[Error - 11:42:15 AM] Error: Failed to load config "@endo" to extend from.
```

treatment: restart the eslint plug-in:
 - Command palette (Ctrl + P), "Developer: reload window", or
 - quit and restart vs-code

_background: [#3355](https://github.com/Agoric/agoric-sdk/pull/3355)_

## Module systems

Agoric SDK and most Dapps use Node.js modules (NESM).

Each `package.json` has properties that indicate whether it is using Node.js modules (NESM) or emulated modules using [standardthings/esm](https://github.com/standard-things/esm), which we call RESM for short, since the invocation is `node -r esm entrypoint.js`. Modules in a NESM package _should_ have a `"type": "module"` property in `package.json`, and modules in a RESM package _must not_ have a `"type": "module"` property in their `package.json` on Node.js 12 or newer. A RESM package will also have `-r esm` in any scripts, a `"ava": {"require": ["esm"]}` directive, and a dependency or dev-dependency on `"esm"`. A RESM package must use the Agoric fork of `esm`, like `"esm": "agoric-labs/esm#Agoric-built"` or `"resolutions": {"**/esm": "agoric-labs/esm#Agoric-built"}` to be able to import from NESM-migrated packages. Published versions of `esm` can only import other RESM packages, transitively.

## Rules for module import specifiers

The following guidance applies to NESM packaging, and is stricter than RESM, which is a thin veneer over Node.js’s implementation of CommonJS.

- All import specifiers within the same package are merely paths to the exact file, must have an extension, and must begin with `./` or `../` to distinguish them from specifiers for modules in other packages.
- Any specifier that is the exact name of another package does not need an extension. The reference points, effectively, at `package.json` which must have a `main` property that points to an exact file with an extension.
- Any other external specifier needs to have an extension.

The motivation behind the rules is that ESM is intended to be more suitable for direct use on the web, which means that ESM does not have a “search path”, won’t issue a sequence of HTTP requests until the response is not 404. It will only try one URL for each module specifier. That disqualifies old tricks like probing the extension (is there a `.node` DLL? is there a `.js` file?) or probing for `name` (if name is a file) or `name/index` (if name is a directory).

These rules are not exhaustive.  Node.js ESM introduces the properties `exports` and `imports` in `package.json` that provide module aliases externally or internally to a package. When using `exports`, another package *cannot* reach for an arbitrary module in another package. There must be an alias, so packages can determine their own API surface and often provide better names, like `@agoric/zoe/contract-support`, which would not need an extension. The sensible convention going forward, after RESM is fully exorcised, would be that *all* external module specifiers are aliases and should not have extensions. We’re not there yet.

## todo
 - [ ] emphasize Jessie; e.g. objects-as-closures over `class`
   - [ ] identify code not intended to be written in Jessie (@erights Jun 8)
 - [ ] static type checking with typescript and JSDoc: [properjs](http://properjs.org/)
   - [ ] handling / avoiding "ambient" types
   - [[adding globals|Add global variables to ESLint and JSDoc annotations validated by Typescript]]
   - [ ] use `unknown` rather than `any` in type declarations (or document justification for `any`) [SES-shim/issues/600](https://github.com/Agoric/SES-shim/issues/600)
 - [ ] CONTRIBUTING.md : move to or cite from 
 - [ ] [github PR template](https://docs.github.com/en/github/building-a-strong-community/creating-a-pull-request-template-for-your-repository) : move / copy to or cite from 
 - [ ] care with interleaving points: "The hazard is that, when both writing and reading a program, especially when reading other people's programs, an explicit `await` is not salient enough for people to understand that there's a turn boundary there, and that arbitrary turns interleave at that point, invalidating stateful assumptions." -- [erights Apr 2020](https://github.com/Agoric/Jessie/issues/45#issuecomment-615469084)
 - [ ] exceptions are not for flow control (or "errors are not normal API" or something like that)

