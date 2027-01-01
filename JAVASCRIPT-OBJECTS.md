

# JavaScript Objects

## 1. What Is an Object?

An object is a data structure that stores information as key-value pairs.

```javascript
const person = {
  name: "Alex",
  age: 25,
  city: "Amsterdam"
};
```

## 2. Accessing Properties

```javascript
console.log(person.name);
console.log(person["age"]);
```

## 3. Adding and Updating Properties

```javascript
person.email = "alex@example.com";
person.age = 26;
```

## 4. Removing Properties

```javascript
delete person.city;
```

## 5. Object Methods

Objects can contain functions called methods.

```javascript
const user = {
  name: "Sam",
  greet: function() {
    return "Hello, " + this.name;
  }
};

console.log(user.greet());
```

## 6. Useful Object Methods

```javascript
Object.keys(person);
Object.values(person);
Object.entries(person);
```

## 7. Practice

Create an object representing a book. Include its title, author, and publication year. Then print each property.

