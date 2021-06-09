JavaScript has several syntaxes for functions / methods. For consistency, conciseness, and security ([#524](https://github.com/Agoric/agoric-sdk/issues/524)), we use [arrow function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) syntax in our preferred dialect, [Jessie](https://github.com/endojs/Jessie):

```js
const foo = (a, b) => a + b;
harden(foo);

const bar = async (a, b) => a + b;
harden(bar);

export const baz = (a, b) => a + b;
harden(bar);
```

```js
const obj = harden({
  add: (a, b) => a + b,
});
```

## Finding without `function foo`

Look for `name = ` or `name: `.

----
_category: [[Coding Style]]_
