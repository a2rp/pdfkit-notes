# 1. PDF and PDFKit overview

A PDF is a portable document format designed to preserve page layout across devices. A PDF can contain text, fonts, images, vector drawings, links, forms, metadata, and page navigation. A PDF viewer displays the finished file; PDFKit is a JavaScript library that helps your program create one.

This course covers the JavaScript PDFKit project for Node.js and browser apps, documented at [pdfkit.org](https://pdfkit.org/). It is different from Apple’s PDFKit framework. In Node.js, PDFKit creates a `PDFDocument`, writes PDF bytes to a writable stream, and finalizes the document when you call `end()`.

Think of a document as a page-by-page drawing program. You choose a page size, position text or graphics, and let PDFKit produce the file. For example, these are conceptual building blocks:

```js
// Create a document
const { PDFDocument } = require('pdfkit');
const doc = new PDFDocument();

// Add content
 doc.text('A small report');

// Finish writing the PDF
 doc.end();
```

This snippet alone does not save a file; later chapters connect the document stream to a destination. PDFKit does not decide what your invoice should say or validate your business data. Your application supplies the data and layout.

## Where PDFKit fits

A typical flow is: application data → layout code → PDFKit document stream → file or HTTP response → PDF viewer. Keep data preparation separate from page drawing so the layout is easier to test. Use realistic test values and inspect the generated file in more than one viewer for important documents.

## Practice

1. **Exercise:** Is PDFKit a PDF viewer or a PDF generator?
2. **Challenge:** Name three kinds of content a PDF can hold.

### Answers

1. It is a library for generating PDF documents.
2. Any three: text, images, vector graphics, links, forms, metadata, outlines, or fonts.

### Further reading

- [PDFKit getting started](https://pdfkit.org/docs/getting_started.html)
- [PDF format overview](https://pdfkit.org/docs/guide.pdf)
