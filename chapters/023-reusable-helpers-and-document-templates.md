# 23. Reusable helpers and document templates

A reusable helper keeps layout rules in one place. Instead of copying the same header drawing code into every report, create a function that accepts the document and the values to display.

```js
function drawHeader(doc, title) {
  doc.save();
  doc.font('Helvetica-Bold').fontSize(18).fillColor('#17324d');
  doc.text(title, 50, 40, { width: doc.page.width - 100 });
  doc.moveTo(50, 68).lineTo(doc.page.width - 50, 68).stroke('#aab7c4');
  doc.restore();
}
```

Call the helper on the first page and from a `pageAdded` handler for later pages. Make sure the header does not trigger another page break. Use a separate function for a footer or repeated table heading. Pass options such as colors, margins, and title explicitly instead of relying on hidden global state.

A template can separate data preparation from presentation:

```js
function drawCustomerBlock(doc, customer) {
  doc.font('Helvetica-Bold').text(customer.name);
  doc.font('Helvetica').text(customer.email);
}
```

Validate required fields before drawing. Keep functions small and give them one responsibility, such as drawing a line item or adding metadata. Test helper output as part of a full generated PDF; a unit test can also verify calculations and data formatting separately.

## Practice

1. **Exercise:** Write a `drawFooter(doc, pageNumber)` helper that prints a small page number.
2. **Challenge:** Why pass `title` as a parameter instead of reading a global variable?

### Answers

1. For example: `function drawFooter(doc, n) { doc.save(); doc.fontSize(9).text(String(n), 50, doc.page.height - 35); doc.restore(); }`.
2. Explicit inputs make the helper reusable, easier to test, and less dependent on unrelated program state.

### Further reading

- [PDFKit document options and page events](https://pdfkit.org/docs/getting_started.html)
- [PDFKit text layout](https://pdfkit.org/docs/text.html)
