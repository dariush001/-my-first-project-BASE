

# JavaScript DOM Manipulation

## 1. What Is the DOM?

The Document Object Model (DOM) represents an HTML document as a tree of objects.

JavaScript can use the DOM to change webpage content, styles, and structure.

## 2. Selecting Elements

```javascript
const heading = document.getElementById("title");
const button = document.querySelector(".submit-button");
const paragraphs = document.querySelectorAll("p");
```

## 3. Changing Text

```javascript
const heading = document.getElementById("title");

heading.textContent = "Welcome to My Website!";
```

## 4. Changing CSS Styles

```javascript
const box = document.querySelector(".box");

box.style.backgroundColor = "lightblue";
box.style.padding = "20px";
```

## 5. Creating New Elements

```javascript
const newParagraph = document.createElement("p");

newParagraph.textContent = "This is a new paragraph.";

document.body.appendChild(newParagraph);
```

## 6. Handling Events

```javascript
const button = document.querySelector("button");

button.addEventListener("click", () => {
  alert("Button clicked!");
});
```

## 7. Removing Elements

```javascript
const message = document.querySelector(".message");

if (message) {
  message.remove();
}
```

## 8. Practice

Create a webpage with a button. When the button is clicked, use JavaScript to change a heading's text.

