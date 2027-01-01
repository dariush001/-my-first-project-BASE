

# JavaScript Regular Expressions

## 1. What Are Regular Expressions?

Regular expressions (RegEx) are patterns used to search, match, and validate text.

They are useful for checking user input and finding specific information in strings.

## 2. Creating a Regular Expression

```javascript
const pattern = /hello/i;

console.log(pattern.test("Hello world"));
```

The `i` flag makes the search case-insensitive.

## 3. Searching for Text

```javascript
const text = "Learning JavaScript is fun.";

const result = text.match(/JavaScript/);

console.log(result);
```

## 4. Common Pattern Characters

- `\d` matches a digit.
- `\w` matches a word character.
- `\s` matches whitespace.
- `.` matches most single characters.
- `+` matches one or more occurrences.
- `*` matches zero or more occurrences.
- `^` marks the beginning of a string.
- `$` marks the end of a string.

## 5. Checking a Pattern

Use `test()` to check whether a string matches a pattern.

```javascript
const numberPattern = /^\d+$/;

console.log(numberPattern.test("12345"));
console.log(numberPattern.test("12abc"));
```

## 6. Replacing Text

```javascript
const message = "I like cats.";

const updatedMessage = message.replace(/cats/, "dogs");

console.log(updatedMessage);
```

## 7. Practice

Write a regular expression that checks whether a string contains only digits. Test it with at least three different strings.

