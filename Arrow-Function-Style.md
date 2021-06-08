JavaScript has several syntaxes for functions / methods. For consistency, conciseness, and security ([#524](https://github.com/Agoric/agoric-sdk/issues/524)), we prefer [arrow function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) syntax:

```js
const foo = (a, b) => a + b;
harden(foo);

const bar = async (a, b) => a + b;
harden(bar);
```

```js
const obj = {
  add: (a, b) => a + b,
};
```

## Finding without `function foo`

Look for `name = ` or `name: `.

