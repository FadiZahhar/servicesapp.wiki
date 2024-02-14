The `display: grid` property in CSS is a powerful layout system designed for two-dimensional layout management. Unlike Flexbox, which is primarily for one-dimensional layouts (either rows or columns), Grid enables you to work with both rows and columns simultaneously. It provides a more efficient way of designing web layouts without having to use floats or positioning.

### Basics of CSS Grid

When you apply `display: grid` to an element, it becomes a grid container, and its direct children become grid items. The grid container can define columns and rows using `grid-template-columns` and `grid-template-rows` properties.

### Columns and Rows

- **`grid-template-columns`** and **`grid-template-rows`**: These properties define the columns and rows of the grid with a space-separated list of values. The values can be lengths, percentages, or the `fr` unit, which represents a fraction of the available space in the grid container.

  ```css
  .container {
    display: grid;
    grid-template-columns: 100px 200px auto;
    grid-template-rows: 50px 100px;
  }
  ```

### Gap Between Grid Items

- **`gap`** (formerly `grid-gap`): This property defines the space between grid items. You can specify it as a single value to set both row and column gaps or as two values to set row and column gaps separately.

  ```css
  .container {
    display: grid;
    gap: 10px; /* Sets both row and column gaps */
    /* Or use the following for specific row and column gaps */
    /* gap: 10px 20px; */
  }
  ```

### Placing Grid Items

- **`grid-column`** and **`grid-row`**: These properties are used on grid items to specify their location within the grid. You can define the start and end lines for each item, controlling its span across rows or columns.

  ```css
  .item {
    grid-column: 1 / 3; /* Spans from column line 1 to 3 */
    grid-row: 1 / 2; /* Spans from row line 1 to 2 */
  }
  ```

### Grid Areas

- **`grid-template-areas`**: This property defines areas within the grid. You assign names to different parts of your grid layout and then place grid items by referencing these names.

  ```css
  .container {
    display: grid;
    grid-template-areas: 
      "header header header"
      "sidebar content content"
      "footer footer footer";
  }

  .header { grid-area: header; }
  .sidebar { grid-area: sidebar; }
  .content { grid-area: content; }
  .footer { grid-area: footer; }
  ```

### Alignment and Justification

- **`justify-items`**, **`align-items`**, **`justify-content`**, and **`align-content`**: These properties control the alignment and spacing of grid items and the grid itself within the container.

  - `justify-*` properties manage horizontal alignment (along the row axis).
  - `align-*` properties manage vertical alignment (along the column axis).

### Responsive Design

Grid's flexibility makes it an excellent choice for responsive design. You can use media queries to change the grid's layout at different breakpoints, making your design adapt to various screen sizes.

```css
.container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
}
```

This example creates a responsive grid that adjusts the number of columns based on the container's width, with each column having a minimum width of 100px and taking up an equal fraction of the available space.

CSS Grid opens up a world of possibilities for web layouts, making it simpler to create complex, responsive designs that were difficult to achieve with older methods.