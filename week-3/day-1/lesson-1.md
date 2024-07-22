# Lesson 1 - Introduction to Bootstrap: Building Responsive Websites Made Easy 🚀

<div style="text-align:center;">

    <img src="https://htmlburger.com/blog/wp-content/uploads/2021/02/lets-talk-about-bootstrap.png" alt="Bootstrap" style="width:40%;">

</div>

## Learning Objectives

- Understand what Bootstrap is and its importance in web development.

- Learn how to include Bootstrap in a project.


## What is Bootstrap? 🤔

Bootstrap is a popular front-end framework for developing responsive and mobile-first websites. It includes HTML, CSS, and JavaScript-based design templates for typography, forms, buttons, navigation, and other interface components.

## Why Bootstrap Matters

Bootstrap simplifies the development of responsive, mobile-first websites. It provides a consistent design foundation and saves developers time by offering pre-built components and a powerful grid system.

## How Bootstrap Works

Bootstrap provides a collection of CSS and JavaScript files that you can include in your project. These files contain styles and scripts that help you quickly build modern, responsive websites.

## Including Bootstrap in Your Project

You can include Bootstrap in your project using a Content Delivery Network (CDN) or by downloading the files.

### Using Bootstrap CDN

Include the following links in the `<head>` section of your HTML document:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bootstrap Introduction</title>
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.9.3/dist/umd/popper.min.js"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"></script>
</head>
<body>
    <!-- Your content here -->
</body>
</html>
```

### Downloading Bootstrap

1\. Download Bootstrap from the official [Bootstrap website](https://getbootstrap.com/).

2\. Unzip the downloaded file and include the CSS and JS files in your project.

```html

```

## Bootstrap Grid System

Bootstrap's grid system allows you to create responsive layouts with ease. It uses a series of containers, rows, and columns to layout and align content.

### Basic Grid Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" rel="stylesheet">
    <title>Bootstrap Grid</title>
</head>
<body>
    <div class="container">
        <div class="row">
            <div class="col-sm-4">Column 1</div>
            <div class="col-sm-4">Column 2</div>
            <div class="col-sm-4">Column 3</div>
        </div>
    </div>
</body>
</html>
```

**Explanation:**

-   The `container` class creates a responsive fixed-width container. It ensures that the content is centered on the page and has some padding.
-   The `row` class creates a horizontal group of columns. It ensures that the columns are aligned properly within the container.
-   The `col-sm-4` class creates a column that spans 4 out of 12 grid spaces on small devices and up. Bootstrap's grid system is based on a 12-column layout, so this means that three `col-sm-4` columns will fit perfectly within a single row.

## Bootstrap Components

Bootstrap includes a wide variety of components to enhance your web page. Here are a few examples:

### Buttons

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" rel="stylesheet">
    <title>Bootstrap Buttons</title>
</head>
<body>
    <button type="button" class="btn btn-primary">Primary</button>
    <button type="button" class="btn btn-secondary">Secondary</button>
    <button type="button" class="btn btn-success">Success</button>
    <button type="button" class="btn btn-danger">Danger</button>
    <button type="button" class="btn btn-warning">Warning</button>
    <button type="button" class="btn btn-info">Info</button>
    <button type="button" class="btn btn-light">Light</button>
    <button type="button" class="btn btn-dark">Dark</button>
</body>
</html>
```

**Explanation:**

-   The `btn` class is a base class that all Bootstrap buttons share. It gives the button a consistent look and feel.
-   The `btn-primary` class applies a blue background color and white text color, indicating a primary action.
-   The `btn-secondary` class applies a grey background color and white text color, indicating a secondary action.
-   The `btn-success` class applies a green background color and white text color, indicating a successful action.
-   The `btn-danger` class applies a red background color and white text color, indicating a dangerous or potentially negative action.
-   The `btn-warning` class applies a yellow background color and black text color, indicating a warning or alert.
-   The `btn-info` class applies a light blue background color and white text color, indicating informational content.
-   The `btn-light` class applies a white background color and black text color, indicating a light or neutral action.
-   The `btn-dark` class applies a dark grey (almost black) background color and white text color, indicating a dark or neutral action.


### Navigation Bar

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" rel="stylesheet">
    <title>Bootstrap Navbar</title>
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-light bg-light">
        <a class="navbar-brand" href="#">Navbar</a>
        <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav">
                <li class="nav-item active">
                    <a class="nav-link" href="#">Home <span class="sr-only">(current)</span></a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#">Features</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#">Pricing</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link disabled" href="#" tabindex="-1" aria-disabled="true">Disabled</a>
                </li>
            </ul>
        </div>
    </nav>
</body>
</html>
```

