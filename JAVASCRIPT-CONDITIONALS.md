

# JavaScript Conditional Statements

## 1. What Are Conditionals?

Conditional statements allow a program to make decisions based on different conditions.

## 2. The if Statement

```javascript
const age = 20;

if (age >= 18) {
  console.log("You are an adult.");
}
```

## 3. The if...else Statement

```javascript
const temperature = 15;

if (temperature > 25) {
  console.log("It is warm.");
} else {
  console.log("It is cool.");
}
```

## 4. The else if Statement

Use `else if` to check multiple conditions.

```javascript
const score = 85;

if (score >= 90) {
  console.log("Grade A");
} else if (score >= 80) {
  console.log("Grade B");
} else if (score >= 70) {
  console.log("Grade C");
} else {
  console.log("Try again.");
}
```

## 5. The switch Statement

```javascript
const day = "Monday";

switch (day) {
  case "Monday":
    console.log("Start of the week");
    break;
  case "Friday":
    console.log("Almost the weekend");
    break;
  default:
    console.log("Another day");
}
```

## 6. The Ternary Operator

A short way to write a simple condition.

```javascript
const isMember = true;

const message = isMember
  ? "Welcome back!"
  : "Please sign up.";

console.log(message);
```

## 7. Practice

Create a variable called `score`. Use conditional statements to print whether the score is passing or failing.

