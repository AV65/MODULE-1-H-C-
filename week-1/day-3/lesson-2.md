# Lesson 2 - Mastering Relative and Absolute Sizes in Web Design 📏

## Learning Objectives

- Understand the difference between relative and absolute units in web design.
- Learn how to effectively use `em`, `rem`, `px`, `%`, `vw`, and `vh` units.
- Emphasize the importance of using percentages (`%`) for responsive design.
- Understand when and how to use `px` for vertical spacing without affecting responsiveness.

### What are Relative and Absolute Sizes? 🤔

In web design, the size of elements can be defined using different units. These units can be broadly categorized into two types: **absolute** and **relative**.

- **Absolute Units**: These units have a fixed size and are not affected by the context in which they are used. The most common absolute unit is `px` (pixels).
- **Relative Units**: These units are relative to another value, such as the size of the parent element or the root element (`<html>`). Common relative units include `em`, `rem`, `%`, `vw`, and `vh`.

### Exploring Different Units

1. **Pixels (`px`)**:
    - **Absolute Unit**: `px` is an absolute unit that represents a fixed number of pixels.
    - **Usage**: Best used for defining vertical spacing (like padding and margins) because it provides precise control and does not affect responsiveness.
    - **Example**: 

    ```css
    .element {
        margin-top: 20px;
    }
    ```

    - **Explanation**: Here, the margin above the element will always be 20 pixels, regardless of screen size.

2. **Percentages (`%`)**:
    - **Relative Unit**: `%` is a relative unit that defines size based on the parent element's dimensions.
    - **Usage**: Highly recommended for creating responsive designs, as it allows elements to resize based on the parent container or viewport.
    - **Example**:

    ```css
    .element {
        width: 50%;
    }
    ```

    - **Explanation**: The element will take up 50% of its parent container's width. If the parent container changes size, the element will adjust accordingly, making it responsive.

3. **EM (`em`)**:
    - **Relative Unit**: `em` is relative to the font size of the element itself or its parent.
    - **Usage**: Commonly used for font sizes and spacing, but can be tricky when used in nested elements, as its value compounds.
    - **Example**:

    ```css
    .element {
        font-size: 1.5em;
    }
    ```

    - **Explanation**: If the parent element's font size is 16px, this element will have a font size of 24px (1.5 times 16px).

4. **REM (`rem`)**:
    - **Relative Unit**: `rem` is relative to the font size of the root element (`<html>`).
    - **Usage**: Preferred over `em` for consistent scaling across the entire document, since it doesn’t compound in nested elements.
    - **Example**:

    ```css
    .element {
        font-size: 1.5rem;
    }
    ```

    - **Explanation**: If the root font size is 16px, this element's font size will be 24px.

5. **Viewport Width (`vw`) and Viewport Height (`vh`)**:
    - **Relative Units**: `vw` and `vh` are relative to the viewport's width and height, respectively.
    - **Usage**: Useful for full-screen elements or making elements that scale with the viewport size.
    - **Example**:

    ```css
    .element {
        height: 50vh;
    }
    ```

    - **Explanation**: The element's height will be 50% of the viewport's height.

### The Power of Percentages in Responsive Design

Percentages are incredibly powerful when creating responsive layouts. They allow your elements to fluidly adapt to the size of their parent containers, making your designs more flexible and adaptive across different screen sizes.

**Example:**

```css
.container {
    width: 80%; /* Takes 80% of the viewport width */
    margin: 0 auto; /* Centers the container horizontally */
}

.column {
    width: 30%; /* Each column takes 30% of the parent container's width */
    float: left;
    margin-right: 5%;
}

.column:last-child {
    margin-right: 0; /* Removes the margin on the last column */
}
```

**Explanation:**
- The `.container` width is set to 80% of the viewport, making it responsive.
- The `.column` elements take up 30% of the parent container, and the layout will adjust depending on the container's width. This approach is ideal for building responsive grids.

### When to Use `px` for Vertical Spacing

While percentages are great for width and overall responsiveness, using `px` for vertical spacing like margins and padding can provide consistency across devices:

```css
.element {
    margin-top: 20px;
    padding-bottom: 10px;
}
```

**Explanation:**
- The top margin will always be 20px, and the bottom padding will always be 10px, regardless of the screen size. This precise control ensures consistent spacing across various devices.

### Learn More

- **To delve deeper into the use of relative and absolute units, check out this [W3Schools Guide](https://www.w3schools.com/cssref/css_units.asp).**
- **Watch the [Relative Sizes, Percentage %](https://www.youtube.com/watch?v=HdSm-aDTes8) by ColorCode for a more visual explanation on how to use percentages and watch this [video](https://www.youtube.com/watch?v=N4Mt32GkBSI) to know why `REM` is better than `RM`.**

### NOTE:

*1- There are scenarios where the use of percentages (`%`) are extremely important. It can also present a drawback in certain use cases as well. Hence, understanding how they work is very important and is something you would learn more and more as you progress in your career*

*2- Remember that `px` and `rem` are still your friends when you need precise control, such as padding and margins.*

*3- Combining relative and absolute units effectively will help you create both visually appealing and functional designs.* 