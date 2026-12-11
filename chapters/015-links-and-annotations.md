# 15. Links and annotations

PDF annotations add interactive or review features on top of page content. A text link can be created with the `link` option:

```js
doc.fillColor('blue').text('Read the documentation', {
  link: 'https://pdfkit.org/docs/',
  underline: true,
});
```

PDFKit also supports annotation helpers for links, notes, highlights, underlines, strikes, and other features. Annotation rectangles use page coordinates, so verify that the clickable area matches the visible text or shape. Use clear link text instead of printing a long URL as the only label.

```js
doc.text('Open the project site', 50, 100, {
  width: 200,
  link: 'https://example.com',
});
```

External links should use expected protocols and destinations. Validate URLs that come from user data; do not create active links from arbitrary untrusted strings. Some viewers display annotations differently, so test the PDF in common target viewers and with keyboard navigation when accessibility matters.

A link annotation is not a substitute for descriptive text. For a report, use link labels that make sense when read out of context, such as “Download the annual report” rather than “click here.”

## Practice

1. **Exercise:** Add a clickable link to `https://pdfkit.org/` with descriptive text.
2. **Challenge:** Why is `link: userSuppliedUrl` risky without validation?

### Answers

1. `doc.text('Visit PDFKit documentation', { link: 'https://pdfkit.org/' });`
2. The destination could be unexpected or malicious; validate allowed schemes and destinations before embedding links.

### Further reading

- [PDFKit annotations](https://pdfkit.org/docs/annotations.html)
- [PDFKit text link options](https://pdfkit.org/docs/text.html)
