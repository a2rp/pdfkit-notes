# 31. Project: image-rich report generator

This project creates a short report with a logo, title, summary, and table. Put a small PNG or JPEG at `assets/logo.png`, or remove the image line if you do not have one. The path should point only to an application-owned file.

```js
const fs = require('node:fs');
const { PDFDocument } = require('pdfkit');

const report = {
  title: 'Weekly Store Summary',
  summary: 'Sales remained steady. The top items are listed below.',
  rows: [
    ['Product', 'Units', 'Revenue'],
    ['Notebook', '18', '$81.00'],
    ['Pen', '42', '$52.50'],
    ['Folder', '11', '$33.00'],
  ],
};

const doc = new PDFDocument({ size: 'A4', margin: 48, info: { Title: report.title } });
const output = fs.createWriteStream('weekly-report.pdf');
doc.pipe(output);
output.on('finish', () => console.log('weekly-report.pdf created'));
output.on('error', console.error);
doc.on('error', console.error);

if (fs.existsSync('assets/logo.png')) {
  doc.image('assets/logo.png', 48, 40, { fit: [90, 50] });
}
doc.font('Helvetica-Bold').fontSize(22).text(report.title, 155, 48, { width: 390 });
doc.moveDown(3);
doc.font('Helvetica').fontSize(11).text(report.summary);
doc.moveDown();
doc.table({
  data: report.rows,
  headerRows: 1,
  columnStyles: [220, 70, 100],
  defaultStyle: { padding: 6 },
});
doc.end();
```

Run with `node report.js`, then inspect the PDF. Try a longer summary, more rows, and a missing image. For production, do not use `existsSync` as a substitute for handling read errors; validate assets during startup or catch failures intentionally.

## Exercises and challenge

1. Add a fourth product row.
2. Add a footer with the report date.
3. Challenge: how would you make each report table’s header repeat on later pages?

### Answers

1. Add another array such as `['Marker', '7', '$14.00']` to `rows`.
2. Draw a footer near `doc.page.height - doc.page.margins.bottom`, taking care not to overlap content; a page-added event or buffered-page pass can help.
3. Set `headerRows: 1` for the first row of the `data` array.

### Further reading

- [PDFKit images](https://pdfkit.org/docs/images.html)
- [PDFKit tables](https://pdfkit.org/docs/table.html)
- [PDFKit pages](https://pdfkit.org/docs/getting_started.html)