**Explanation:**

-   The `navbar` class creates a responsive navigation bar.
-   The `navbar-expand-lg` class makes the navbar expand (show its content) on large screens and collapse (hide its content) on smaller screens.
-   The `navbar-light` class applies light background color and dark text color to the navbar.
-   The `bg-light` class applies a light background color to the navbar.
-   The `navbar-brand` class styles the brand/logo link in the navbar.
-   The `navbar-toggler` class styles the toggle button for the collapsible navbar.
-   The `navbar-toggler-icon` class adds an icon to the toggle button.
-   The `collapse navbar-collapse` classes make the navbar content collapsible on small screens.
-   The `navbar-nav` class styles the list of navigation links.
-   The `nav-item` class styles each navigation link as an item in the navbar.
-   The `nav-link` class styles the actual links in the navbar.
-   The `active` class indicates the active/current page.
-   The `disabled` class indicates a disabled link.

## Bootstrap Forms

Bootstrap also provides styling for forms:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" rel="stylesheet">
    <title>Bootstrap Forms</title>
</head>
<body>
    <div class="container">
        <form>
            <div class="form-group">
                <label for="exampleInputEmail1">Email address</label>
                <input type="email" class="form-control" id="exampleInputEmail1" aria-describedby="emailHelp">
                <small id="emailHelp" class="form-text text-muted">We'll never share your email with anyone else.</small>
            </div>
            <div class="form-group">
                <label for="exampleInputPassword1">Password</label>
                <input type="password" class="form-control" id="exampleInputPassword1">
            </div>
            <div class="form-check">
                <input type="checkbox" class="form-check-input" id="exampleCheck1">
                <label class="form-check-label" for="exampleCheck1">Check me out</label>
            </div>
            <button type="submit" class="btn btn-primary">Submit</button>
        </form>
    </div>
</body>
</html>
```
**Explanation:**

-   The `container` class creates a responsive fixed-width container for the form.
-   The `form-group` class creates a margin around each form control, making the form more readable and organized.
-   The `form-control` class styles the input fields, giving them a consistent look and feel.
-   The `form-check` class styles checkboxes and radio buttons, ensuring they are aligned and spaced properly.
-   The `form-check-input` class styles the actual checkbox input.
-   The `form-check-label` class styles the label for the checkbox.
-   The `btn` class is a base class for buttons, and the `btn-primary` class gives the button a primary style.

## Learn More

Watch these videos from Netninja's playlist on Bootstrap 5
- [Bootstrap 5 - Intro & Setup](https://www.youtube.com/watch?v=O_9u1P5YjVc&list=PL4cUxeGkcC9joIM91nLzd_qaH_AimmdAR&index=1)
- [Bootstrap 5 - New Features](https://www.youtube.com/watch?v=YQRmczOYIG0&list=PL4cUxeGkcC9joIM91nLzd_qaH_AimmdAR&index=2)
- [Bootstrap 5 - Colours & Typography](https://www.youtube.com/watch?v=iUCyU_U0J2E&list=PL4cUxeGkcC9joIM91nLzd_qaH_AimmdAR&index=3)

### NOTE:
Watching the entire playlist is **OPTIONAL**. You only need to watch the first few videos to get a hang of how to use Bootstrap. 

### You're on your way to mastering Bootstrap! 🚀 Keep designing and experimenting! 💻
