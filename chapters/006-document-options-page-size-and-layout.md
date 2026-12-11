# 6. Document options, page size, and layout

Pass options to `PDFDocument` to control page size, orientation, margins, metadata, and other document behavior. PDFKit adds the first page automatically unless you disable `autoFirstPage`.

```js
const doc = new PDFDocument({
  size: 'A4',
  layout: 'portrait',
  margins: { top: 54, bottom: 54, left: 60, right: 60 },
  info: { Title: 'Study Guide', Author: 'Example Author' },
});
```

`size` can be a predefined paper size or a width/height array in PDF points. `layout` is usually `portrait` or `landscape`. Page size and margin choices affect available writing area; use the same choices consistently in a document unless a section intentionally changes orientation.

You can add another page with options:

```js
doc.addPage({ size: 'A4', layout: 'landscape', margin: 40 });
doc.text('Wide comparison table');
```

The document’s `pageAdded` event lets you draw repeated elements whenever a page is created. Use it carefully: content that triggers additional pages can also trigger the handler. Header/footer patterns and page flow are covered later.

PDF viewers can show a page layout preference through options such as `pageLayout`, but that is a viewing hint, not a replacement for choosing readable page dimensions. Check PDFKit’s current option list for the installed version.

## Practice

1. **Exercise:** Create an A4 landscape document with 40-point margins.
2. **Challenge:** What does `autoFirstPage: false` change?

### Answers

1. `const doc = new PDFDocument({ size: 'A4', layout: 'landscape', margin: 40 });`
2. It prevents PDFKit from adding the initial page automatically; add a page explicitly before drawing.

### Further reading

- [PDFKit getting started: document options and pages](https://pdfkit.org/docs/getting_started.html)
- [PDFKit paper sizes](https://pdfkit.org/docs/paper_sizes.html)
