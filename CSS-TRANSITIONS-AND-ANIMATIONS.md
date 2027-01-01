

# CSS Transitions and Animations

## 1. What Are CSS Transitions?

Transitions make changes between CSS property values happen smoothly.

## 2. Creating a Transition

```css
.button {
  background-color: blue;
  transition: background-color 0.3s ease;
}

.button:hover {
  background-color: green;
}
```

## 3. Transition Properties

Common transition properties include:

- `transition-property`
- `transition-duration`
- `transition-timing-function`
- `transition-delay`

## 4. CSS Animations

Animations allow elements to change styles through multiple keyframes.

```css
@keyframes slide {
  from {
    transform: translateX(0);
  }

  to {
    transform: translateX(100px);
  }
}

.box {
  animation: slide 2s ease-in-out infinite alternate;
}
```

## 5. Animation Properties

- `animation-name`: The animation's name.
- `animation-duration`: How long it takes.
- `animation-delay`: When it starts.
- `animation-iteration-count`: How many times it runs.
- `animation-direction`: The direction of playback.

## 6. Accessibility

Some users prefer reduced motion. Respect that preference when appropriate.

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

## 7. Practice

Create a button with a smooth hover transition and a box that moves using a CSS keyframe animation.

