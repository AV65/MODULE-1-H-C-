# Lesson 3 - Activity

## Task: Create an HTML and CSS File

- The objective of this task is to create a simple HTML file with a heading and style it using CSS. You will use Visual Studio Code (VSCode) and test your work using the Live Server extension.

### Task Description

1. **Set Up Your Environment**: Ensure you have Visual Studio Code (VSCode) installed on your computer. If not, download and install it from [here](https://code.visualstudio.com/).

2. **Install Live Server Extension**: Install the Live Server extension in VSCode. You can find it in the Extensions view (click the Extensions icon on the Sidebar or press `Ctrl+Shift+X`).

3. **Create an HTML File**:
    - Open VSCode and create a new file.
    - Save the file as `index.html`.
    - Add the following code to your `index.html` file:
        ```html
        <!DOCTYPE html>
        <html lang="en">
        <head>
            <meta charset="UTF-8">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <title>My First HTML Page</title>
            <link rel="stylesheet" href="styles.css">
        </head>
        <body>
            <h1>Hello SHEros</h1>
        </body>
        </html>
        ```

4. **Create a CSS File**:
    - In the same directory as your `index.html` file, create another new file.
    - Save the file as `styles.css`.
    - Add the following code to your `styles.css` file:
        ```css
        h1 {
            color: blue;
        }
        ```

5. **Run Your Project**:
    - Open your `index.html` file in VSCode.
    - Right-click on the `index.html` file and select "Open with Live Server". Your default web browser should open, displaying your HTML file.
    - Verify that the text "Hello SHEros" appears in blue color.

6. **Use GitFlow to Implement the Project**:
    - **Initialize a Git Repository**: 
        ```sh
        git init
        git add .
        git commit -m "Initial commit"
        ```

    - **Create a Feature Branch**:
        ```sh
        git checkout -b feature/create-html-css
        ```

    - **Develop Your Project**:
        - Create your `index.html` and `styles.css` files as described above.
        - Add and commit your changes:
            ```sh
            git add index.html styles.css
            git commit -m "Add HTML and CSS files with Hello SHEros heading"
            ```

    - **Merge Your Feature Branch**:
        - Switch to the `develop` branch and merge your feature branch:
            ```sh
            git checkout develop
            git merge feature/create-html-css
            ```

7. **Create a Pull Request on GitHub**:
    - Push your branches to GitHub:
        ```sh
        git remote add origin <your-github-repository-url>
        git push -u origin develop
        git push origin feature/create-html-css
        ```

    - Open GitHub and create a Pull Request from your `feature/create-html-css` branch into the `develop` branch.
    - Request a review from your instructor or peers.

8. **Submit Your Work**:
    - Ensure your project is correctly displaying "Hello SHEros" in blue.
    - Save your work and be prepared to present your code and the output to your instructor or peers.

**NOTE:** If you are unfamiliar with using VSCode or the Live Server extension, visit this [link](https://www.youtube.com/watch?v=5lX9gQqjQ5w) for a tutorial on how to set up and use Live Server. For a guide on using GitFlow and creating pull requests, watch this [video](#).

### You're making excellent progress! Keep up the great work SHEro!🚀
fgv