

# JavaScript Asynchronous Programming

## 1. What Is Asynchronous Programming?

Asynchronous programming allows JavaScript to perform tasks without blocking the rest of the program.

It is useful for network requests, timers, and reading files.

## 2. setTimeout

`setTimeout` runs a function after a specified delay.

```javascript
setTimeout(() => {
  console.log("This message appears later.");
}, 2000);
```

## 3. Promises

A Promise represents the eventual success or failure of an asynchronous operation.

```javascript
const myPromise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Operation completed!");
  } else {
    reject("Operation failed.");
  }
});

myPromise
  .then(result => console.log(result))
  .catch(error => console.log(error));
```

## 4. Async and Await

The `async` and `await` keywords make asynchronous code easier to read.

```javascript
async function getData() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/posts/1"
  );

  const data = await response.json();
  console.log(data);
}

getData();
```

## 5. Handling Errors

Use `try...catch` inside an async function to handle errors.

```javascript
async function loadData() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/posts/1"
    );

    if (!response.ok) {
      throw new Error("Request failed");
    }

    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.log(error.message);
  }
}
```

## 6. Practice

Write an async function that fetches a public API and displays the returned data.

