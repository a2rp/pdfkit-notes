# 16. Metadata, outlines, and navigation

Metadata describes a document to readers and software. PDFKit lets you set fields such as title, author, subject, keywords, creation date, and modification date through `doc.info` or constructor options.

```js
const doc = new PDFDocument({
  info: {
    Title: 'Product Guide',
    Author: 'Example Company',
    Subject: 'Getting started with the product',
    Keywords: 'guide, product, help',
  },
});
```

Use accurate metadata and avoid putting confidential information into fields that may be inspected. A PDF outline is a bookmark tree shown by many PDF readers. PDFKit exposes `doc.outline.addItem()`:

```js
const intro = doc.outline.addItem('Introduction');
doc.text('Introduction content...');
intro.addItem('Goals');
```

Create bookmarks in the same logical order as the document and test them in a viewer. PDFKit documents page bookmarks and outline options; advanced navigation behavior may vary between readers. A table of contents printed on the page is separate from the PDF’s interactive outline.

Metadata and bookmarks help users find and understand a document, but do not replace semantic headings, accessible reading order, or a well-designed contents page.

## Practice

1. **Exercise:** Set the document title to `Training Notes`.
2. **Challenge:** What is the difference between a printed table of contents and a PDF outline?

### Answers

1. `doc.info.Title = 'Training Notes';` (or set it in the constructor options).
2. A printed contents page is visible page content; an outline is an interactive bookmark tree in the PDF viewer.

### Further reading

- [PDFKit getting started: metadata](https://pdfkit.org/docs/getting_started.html)
- [PDFKit outlines](https://pdfkit.org/docs/outline.html)
