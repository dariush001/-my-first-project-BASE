

# JavaScript Error Handling

## 1. What Is Error Handling?

Error handling helps developers manage unexpected problems without stopping an application unexpectedly.

## 2. The try...catch Statement

Use `try` to run code that might cause an error and `catch` to handle the error.

```javascript
try {
  const result = JSON.parse("invalid JSON");
  console.log(result);
} catch (error) {
  console.log("Something went wrong:", error.message);
}
```

## 3. The finally Block

The `finally` block runs whether an error occurs or not.

```javascript
try {
  console.log("Trying something...");
} catch (error) {
  console.log(error.message);
} finally {
  console.log("Operation finished.");
}
```

## 4. Throwing Custom Errors

Use `throw` to create an error when a condition is not valid.

```javascript
function checkAge(age) {
  if (age < 18) {
    throw new Error("You must be at least 18.");
  }

  return "Access granted.";
}

try {
  console.log(checkAge(16));
} catch (error) {
  console.log(error.message);
}
```

## 5. Best Practices

- Use clear and meaningful error messages.
- Handle errors close to where they occur.
- Avoid empty catch blocks.
- Do not expose passwords or private information in error messages.
- Log useful information when debugging.

## 6. Practice

Write a function that checks whether a number is positive. Throw an error if the number is zero or negative, then handle that error with `try...catch`.

