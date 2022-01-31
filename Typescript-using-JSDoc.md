Part of our [[Coding Style]] is to use TypeScript to annotate code. The code remains Javascript code, not TypeScript code, with the types defines in JSDoc.

There are some `.d.ts` files for when the [JSDoc supported types](https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html) don't suffice. (For example,   - [[adding globals|Add global variables to ESLint and JSDoc annotations validated by Typescript]]).

# Guidance

## Prefer type declarations at code sites

When type annotations were introduced they were mostly kept out of the code in a `types.js` file. Over time we've found that it's better to have the annotations with the code.

## Prefer explicit imports of types

Many types are still defined in the `types.js` and available implicitly through imports. Over time we've found that it's better to explicitly import types that are needed. E.g.,
```js
/** @typedef {import('child_process').ChildProcess} ChildProcess */
```

## Prefer `unknown` to `any`

Use `unknown` rather than `any` in type declarations (or document justification for `any`) [SES-shim/issues/600](https://github.com/Agoric/SES-shim/issues/600)

----

see also:
 - [[Add global variables to ESLint and JSDoc annotations validated by Typescript]]
 - http://properjs.org/