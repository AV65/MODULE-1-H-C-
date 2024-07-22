# Lesson 1 - Adding Background Pictures or Videos to a Website 🌆🎥

## Learning Objectives

- Understand the methods to add background pictures and videos to a website.
- Learn to utilize CSS properties for background images and HTML5 for background videos.
- Gain proficiency in creating visually appealing web pages with dynamic backgrounds.

## Why Background Images and Videos Matter

Background images and videos can greatly enhance the visual appeal of a website, creating a more engaging and immersive user experience. They help set the tone and mood of the website, making it more memorable and visually attractive.

## Key Concepts for Background Images and Videos

1. **Background Images**:
    - **CSS Properties**: Use CSS properties to set and style background images.
    - **Positioning and Sizing**: Control the position, size, and repeat behavior of background images.

2. **Background Videos**:
    - **HTML5 `<video>` Element**: Embed videos using the HTML5 `<video>` element.
    - **CSS for Styling**: Use CSS to control the appearance and behavior of background videos.

## Adding Background Images

### CSS Properties for Background Images

To add a background image to an element, use the `background-image` property in CSS. Here is an example:

```css
body {
    background-image: url('background.jpg');
    background-size: cover; /* Ensure the image covers the entire background */
    background-position: center; /* Center the background image */
    background-repeat: no-repeat; /* Prevent the image from repeating */
}
```

- **`background-image`**: Specifies the image to use.
- **`background-size`**: Controls the size of the image (e.g., `cover`, `contain`, specific dimensions).
- **`background-position`**: Determines the position of the image within the element.
- **`background-repeat`**: Defines if and how the background image repeats.

## Adding Background Videos

### HTML5 and CSS for Background Videos

To add a background video, use the HTML5 `<video>` element and style it with CSS:

```html
<div class="video-background">
    <video autoplay muted loop>
        <source src="background-video.mp4" type="video/mp4">
        Your browser does not support the video tag.
    </video>
</div>
```

```css
.video-background {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
    z-index: -1; /* Ensure the video is behind other content */
}

.video-background video {
    width: 100%;
    height: 100%;
    object-fit: cover; /* Ensure the video covers the entire background */
}
```

- **`<video>` Element**: The HTML5 `<video>` element is used to embed the video.
- **`autoplay`**: Starts the video automatically.
- **`muted`**: Mutes the audio.
- **`loop`**: Loops the video playback.
- **`object-fit`**: Ensures the video covers the entire background area.

## Learning More About Adding Background Images and Videos

- For a better understanding of how to add background images and videos to a website, read this comprehensive article: [How to Add Background Images and Videos](https://www.w3schools.com/howto/howto_css_full_page.asp) on W3Schools.

- Also watch [Background images with HTML & CSS](https://www.youtube.com/watch?v=zHZRFwWQt2w&t=542s) by Kevin Powell

### You're on your way to mastering background images and videos! 🚀 Keep designing and experimenting! 💻
