# 33. Best practices and common pitfalls

Use these habits for reliable PDF generation:

- Separate validated data from drawing code; make layout helpers accept explicit inputs.
- Use streams for large documents and handle both document and destination errors.
- Call `doc.end()` exactly once after adding all content.
- Choose fonts with the required glyphs and confirm embedding rights.
- Use page flow for paragraphs and tables; use fixed coordinates for deliberate labels and diagrams.
- Check page boundaries, long values, missing assets, and output in real PDF viewers.
- Restrict file paths, input size, row count, runtime, and endpoint access.
- Treat accessibility, metadata, password protection, and viewer compatibility as requirements to test—not checkboxes that automatically guarantee compliance.

Common mistakes include ending the document before all content is added, assuming the output file exists as soon as `doc.end()` is called, scaling an image by setting both width and height and accidentally distorting it, forgetting to reserve room for a footer, trusting a browser-provided invoice total, and embedding a font without checking its license.

Before release, generate examples with an empty dataset, long text, special characters, many pages, and missing optional images. Check accessibility structure if required. Keep package versions pinned and compare output after upgrades. Use secure delivery for sensitive reports; PDF permission flags alone are not a full security boundary.

## Practice

1. **Exercise:** Name the method that finalizes a PDFKit document.
2. **Challenge:** A long table overlaps the footer. Give two ways to address it.

### Answers

1. `doc.end()`.
2. Reserve bottom margin/footer space and let the table flow across pages; alternatively, add a tested pagination/layout strategy that draws the footer after content on each page.

### Further reading

- [PDFKit getting started](https://pdfkit.org/docs/getting_started.html)
- [PDFKit accessibility](https://pdfkit.org/docs/accessibility.html)
