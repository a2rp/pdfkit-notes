# 10. Page flow headers and footers

Long text can flow onto new pages. PDFKit adds a new page automatically when flowing content reaches the bottom margin. You can also call `addPage()` for a deliberate section break. Repeated headers can be drawn when a page is added:

```js
doc.on('pageAdded', () => {
  doc.save();
  doc.fontSize(9).fillColor('#666666').text('Quarterly report', 50, 25);
  doc.restore();
});
```

`save()` and `restore()` protect the document’s drawing state so header color and font do not leak into body content. Design the header inside the page margins and reserve enough top space for it. For body paragraphs, flow text rather than placing every line manually.

Page numbers are often easiest with buffered pages. Create the document with `{ bufferPages: true }`, add all content, then loop through the buffered page range and draw the number at a fixed position:

```js
const range = doc.bufferedPageRange();
for (let i = range.start; i < range.start + range.count; i++) {
  doc.switchToPage(i);
  doc.save();
  doc.fontSize(9).text(`Page ${i + 1}`, 0, doc.page.height - 35, {
    align: 'center', width: doc.page.width,
  });
  doc.restore();
}
doc.end();
```

Page indexes may start at zero, so add one for human-readable numbering. Buffering keeps pages in memory; for very large files consider another strategy or a post-processing step. Test long and short documents, since a short document may have only one page.

## Practice

1. **Exercise:** Add a report header that uses a muted gray and 9-point text.
2. **Challenge:** Why might buffering all pages be a concern for a very large PDF?

### Answers

1. Use the `pageAdded` handler above with a chosen header string and `fillColor('#666666')`.
2. Buffered page objects use memory; large documents can consume too much memory.

### Further reading

- [PDFKit pages and document options](https://pdfkit.org/docs/getting_started.html)
- [PDFKit text flow](https://pdfkit.org/docs/text.html)
