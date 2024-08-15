# Lesson 5 - Introduction to SASS: Supercharging Your CSS 🚀

<div style="text-align:center;">
    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR01L6Jq6BvPIjmhTliTvigg2nAADj_Z-cfPw&s" alt="SASS" style="width:30%;">
</div>

## Learning Objectives

- Understand what SASS is and its importance in CSS development.
- Learn how to include SASS in a project.
- Explore the key features and benefits of using SASS, such as variables, nesting, and mixins.

## What is SASS? 🤔

SASS (Syntactically Awesome Style Sheets) is a powerful CSS preprocessor that allows developers to write more maintainable, readable, and reusable CSS. It adds features like variables, nested rules, and functions that aren't available in regular CSS, making the styling process more efficient.

## Why SASS Matters

SASS helps you write cleaner and more organized CSS by providing advanced features like variables, loops, and inheritance. It enables you to split your CSS into smaller, reusable modules and streamline your workflow with its powerful tools.

## How SASS Works

SASS compiles into regular CSS. You write your styles in SASS syntax, and the SASS compiler processes your code and outputs standard CSS that can be used in the browser.

### Two SASS Syntaxes:
1. **SCSS**: This syntax is similar to regular CSS but adds SASS's extra features. It uses curly braces and semicolons like CSS.
2. **Indented Syntax**: This is the older syntax, which uses indentation instead of curly braces and semicolons. However, SCSS is more popular due to its similarity to CSS.

## Including SASS in Your Project

You can include SASS in your project by installing the SASS compiler and setting up a build process.

### Using SASS in Your Project

To get started, you need to install SASS. You can do this globally on your system or locally within your project.

1. **Install SASS via npm**:
   ```bash
   npm install -g sass
   ```

2. **Compile SASS to CSS**:
   After installing SASS, you can compile your `.scss` files into `.css` by running the following command:
   ```bash
   sass input.scss output.css
   ```

   You can also set it to watch mode to automatically compile your SASS when changes are made:
   ```bash
   sass --watch input.scss:output.css
   ```

## Key Features of SASS

### 1. Variables

SASS allows you to define variables for colors, fonts, spacing, and other CSS values. This makes it easier to manage and update your styles.

```scss
// Define variables
$primary-color: #3498db;
$font-stack: 'Roboto', sans-serif;

body {
  font-family: $font-stack;
  color: $primary-color;
}
```

### 2. Nesting

SASS lets you nest your CSS selectors, making your code more readable and maintaining a clear hierarchy.

```scss
nav {
  ul {
    margin: 0;
    padding: 0;
    list-style: none;

    li {
      display: inline-block;

      a {
        text-decoration: none;
        color: $primary-color;
      }
    }
  }
}
```

### 3. Mixins

Mixins allow you to create reusable chunks of CSS that you can include in other styles. They are especially useful for handling vendor prefixes.

```scss
@mixin border-radius($radius) {
  -webkit-border-radius: $radius;
  -moz-border-radius: $radius;
  border-radius: $radius;
}

button {
  @include border-radius(5px);
}
```

### 4. Inheritance

SASS allows you to extend an existing class and inherit its styles. This is useful for sharing common styles between elements.

```scss
.message {
  padding: 10px;
  border: 1px solid #ccc;
  color: #333;
}

.success {
  @extend .message;
  border-color: green;
}

.error {
  @extend .message;
  border-color: red;
}
```

## SASS in Action

Below is an example of a SASS file that uses variables, nesting, and mixins:

```scss
$primary-color: #3498db;
$secondary-color: #2ecc71;
$font-stack: 'Roboto', sans-serif;

@mixin button-style($bg-color) {
  background-color: $bg-color;
  border: none;
  color: white;
  padding: 10px 20px;
  cursor: pointer;
  &:hover {
    background-color: darken($bg-color, 10%);
  }
}

body {
  font-family: $font-stack;
  color: $primary-color;
}

button.primary {
  @include button-style($primary-color);
}

button.secondary {
  @include button-style($secondary-color);
}
```

When compiled, this SASS file will generate the following CSS:

```css
body {
  font-family: 'Roboto', sans-serif;
  color: #3498db;
}

button.primary {
  background-color: #3498db;
  border: none;
  color: white;
  padding: 10px 20px;
  cursor: pointer;
}

button.primary:hover {
  background-color: #2980b9;
}

button.secondary {
  background-color: #2ecc71;
  border: none;
  color: white;
  padding: 10px 20px;
  cursor: pointer;
}

button.secondary:hover {
  background-color: #27ae60;
}
```

## Learn More (OPTIONAL)

To dive deeper into SASS, check out the following resources:

- [SASS Official Documentation](https://sass-lang.com/documentation)
- [SASS Crash Course - Traversy Media](https://www.youtube.com/watch?v=nu5mdN2JIwM)
- [SASS Tutorial - The Net Ninja](https://www.youtube.com/watch?v=_kqN4hl9bGc&list=PL4cUxeGkcC9jxJX7vojNVK-o8ubDZEcNb)

### NOTE:

*While using SASS is not mandatory during your training at ElevateHER, this lesson is designed to introduce you to different options for styling a webpage. As you progress in your web development career, you may choose to explore and experiment with SASS to enhance your skills and efficiency.*