# 25. Building reports and multipage documents

A report often combines a title, summary, table, charts, and notes. Separate data preparation from drawing: validate and sort the input first, then pass clean values to PDFKit. This keeps page layout from becoming tangled with business logic.

```js
const report = {
  title: 'Monthly Sales',
  rows: [
    ['Month', 'Orders', 'Revenue'],
    ['January', '42', '$2,400'],
    ['February', '51', '$2,950'],
  ],
};

doc.font('Helvetica-Bold').fontSize(22).text(report.title);
doc.moveDown();
doc.font('Helvetica').fontSize(10);
doc.table({ data: report.rows, headerRows: 1 });
doc.moveDown();
doc.text('Prepared for the operations team.');
```

PDFKit’s table method tracks the current document position and can flow rows across pages. Use repeated header rows for long tables. For charts, draw shapes and labels or include an image generated elsewhere. Keep the chart’s data available as text or a table so the report remains understandable without color or graphics.

For long documents, test a one-page case, a page-boundary case, and a many-page case. Check that headings do not become stranded at the bottom of a page, that footer space is reserved, and that large tables remain readable. For very complex pagination, calculate section heights before drawing or use a layout helper built for your requirements.

## Practice

1. **Exercise:** Add a second summary paragraph below the report table.
2. **Challenge:** What test case is especially useful for finding page-break bugs?

### Answers

1. Call `doc.moveDown()` and then `doc.text('Your summary...')` after the table.
2. A document whose content ends just before, at, and just after a page boundary; also test several pages of table rows.

### Further reading

- [PDFKit tables](https://pdfkit.org/docs/table.html)
- [PDFKit text flow](https://pdfkit.org/docs/text.html)
