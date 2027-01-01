

# HTML Multimedia Guide

## 1. What Is HTML Multimedia?

HTML provides elements for adding images, audio, and video to webpages.

## 2. Adding Images

Use the `<img>` element to display an image.

```html
<img
  src="images/photo.jpg"
  alt="A landscape with mountains"
  width="400"
>
```

The `alt` attribute provides alternative text for users who cannot see the image.

## 3. Adding Audio

Use the `<audio>` element to embed audio.

```html
<audio controls>
  <source src="audio/music.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>
```

## 4. Adding Video

Use the `<video>` element to embed video.

```html
<video controls width="500">
  <source src="video/demo.mp4" type="video/mp4">
  Your browser does not support video.
</video>
```

## 5. Responsive Images

The `picture` element allows different image sources for different screen sizes.

```html
<picture>
  <source media="(max-width: 600px)" srcset="images/small.jpg">
  <img src="images/large.jpg" alt="A beautiful landscape">
</picture>
```

## 6. Accessibility Best Practices

- Write meaningful image descriptions.
- Provide captions or transcripts for media when appropriate.
- Make media controls accessible.
- Avoid autoplaying audio unexpectedly.
- Consider users with limited bandwidth.

## 7. Practice

Create a webpage containing an image, an audio player, and a video player. Add appropriate alternative text and controls.

