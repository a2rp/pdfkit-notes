# 17. Tables and structured data

Tables help readers compare repeated values such as line items, scores, or monthly totals. PDFKit’s table API accepts a `data` array. The first row can serve as headings, and additional rows can flow onto later pages.

```js
doc.table({
  data: [
    ['Item', 'Quantity', 'Price'],
    ['Notebook', '2', '$4.50'],
    ['Pen', '3', '$1.25'],
  ],
  columnStyles: [120, 70, 80],
  rowStyles: { border: 0.5, padding: 6 },
});
```

The table participates in document flow, so later text is placed below it. Options can customize column widths, cell padding, borders, alignment, background, and header rows. When a table spans pages, set `headerRows` if you want header rows repeated. Test long values and narrow columns because text wrapping changes row height.

Tables should remain readable when printed and zoomed. Avoid tiny type, excessive grid lines, and color-only meaning. For accessibility, table headers and data cells need correct logical structure; see the accessibility chapter rather than assuming visual layout creates tags automatically.

## Practice

1. **Exercise:** Add a fourth row for `Pencil`, quantity `5`, price `$0.50`.
2. **Challenge:** Which option repeats the header row on following pages?

### Answers

1. Add `['Pencil', '5', '$0.50']` after the pen row.
2. Use `headerRows: 1` when the first row is the one header row.

### Further reading

- [PDFKit tables](https://pdfkit.org/docs/table.html)
