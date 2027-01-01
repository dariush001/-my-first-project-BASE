

# JavaScript Classes

## 1. What Are Classes?

Classes are templates for creating objects with shared properties and methods.

They provide a structured way to write object-oriented JavaScript.

## 2. Creating a Class

```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  introduce() {
    return `My name is ${this.name}.`;
  }
}

const person1 = new Person("Alex", 25);

console.log(person1.introduce());
```

## 3. Class Inheritance

A class can inherit properties and methods from another class using `extends`.

```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }

  speak() {
    return `${this.name} makes a sound.`;
  }
}

class Dog extends Animal {
  speak() {
    return `${this.name} barks.`;
  }
}

const dog = new Dog("Buddy");

console.log(dog.speak());
```

## 4. Static Methods

Static methods belong to the class itself, not to individual instances.

```javascript
class Calculator {
  static add(a, b) {
    return a + b;
  }
}

console.log(Calculator.add(5, 3));
```

## 5. Getters and Setters

Getters and setters allow controlled access to object properties.

```javascript
class Product {
  constructor(price) {
    this._price = price;
  }

  get price() {
    return this._price;
  }

  set price(value) {
    if (value >= 0) {
      this._price = value;
    }
  }
}

const item = new Product(20);
item.price = 30;

console.log(item.price);
```

## 6. Practice

Create a `Car` class with properties for brand, model, and year. Add a method that displays the car's information.

