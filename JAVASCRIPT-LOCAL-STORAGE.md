

# JavaScript Local Storage

## 1. What Is Local Storage?

Local Storage is a browser feature that allows websites to store data as key-value pairs.

The data remains available after the browser is closed and reopened, unless it is cleared.

## 2. Saving Data

Use `setItem()` to save a value.

```javascript
localStorage.setItem("username", "Alex");
```

## 3. Reading Data

Use `getItem()` to retrieve a saved value.

```javascript
const username = localStorage.getItem("username");

console.log(username);
```

## 4. Removing Data

Use `removeItem()` to delete a specific item.

```javascript
localStorage.removeItem("username");
```

## 5. Clearing Local Storage

Use `clear()` to remove all items from the current website's local storage.

```javascript
localStorage.clear();
```

## 6. Storing Objects

Local Storage stores strings, so objects must be converted using JSON.

```javascript
const user = {
  name: "Alex",
  age: 25
};

localStorage.setItem("user", JSON.stringify(user));

const savedUser = JSON.parse(
  localStorage.getItem("user")
);

console.log(savedUser.name);
```

## 7. Best Practices

- Do not store passwords or sensitive information in Local Storage.
- Handle missing or invalid data.
- Use JSON to store structured data.
- Remember that Local Storage is specific to a website's origin.

## 8. Practice

Create a small application that saves a user's name in Local Storage and displays it when the page is opened again.

