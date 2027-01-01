

# HTML Tables Guide

## 1. What Are HTML Tables?

HTML tables display structured information in rows and columns.

## 2. Basic Table Structure

```html
<table>
  <tr>
    <th>Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Alex</td>
    <td>25</td>
  </tr>
  <tr>
    <td>Sam</td>
    <td>30</td>
  </tr>
</table>
```

## 3. Important Table Elements

- `<table>` creates the table.
- `<tr>` creates a row.
- `<th>` creates a header cell.
- `<td>` creates a data cell.
- `<caption>` adds a table caption.
- `<thead>` groups header rows.
- `<tbody>` groups body rows.
- `<tfoot>` groups footer rows.

## 4. Using Table Sections

```html
<table>
  <caption>Student Scores</caption>
  <thead>
    <tr>
      <th>Student</th>
      <th>Score</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Alex</td>
      <td>95</td>
    </tr>
  </tbody>
</table>
```

## 5. Spanning Cells

Use `colspan` to span multiple columns and `rowspan` to span multiple rows.

```html
<table>
  <tr>
    <th colspan="2">Personal Information</th>
  </tr>
  <tr>
    <td>Name</td>
    <td>Alex</td>
  </tr>
</table>
```

## 6. Accessibility Tips

- Use `<th>` for table headers.
- Add a descriptive `<caption>`.
- Use `scope="col"` or `scope="row"` where appropriate.
- Avoid tables for general page layout.

## 7. Practice

Create a table showing three products, their prices, and their categories.

