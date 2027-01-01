

# CSS Positioning Guide

## 1. What Is CSS Positioning?

The CSS `position` property controls how an element is placed in a webpage.

## 2. Static Position

`static` is the default positioning behavior.

```css
.box {
  position: static;
}
```

## 3. Relative Position

`relative` positions an element relative to its normal position.

```css
.box {
  position: relative;
  top: 10px;
  left: 20px;
}
```

## 4. Absolute Position

`absolute` positions an element relative to its nearest positioned ancestor.

```css
.container {
  position: relative;
}

.child {
  position: absolute;
  top: 0;
  right: 0;
}
```

## 5. Fixed Position

`fixed` positions an element relative to the browser viewport.

```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
}
```

## 6. Sticky Position

`sticky` behaves like relative positioning until a scrolling threshold is reached.

```css
.header {
  position: sticky;
  top: 0;
}
```

## 7. The z-index Property

The `z-index` property controls the stacking order of positioned elements.

```css
.modal {
  position: fixed;
  z-index: 1000;
}
```

## 8. Practice

Create a webpage with a sticky header and a notification badge positioned at the top-right corner of a button.

