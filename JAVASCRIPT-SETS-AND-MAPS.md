

# JavaScript Sets and Maps

## 1. What Is a Set?

A `Set` is a collection of unique values. Duplicate values are automatically removed.

```javascript
const numbers = new Set([1, 2, 2, 3, 4]);

console.log(numbers);
```

## 2. Adding and Removing Set Values

```javascript
const fruits = new Set();

fruits.add("apple");
fruits.add("banana");
fruits.add("orange");

fruits.delete("banana");

console.log(fruits.has("apple"));
console.log(fruits.size);
```

## 3. What Is a Map?

A `Map` stores key-value pairs. Unlike ordinary objects, its keys can be values of different types.

```javascript
const user = new Map();

user.set("name", "Alex");
user.set("age", 25);

console.log(user.get("name"));
```

## 4. Checking and Removing Map Entries

```javascript
const scores = new Map();

scores.set("Sam", 90);
scores.set("Taylor", 85);

console.log(scores.has("Sam"));

scores.delete("Taylor");

console.log(scores.size);
```

## 5. Iterating Through a Map

```javascript
const countries = new Map([
  ["NL", "Netherlands"],
  ["DE", "Germany"],
  ["FR", "France"]
]);

for (const [code, country] of countries) {
  console.log(code, country);
}
```

## 6. Set vs. Map

- A `Set` stores unique values.
- A `Map` stores key-value pairs.
- Both are iterable.
- Both provide useful methods for managing collections.

## 7. Practice

Create a Set containing five favorite colors, including one duplicate. Then create a Map containing three students and their scores.

