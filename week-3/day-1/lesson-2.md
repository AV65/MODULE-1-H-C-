# Lesson 2 - Introduction to Tailwind CSS: Styling Simplified 🎨

<div style="text-align:center;">
    <img src="https://miro.medium.com/v2/resize:fit:1400/0*nGTqAcuGJb118YAO.png" alt="Tailwind CSS" style="width:40%;">
</div>

## Learning Objectives

- Understand what Tailwind CSS is and its importance in web development.

- Learn how to include Tailwind CSS in a project.

## What is Tailwind CSS? 🤔

Tailwind CSS is a utility-first CSS framework for rapidly building custom user interfaces. Unlike traditional CSS frameworks that provide pre-designed components, Tailwind provides low-level utility classes that let you build completely custom designs without ever leaving your HTML.

## Why Tailwind CSS Matters

Tailwind CSS simplifies the process of styling by providing utility classes that directly apply styles to elements. This approach promotes consistency, reduces the need for custom CSS, and speeds up the development process.

## How Tailwind CSS Works

Tailwind CSS uses a utility-first approach, meaning you can apply classes directly to HTML elements to style them. These classes are designed to be composable, allowing you to build complex designs by combining simple utility classes.

## Including Tailwind CSS in Your Project

You can include Tailwind CSS in your project using a Content Delivery Network (CDN) or by installing it via npm and building your custom CSS.

### Using Tailwind CSS CDN

Include the following link in the `<head>` section of your HTML document:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tailwind CSS Introduction</title>
    <link href="https://unpkg.com/tailwindcss@^2.2.0/dist/tailwind.min.css" rel="stylesheet">
</head>
<body>
    <!-- Your content here -->
</body>
</html>
```

### Installing Tailwind CSS via npm

1\. Install Tailwind CSS via npm:

```bash
npm install tailwindcss
```

2\. Create a `tailwind.config.js` file:

```bash
npx tailwindcss init
```

3\. Configure your template paths:

```javascript
module.exports = {
  purge: ['./src/**/*.{js,jsx,ts,tsx}', './public/index.html'],
  darkMode: false, // or 'media' or 'class'
  theme: {
    extend: {},
  },
  variants: {
    extend: {},
  },
  plugins: [],
}
```

4\. Add the Tailwind directives to your CSS:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

5\. Build your CSS:

```bash
npx tailwindcss build styles.css -o output.css
```

## Tailwind CSS Utility Classes

Tailwind CSS provides a wide variety of utility classes for building custom designs. Here are some common examples:

### Flexbox Utilities

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://unpkg.com/tailwindcss@^2.2.0/dist/tailwind.min.css" rel="stylesheet">
    <title>Tailwind CSS Flexbox</title>
</head>
<body>
    <div class="flex justify-center items-center h-screen">
        <div class="bg-blue-500 text-white p-4 rounded">Centered Box</div>
    </div>
</body>
</html>
```

**Explanation:**

- `flex` class makes the container a flex container.

- `justify-center` class centers the content horizontally.

- `items-center` class centers the content vertically.

- `h-screen` class sets the height of the container to the full height of the viewport.

- `bg-blue-500` class applies a blue background color.

- `text-white` class sets the text color to white.

- `p-4` class adds padding.

- `rounded` class rounds the corners of the box.

### Grid Utilities

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://unpkg.com/tailwindcss@^2.2.0/dist/tailwind.min.css" rel="stylesheet">
    <title>Tailwind CSS Grid</title>
</head>
<body>
    <div class="grid grid-cols-3 gap-4 p-4">
        <div class="bg-green-500 text-white p-4 rounded">Column 1</div>
        <div class="bg-green-500 text-white p-4 rounded">Column 2</div>
        <div class="bg-green-500 text-white p-4 rounded">Column 3</div>
    </div>
</body>
</html>
```

**Explanation:**

- `grid` class makes the container a grid container.

- `grid-cols-3` class creates three equal columns.

- `gap-4` class adds a gap between grid items.

- `p-4` class adds padding.

- `bg-green-500` class applies a green background color.

- `text-white` class sets the text color to white.

- `rounded` class rounds the corners of the boxes.

## Tailwind CSS Components

Tailwind CSS allows you to build components using utility classes. Here are a few examples:

### Buttons

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://unpkg.com/tailwindcss@^2.2.0/dist/tailwind.min.css" rel="stylesheet">
    <title>Tailwind CSS Buttons</title>
</head>
<body>
    <button class="bg-blue-500 text-white font-bold py-2 px-4 rounded">Primary</button>
    <button class="bg-gray-500 text-white font-bold py-2 px-4 rounded">Secondary</button>
    <button class="bg-green-500 text-white font-bold py-2 px-4 rounded">Success</button>
    <button class="bg-red-500 text-white font-bold py-2 px-4 rounded">Danger</button>
</body>
</html>
```

**Explanation:**

- `bg-blue-500` class applies a blue background color.

- `text-white` class sets the text color to white.

- `font-bold` class makes the text bold.

- `py-2` class adds vertical padding.

- `px-4` class adds horizontal padding.

- `rounded` class rounds the corners of the buttons.

