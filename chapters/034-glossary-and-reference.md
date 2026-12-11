# 34. Glossary and reference

## Glossary

- **Annotation:** Interactive or review feature attached to a PDF page, such as a link or note.
- **Blob:** Browser object representing immutable binary data, often used for downloads.
- **Buffer:** Node.js object for binary data held in memory.
- **Document outline:** Interactive bookmark tree shown by many PDF readers.
- **Font embedding:** Including font data in a PDF so text can render without the recipient having the same font installed.
- **Margin:** Space between the page edge and the normal content area.
- **Metadata:** Descriptive document properties such as title, author, and subject.
- **PDFDocument:** PDFKit class that represents a document and produces a readable stream.
- **Point:** PDF layout unit; 72 points equal one inch.
- **Readable stream:** Node.js source of data that can be connected to a writable destination.
- **Tagged PDF:** PDF with structural information that can help assistive technologies understand content and order.
- **Writable stream:** Node.js destination that accepts generated data, such as a file or HTTP response.

## Quick reference

```js
const { PDFDocument } = require('pdfkit');
const fs = require('node:fs');
const doc = new PDFDocument({ size: 'A4', margin: 50 });
doc.pipe(fs.createWriteStream('example.pdf'));
doc.fontSize(18).text('Hello PDF');
doc.end();
```

Remember: pipe to a destination, add content, call `end()`, wait for the destination’s `finish` event, and inspect the resulting PDF.

## Official links

- [PDFKit getting started](https://pdfkit.org/docs/getting_started.html)
- [Text](https://pdfkit.org/docs/text.html) · [Images](https://pdfkit.org/docs/images.html) · [Vector graphics](https://pdfkit.org/docs/vector.html)
- [Tables](https://pdfkit.org/docs/table.html) · [Forms](https://pdfkit.org/docs/forms.html) · [Annotations](https://pdfkit.org/docs/annotations.html)
- [Accessibility](https://pdfkit.org/docs/accessibility.html) · [Outlines](https://pdfkit.org/docs/outline.html)
- [PDFKit source and releases](https://github.com/foliojs/pdfkit)

## Final self-check

Can you create a document and stream it to a file, control page size and margins, style flowing text, place images, draw vectors, create a table and link, explain the limits of accessibility and permissions, test output, and validate data before generating an invoice? Revisit the relevant chapter and rebuild the examples without copying them line by line.

## Practice

1. **Exercise:** What is the name of PDFKit’s main document class?
2. **Challenge:** What should you do after generating a PDF that must work for users of assistive technology?

### Answers

1. `PDFDocument`.
2. Add and verify meaningful logical structure, reading order, language, and alternatives; test with a PDF accessibility checker and assistive technology. Do not assume visual correctness guarantees conformance.
