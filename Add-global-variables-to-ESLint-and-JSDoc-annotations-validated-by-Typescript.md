# How to add globals to ESLint

Add an entry in the `globals` object in the [eslint-config package settings](https://github.com/Agoric/agoric-sdk/blob/db202b39235fcbbeba5ad131d8698bceb54f2566/packages/eslint-config/eslint-config.json#L12):

```json
  "globals": {
    "globalThis": "readonly",
    "BigInt": "readonly",
    ...
  },
```

Make sure to remove any `/* global */` comments as they will cause a linting error (no-redeclare) due to the variable already being declared.

# How to add globals to JSDoc annotations validated by TypeScript
Find or add a `globals.d.ts` to your package. Within the file, add a line, like:

```ts
declare global {
  var makeKind: function;
}
```

In the `jsconfig.json` for your package, make sure the `globals.d.ts` is included:

```
  "include": ["src/**/*.js", "exported.js", "globals.d.ts"],
```
