

# CSS Custom Properties

## 1. What Are CSS Custom Properties?

CSS Custom Properties, also called CSS variables, allow developers to define reusable values in stylesheets.

They help keep designs consistent and make styles easier to maintain.

## 2. Defining Variables

Use two hyphens (`--`) to create a custom property.

```css
:root {
  --primary-color: #2563eb;
  --text-color: #222222;
  --spacing: 16px;
}
```

## 3. Using Variables

Use the `var()` function to access a custom property.

```css
button {
  background-color: var(--primary-color);
  padding: var(--spacing);
  color: white;
}
```

## 4. Providing Fallback Values

A fallback value is used when a custom property is unavailable.

```css
.card {
  color: var(--text-color, black);
}
```

## 5. Changing Variables Locally

Custom properties can be overridden inside specific elements.

```css
:root {
  --theme-color: blue;
}

.dark-section {
  --theme-color: white;
  color: var(--theme-color);
}
```

## 6. Benefits

- Reuse common design values.
- Maintain consistent colors and spacing.
- Make themes easier to implement.
- Reduce repeated CSS values.

## 7. Practice

Create CSS variables for a website's primary color, background color, and font size. Use them to style a heading and a button.

