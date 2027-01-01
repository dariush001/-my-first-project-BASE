

# JavaScript Modules

## 1. What Are JavaScript Modules?

Modules allow developers to split JavaScript code into separate files.

This makes projects easier to organize, maintain, and reuse.

## 2. Exporting Functions

Use `export` to make a function available to other files.

```javascript
// math.js

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

## 3. Importing Functions

Use `import` to use exported functions.

```javascript
// app.js

import { add, subtract } from "./math.js";

console.log(add(5, 3));
console.log(subtract(5, 3));
```

## 4. Default Export

A module can have one default export.

```javascript
// greeting.js

export default function greet(name) {
  return `Hello, ${name}!`;
}
```

Import it without curly braces:

```javascript
// app.js

import greet from "./greeting.js";

console.log(greet("Alex"));
```

## 5. Using Modules in HTML

Add `type="module"` to a script element.

```html
<script type="module" src="app.js"></script>
```

## 6. Benefits of Modules

- Organize large applications.
- Reuse code across files.
- Reduce global variable conflicts.
- Make code easier to test and maintain.

## 7. Practice

Create a module named `calculator.js` with functions for addition and multiplication. Import those functions into `app.js` and test them.

