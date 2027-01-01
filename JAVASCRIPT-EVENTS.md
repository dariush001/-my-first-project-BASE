

# JavaScript Events

## 1. What Are Events?

Events are actions or occurrences that happen in a browser, such as clicking a button, typing text, or submitting a form.

JavaScript can respond to these events.

## 2. Click Events

```javascript
const button = document.querySelector("#myButton");

button.addEventListener("click", () => {
  console.log("The button was clicked!");
});
```

## 3. Mouse Events

```javascript
const box = document.querySelector(".box");

box.addEventListener("mouseover", () => {
  box.textContent = "Mouse is over the box";
});

box.addEventListener("mouseout", () => {
  box.textContent = "Move your mouse here";
});
```

## 4. Keyboard Events

```javascript
document.addEventListener("keydown", (event) => {
  console.log("Key pressed:", event.key);
});
```

## 5. Form Events

```javascript
const form = document.querySelector("#myForm");

form.addEventListener("submit", (event) => {
  event.preventDefault();
  console.log("Form submitted!");
});
```

## 6. The Event Object

The event object contains information about an event.

```javascript
document.addEventListener("click", (event) => {
  console.log("Clicked element:", event.target);
});
```

## 7. Practice

Create a button and use an event listener to count how many times it is clicked.

