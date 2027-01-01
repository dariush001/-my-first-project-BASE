# JavaScript Strings Guide

## What Is a String?

A string is a data type used to represent text in JavaScript.

```javascript
const firstName = "Alex";
const message = 'Hello, world!';
```

## String Length

Use the `length` property to get the number of characters.

```javascript
const language = "JavaScript";
console.log(language.length);
```

## Changing Letter Case

```javascript
const text = "Hello World";

console.log(text.toUpperCase());
console.log(text.toLowerCase());
```

## Finding Text

Use `includes()` to check whether a string contains specific text.

```javascript
const sentence = "Learning JavaScript is useful";

console.log(sentence.includes("JavaScript"));
```

## Extracting Parts of a String

Use `slice()` to extract part of a string.

```javascript
const word = "JavaScript";

console.log(word.slice(0, 4));
```

## Template Literals

Template literals use backticks and allow variables inside strings.

```javascript
const name = "Alex";
const greeting = `Hello, ${name}!`;

console.log(greeting);
```

## Best Practices

- Use clear variable names.
- Prefer template literals for dynamic text.
- Remember that strings are immutable.
- Use built-in string methods when possible.
- Handle empty strings when necessary.

## Summary

JavaScript strings provide useful tools for creating, searching, and manipulating text.
