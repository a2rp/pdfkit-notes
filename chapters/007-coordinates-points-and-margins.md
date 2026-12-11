# 7. Coordinates, points, and margins

PDFKit uses PDF points for page measurements: 72 points equal one inch. A common page size such as US Letter is 612 × 792 points; A4 is a different size. Coordinates begin at the top-left of the page: `x` increases to the right and `y` increases downward.

```js
doc.fontSize(18).text('Placed at x=72, y=72', 72, 72);
doc.rect(72, 110, 200, 60).stroke();
```

The document has a current text position. Calling `text()` without explicit coordinates places content at the current point and advances that point after drawing. Explicit coordinates are useful for fixed layouts such as labels; flow-based text is easier for paragraphs that wrap and continue down the page.

Margins define the normal text area and can be read from the current page. A simple inner rectangle might use:

```js
const { left, right, top, bottom } = doc.page.margins;
const contentWidth = doc.page.width - left - right;
const contentHeight = doc.page.height - top - bottom;
```

Use `doc.page.width` and `doc.page.height` instead of hard-coded page dimensions when a document supports multiple sizes. Leave enough padding for printers and visual comfort. Test coordinates with temporary guide lines or `debug` options while learning.

## Practice

1. **Exercise:** How many points are in a 2-inch horizontal distance?
2. **Challenge:** Calculate content width for a 612-point page with 54-point left and right margins.

### Answers

1. `2 * 72 = 144` points.
2. `612 - 54 - 54 = 504` points.

### Further reading

- [PDFKit getting started: pages and coordinates](https://pdfkit.org/docs/getting_started.html)
- [PDFKit text options](https://pdfkit.org/docs/text.html)
