### Arrow Functions in JavaScript

An **arrow function** is a concise way to write a function expression.  
It's introduced in ES6 and often used for short, single-purpose callbacks.

```js
const greet = name => `Hello, ${name}!`
```

This arrow function takes one parameter and returns a string.

Key Difference: Arrow functions do not have their own this context — they inherit it from the surrounding scope.
That makes them great for callbacks, but you should avoid them for methods or constructors.

MDN Reference:
[Arrow functions – MDN Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)