### Navigation Bar

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://unpkg.com/tailwindcss@^2.2.0/dist/tailwind.min.css" rel="stylesheet">
    <title>Tailwind CSS Navbar</title>
</head>
<body>
    <nav class="bg-gray-800 p-4">
        <div class="container mx-auto flex justify-between items-center">
            <a href="#" class="text-white text-lg font-bold">Navbar</a>
            <div>
                <a href="#" class="text-gray-300 hover:text-white px-3 py-2 rounded-md text-sm font-medium">Home</a>
                <a href="#" class="text-gray-300 hover:text-white px-3 py-2 rounded-md text-sm font-medium">Features</a>
                <a href="#" class="text-gray-300 hover:text-white px-3 py-2 rounded-md text-sm font-medium">Pricing</a>
            </div>
        </div>
    </nav>
</body>
</html>
```

**Explanation:**

- `bg-gray-800` class applies a dark grey background color.

- `p-4` class adds padding.

- `container` class centers the content and provides padding.

- `mx-auto` class centers the container horizontally.

- `flex` class makes the container a flex container.

- `justify-between` class spaces the children elements evenly.

- `items-center` class centers the children elements vertically.

- `text-white` class sets the text color to white.

- `text-lg` class sets the text size to large.

- `font-bold` class makes the text bold.

- `text-gray-300` class applies a light grey text color.

- `hover:text-white` class changes the text color to white on hover.

- `px-3` class adds horizontal padding.

- `py-2` class adds vertical padding.

- `rounded-md` class rounds the corners of the elements.

- `text-sm` class sets the text size to small.

- `font-medium` class sets the font weight to medium.

## Tailwind CSS Forms

Tailwind CSS provides utility classes for styling forms:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://unpkg.com/tailwindcss@^2.2.0/dist/tailwind.min.css" rel="stylesheet">
    <title>Tailwind CSS Forms</title>
</head>
<body>
    <div class="container mx-auto p-4">
        <form class="bg-white shadow-md rounded px-8 pt-6 pb-8 mb-4">
            <div class="mb-4">
                <label class="block text-gray-700 text-sm font-bold mb-2" for="email">
                    Email Address
                </label>
                <input class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline" id="email" type="email">
            </div>
            <div class="mb-6">
                <label class="block text-gray-700 text-sm font-bold mb-2" for="password">
                    Password
                </label>
                <input class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 mb-3 leading-tight focus:outline-none focus:shadow-outline" id="password" type="password">
            </div>
            <div class="flex items-center justify-between">
                <button class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded focus:outline-none focus:shadow-outline" type="button">
                    Sign In
                </button>
                <a class="inline-block align-baseline font-bold text-sm text-blue-500 hover:text-blue-800" href="#">
                    Forgot Password?
                </a>
            </div>
        </form>
    </div>
</body>
</html>
```

**Explanation:**

- `container` class centers the content and provides padding.

- `mx-auto` class centers the container horizontally.

- `p-4` class adds padding.

- `bg-white` class sets the background color to white.

- `shadow-md` class adds a medium shadow.

- `rounded` class rounds the corners of the form.

- `px-8`, `pt-6`, `pb-8`, and `mb-4` classes add padding and margin.

- `mb-4` and `mb-6` classes add margin-bottom.

- `block` class makes the label a block element.

- `text-gray-700` class sets the text color to grey.

- `text-sm` class sets the text size to small.

- `font-bold` class makes the text bold.

- `shadow`, `appearance-none`, `border`, `rounded`, `w-full`, `py-2`, `px-3`, `text-gray-700`, `leading-tight`, `focus:outline-none`, and `focus:shadow-outline` classes style the input fields.

- `bg-blue-500`, `hover:bg-blue-700`, `text-white`, `font-bold`, `py-2`, `px-4`, `rounded`, `focus:outline-none`, and `focus:shadow-outline` classes style the button.

- `inline-block`, `align-baseline`, `font-bold`, `text-sm`, `text-blue-500`, and `hover:text-blue-800` classes style the link.

## Learn More

Watch these videos from Netninja's playlist on Tailwind CSS:

- [Tailwind CSS - Intro & Setup](https://www.youtube.com/watch?v=bxmDnn7lrnk&list=PL4cUxeGkcC9gpXORlEHjc5bgnIi5HEGhw)

- [Tailwind CSS - HTML Template](https://www.youtube.com/watch?v=3ZMUgga6SsY&list=PL4cUxeGkcC9gpXORlEHjc5bgnIi5HEGhw&index=2)

- [Tailwind CSS - Colors and Fonts](https://www.youtube.com/watch?v=w0KZhi3DD-0&list=PL4cUxeGkcC9gpXORlEHjc5bgnIi5HEGhw&index=3)

- [Tailwind CSS - Margin, Padding & Borders](https://www.youtube.com/watch?v=1g4W2U-l350&list=PL4cUxeGkcC9gpXORlEHjc5bgnIi5HEGhw&index=4)

### NOTE:

Watching the entire playlist is **OPTIONAL**. You only need to watch the first few videos to get a hang of how to use Tailwind CSS.

### You're on your way to mastering Tailwind CSS! 🎨 Keep designing and experimenting! 💻