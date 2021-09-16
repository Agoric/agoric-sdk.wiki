# Linting for Agoric Style

_part of [[Coding Style]]_

To be consistent with Agoric style, packages must use Agoric’s eslint rules and tooling. These are captured in packages, `@agoric/eslint-config` and `@agoric/eslint-plugin`. These must be configured in each of a project’s `package.json` files. The best way to get set up is to graft the most up-to-date properties from an example dapp like [`dapp-card-store`](https://github.com/agoric/dapp-card-store).

- [package.json](https://github.com/Agoric/dapp-card-store/blob/main/package.json)
- [contract/package.json](https://github.com/Agoric/dapp-card-store/blob/main/contract/package.json)
- [api/package.json](https://github.com/Agoric/dapp-card-store/blob/main/api/package.json)
- [ui/package.json](https://github.com/Agoric/dapp-card-store/blob/main/ui/package.json)

The noteworthy properties are:

- `eslintConfig`, which must at least have `"extends": ["@agoric"]`
- `prettier`, which must at least have `"trailingComma": "all"` and `"singleQuote": true` to be compatible with our eslint rules
- `devDependencies`, which must include all of the mentioned `eslint-plugin` packages because somehow we got this far without these becoming automatic.

By convention, we add `scripts` with the names `lint` and `lint-fix` so `yarn lint` and `yarn lint-fix` check and auto-fix source files automatically. We check all `.js` files, and you may to augment the pattern to reach any other extensions you use like `.cjs` or `.jsx`.

```json
{
  "scripts": {
    "lint": "eslint '**/*.{js,jsx}'",
    "lint-fix": "eslint --fix '**/*.{js,jsx}'"
  }
}
```