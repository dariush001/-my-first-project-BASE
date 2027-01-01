

# JavaScript JSON Guide

## 1. What Is JSON?

JSON stands for JavaScript Object Notation. It is a lightweight format used to store and exchange data.

## 2. JSON Example

```json
{
  "name": "Alex",
  "age": 25,
  "isStudent": true,
  "skills": ["HTML", "CSS", "JavaScript"]
}
```

## 3. Convert JavaScript Objects to JSON

Use `JSON.stringify()` to convert an object into a JSON string.

```javascript
const user = {
  name: "Alex",
  age: 25
};

const jsonData = JSON.stringify(user);

console.log(jsonData);
```

## 4. Convert JSON to JavaScript Objects

Use `JSON.parse()` to convert a valid JSON string into a JavaScript value.

```javascript
const jsonData = '{"name":"Alex","age":25}';

const user = JSON.parse(jsonData);

console.log(user.name);
```

## 5. Handling Invalid JSON

Invalid JSON causes `JSON.parse()` to throw an error.

```javascript
try {
  const data = JSON.parse("{invalid}");
  console.log(data);
} catch (error) {
  console.log("Invalid JSON:", error.message);
}
```

## 6. Common Uses

- Sending data between a browser and a server.
- Working with REST APIs.
- Saving structured information.
- Configuring applications.

## 7. Practice

Create a JavaScript object containing a book's title, author, and year. Convert it to JSON, then parse it back into an object.

