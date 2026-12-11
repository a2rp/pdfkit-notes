# 19. Accessibility and tagged PDFs

A PDF’s visual appearance is only one part of usability. Screen-reader users need meaningful reading order, document language, headings, descriptions for meaningful images, and correctly structured lists and tables. PDFKit supports marked content and logical structure APIs, but its accessibility documentation lists limitations—for example, annotations and forms are not currently included in its logical-structure support. Do not promise PDF/UA conformance without validating the complete output.

A simple marked paragraph can look like this:

```js
const paragraph = doc.markStructureContent('P');
doc.text('This paragraph has a structural tag. ');
doc.endMarkedContent();
doc.addStructure(doc.struct('P', paragraph));
```

For accessible output, create logical structure in the same order that a person should read the page. Add alt text or actual text to meaningful visual elements; mark decorative content as an artifact. Give the document a useful title and natural language. Use embedded fonts where the target standard requires them.

Accessibility is not a last-minute switch. Layout, content order, image descriptions, tables, links, and form fields must work together. Run a PDF accessibility checker and manually test with assistive technology. PDFKit’s API support does not itself prove conformance; some standards require checks beyond what a library can generate.

## Practice

1. **Exercise:** What should a meaningful chart include for a screen-reader user?
2. **Challenge:** Does setting `tagged: true` by itself guarantee PDF/UA compliance?

### Answers

1. A useful text summary or structured data equivalent, and appropriate alternative text/structure.
2. No. Correct tags, reading order, metadata, language, fonts, artifact handling, and validation are also required; the library documents feature limitations.

### Further reading

- [PDFKit accessibility guide](https://pdfkit.org/docs/accessibility.html)
- [PDFKit document options](https://pdfkit.org/docs/getting_started.html)
