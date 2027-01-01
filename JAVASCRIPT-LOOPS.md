

# JavaScript Loops

## 1. What Are Loops?

Loops allow us to repeat a block of code multiple times.

## 2. For Loop

A `for` loop is useful when we know how many times we want to repeat an action.

```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

## 3. While Loop

A `while` loop repeats as long as its condition is true.

```javascript
let count = 1;

while (count <= 5) {
  console.log(count);
  count++;
}
```

## 4. Do...While Loop

This loop runs its code at least once before checking the condition.

```javascript
let number = 1;

do {
  console.log(number);
  number++;
} while (number <= 5);
```

## 5. For...Of Loop

Use `for...of` to iterate over values in an array.

```javascript
const fruits = ["apple", "banana", "orange"];

for (const fruit of fruits) {
  console.log(fruit);
}
```

## 6. Break and Continue

- `break` stops the loop.
- `continue` skips the current iteration.

```javascript
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    continue;
  }

  console.log(i);
}
```

## 7. Practice

Write a loop that prints all even numbers between 2 and 20.

